## 标题

`[DeepSWE][Verifier] separate verifier 环境未使用任务正确的 /app checkout，导致 103/113 个 model.patch 无法应用，全部被记为 0 分`

## 类型 / 优先级

- 类型：Bug（评测结果错误 / 基础设施失败伪装成零分）
- 优先级：P1（整批评测成绩不可信，并可能进入报告和榜单）
- 组件：DeepSWE verifier、Harbor `environment_mode = separate`、`tests/grader.py prepare`
- 影响：run `52de4930-...`，report `84dccd73-2805-4016-be67-d78b3c718d6a`（v7）

## 摘要

DeepSWE 任务 `52de4930` 的最新 113 个 attempt 中：

```text
apply_failed = 1 : 103
apply_failed 缺失: 10
score = 1.0      : 2
score = 0.0      : 110
score = -1.0     : 1
```

`apply_failed=1` 表示 verifier **没有执行任何测试**，直接写入了 `reward=0`。因此大量零分不是模型答题结果，而是 verifier 应用 `model.patch` 失败。

在任务自己的 Docker image 中，同一个 patch 可以正常应用：

```text
docker run --rm -v /tmp/bandit.patch:/tmp/bandit.patch \
  public.ecr.aws/d3j8x8q7/swe-bench-202605:kh77... \
  sh -c 'cd /app && git apply --check /tmp/bandit.patch'
APPLY_RC=0
```

说明 patch 本身有效，失败的是 verifier 运行环境。

## 现场证据

### 1. 任务整体统计

最新 attempt 的 `verifier/reward.json`：

```text
apply_failed=1 : 103 / 113
```

其中大多数 `score=0` 的样本 `status` 为 `success`：

```text
success + score 0 : 104
success + score 1 :   2
failed  + score 0 :   6
failed  + score -1:   1
```

只有 2 个样本真正得到 `reward=1`：

```text
abs-module-cache-flags
awilix-async-container-initialization
```

### 2. 失败样本示例

样本：

```text
bandit-interprocedural-taint-checks
trial: bandit-interprocedural-taint-che__jpUKAZc
```

`model.patch`：

```text
size = 36,339 bytes
path = artifacts/logs/artifacts/model.patch
```

内容正常，例如：

```diff
diff --git a/bandit/core/issue.py b/bandit/core/issue.py
...
diff --git a/bandit/core/taint.py b/bandit/core/taint.py
new file mode 100644
```

但 `verifier/reward.json` 是：

```json
{
  "reward": 0,
  "f2p_total": 66,
  "f2p_passed": 0,
  "p2p_total": 293,
  "p2p_passed": 0,
  "apply_failed": 1
}
```

`verifier/test-stdout.txt`：

```text
error: bandit/core/issue.py: No such file or directory
error: setup.cfg: No such file or directory
[verifier] ERROR: submitted model.patch failed to apply
[grade] model.patch failed to apply; reward.json=...
```

### 3. patch 在任务镜像中可以应用

任务 `task.toml` 声明：

```toml
docker_image = "public.ecr.aws/d3j8x8q7/swe-bench-202605:kh77yap0nc4zwm5bysc954xbr182tptg-v1.1"
base_commit_hash = "b46fa3a2723635aa29cc012538df4867ac2ac006"
```

把同一个 patch 挂载进任务镜像：

```bash
docker run --rm \
  -v /tmp/bandit.patch:/tmp/bandit.patch \
  public.ecr.aws/d3j8x8q7/swe-bench-202605:kh77yap0nc4zwm5bysc954xbr182tptg-v1.1 \
  sh -c 'cd /app && git apply --check /tmp/bandit.patch; echo RC=$?; ls bandit/core/issue.py'
```

输出：

```text
RC=0
bandit/core/issue.py
```

### 4. 另一个任务同样失败

`koota-deferred-mutation-buffer`：

```text
model.patch = 0 bytes
verifier/test-stdout.txt:
error: packages/core/src/entity/entity-methods-patch.ts: No such file or directory
error: packages/core/src/entity/entity.ts: No such file or directory
...
[verifier] ERROR: submitted model.patch failed to apply
```

