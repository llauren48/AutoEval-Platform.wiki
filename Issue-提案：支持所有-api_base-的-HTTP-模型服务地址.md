## 标题

`[Platform] 放行所有 api_base 的 HTTP 模型服务，避免按主机逐个打补丁`

## 类型 / 优先级

- 类型：Feature / Bug fix
- 优先级：P1（内部 HTTP 模型服务当前无法提交测评，且异常表现为 500）
- 组件：平台目标地址校验、测评提交、模型服务注册
- 影响范围：所有使用 `http://<host>:<port>/v1` 作为模型 `api_base` 的部署

## 背景

当前平台对模型目标地址做强制 HTTPS 校验：

```python
# autoeval/resources/targets.py
def validate_url(url: str, allowed_hosts: list[str]) -> str:
    parsed = urlsplit(url)
    if (
        parsed.scheme != "https"
        or parsed.hostname not in allowed_hosts
        or parsed.username
        or parsed.password
        or parsed.query
        or parsed.fragment
        or parsed.port not in (None, 443)
    ):
        raise ValueError("Only explicitly allowed HTTPS model endpoints are accepted")
    return url.rstrip("/")
```

现场是内网 OpenAI-compatible 服务，例如：

```text
http://80.48.33.129:8000/v1
http://80.254.131.64:8000/v1
http://172.16.0.1:18000/v1
```

这些地址在环境检查/预检阶段可以通过，但点击“提交测评”时：

```text
evaluation_tasks.py: submit
  → submission.py: create_run
    → validate_url(target.base_url, settings.allowed_model_hosts)
      → ValueError: Only explicitly allowed HTTPS model endpoints are accepted
```

异常没有被转换成 422，最终前端只看到：

```text
Internal server error
```

目前只能通过每次新增主机时修改容器内 `targets.py` 白名单，例如：

```text
/home/ais_bench/patches/9e0af99-target-hotfix.sh
```

这不可持续：新增模型服务、换端口、换主机都会再次触发 500，而且平台升级重建容器后补丁会丢失。

## 期望行为

允许平台接受所有显式注册的 **模型服务 `api_base`** 的 HTTP 地址，不再要求逐主机加入代码白名单。

目标策略：

1. `TargetBinding.base_url` 为 `http://` 时，默认允许提交（可由部署开关控制）。
2. 仍保留以下安全限制：
   - 禁止 `parsed.username` / `parsed.password`；
   - 禁止 query / fragment；
   - 禁止云元数据地址 `169.254.169.254`、链路本地地址等高风险目标；
   - 可选禁止 loopback（`127.0.0.1`、`::1`），除非部署明确允许。
3. HTTPS 地址行为保持不变：仍需在允许的主机列表中。
4. 校验失败必须返回 **4xx（推荐 422）**，不能返回 500。
5. UI 对 HTTP 模型地址显示“明文 HTTP / 内网地址”提示，但不阻止内部部署使用。

## 建议实现

### 1. 增加部署级开关

建议新增设置：

```text
AE_ALLOW_HTTP_MODEL_ENDPOINTS=true
AE_HTTP_MODEL_HOST_ALLOWLIST=          # 可选；空表示允许所有非高风险 HTTP 主机
```

- 默认值建议 `false`，保持现有安全基线；
- 内网部署显式设置为 `true`；
- 如仍希望限制网段，可填 CIDR 或主机列表，例如：
  `80.48.0.0/16,80.254.0.0/16,172.16.0.0/12`。

### 2. 修改 `validate_url`

建议签名：

```python
def validate_url(
    url: str,
    allowed_hosts: list[str],
    *,
    allow_http: bool = False,
    http_host_allowlist: list[str] | None = None,
) -> str:
    parsed = urlsplit(url)
    if parsed.username or parsed.password or parsed.query or parsed.fragment:
        raise ValueError("Credentials, query and fragment are not allowed")

    if parsed.scheme == "https":
        if parsed.hostname not in allowed_hosts or parsed.port not in (None, 443):
            raise ValueError("HTTPS model endpoint is not allowed")
        return url.rstrip("/")

    if parsed.scheme != "http" or not allow_http:
        raise ValueError("Only HTTPS model endpoints are accepted")

    host = parsed.hostname
    if not host:
        raise ValueError("HTTP model endpoint requires a host")
    if _is_blocked_http_host(host):
        raise ValueError("HTTP model endpoint targets a blocked address")
    if http_host_allowlist and not _match_allowlist(host, http_host_allowlist):
        raise ValueError("HTTP model endpoint is outside the allowlist")
    return url.rstrip("/")
```

