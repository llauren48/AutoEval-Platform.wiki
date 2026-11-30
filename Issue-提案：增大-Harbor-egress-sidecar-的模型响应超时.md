## 标题

`[Harbor][Egress Sidecar] 默认 15 秒读超时会截断长响应 LLM 调用，应支持可配置的 read/dial timeout`

## 类型 / 优先级

- 类型：Bug / Feature
- 优先级：P1（DeepSWE Agent 全部 trial 可能在模型响应阶段失败）
- 组件：Harbor `harbor-docker-egress-control-sidecar`、gost 透明代理、DeepSWE 执行环境
- 影响版本：`harbor-prebuilt:harbor-docker-egress-control-sidecar--b1e6760734a9e6f6`（gost 3.3.0）

## 背景

Harbor 的 Docker egress control sidecar 使用：

```text
/opt/egress-sidecar/entrypoint.sh
/opt/egress-sidecar/gost.yaml
/bin/gost 3.3.0
```

当前 `gost.yaml` 的 handler 配置只设置了 sniffing：

```yaml
handler:
  type: red
  metadata:
    sniffing: true
    sniffing.timeout: 5s
    sniffing.fallback: true
```

没有配置 `readTimeout` / `dialTimeout`。真实 LLM 请求经过 gost 透明代理时，如果模型响应时间超过默认的 15 秒，sidecar 会主动断开：

```text
read response: read tcp 10.141.192.2:xxxxx->141.61.33.201:80: i/o timeout
duration=15000816938
inputBytes=127082
outputBytes=0
```

结果是：

- sidecar 已经建立到模型服务的连接；
- 请求已发出；
- 模型响应超过 15 秒；
- sidecar 切断连接；
- mini-swe-agent 收到：
  ```text
  InternalServerError: OpenAIException - Connection error.
  ```
- 所有 trial 失败；
- 平台最终可能只显示：
  ```text
  Result identity or evidence validation failed; raw result preserved
  ```

这不是模型不可达，也不是 API Key 问题，而是 **egress sidecar 的读超时过短**。

## 实际影响

在现场 80.48.9.136 上，Ascend `deepseek-v4.1-flash` 的主机直连测试成功：

```text
/models → 200
/chat/completions（deepseek-v4.1-flash）→ 200
```

但 Harbor task 容器内的真实 agent 调用经过 egress sidecar，15 秒内没有收到模型响应，sidecar 报：

```text
read response: i/o timeout
```

所有 trial 都因 `OpenAIException - Connection error` 失败。

## 当前临时修复

在 80 / 90 的本地 sidecar 镜像中追加：

```yaml
readTimeout: 120s
dialTimeout: 120s
```

使用 Dockerfile 从原 sidecar 镜像继承并覆盖 `gost.yaml`：

```dockerfile
FROM harbor-prebuilt:harbor-docker-egress-control-sidecar--b1e6760734a9e6f6-pre-timeout
COPY gost.yaml /opt/egress-sidecar/gost.yaml
```

当前新镜像：

```text
80: sha256:6490ed9b61b0fbe5a0a433baadff976153fd9019071b4065f868e7a27916ca29
90: sha256:be12816d6d547c62c8607a4e5510911e368c5575af6656e78bcaeb05dcd251b6
```

原镜像 tag 保留为：

```text
harbor-prebuilt:harbor-docker-egress-control-sidecar--b1e6760734a9e6f6-pre-timeout
```

验证 run：

```text
run_id = 51302273-b340-417f-afc1-159a426b7c18
report = 02f1f8b6-3658-4b7b-a226-3d9e0cff915b
状态 = completed / complete
样本 = 1/1 成功
score = 1.0
token = 2,496,550 / 38,630
```

说明增大超时后真实 agent 可以正常完成。

## 问题

当前修复是**主机级、覆盖同名 image tag** 的临时方案：

- 不是 Harbor 正式配置能力；
- 重新加载 task image 或 prebuilt sidecar 后可能被覆盖；
- 每个 DeepSWE 节点都要手工重建；
- 没有版本号/变更记录；
- 默认 15 秒仍会影响其他用户/其他长响应模型。

