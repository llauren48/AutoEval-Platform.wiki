# Issue 提案：DeepSWE offline 执行镜像在 agent 初始化阶段失败

## 标题

`[DeepSWE][offline-e968d1b] 执行镜像的 mini-swe agent 在 YAML 配置、离线安装和模型名上连续失败`

## 类型 / 优先级

- 类型：Bug
- 优先级：P1（新 DeepSWE 镜像下单样本无法启动，所有任务在模型调用前失败）
- 组件：DeepSWE 执行镜像 / Harbor agent / AISBench Harbor runner
- 影响版本：`autoeval/deepswe:offline-e968d1b-20261126`，镜像 ID `sha256:dd90e0520919a049e10a195f05c1abcbc4b81872e542f258e0d74a6f06113bce`，Harbor commit `e968d1b`

## 摘要

在 AutoEval 30739ba 平台、80.48.9.136 执行节点上，使用新 DeepSWE 镜像跑单样本 `abs-module-cache-flags` 时，任务在 Harbor `AgentFactory` 初始化阶段失败，未发起任何模型请求。

修复过程中依次暴露三个独立问题：

1. `mini_swe_agent.py` 直接用 `yaml.safe_dump(config)` 序列化非普通 mapping，抛 `RepresenterError`；
2. `harbor_runner.py` 用错误的 `AISLogger.error(msg)` 记录异常，抛 `TypeError`，掩盖原始异常；
3. 新镜像的 agent 安装逻辑仍强制访问 PyPI，且 `mini-swe-agent` 要求 `provider/model_name`，裸模型名 `deepseek-flash` 被拒绝。

最终通过镜像内 agent 兼容补丁和日志签名修复，单样本跑通：run `ed28834d-14af-444d-807b-1f1119d4f811`，report `5dd731fc-b2bd-4bb6-9cee-25524c09e185`，validity `complete`，accuracy `100.0`。

## 环境

- 平台：10.175.0.160，AutoEval 30739ba，迁移 `0044_compilation_display_name`
- 执行节点：80.48.9.136 / 90.90.80.85
- DeepSWE 镜像：`autoeval/deepswe:offline-e968d1b-20261126`（`sha256:dd90e052...`，linux/amd64）
- 任务镜像：`public.ecr.aws/d3j8x8q7/swe-bench-202605:kh756-miniswe2-20261126`
- 任务：`abs-module-cache-flags`（DeepSWE Lite 单样本）
- 模型：`deepseek-flash`，OpenAI-compatible endpoint
- 失败任务示例：`49a7415e`（截图任务）；Harbor job `86c5d294-dc7c-4eeb-b0a4-a4e7be19dbf7`

## 复现

1. 在 80/90 加载 `deepswe:offline-e968d1b-20261126`，将执行模板 `image_id` 指向 `sha256:dd90e052...`。
2. 使用 `abs-module-cache-flags` 单样本提交 DeepSWE 测评（目标为 OpenAI-compatible `deepseek-flash`）。
3. 任务在 Harbor `Trial.create()` 阶段失败，Harbor 日志出现 `yaml.representer.RepresenterError`，随后出现 `TypeError: AISLogger.error() missing 1 required positional argument: 'msg'`。
4. 修复 YAML 后再跑，出现 `NonZeroAgentExitCodeError`，命令为 `uv tool install mini-swe-agent ...`，`pypi.org` 超时。
5. 跳过安装后再跑，出现 `ValueError: Model name must be in the format provider/model_name`。

## 实际行为

### 问题 1：YAML 序列化失败

```text
File "/opt/venvs/harbor/lib/python3.12/site-packages/harbor/agents/installed/mini_swe_agent.py", line 551
    self._config_yaml = yaml.safe_dump(config, sort_keys=False)
...
yaml.representer.RepresenterError:
('cannot represent an object',
 {'agent': {'step_limit': 500},
  'model': {'model_class': 'litellm',
            'model_kwargs': {'reasoning_effort': 'max',
                             'temperature': 1.0,
                             'top_p': 0.95}}})
```

`config` 不是 SafeDumper 可识别的普通 dict；trial 在 `AgentFactory.create_agent_from_config()` 中直接失败，模型调用次数为 0。

### 问题 2：原始异常被 logger API 错误掩盖

