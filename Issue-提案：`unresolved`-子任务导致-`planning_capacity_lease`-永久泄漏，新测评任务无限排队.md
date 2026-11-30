## 标题

`[AutoEval][Scheduler] 子任务进入 unresolved 后容量租约永不释放，导致后续测评任务长期停留在"排队中/等待执行资源"`

## 类型 / 优先级

- 类型：Bug（资源泄漏 / 调度死锁）
- 优先级：P1（可让整个执行资源节点对新任务不可用，且无自愈）
- 组件：`autoeval.evaluation`（容量调度）、`orchestration`、`isolated_cleanup`、`reconciler`
- 影响版本：平台 `9e0af99`（`/app/src/autoeval/evaluation/*`）

## 现象

控制台提交 113 样本 DeepSWE 测评后，任务详情页一直显示：

```text
任务 52de4930    排队中
当前阶段：排队中
提示：提交已接收，正在等待执行资源
当前耗时：18 分 27 秒（持续增长）
样本执行进度：等待作业启动
```

平台侧状态：

```text
evaluation_run.state        = queued
dataset_execution.state     = pending
evaluation_execution_round  = 无记录
evaluation_execution_shard  = 无记录
dataset_execution_environment = 无记录
```

即：任务已入库，但调度器始终没有为它申请容量租约，也不会报错、不会超时、不会自动重试成功。

实际卡住时长约 **33 分钟**（`07:41:16` → `08:14:02` UTC），期间无任何进展。

## 关键证据

### 1. 存在一条 5 天前的未释放租约

```text
lease_id    = ae16c207-15df-4e5f-ae8b-190bae3c31de
created_at  = 2026-11-25 16:48:20.052042+00
node_id     = 40e9ccd91d7024e93fff1d26c5dc74301820fb7bf7877c4a77326e24f5c2959e
owner_id    = c34a8f1e-1e19-4fd6-b625-8b80b27ffdea
demand      = {"cpu": 2.5, "mem": 8448, "disk": 20, "networks": 1}
released    = false
```

### 2. 该租约的 owner 是一个永远无法终结的僵尸执行

```text
evaluation_run.state   = cancelling      ← 停在 cancelling，从未进入 cancelled
dataset_execution.state = unresolved     ← 不在 DATASET_TERMINAL 集合内
dataset_execution.started_at = 2026-11-25 16:48:20+00
```

`bb9d8ac6-404d-4a6f-8980-5b765e7ca737` 从 11 月 25 日卡到 11 月 30 日，**5 天**未收敛。

### 3. 释放该租约后，新任务立即恢复

```sql
update planning_capacity_lease set released = true
 where id = 'ae16c207-15df-4e5f-ae8b-190bae3c31de' and released = false;
```

执行后，调度器立刻创建新租约并启动任务：

```text
新 lease_id = 99c7677d-e8ab-44f3-9fa9-b20b44dd668a
run 52de4930.state = running
dataset_execution.state = running
started_at = 2026-11-30 08:14:02 UTC
```

## 根因分析

### 根因 A：`unresolved` 不在终态集合，`clean_terminal_jobs` 永不触发释放

```python
# infrastructure/domain.py:40
DATASET_TERMINAL = frozenset({DatasetState.SUCCEEDED, DatasetState.FAILED, DatasetState.CANCELLED})
```

```python
# evaluation/orchestration.py:721
async def clean_terminal_jobs(sessions, settings, children, adapters, env_model, isolated):
    terminal = {child.id: child for child in children if child.state in TERMINAL}
    if not terminal:
        return False                      # ← unresolved 子任务直接跳过
    ...
    await release(session, owner)          # ← 唯一的正常释放点
```

`unresolved` 既不是 ACTIVE 也不是 TERMINAL，因此：

- 不会进入 `terminal` 字典；
- `release()` 永远不被调用；
- 也没有其他兜底路径来处理它。

### 根因 B：`unresolved` 是"故意保留租约"的设计，但没有配套回收

```python
# evaluation/orchestration.py:262
if observation.state in {"unknown", "cleaned"}:
    await update_child(
        sessions,
        child,
        state="unresolved",
        summary={
            "reason": "Remote state uncertain; lease retained, no automatic resubmission"
        },
    )
    child.state = "unresolved"
    continue
```

这个分支在远端状态不确定时**主动保留租约**，以避免重复提交产生双重计费。设计意图合理，但缺少：

- 租约 TTL / 过期时间；
- 后台 reconciler 对这些 `unresolved` 执行做最终裁决；
- 人工确认入口（acknowledge / force-release）。

### 根因 C：`CapacityLease` 没有过期语义