`bandit-structured-nosec-directives`：

```text
model.patch = 26,230 bytes
verifier/test-stdout.txt:
error: bandit/core/manager.py: No such file or directory
error: bandit/core/tester.py: No such file or directory
...
[verifier] ERROR: submitted model.patch failed to apply
```

即：**即使 patch 有内容，verifier 也找不到 patch 中指定的文件。**

## 代码路径

DeepSWE task 的 verifier：

```toml
[verifier]
network_mode = "no-network"
environment_mode = "separate"

[verifier.environment]
build_timeout_sec = 1800.0
cpus = 2
memory_mb = 8192
storage_mb = 20480
```

`tests/test.sh`：

```bash
cd /app || { mkdir -p /logs/verifier; exit 6; }

python3 /tests/grader.py prepare || exit $?
[ -f /logs/verifier/reward.json ] && exit 0   # model.patch didn't apply -> graded 0
```

`tests/grader.py`：

```python
APP_DIR = Path(os.environ.get("APP_DIR", "/app"))
...
os.chdir(APP_DIR)
...
model_patch = ARTIFACTS_DIR / "model.patch"
if model_patch.exists() and model_patch.stat().st_size > 0:
    reset_paths(patch_paths(read_patch(model_patch)), base)
    rc = git("apply", "--whitespace=nowarn", str(model_patch)).returncode
    if rc != 0:
        log("ERROR: submitted model.patch failed to apply")
        cmd_grade(["--apply-failed"])
        sys.exit(0)
```

`git()` 始终：

```python
subprocess.run(["git", *args], cwd=APP_DIR)
```

所以失败发生在 **verifier 的 `/app` 中找不到补丁路径**，不是 patch 解析失败。

## 根因判断

以下条件同时成立：

1. patch 已在任务镜像的 `/app` 中通过 `git apply --check`；
2. 任务镜像的 `/app` 是正确 base commit；
3. verifier 在 `/app` 执行 `git apply`；
4. verifier 却报告补丁中的所有文件不存在；
5. 103/113 个 case 出现同样问题；
6. 只有少数 case 的 verifier 成功应用 patch 并运行了测试。

因此高度怀疑：

### 主要原因

**Harbor `environment_mode = separate` 的 verifier 容器没有拿到任务对应的 `/app` checkout**：

- 可能是 verifier 容器使用了错误的 task image；
- 可能是 `/app` 被替换为空卷/错误工作目录；
- 可能是 separate verifier 的 workspace 未按任务 base commit 初始化。

这不是模型输出问题，也不应计为模型 0 分。

### 次要原因

Harbor 日志中还存在 artifact 冲突：

```text
Artifact sources overlap:
  '/logs/artifacts' and '/logs/artifacts/model.patch'
→ keeping the first and skipping this one
```

部分 task 的 `model.patch` 被记录为 0 字节，说明 artifact 收集路径也不稳定；需要同时检查。

## 影响

1. **103 个 case 被零分**
   其中大量 agent 实际完成了修改、提交和自测，但 verifier 未执行测试。

2. **报告准确率失真**
   当前报告：

   ```text
   accuracy = 1.8868%
   successful_samples = 106
   failed_samples = 7
   ```

   机械计算正确，但 **不能作为 DeepSWE 真实准确率**，因为 103 个样本根本没有进入测试阶段。

3. **证据状态误导**
   报告对象可以通过完整性校验（`evidence_status=verified`），但 verifier 执行失败；页面会显示“证据已校验”，容易被理解为评分有效。

4. **榜单/发布风险**
   如果此报告进入榜单或发布门禁，会系统性低估模型成绩。

## 期望行为

1. verifier 容器必须使用任务对应的 task image，并在 `/app` 检出 `base_commit`。
2. 在 `grader.py prepare` 前增加 preflight：
   ```bash
   git -C /app rev-parse HEAD
   git -C /app apply --check /logs/artifacts/model.patch
   ```
   并在失败时输出：
   - 当前 image ID
   - `/app` HEAD
   - `/app` 文件列表
   - patch 路径