## 期望行为

1. egress sidecar 支持显式配置：
   - `readTimeout`
   - `dialTimeout`
   - 可选 `sniffing.timeout`
2. 默认值应对 LLM 场景合理（建议 read timeout ≥ 300 秒；dial timeout 30–60 秒）。
3. 配置可由 Harbor task/environment 传入，而不是修改镜像内的静态 `gost.yaml`。
4. 超时只影响已允许的 egress host，不削弱 allowlist / nftables 安全策略。
5. sidecar 超时应返回可诊断的错误，而不是只让 agent 看到连接断开。
6. 新版本 sidecar image 使用不可变 tag/digest，不覆盖 content-addressed tag。

## 建议实现

### 1. Harbor 任务配置增加 egress 超时

建议在 `task.toml` 或 Harbor environment 配置中支持：

```toml
[environment.egress]
read_timeout_sec = 300
dial_timeout_sec = 60
sniffing_timeout_sec = 5
```

或环境变量：

```text
EGRESS_CONTROL_READ_TIMEOUT=300s
EGRESS_CONTROL_DIAL_TIMEOUT=60s
```

### 2. entrypoint 动态生成 gost.yaml

`entrypoint.sh` 根据环境变量渲染：

```yaml
handler:
  type: red
  metadata:
    sniffing: true
    sniffing.timeout: ${SNIFFING_TIMEOUT}
    sniffing.fallback: true
    readTimeout: ${READ_TIMEOUT}
    dialTimeout: ${DIAL_TIMEOUT}
```

### 3. Harbor 默认 sidecar 配置

在 Harbor 默认 DeepSWE/Docker executor 中设置：

```text
readTimeout = 300s
dialTimeout = 60s
```

不要使用无限超时，避免连接泄漏和并发资源被长期占用。

### 4. 超时错误可观测

sidecar/gost 日志应记录：

```text
host
port
read timeout value
bytes sent
duration
```

Harbor/agent 层应把该信息转换为明确错误，而不是笼统的 `Connection error`。

## 安全与边界

- 只对 allowlist/nftables 已允许的目标生效；
- 不改变 `network_mode`、allowlist 和 host 过滤；
- 超时上限要配置化，避免无限连接；
- 长响应会增加 sidecar 并发占用，需要评估 `AE_HARBOR_NETWORK_CAPACITY` 和 sidecar 内存/连接数；
- 仅增加读超时，不绕过鉴权、TLS 或目标校验。

## 验收标准

1. 在 80 和 90 节点，使用真实 DeepSWE 单样本（模型响应 >15 秒）完成，report `complete`。
2. sidecar 日志中不再出现 15 秒 `read response: i/o timeout`。
3. `inputBytes > 0` 且 `outputBytes > 0`，agent token 非零。
4. 长响应模型正常，短响应模型回归通过。
5. allowlist / no-network 模式下未授权主机仍被拒绝。
6. 新 sidecar 镜像以新版本 tag 发布，原 tag 可回退。
7. 不再需要手工覆盖 `harbor-prebuilt:...` image tag。

## 回归测试

- 15 秒内响应：正常。
- 15–120 秒响应：正常，不中断。
- 超过配置的 300 秒：按预期超时并返回可诊断错误。
- 未授权 host：被 nftables/allowlist 拒绝。
- 并发多个长响应 trial：无 sidecar 端口/内存/连接泄漏。
- 80/90 两个节点均通过。

## 回退

- 恢复原 sidecar 镜像 tag：
  ```text
  harbor-prebuilt:harbor-docker-egress-control-sidecar--b1e6760734a9e6f6-pre-timeout
  ```
- 或将 `readTimeout`/`dialTimeout` 调回原默认值；
- 该变更不涉及任务数据、评分数据或平台数据库。

## 当前状态

现场临时修复已验证有效，但属于主机级镜像覆盖；本 Issue 的目标是把超时配置变成 Harbor/egress sidecar 的正式、可配置、可发布能力。