```python
# evaluation/models.py:77
class CapacityLease(Record, Base):
    __tablename__ = "planning_capacity_lease"
    owner_id: Mapped[uuid.UUID] = mapped_column(unique=True)
    node_id: Mapped[str] = mapped_column(String(128), index=True)
    demand: Mapped[dict] = mapped_column(JSONB)
    released: Mapped[bool] = mapped_column(default=False)
```

只有 `released` 布尔位，没有 `expires_at`、没有 `heartbeat`、没有 stale 判定。

### 根因 D：`acquire()` 无条件信任所有未释放租约

```python
# evaluation/resource_allocation.py:59
leases = (await session.scalars(
    select(CapacityLease).where(
        CapacityLease.node_id == node,
        CapacityLease.released.is_(False),
    )
)).all()
used = {k: sum(row.demand.get(k, 0) for row in leases) for k in demand}
if not fits(demand, used, resource):
    return False
```

只要租约没被显式释放，就永远计入已用容量，无论它已经存在了 5 秒还是 5 天。

### 根因 E：`reclaim_child` 只处理 `cleanup_pending`，异常时静默滞留

```python
# evaluation/isolated_cleanup.py:36
row = await session.get(model, owner, with_for_update=True)
if row is None or row.state != "cleanup_pending":
    return                                    # ← unresolved 直接返回
...
except (OSError, RuntimeError, ValueError):
    log.warning("Isolated cleanup deferred for child %s", owner)
    return                                    # ← 只打日志，不释放
except Exception:
    log.warning("Isolated cleanup deferred for child %s", owner)
    return
```

失败只记 warning，没有重试计数上限、没有升级为 run 级失败、没有告警。

### 根因 F：run 卡在 `cancelling` 无人推进

`bb9d8ac6-...` 的取消流程走到 `cancelling` 后停止：

```text
evaluation_run.state = cancelling   （5 天）
```

现有 reconciler 只处理"容器还在"的情形，对这种"执行已 unresolved、run 已 cancelling"的组合没有终态化路径，导致租约归属的执行对象永远不是 terminal。

## 影响

1. **调度层资源泄漏**
   单条泄漏租约即可长期占用节点容量；多条泄漏会让节点对新任务完全不可用。

2. **用户侧表现为"永远排队"**
   UI 只显示"排队中 / 等待执行资源"，没有原因、没有预期时间、没有可操作提示，用户无法自助解决。

3. **无自愈能力**
   必须人工查库、手工执行 SQL 才能恢复；重启服务也不会自动清理。

4. **静默失败**
   全流程没有异常、没有告警，只有 `log.warning`（且该 warning 甚至不覆盖此路径）。

5. **容量统计失真**
   任何基于 `planning_capacity_lease` 的容量视图都会长期偏高。

## 期望行为

1. `unresolved` 执行必须有明确的最终归宿：
   - 要么由 reconciler 收敛到 `failed` / `cancelled` 并释放租约；
   - 要么由人工确认后强制释放。
2. 容量租约必须有生命周期约束：
   - `expires_at` 或 `heartbeat_at`；
   - 超过阈值未续租的租约视为 stale，不再计入 `used`，并进入待回收队列。
3. run 长期停留在 `cancelling` 时，必须被 reconciler 收敛为 `cancelled`，并级联终结其子执行与租约。
4. 排队必须有可解释性：
   - run 上记录 `waiting_capacity` 的具体原因（哪个节点、差多少、被哪个 owner 占用）；
   - UI 展示原因。
5. 泄漏必须可观测：
   - 指标：`capacity_lease_unreleased_total`、`capacity_lease_stale_total`、`capacity_lease_age_seconds`；
   - 超过阈值（如 1 小时）告警。

## 建议修复

### 1. 引入租约心跳与过期（推荐，治本）

```python
class CapacityLease(Record, Base):
    ...
    released: Mapped[bool] = mapped_column(default=False)
    heartbeat_at: Mapped[datetime | None]
    expires_at: Mapped[datetime | None]
```

- `acquire()` 时写入 `expires_at = now + lease_ttl`；
- 活跃执行周期性续租；
- `acquire()` 计算 `used` 时只统计 `released = false and expires_at > now`；
- 另有 sweeper 把过期租约标记 `released = true`（并记录原因 `expired`）。

注意：不能仅靠 TTL 就立刻允许同 owner 重复提交，需与"禁止自动重提"策略配合。

### 2. 让 `unresolved` 成为可回收状态

```python
RECLAIMABLE = {"unresolved"}

async def sweep_unresolved_leases(sessions, settings):
    # 查找 unresolved 且超龄的子执行
    # 尝试确认远端无容器 → 标记 cancelled/failed → release 租约
    # 无法确认 → 升级为人工待办，并在 UI 暴露"需要确认"
```

