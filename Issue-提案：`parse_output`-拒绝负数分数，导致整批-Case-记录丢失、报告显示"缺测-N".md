## 标题

`[AutoEval][Reporting] parse_output 对 score / total_score 的负数校验过严，单个惩罚性 -1 分即可丢弃全部 Case 记录`

## 类型 / 优先级

- 类型：Bug（数据展示丢失 / 报告失真）
- 优先级：P1（一次运行的全部逐样本证据在平台上不可见，且用户无法定位失败原因）
- 组件：`autoeval.reporting.unified_outputs`（统一结果归档）、`autoeval.evaluation.orchestration`（归档调用方）
- 影响版本：平台 `9e0af99`

## 现象

任务详情页出现自相矛盾的展示：

```text
样本执行进度            113 / 113 · 100%      ← Harbor 已跑完全部 trial
数据源                  harbor_result_files · 终态已归档
执行成功                0
执行失败                0
缺测样本                113
判分准确率              —
报告有效性              partial
```

点"定位失败记录"没有任何可用记录。

5 样本的同类任务只显示一句话：

```text
Result identity or evidence validation failed; raw result preserved
```

## 根因

### 1. 校验函数拒绝一切负数

```python
# reporting/unified_outputs.py  约 39-50 行
def finite(value, name, integer=False):
    if value is None:
        return None
    if (
        isinstance(value, bool)
        or not isinstance(value, (int, float))
        or not math.isfinite(value)
        or value < 0                      # ← 关键：负数一律拒绝
        or (integer and not isinstance(value, int))
    ):
        raise ValueError("Invalid numeric field: " + name)
    return value
```

该函数同时服务于：

| 字段 | 调用点 | 负数是否合理 |
| --- | --- | --- |
| `duration_sec` | `finite(case.get("duration_sec"), "duration_sec")` | 不合理，应拒绝 |
| `score` | `finite(case.get("score"), "score")` | **在本场景中合理** |
| `input_tokens` / `output_tokens` | `integer=True` | 不合理，应拒绝 |
| `total_score` | `finite(body.get("total_score"), "total_score")`（约 185 行） | **在本场景中合理** |

也就是说：**一次校验放宽或收紧，会同时影响 5 类语义完全不同的字段。**

### 2. 上游确实会产出负数（不是脏数据）

AISBench / Harbor 对失败 trial 给出惩罚分 `-1`，并把它计入聚合均分：

```text
单样本 score        = -1.0
聚合 total_score    = -0.1416
```

这是上游**约定俗成的惩罚语义**，属于合法输出，不是数据损坏。

### 3. 一次性异常丢弃整批结果

```python
# reporting/unified_outputs.py  约 208-213 行
async def archive_output(...):
    try:
        cases, summary = parse_output(raw, expected, default_dataset)
    except ValueError as exc:
        raise InvalidUnifiedOutput(str(exc)) from exc
```

```python
# evaluation/orchestration.py  约 655-670 行
try:
    ...
    summary = await archive_output(...)
except InvalidUnifiedOutput:
    summary = {
        "validity": "failed",
        "reason": "Result identity or evidence validation failed; raw result preserved",
    }
```

结果：

- **一条** case 的 `-1.0` → 全部 N 条 case 都不写入 `case_execution_record`；
- 报告只能基于空表统计 → `missing_samples = N`、`accuracy = null`；
- 页面上的"执行成功 / 执行失败 / 缺测"全部失真；
- 原始结果仅留存在 `planning/raw_result/*.json` 与 `harbor-details/*`，平台 UI 不可见。

### 4. 两处独立触发点，修一处不够

实测两个真实案例表明需要两处都处理：

| 案例 | case 数 | 单样本负数 | 聚合负数 | 触发位置 |
| --- | --- | --- | --- | --- |
| run `47ba7e17` / exec `a0f583fd` | 5 | 2 个 `-1.0` | 无 | `score` |
| run `52de4930` / shard `a333ab00` | 113 | 16 个 `-1.0` | `-0.1416` | `score` **和** `total_score` |

