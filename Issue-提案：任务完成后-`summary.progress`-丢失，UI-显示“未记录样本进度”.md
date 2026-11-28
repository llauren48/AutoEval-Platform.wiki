## 标题

`[AutoEval][backend/frontend] 任务收尾覆盖 summary 时丢失 progress，已完成任务显示“未记录样本进度”`

## 类型 / 优先级

- 类型：Bug（进度元数据契约不一致）
- 优先级：P1（用户无法从任务详情确认完成样本数；不影响评分/报告）
- 组件：
  - 后端：`autoeval.evaluation` 结果收尾 / `dataset_execution.summary` 写入
  - 前端：`index-*.js` 的样本进度格式化逻辑

## 现象

任务 `f1505d6a-6df9-46cc-9e7c-a8507947faf5` 已完整完成：

```text
run state: completed
dataset execution: succeeded
case_execution_record: 5 条，全部 succeeded
report: e243d42b-3123-4fc7-9c83-cd17bbe5ff01
validity: complete
scored_cases: 5 / expected_cases: 5 / observed_cases: 5
```

但任务详情页显示：

```text
样本执行进度
未记录样本进度
未记录有效样本计数
```

### 关键证据

最终 `dataset_execution.summary`：

```json
{
  "validity": "complete",
  "gate_status": "not_applicable",
  "failed_cases": 0,
  "score_source": "ais_bench_results_json",
  "scored_cases": 5,
  "attempt_count": 5,
  "missing_cases": 0,
  "expected_cases": 5,
  "observed_cases": 5,
  "token_coverage": {...},
  "adaptor_revision": "955089ab...",
  "metric_conversion": "not_verified",
  "upstream_total_score": 0.2
}
```

**没有 `progress` 字段。**

任务运行中曾经返回过：

```json
{
  "progress": {
    "finish_count": 0,
    "total_count": 5,
    "source": "harbor_result_files"
  }
}
```

说明样本总数和进度通道本身是通的，只是在任务收尾/最终 summary 写入时 `progress` 没有被保留。

## 前端行为

前端进度组件只读取：

```js
const p = task.summary?.progress;
if (!p) return "未采集样本进度";
if (typeof p.finish_count !== "number" || typeof p.total_count !== "number") {
  return "执行状态已采集，等待样本计数";
}
return `已完成 ${p.finish_count}/${p.total_count}`;
```

因此：

- 运行中 `progress` 存在 → 可以显示 `0/5`；
- 完成后最终 summary 没有 `progress` → 显示“未记录样本进度”；
- 前端没有回退使用 `selected_cases`、`observed_cases` 或 case 记录数。

## 根因

**任务收尾时把 `dataset_execution.summary` 替换为结果摘要，但没有合并最后一次 monitor progress。**

结果是：

- 样本、case、评分、报告都正常；
- 仅实时进度元数据在最终状态中丢失；
- UI 将“progress 缺失”误显示为“样本未记录”。

这不是样本执行失败，也不是 case 丢失。

## 建议修复

### 方案 A（推荐，后端修复）

在写入最终 `dataset_execution.summary` 时保留最后一次进度，例如：

```json
{
  "validity": "complete",
  "scored_cases": 5,
  "observed_cases": 5,
  "expected_cases": 5,
  "progress": {
    "finish_count": 5,
    "total_count": 5,
    "source": "final",
    "snapshot_kind": "final"
  },
  ...
}
```

实现要求：

1. 收尾时读取最后一次 monitor observation；
2. 如果最终 summary 不含 `progress`，合并/保留最后 progress；
3. 将 `finish_count` 固定为实际完成数（5），`total_count` 为选择样本数（5）；
4. 不得用 `progress` 覆盖评分字段；
5. 旧任务/无 monitor 的历史记录允许 `progress` 缺失，但新任务应保证字段存在。

### 方案 B（前端兜底）

前端在 `progress` 缺失时，回退使用任务级字段：

```js
if (!p) {
  const total = task.selected_cases ?? task.snapshot?.sample_count;
  const done = task.observed_cases ?? task.summary?.observed_cases;
  if (typeof done === "number" && typeof total === "number") {
    return `已完成 ${done}/${total}`;
  }
  return "未记录样本进度";
}
```

这样即使后端历史数据缺失，已完成任务也能显示 `5/5`。

### 方案 C（数据修复）

对已完成的 run，仅在前端兜底，不修改历史 `summary`；如后续 API 做回填，可使用：

```text
case_execution_record 中 succeeded 数量 = finish_count
report.summary.expected_cases = total_count
```

## 验收标准

1. 新提交的 5 样本任务：
   - 运行中显示 `0/5`；
   - 完成后显示 `5/5`，不再显示“未记录样本进度”。
2. 全量任务完成后显示实际完成数/113。
3. case 记录、报告、评分保持不变。
4. 历史已完成任务在前端兜底后也能显示 `observed_cases/expected_cases`。
5. 不引入 `finish_count > total_count` 或 `0/0`。

## 测试

- 后端单元测试：最终 summary 合并 progress，保留 `finish_count/total_count`。
- API 集成测试：completed dataset execution 的 `summary.progress` 存在且与 case 数一致。
- 前端单测/渲染测试：`summary.progress` 缺失时使用 `selected_cases`/`observed_cases`。
- E2E：5 样本任务完成后页面显示 `5/5`。

## 发布与风险

- 后端变更不涉及数据库 schema；`summary` 为 JSON。
- 前端兜底可独立发布，兼容历史数据。
- 风险：`selected_cases` 对性能/非样本任务可能无意义，兜底仅对 DeepSWE/有 case 的 dataset execution 生效。
- 回退：保留旧 summary 写入逻辑；新字段为可选。

## 参考

- 失败任务：`f1505d6a-6df9-46cc-9e7c-a8507947faf5`
- 报告：`e243d42b-3123-4fc7-9c83-cd17bbe5ff01`
- 5 样本清单：`78576bda-df55-4a00-bbbc-e5fff25d8977`
- 平台：`1b2e823` / 前端 `0.7.3`