`_is_blocked_http_host` 至少拒绝：

- `169.254.0.0/16`（含云元数据）
- `::1`、`127.0.0.0/8`（可按部署决定是否允许本机）
- `0.0.0.0`、多播、保留地址

### 3. 提交路径错误处理

`submission.create_run` 调用 `validate_url` 时捕获 `ValueError`：

```python
try:
    base_url = validate_url(...)
except ValueError as exc:
    raise HTTPException(422, str(exc)) from exc
```

避免把配置错误变成 500。

### 4. 注册/编辑目标时提前校验

`target_bindings` 创建/更新接口也使用同一策略，避免目标注册成功、提交时才失败。

### 5. UI 提示

在目标列表和测评配置页显示：

```text
HTTP 明文连接（仅限可信内网）
```

只做提示，不改变可选状态。

## 安全与边界

- HTTP 是明文传输，模型 API Key 可能被内网嗅探；需要确认部署网络可信，或使用内网 TLS/反向代理。
- 放行所有 HTTP 主机可能带来 SSRF 风险；因此建议保留：
  - 云元数据/链路本地/保留地址阻断；
  - 可选主机/CIDR allowlist；
  - 禁止 URL 内嵌凭据、query、fragment；
  - 禁止 HTTP 重定向（模型探测客户端已无重定向）。
- 本次只放行模型 `api_base`，不改变 SSH、任务数据源、Harbor 任务 URL 等其他地址的校验。
- 若安全要求更高，替代方案是内网 HTTPS 反向代理；但会增加证书和运维成本。

## 验收标准

1. 注册并提交 `http://80.48.33.129:8000/v1`，返回 202，不再 500。
2. 任意内部 HTTP 模型地址在开关打开时可通过；关闭时仍拒绝。
3. HTTPS 允许列表行为不变。
4. `http://user:pass@host/v1`、带 query/fragment、`http://169.254.169.254/...` 被拒绝，返回 422。
5. 环境检查和提交使用同一策略，前置检查能提前发现非法地址。
6. 不再需要按主机维护容器内 `targets.py` 补丁。
7. 现有 `80.254.131.64`、`172.16.0.1`、`90.90.81.28`、`80.48.33.129` 等地址回归通过。
8. 提交失败时 API 返回结构化 4xx，前端能展示可读原因。

## 回归测试

- `validate_url` 单元测试：
  - HTTPS + 允许 host + 443 → 通过
  - HTTPS + 非允许 host → 拒绝
  - HTTP + allow_http=false → 拒绝
  - HTTP + allow_http=true + 普通内网 host → 通过
  - HTTP + allow_http=true + 元数据地址 → 拒绝
  - HTTP + URL 凭据/query/fragment → 拒绝
- API 集成测试：
  - 创建 HTTP target → preflight → submit → 202
  - submit 失败返回 422 而不是 500
- 现网回归：
  - 80 的 `b8b24c5e` + `78576bda` + profile `deepswe-lite-5-fast-80` 提交成功
  - 现有 HTTPS 目标不受影响

## 回退

- 关闭 `AE_ALLOW_HTTP_MODEL_ENDPOINTS` 即恢复只允许 HTTPS。
- 保留现有逐主机补丁作为应急兜底，但不再作为长期方案。
- 本变更不需要数据库迁移。

## 当前临时状态

现场已经通过容器内补丁放行：

```text
/home/ais_bench/patches/9e0af99-target-hotfix.sh
```

包含：

```text
80.48.33.129:8000
80.254.131.64:8000
172.16.0.1:18000
90.90.81.28:8000
```

该补丁只解决当前主机，容器重建后会丢失；本 Issue 的目标是把它变成平台配置能力。