第 11 行那个案例即使把单样本负数都钳制为 0，仍会在约 185 行被 `total_score = -0.1416` 拦下：

```text
ValueError: Invalid numeric field: total_score
```

## 影响

1. **证据不可见**
   113 个 trial 的分数、耗时、token、异常类型全部拿不到，只能去 S3 手工翻 JSON。

2. **报告失真且误导**
   `缺测 113` 与 `进度 113/113` 同时出现，用户会误以为任务没跑。

3. **失败归因断裂**
   `NonZeroAgentExitCodeError`、`ApiRateLimitError`、`AgentTimeoutError`、`NetworkConnectionError` 这些异常类型本应直接展示，现在被一起吞掉。

4. **无法复算**
   没有 `case_execution_record` 就没有 evidence 记录、没有 attempt 编号，后续 follow-up / 重判都缺基础数据。

5. **处罚越界**
   一个样本的负分，惩罚了其余 112 个样本的可见性。

## 期望行为

1. 负数 `score` 属于已知上游语义时，**归一化后归档**，而不是拒绝整批：
   - 归档分（用于统计）钳制为 `0.0`；
   - 原始分保留在 `score_raw` 与 `diagnostics` 中；
   - 报告可注明"含 N 个惩罚性负分样本"。
2. 负数 `total_score` 同样处理：
   - 已存在 `upstream_total_score` 字段用于保留原始聚合值；
   - 归档用 `total_score` 应为非负或 `null`，不应导致整批丢弃。
3. 校验失败时**降级而不是清空**：
   - 能解析的 case 先入库，标记 `validity = partial`；
   - 仅对真正无法归属身份的 case 拒绝（如 `case_id` 不在冻结清单内）。
4. 拒绝原因必须可在 UI 看到具体字段与样本，而不是一句笼统文案。
5. `duration_sec`、`tokens` 等字段的严格非负校验**保持不变**。

## 建议修复

### 方案 A（推荐）：按字段语义分开校验

```python
def finite(value, name, integer=False):          # 保持严格，不含 score
    ...

def metric(value, name):                          # 新增：允许已知负分语义
    if value is None:
        return None, None
    if isinstance(value, bool) or not isinstance(value, (int, float)) or not math.isfinite(value):
        raise ValueError("Invalid numeric field: " + name)
    raw = value
    return max(value, 0.0), (raw if raw < 0 else None)
```

在 `parse_output` 中：

```python
score, penalty = metric(case.get("score"), "score")
...
"score": score,
"score_raw": penalty,          # 仅负数时非空
"diagnostics": issues + (["negative_reward"] if penalty is not None else []),
```

```python
total, total_raw = metric(body.get("total_score"), "total_score")
"total_score": total,
"upstream_total_score": total_raw if total_raw is not None else total,
```

优点：不削弱时长/token 校验；语义清晰；统计口径统一为非负。

### 方案 B：适配器层归一化

在 AISBench adaptor 产出 unified result 时就把 `-1 → 0` 并写入 `reward_raw`。

优点：平台侧完全无改动、口径最干净。  
缺点：需要同步升级 adaptor 并处理 `adaptor_revision` 兼容；已归档的历史结果仍需迁移脚本。

### 方案 C：`archive_output` 部分成功

`parse_output` 返回 `(cases, summary, rejected)`，`archive_output` 只跳过 `rejected`，其余入库，并把 `rejected` 写入 `summary.validation_rejections`。

优点：即使未来出现新的字段异常，也不会再"一条坏、全批丢"。  
建议与方案 A 同时实施。

### 不应采用的做法

- 直接把 `finite()` 里的 `value < 0` 删掉：会让 `duration_sec`、`tokens` 失去负数防护，且 `-1` 会污染准确率统计。
- 捕获异常后静默跳过校验：会破坏证据校验的防篡改意图。