关键点：**不能因为 uncertainty 而永久占用容量**；应把不确定性暴露给用户，而不是让调度器静默死锁。

### 3. run 级终态收敛

对 `state = cancelling` 且所有子执行均不活跃（`unresolved` / 无容器）的 run：

```text
cancelling → cancelled
```

并级联：

- 子执行 `unresolved` → `cancelled`（附 `reason = "lease_reclaimed_after_timeout"`）；
- 释放对应 `planning_capacity_lease`；
- 清理 `dataset_execution_environment`（若已 `cleaned`）。

### 4. 排队原因落地

在 `dataset_execution.summary` 写入：

```json
{
  "waiting_capacity": {
    "node_id": "...",
    "demand": {"cpu": 24.5, "mem": 98560, "disk": 240, "networks": 12},
    "used": {"cpu": 2.5, "mem": 8448, "disk": 20, "networks": 1},
    "blocking_owners": ["c34a8f1e-..."],
    "stale_owners": ["c34a8f1e-..."],
    "since": "2026-11-30T07:41:16Z"
  }
}
```

### 5. 清理路径不再静默

`isolated_cleanup.reclaim_child` / `clean_terminal_jobs` 中：

- 记录 `cleanup_attempts`；
- 超过 N 次后置 `cleanup_failed` 并告警；
- 不再仅 `log.warning` 后 `return`。

## 临时缓解（当前现场做法）

```sql
-- 仅在确认远端容器已不存在时执行
update planning_capacity_lease
   set released = true
 where id = '<lease_id>'
   and released = false;
```

排查用查询：

```sql
-- 找出长期未释放的租约及其归属
select l.id, l.created_at, l.node_id, l.demand, l.owner_id,
       e.state as exec_state, r.state as run_state
  from planning_capacity_lease l
  left join dataset_execution e on e.id = l.owner_id
  left join evaluation_run r on r.id = e.run_id
 where l.released = false
 order by l.created_at;
```

## 验收标准

1. 构造 `unresolved` 子执行，等待 reconciler 周期后：
   - 租约 `released = true`；
   - run 进入 `cancelled` / `failed`；
   - 新任务可被立即调度。
2. 构造超过 TTL 的租约：
   - 不再计入 `used`；
   - 有指标与告警；
   - 有审计记录（`released_reason = expired`）。
3. 正常取消流程回归：`cancelling` 必须在有限时间内进入 `cancelled`。
4. 正常成功/失败流程回归：租约在 `clean_terminal_jobs` 中被释放，无新增泄漏。
5. 进程崩溃/重启后，遗留租约能在重启后被回收。
6. 排队中的 run 在 UI 上能看到阻塞原因与阻塞 owner。
7. 并发场景：多 run 同时申请容量，无重复租约、无 `owner_id` 唯一约束冲突。

## 回归测试建议

- `test_lease_released_when_child_unresolved`
- `test_stale_lease_not_counted_in_capacity`
- `test_run_cancelling_converges_to_cancelled`
- `test_acquire_idempotent_for_same_owner`
- `test_cleanup_failure_escalates_after_attempts`
- `test_waiting_capacity_reason_recorded`

## 附：现场时间线

| 时间（UTC） | 事件 |
| --- | --- |
| 2026-11-25 16:48:20 | 僵尸执行 `c34a8f1e...` 启动并申请租约 `ae16c207...` |
| 2026-11-25 16:48:20 | run `bb9d8ac6...` 进入 `cancelling` |
| 2026-11-25 ~ 11-30 | 租约一直 `released = false`，无人处理 |
| 2026-11-30 07:41:16 | 新任务 `52de4930...` 提交，进入 `queued` |
| 2026-11-30 07:41 ~ 08:14 | UI 持续显示"排队中 / 等待执行资源" |
| 2026-11-30 08:0x | 人工将 `ae16c207...` 置为 `released = true` |
| 2026-11-30 08:14:02 | 新租约 `99c7677d...` 创建，任务开始执行 |

## 备注

- 本次泄漏的直接证据（SQL 记录、时间线、代码路径）均已核对；
- 单纯从 demand 数值看，单条租约本身未必足以耗尽节点容量，因此建议在修复时**同时核查 `fits()` 的判定输入**（`network_available`、`override_cpus`/`override_memory_mb` 是否取到预期值），确认是否存在"容量虚占"或"准入门槛过严"的叠加因素；
- 无论该叠加因素是否存在，`unresolved → 租约永不释放` 本身已构成必须修复的缺陷。