```text
File ".../ais_bench/benchmark/runners/harbor_runner.py", line 129
    self.logger.error(
TypeError: AISLogger.error() missing 1 required positional argument: 'msg'
```

`AISLogger.error` 的实际签名是：

```python
def error(self, error_code, msg, *args, **kwargs):
```

调用只传了一个 msg，导致二次异常，掩盖了 YAML 原始错误。

### 问题 3：离线环境仍访问 PyPI

修复 YAML 后：

```text
NonZeroAgentExitCodeError: Command failed (exit 2):
... uv tool install mini-swe-agent --with 'litellm[proxy]==1.96.2' --with 'pydantic==2.12.5' ...
stdout: error: Failed to fetch: `https://pypi.org/simple/mini-swe-agent/`
```

执行节点/任务容器没有公网，任务镜像或运行时已带 mini-swe 时仍会尝试联网安装。

### 问题 4：裸模型名不符合 provider/model_name

```text
ValueError: Model name must be in the format provider/model_name
```

`AgentConfig.model_name` 为 `deepseek-flash`，新 mini-swe 要求 `provider/model_name`；OpenAI-compatible endpoint 应使用 `openai/deepseek-flash`。

## 期望行为

- 新 DeepSWE 镜像在 agent 初始化阶段能处理 Harbor 传入的 mapping 配置。
- 原始异常完整记录，不被 logger 二次异常掩盖。
- 任务环境已经安装 mini-swe 时，不访问 PyPI；纯离线可运行。
- OpenAI-compatible 目标自动使用 `openai/<model>`，不要求调用方手工拼 provider。
- 单样本可完成并生成 `validity=complete` 报告，且 token/score 正常记录。

## 根因

1. **Harbor mini-swe agent 的 YAML 兼容性缺失**：`mini_swe_agent.py` 对 `config` 直接 `yaml.safe_dump`，而 AISBench 传入的是非 `dict` 的 mapping（如 OmegaConf/DictConfig 或自定义 Config）。旧 `configfix6` 镜像曾通过 `_plain_yaml`/`config_file` 修复，但 `offline-e968d1b` 镜像未带该修复。
2. **AISLogger API 不兼容**：`harbor_runner.py` 使用 `logger.error(msg)`，而实际签名要求 `error(error_code, msg)`；旧环境曾把 `.exception` 改成 `.error`，但没有补 error_code。
3. **agent 安装不幂等/不离线**：`install()` 无条件执行 `uv tool install`；任务镜像或 `/opt/miniswe` 已有 mini-swe 时仍会访问 PyPI。
4. **模型 provider 未归一化**：AISBench 的 `model_names` 仍是裸 `deepseek-flash`，而新 mini-swe 要求带 provider 前缀；OpenAI-compatible endpoint 应自动加 `openai/`。
5. **镜像布局变化**：新镜像使用 `/opt/venvs/harbor`、`/benchmark`，旧镜像的 `/opt/autoeval-harbor-f59cb89`、`/opt/miniswe` 兼容挂载不再适用；部署时移除旧挂载后，新镜像自身缺陷暴露。

## 建议修复

### 1. 修复 YAML 序列化（镜像/上游）

在 `mini_swe_agent.py` 中增加普通对象转换，例如：

```python
from collections.abc import Mapping

def _plain_yaml(value):
    if isinstance(value, Mapping):
        return {str(k): _plain_yaml(v) for k, v in value.items()}
    if isinstance(value, (list, tuple)):
        return [_plain_yaml(v) for v in value]
    return value

self._config_yaml = yaml.safe_dump(_plain_yaml(config), sort_keys=False)
```

或使用 `OmegaConf.to_container(config, resolve=True)`。建议为该路径增加单元测试，输入 OmegaConf/DictConfig 配置。

### 2. 修复 logger 调用（AISBench 侧）

二选一：

```python
self.logger.error("HARBOR_AGENT_FAILED", f"Harbor agent task '{task_name}' failed in-process")
```

或为 `AISLogger` 增加兼容方法：

```python
def exception(self, msg, *args, **kwargs):
    return self.error("UNHANDLED_EXCEPTION", msg, *args, **kwargs)
```

同时保留原始 traceback，避免二次异常掩盖。

### 3. 离线优先安装（镜像/任务镜像）

```bash
if command -v mini-swe-agent >/dev/null 2>&1; then
  mini-swe-agent --help