## 临时缓解（现场可执行）

```python
# 仅用于让历史已归档数据重新入库，需人工确认后执行
for case in raw["cases"]:
    if isinstance(case.get("score"), (int, float)) and case["score"] < 0:
        case["score_raw"] = case["score"]
        case["score"] = 0.0
if isinstance(raw.get("total_score"), (int, float)) and raw["total_score"] < 0:
    raw["upstream_total_score"] = raw["total_score"]
    raw["total_score"] = None
```

随后重新调用 `archive_output` 归档。注意：

- 会写入 `case_execution_record`，属于数据变更；
- 只能对"已知负分语义"的数据使用；
- 需保留原始 `raw_result` 对象不变，新归档生成新的 `unified-results/<run_id>/<sha>.json`。

## 验收标准

1. 含 `score = -1.0` 的结果：113 条 case 全部入库，`failed_cases` 正确，`scored_cases` 正确，`accuracy` 可计算。
2. 含 `total_score = -0.1416` 的结果：不再因聚合负数而整批失败。
3. `duration_sec = -1`、`input_tokens = -1` 仍被拒绝（回归保护）。
4. `case_id` 不在冻结清单内时仍被拒绝，且 UI 能显示具体是哪个 case。
5. 归档后报告数值自洽：

   ```text
   expected_cases = observed_cases + missing_cases
   执行成功 + 执行失败 = observed_cases
   进度百分比与实际 trial 数一致
   ```

6. 新增字段 `score_raw` 只在负分样本上出现，正分样本输出不变（避免破坏既有下游消费方）。
7. `adaptor_revision` 与 `metric_conversion` 仍能正确标识口径。

## 回归测试建议

- `test_negative_single_score_archived_as_zero_with_raw`
- `test_negative_total_score_not_rejected`
- `test_negative_duration_still_rejected`
- `test_negative_tokens_still_rejected`
- `test_unknown_case_id_still_rejected`
- `test_partial_archive_keeps_valid_cases`（对应方案 C）
- `test_report_totals_consistent_after_normalization`

## 影响面评估

- 只改归档解析层，不触碰 Harbor 执行、不触碰凭证注入、不影响不可变快照；
- 已存在的 `unified-results/*` 与 `case-evidence/*` 不受影响；
- 需要一次前向兼容考虑：老版本读取方若强校验 `score >= 0`，仍成立（归档值已钳制为非负）。

## 相关观察（不属本 Issue，建议单独立项）

run `52de4930` 在主执行 `08:22` 被取消（`cancelled`）之后，follow-up round `5492a1b5` 仍在 `08:38` 启动，并在 80 节点持续执行 5 小时 22 分（`08:38:40 → 14:01:00`）跑完全部 113 个 trial。这种"已取消的 run 继续产生长时执行"的行为需要单独确认是否符合预期（资源占用与计费口径）。

## 附：现场证据

```text
run 52de4930-52a7-4e9c-9865-ecca3b461d20   state = cancelled
shard a333ab00-1b4d-4c60-85f3-369dc67bdb04 state = failed
raw_result  planning/raw_result/1713c479e3e50c21b438e0d3f1dd925e86b8898e3e6e410b7c16ccfed57acf95.json

113 trials:
  status   : success 86 / failed 27
  score    : 0.0 × 97 / -1.0 × 16 / 1.0 × 0
  total    : -0.1416
  exception: NonZeroAgentExitCodeError 21 / ApiRateLimitError 3 /
             AgentTimeoutError 2 / NetworkConnectionError 1

case_execution_record = 0
evaluation_report.validity = partial
missing_samples = 113, accuracy = null

parse_output 复现：
  ValueError: Invalid numeric field: score        （单样本 -1.0）
  ValueError: Invalid numeric field: total_score   （聚合 -0.1416）
```
