标题
[AutoEval][backend] Harbor result-file progress 未返回 total_count，前端一直显示“等待样本计数”

类型 / 优先级
类型：Bug（后端进度数据契约不完整）
优先级：P1（运行中任务的样本进度不可见；不影响最终评分/报告）
组件：autoeval.planning.planning_transport / autoeval.evaluation.task_monitor / autoeval.planning.planning_observations
影响版本：daee536 平台镜像（同一代码路径也可能影响 30739ba）
前端：index-CVAMAiK-.js 的 qb() 进度格式化函数
摘要
5 样本 DeepSWE 任务运行中，后端任务详情已经返回：

代码块


sample_count = 5
selected_cases = 5
finish_count = 4
但 summary.progress 只有 finish_count，没有 total_count：

json


{
  "job_id": "4e1436b3-...",
  "source": "harbor_result_files",
  "finish_count": 4,
  "observed_at": "2026-11-27T03:23:40Z",
  "snapshot_kind": "live"
}
前端要求 finish_count 和 total_count 同时为数字，否则显示“等待样本计数”，因此无法显示 4/5。

复现
创建并提交一个 5 样本 DeepSWE Lite 清单任务（例如 e8546501-e01b-4644-964a-87f91aac669a）。
任务进入 running 后查看任务详情。
后端 dataset_execution.summary.progress 有 finish_count，无 total_count。
前端“样本执行进度”显示“等待样本计数”，即使已完成 4/5。
证据
运行：

代码块


run: 4a2ed18c-e582-4a5a-b446-a38e46cc873c
dataset_execution: 4e1436b3-c775-4eca-a03c-916e0087fbcd
sample_count: 5
selected_cases: 5
progress.finish_count: 4
progress.total_count: 缺失
前端逻辑：

js


const p = task.summary?.progress;
return typeof p.finish_count === "number"
    && typeof p.total_count === "number"
  ? `已完成 ${p.finish_count}/${p.total_count}`
  : "执行状态已采集，等待样本计数";
后端投影逻辑：

python


# task_monitor.py
finished, total = count("finish_count"), count("total_count")
...
"finish_count": finished,
"total_count": total,
根因
1. 内联 Harbor 扫描脚本只生成 finish_count
autoeval/planning/planning_transport.py 的 read_container_progress() 中，Harbor 结果扫描脚本：

python


spec = json.loads((root / 'spec.json').read_text())
...
print(json.dumps({
    'job_id': root.name,
    'source': 'harbor_result_files',
    'finish_count': len(done),
    'observed_at': datetime.now(timezone.utc).isoformat(),
    'snapshot_kind': 'live',
}))
没有从 spec 的 task_names/manifest 样本数生成 total_count。

2. task_monitor 把 total_count 投影为 None
task_monitor.py 只从传入的 detail 读取 total_count，缺失时保持 None，最终 API 返回：

json


{"finish_count": 4, "total_count": null}
3. planning_observations 没有稳定的 fallback
planning_observations.py 当前逻辑：

python


"total_count": progress.get("total_count")
if progress.get("total_count") is not None
else (binding.latest or {}).get("total_count"),
如果最新一次 observation 已经把 total_count 置空，fallback 也可能继续为空；初始提交时虽然知道 selected_cases/sample_count，但没有作为稳定期望值保留。

4. 前端严格依赖 total_count
前端没有用 selected_cases 或 snapshot.sample_count 兜底；后端契约缺失就直接等待。因此这是后端数据契约问题，前端刷新不会恢复。

建议修复
方案 A（推荐）：后端扫描结果补齐 total_count
在 planning_transport.py 的 Harbor 扫描脚本中从 spec 推导期望总数：

python


params = spec.get("compilation", {}).get("config", {}).get("params", {})
task_names = params.get("task_names") or []
total_count = len(task_names) or None
print(json.dumps({
    "job_id": root.name,
    "source": "harbor_result_files",
    "finish_count": len(done),
    "total_count": total_count,
    "observed_at": datetime.now(timezone.utc).isoformat(),
    "snapshot_kind": "live",
}))
要求：

