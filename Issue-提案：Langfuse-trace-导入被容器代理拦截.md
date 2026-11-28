## 标题

`[Observability][Langfuse] 平台容器访问本机 Langfuse 时走 HTTP_PROXY，所有 trace 导入返回 TRACE_IMPORT_FAILED`

## 类型 / 优先级

- 类型：Bug（可观测性数据导入失败，不影响评分/报告）
- 优先级：P2（trace 无法入库；原始 trace 和评分证据仍在）
- 组件：`autoeval.reporting.langfuse_integration` / Langfuse Exporter / 容器代理环境
- 影响版本：平台 `1b2e823`（daee536 也复现过）
- Langfuse：`4.86.0`

## 摘要

任务 `f1505d6a-6df9-46cc-9e7c-a8507947faf5` 的 5 个样本全部执行成功，报告为 `complete`，但 5 条 trace 导入记录全部为：

```text
status = failed
error_code = TRACE_IMPORT_FAILED
```

Langfuse 服务本身正常：

```text
GET http://10.175.0.160:18931/api/public/health -> 200
{"status":"OK","version":"4.86.0"}
```

根因是容器内 `httpx` 默认读取 `HTTP_PROXY`/`HTTPS_PROXY`，而小写 `no_proxy` 没有包含 `10.175.0.160`，导致本机 Langfuse 请求被送到公司代理并返回 504。

## 复现与证据

### 失败的 import 行

```text
langfuse_trace_import:
aacf3c58... failed TRACE_IMPORT_FAILED
1e463937... failed TRACE_IMPORT_FAILED
1c55186d... failed TRACE_IMPORT_FAILED
35be6ef3... failed TRACE_IMPORT_FAILED
c9c4d6d2... failed TRACE_IMPORT_FAILED
```

### 容器环境

`autoeval-api-1` 和 `autoeval-langfuse-1` 均有：

```text
HTTP_PROXY=http://p_atlas:...@100.105.204.134:6433
HTTPS_PROXY=http://p_atlas:...@100.105.204.134:6433
no_proxy=localhost,127.0.0.1,80.48.9.136
NO_PROXY=localhost,127.0.0.1,.local,.huawei.com,10.175.0.160,postgres,temporal,temporal-db,storage,80.48.9.136
```

小写 `no_proxy` 缺少 `10.175.0.160`；大写 `NO_PROXY` 虽有，但 Python `httpx` 实际使用了小写 `no_proxy`。

### 容器内验证

```text
httpx.Client(timeout=8).get("http://10.175.0.160:18931/api/public/health")
-> 504 HIS Proxy Notification

httpx.Client(timeout=8, trust_env=False).get("http://10.175.0.160:18931/api/public/health")
-> 200 {"status":"OK","version":"4.86.0"}
```

### 代码路径

`autoeval/reporting/langfuse_integration.py` 的 `import_one()`：

```python
async with httpx.AsyncClient(
    timeout=15, headers={"Authorization": "Basic " + auth}
) as client:
    response = await client.get(host + "/api/public/v2/observations", ...)
```

没有设置 `trust_env=False`。

后续 `Exporter`/Langfuse SDK/`backfill` 也可能使用默认环境代理。

## 根因

1. 容器全局设置了 `HTTP_PROXY`/`HTTPS_PROXY`；
2. `httpx` 默认 `trust_env=True`，会读取小写 `no_proxy`；
3. `no_proxy` 未包含 `10.175.0.160`；
4. 本机 Langfuse 请求经代理返回 504；
5. `import_one` 的 `raise_for_status()` 抛异常；
6. `import_harbor_trace` 捕获异常后只写 `TRACE_IMPORT_FAILED`，因此 5 条 trace 均失败；
7. 评分/报告链路独立，所以任务仍为 5/5 success、report complete。

## 建议修复

### 方案 A（代码优先，推荐）

为所有 Langfuse HTTP 客户端显式关闭环境代理：

```python
async with httpx.AsyncClient(
    timeout=15,
    trust_env=False,
    headers={"Authorization": "Basic " + auth},
) as client:
    ...
```

同时检查：

- `harborstack.convert.export.Exporter` 的 HTTP 客户端；
- `harborstack.convert.scores.backfill`；
- Langfuse SDK 初始化路径，必要时传入显式 `httpx.Client(trust_env=False)` 或在初始化前临时清理 `HTTP_PROXY`/`HTTPS_PROXY`。

建议封装一个统一工厂：

```python
def _langfuse_client(timeout=15, headers=None):
    return httpx.AsyncClient(
        timeout=timeout,
        trust_env=False,  # Langfuse is a local service; never route via egress proxy
        headers=headers or {},
    )
```

### 方案 B（环境修复）

在 `api` 和 `langfuse` worker 中将小写 `no_proxy` 补齐：

```text
no_proxy=localhost,127.0.0.1,.local,.huawei.com,10.175.0.160,postgres,temporal,temporal-db,storage,80.48.9.136
```

然后重启：

```bash
docker compose ... restart api langfuse
```

注意：只补大写 `NO_PROXY` 不够；必须以实际 `httpx` 使用的 lowercase 为准。

### 方案 C（导入重试）

修复后调用已有接口：

```http
POST /api/autoeval/v1/runs/f1505d6a-6df9-46cc-9e7c-a8507947faf5/traces/retry
```

将 5 条 failed 记录重新置为 pending 并投递导入 workflow。

## 测试与验收

### 单元/组件

1. 设置 `HTTP_PROXY` 且 lowercase `no_proxy` 不含 Langfuse host，`import_one` 仍直连 200。
2. 断言内部客户端 `trust_env=False`。
3. `Exporter`/`backfill` 不走代理。
4. 导入失败不覆盖已有成功记录；重试幂等。

### 集成

1. 在 `autoeval-langfuse-1` 内执行 health 检查，默认请求返回 200（或代码已强制 direct）。
2. 触发一条 trace 导入，`langfuse_trace_import.status=succeeded`。
3. Langfuse `/api/public/v2/observations?traceId=...` 能查到预期 spans。
4. 对 `f1505d6a` 的 5 条记录执行 retry，5/5 变为 succeeded。
5. 前端不再显示“Trace 导入失败”。

## 发布与回退

- 代码修复进入下一平台镜像；无 DB migration。
- 环境修复只需重启 `api`/`langfuse`，无需重建业务容器。
- 回退：恢复原代理环境/旧客户端；原始 trace 仍在 S3 `harbor-traces/...`，可再次 retry。
- 重试失败不应影响已有评分/报告。

## 风险

- `trust_env=False` 会让该客户端绕过所有代理；Langfuse 是本机服务，这是预期行为。
- 不要在代码中硬编码代理凭据。
- 如果 Langfuse 部署在未来改为外部地址，应改为显式代理/NO_PROXY 配置，而不是永久关闭代理。
- 生产环境可能有其他 `NO_PROXY` 大小写差异，建议统一规范化。

## 参考

- 失败 run：`f1505d6a-6df9-46cc-9e7c-a8507947faf5`
- 原始 trace：`harbor-traces/f1505d6a.../...json`
- Langfuse：`http://10.175.0.160:18931`
- 相关代码：`autoeval/reporting/langfuse_integration.py`