3. `apply_failed=1` 不应被当作合法的 `score=0`：
   - 标记 `scoring_invalid`
   - 标记 `verifier_environment_error`
   - 不计入 accuracy / 榜单
4. artifact 收集必须保证 `model.patch` 不丢失、不为 0 字节。
5. 报告 UI 应区分：
   ```text
   执行成功
   测试通过
   测试未执行 / 基础设施失败
   ```
   不能把“未执行测试”汇总成零分。

## 建议修复

### 1. 固定 separate verifier 的 task image 与 workspace

在 Harbor verifier 配置或 task.toml 中显式传入 `docker_image`，不要依赖默认推导：

```toml
[verifier.environment]
docker_image = "<same task image>"
```

启动后立即校验：

```bash
test -f /app/<first-path-in-model.patch>
git -C /app rev-parse HEAD == base_commit
```

### 2. 新增 preflight 失败分类

在 `grader.py prepare` 中：

```python
if git("rev-parse", "HEAD").stdout.strip() != base:
    write_infra_error("verifier_base_mismatch")
if not all((APP_DIR / p).exists() for p in patch_paths):
    write_infra_error("verifier_workspace_missing_patch_paths")
rc = git("apply", "--check", str(model_patch)).returncode
if rc != 0:
    write_infra_error("verifier_patch_check_failed")
```

`write_infra_error` 写 `reward.json` 时增加：

```json
{
  "scoring_invalid": true,
  "reason": "verifier_workspace_missing_patch_paths",
  "apply_failed": 1
}
```

而不是只写 `reward:0`。

### 3. 批量重算已有 case

这 103 个 case 的 `model.patch` 已归档，不需要重新调用模型：

1. 修复 verifier 环境；
2. 按 case 重新运行 `grader.py prepare/grade`；
3. 写入新的 attempt evidence；
4. 重新生成报告。

### 4. 修 artifact 冲突

避免同时采集：

```text
/logs/artifacts
/logs/artifacts/model.patch
```

应只声明一个来源，或在收集时去重但保留非空 `model.patch`。

## 验收标准

1. 选 10 个此前 `apply_failed=1` 的 case：
   - 在 verifier 中 `git apply --check` 成功；
   - `test.sh` 能运行测试；
   - 产生 `f2p_passed/p2p_passed` 非零或明确测试失败。
2. 113 个 case 的 verifier 中，`apply_failed=1` 数量为 0（或全部标记为 `scoring_invalid`，不再写 `score=0`）。
3. `model.patch` 为 0 字节的 case 能被识别为 artifact 缺失，而不是模型 0 分。
4. 报告准确率不再包含 `apply_failed` 的 case。
5. 报告 UI 能显示：
   ```text
   评分无效：verifier patch 应用失败
   ```
   而不是 `0 分`。
6. 修复后重新计算 run `52de4930`，报告准确率与真实测试结果一致。

## 复现步骤

```text
run_id          = 52de4930-52a7-4e9c-9865-ecca3b461d20
retry shard     = ef37fea3-958f-4903-b64e-666b2194a925
case            = bandit-interprocedural-taint-checks
trial           = bandit-interprocedural-taint-che__jpUKAZc
```

读取：

```text
harbor-details/.../artifacts/logs/artifacts/model.patch          # 36,339 bytes
harbor-details/.../verifier/reward.json                          # apply_failed=1
harbor-details/.../verifier/test-stdout.txt                      # No such file or directory
```

对比：

```bash
docker run --rm -v /tmp/bandit.patch:/tmp/bandit.patch \
  public.ecr.aws/d3j8x8q7/swe-bench-202605:kh77... \
  sh -c 'cd /app && git apply --check /tmp/bandit.patch'
# RC=0
```

## 当前报告处置建议

在 verifier 修复前：

- 不把 `84dccd73-...` 的 `1.8868%` 作为 DeepSWE 正式成绩；
- 不将本报告录入有效历史/榜单；
- 保留 raw evidence 和 attempt 数据，便于后续批量重算；
- 页面若要展示，应显示“评分无效：verifier 环境失败”，而不是 0 分。