else
  uv tool install mini-swe-agent --with 'litellm[proxy]==1.96.2' --with 'pydantic==2.12.5'
  mini-swe-agent --help
fi
```

更推荐：把 mini-swe 固化到任务镜像（或挂载的预置 venv），在 `install()` 中只做版本检查，完全跳过网络。

### 4. 模型 provider 归一化（AISBench/适配层）

- 对 OpenAI-compatible endpoint，将裸 `deepseek-flash` 归一化为 `openai/deepseek-flash`；
- 在配置中显式支持 `provider` 字段，避免对所有 endpoint 硬编码 `openai/`；
- 保持 `OPENAI_BASE_URL`/`OPENAI_API_KEY` 注入不变。

## 已落地的临时修复

为避免阻塞现场，当前在 80/90 主机做了等价修复：

- `/data/autoeval-cache/patch/mini_swe_agent_plain.py`
  - `_plain_yaml` 转换；
  - 已安装 mini-swe 时跳过 PyPI；
  - 裸模型名补 `openai/`。
- 挂载到两个执行模板：
  - `5b4b0adc`（80.48.9.136）
  - `5b8e82a3`（90.90.80.85）
  - target：`/opt/venvs/harbor/lib/python3.12/site-packages/harbor/agents/installed/mini_swe_agent.py`
- 修复 `/data/autoeval-cache/pier/ais_bench/benchmark/runners/harbor_runner.py` 的 logger 调用，使用 `error("HARBOR_AGENT_FAILED", msg)`。

这些是主机文件/挂载级 hotfix，镜像 `dd90e052...` 本身未重建；镜像或工具根被替换后需要重新应用。

## 验证结果

| 项 | 值 |
| --- | --- |
| 验证 run | `ed28834d-14af-444d-807b-1f1119d4f811` |
| 状态 | completed |
| report | `5dd731fc-b2bd-4bb6-9cee-25524c09e185` |
| validity | complete |
| accuracy | 100.0 |
| 样本 | 1/1 成功 |
| 输入/输出 token | 2,157,742 / 36,652 |
| 模型命令 | `mini-swe-agent --model=openai/deepseek-flash` |
| 失败阶段 | 修复前在 AgentFactory 初始化；修复后完成 agent+verifier |

中间失败记录：

- `1c7b2cef-771c-4822-9827-b835b8385f45`：YAML 修复后、安装跳过修复前，PyPI 超时；
- `50492912-62b8-439d-821a-1bc7e6456011`：安装修复后、模型前缀修复前，裸模型名报错；
- `ed28834d...`：全部修复后成功。

## 验收标准

1. 新 DeepSWE 镜像上单样本 `abs-module-cache-flags` 完成，report `validity=complete`。
2. 执行日志不再出现 `RepresenterError`、`AISLogger.error missing msg`、PyPI 访问、裸模型名错误。
3. 80 和 90 两个资源均通过新镜像预检并跑通单样本。
4. 移除临时挂载后，镜像自身仍通过测试；否则不得关闭本 issue。
5. 回归：旧镜像/旧执行模板仍可回退，旧报告与对象不受影响。

## 风险与替代方案

- **硬编码 `openai/` 前缀**可能不适用于所有 provider；应改为配置驱动，仅在 OpenAI-compatible target 上自动补全。
- 如果新镜像不内置 mini-swe，必须确保任务镜像/挂载的 venv 存在，否则离线跳过安装后 agent 仍不可用。
- 仅修 logger 而不修 YAML 只会让错误可见，不会恢复任务；仅修 YAML 不修安装/模型前缀仍会失败。
- 临时挂载会覆盖镜像内文件，镜像升级后需重新评估，避免旧补丁覆盖新修复。

## 参考

- 失败截图任务：`49a7415e`
- Harbor job：`86c5d294-dc7c-4eeb-b0a4-a4e7be19dbf7`
- 失败日志关键路径：`/opt/venvs/harbor/lib/python3.12/site-packages/harbor/agents/installed/mini_swe_agent.py:551`、`/opt/autoeval-cache/pier/ais_bench/benchmark/runners/harbor_runner.py:129`
- 交付记录：`DELIVERY-30739ba-PLATFORM-DEEPSWE.md`