total_count 为稳定正整数，不随快照增减；
finish_count <= total_count；
若 task_names 缺失，回退到 manifest 的 sample_count / dataset_execution.selected_cases；
不得按已产生的 trial 目录数计算 total（会把总数算成已完成数）。
方案 B（防御性）：planning_observations 保留首次已知总数
在观察投影中把 selected_cases/manifest sample_count 作为 fallback：

python


total_count = progress.get("total_count")
if total_count is None:
    total_count = (binding.latest or {}).get("total_count")
if total_count is None:
    total_count = task.get("selected_cases")  # 或 manifest sample_count
task_monitor 对 total_count 为 None 不应覆盖已有的非空值。

方案 C（可选）：前端兜底
前端 qb() 可在 total_count 缺失时使用 selected_cases/sample_count；但推荐先修后端，保持前端进度契约简单。

测试与验收
单元测试
planning_transport 的 Harbor 脚本：
task_names=5、4 个完成 → finish_count=4,total_count=5；
task_names 缺失 → fallback 到 manifest/selected_cases；
0 个完成 → 0/5，不是 0/0。
task_monitor：
缺失 total 时保留既有 total；
finish_count > total_count 记录 progress_count_inconsistent。
planning_observations：
连续快照不把 total_count 从 5 覆盖为 null。
集成验收
提交 5 样本任务后，任务详情进度依次出现：
已完成 0/5
已完成 4/5
已完成 5/5
前端“等待样本计数”消失。
报告仍为 validity=complete，评分不变。
1 样本任务显示 0/1 → 1/1。
性能/非 Harbor 任务不受影响。
发布与回退
该修复属于平台镜像代码变更，需进入下一平台镜像；无需数据库迁移（summary 是 JSON）。
若用容器级 hotfix，只 patch API/planning/planning-execution 容器中的 planning_transport.py 并重启相关进程；当前运行中的任务可能仍使用旧探测逻辑，新任务生效。
回退只需恢复旧镜像/旧文件；历史报告、case 记录和评分数据不需要迁移。
前端不需要同步改版；后端补字段即可恢复显示。
风险
task_names 可能包含重复项或仅表示任务过滤条件，不能盲目当总数；应优先使用 manifest 的 sample_count 或 selected_cases。
不能把“已完成的 trial 目录数”当作 total_count，否则完成 4 个时会显示 4/4。
性能任务没有样本次数，不应强制填 total；仍返回 null 并由对应 UI 处理。
旧任务历史 progress 没有 total；不做回填，前端只影响当时显示。
相关代码
autoeval/planning/planning_transport.py — read_container_progress() / Harbor inline probe
autoeval/evaluation/task_monitor.py — finish_count/total_count 投影
autoeval/planning/planning_observations.py — monitor observation fallback
autoeval/evaluation/submission.py — 初始 total_count = len(samples)
前端 index-CVAMAiK-.js — qb() 进度格式化
参考
当前 5 样本 run：4a2ed18c-e582-4a5a-b446-a38e46cc873c
当前 dataset execution：4e1436b3-c775-4eca-a03c-916e0087fbcd
5 样本 manifest：e8546501-e01b-4644-964a-87f91aac669a
实现状态（2026-11-27）
已在 daee536 平台容器内应用后端 hotfix： /home/ais_bench/patches/daee536-progress-total-fix.sh
修改点：planning_transport.py 的 Harbor 内联进度脚本新增 total_count，从 spec.compilation.config.params.task_names 推导；缺失时回退 spec.samples。
已重启 api、planning、planning-execution、probe，健康检查通过。
合成验证通过：5 个 task_names、4 个已完成，输出 finish_count=4,total_count=5。
尚未重新跑 5 样本真实任务；当前已完成 run 4a2ed18c... 的历史 progress 不回溯。下一次 5 样本任务应显示 0/5 → 4/5 → 5/5。
hotfix 为容器级；容器重建后需重新执行该脚本，永久修复仍需进入下一平台镜像。