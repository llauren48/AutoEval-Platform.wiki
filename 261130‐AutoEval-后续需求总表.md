### AutoEval 后续需求总表

目标版本 **1.0.0**。**2026-11-25** 依据已合入主线的 [PR #25][pr25] 和 11 月 23 日的[真实 SSH 验收记录][perfaccept]更新 R04–R06，并依据 [PR #10][pr10] 核对 R12 的合入与验收范围。其余条目沿用 2026-11-21 对 [`main@a742e86`][main] 的核对结果。

| 编号 | 需求 | 开发状态 | 主线已有能力与验证 | 待交付或验收范围 | 优先级 | 截止时间 |
| --- | --- | --- | --- | --- | --- | --- |
| R01 | Bad Case 筛选 | 已实现 | 报告的 Badcase 对比页可筛选得分恰为 0 的 Case，分别标识清单内缺测、评分失败和证据不可用。缺分保留为空。[页面实现][badui] | 零分筛选与异常标识已合入。 | 高 | 2026-11-30 |
| R02 | Case 历史结果对比 | 已实现 | 可查看同一 Case 在同配置、已审核报告中的历次得分，并排查看当前回答与历史正确回答。无有效历史时可通过现有 API 发起同配置测评，报告审核后可作为基准。[对比页面][badui] · [同配置匹配][badapi] | 使用历史回答对照时，需要有可回读的回答证据。[合入与验证记录][pr7] | 高 | 2026-11-30 |
| R03 | 全量结果 Excel 导出 | 部分实现 | 页面支持导出全部 Case；现有产物为 ZIP 分析包，包含 `scores.csv` 和按 Case 组织的证据。[导出实现][export] | 交付报告级 `.xlsx`，在工作簿中逐条呈现得分、回答及异常状态，核对行数与报告清单一致。 | 高 | 2026-11-30 |
| R04 | 独立性能测评入口与普通推理性能测评 | 已合入，普通推理真机验收通过 | 控制台新增「性能测评」页签，可配置目标输入长度、最大输出长度、并发数和请求数。真实 SSH 作业以并发 2 完成 2 个请求，最大输出设为 4096 token，实测最长输出 279 token。[操作指南][perfguide] · [普通推理验收][infer] | 本期使用已登记的 SSH 节点。极光资源接入与实测另行排期。 | 高 | 2026-11-30 |
| R05 | AgentX 性能测评接入 | 已合入，真实 SSH smoke 验收通过 | Weka `256k` 单档 smoke 已完成提交、运行中观测、终态查证和归档。从对象存储回读的原生 CSV 与下载文件逐字节一致，TTFT P90 为 877.87 ms，`comparison_scope=smoke`。[作业 ID、观测与产物][agentx] | 11 月 30 日要求的 smoke 闭环已完成。多档回放已有固定产物回归；每档至少 900 秒的正式 benchmark 和 Weka full 尚待真机实测。 | 高 | 2026-11-30 |
| R06 | 性能报告与任务类型筛选 | 已合入，报告与筛选已验证 | 「报告管理 → 任务类型」支持全部、精度、性能和其他，可与模型、分析状态组合筛选后分页。两类性能报告均展示冻结配置、带单位和统计口径的指标、原生 CSV 预览与下载；AgentX 按并发档位展示可比范围。[报告指南][perfguide] · [筛选与分页回归][filtercheck] | 已核对普通推理 68 个指标值、AgentX smoke 386 个统计值及单位。AgentX 多档提前失败和后续档位缺结果由固定产物回归覆盖。[指标与验收范围][perfaccept] | 高 | 2026-11-30 |
| R07 | GitHub、GitCode 账号登录 | 待实现 | 主线为单工作空间模式，公开接口中未见两个平台的授权登录与回调。[平台说明][main] · [接口清单][api] | 接入两种授权登录、退出，以及取消授权和失败提示。 | 高 | 2026-11-30 |
| R08 | 管理员与普通用户权限 | 待实现 | 开发工作台使用固定操作员；部分维护接口已有环境限制，报告已有审核与撤销动作。[工作台权限现状][workbench] · [报告审核][pr7] | 设置管理员和普通用户角色，落实后端接口及报告访问范围校验，支持管理员管理角色和平台配置。原建议为新账号默认普通用户。 | 高 | 2026-11-30 |
| R09 | AISBench 在线异常检测 | 待验证方案 | 已有 AISBench 任务状态、日志及终态监控；仓库验证记录覆盖监控协议及任务级取消。[监控记录][monitor] | 先确认能否在生成过程中读取单 Case 输出，再验证命令行开关、重复乱码或循环输出检测、仅终止异常 Case、保留记录并继续后续 Case。 | 中 | 2026-11-30，先验证方案 |
| R10 | 精度测评过程的性能指标与图表 | 部分实现 | 已展示原生记录提供的 Case 耗时及输入/输出 Token，缺失值显示「未采集」。[Case 指标口径][metrics] | 补齐精度测评运行时的 TPS、QPS、端到端耗时采集及图表；按流式能力采集 TTFT，先评估 TPOT 采集成本。 | 低 | 待定，一期非重点 |
| R11 | Bad Case 资产沉淀及自动归因能力 | 部分实现 | 已支持按可疑度筛选、查看判定信号，并导出当前及历史证据分析包；报告级手动分析有独立验证记录。[Badcase 分析包][pr7] · [报告分析验收][analysis] | 原表未规定资产管理及自动归因的验收口径；待明确资产如何保存复用、归因结果如何核验。 | 低 | 待定，一期非重点 |
| R12 | 取消后续跑测评 | 已合入，受控验收通过 | 2026-11-22 合入主线。在任务列表选择「续跑测评」，预览待执行样本及阻塞原因，确认后在原任务创建新轮次。受控执行器已验证精确选样、取消、幂等、丢失回执和报告归档。[合入与验收记录][pr10] · [预览与确认接口][resumeapi] | 服务端隔离验收使用固定结果。PR 记录中的线上真实 Case 因资源变更及样本状态未决，确认返回 409；该次核验未产生新的模型执行记录。 | 高 | 2026-11-30 |
| R13 | 按任务创建独立执行容器 | 已合入，专项验收通过 | 每次新建测评为每个数据集子任务创建独立容器，同一 SSH 主机可承载多个子任务，按容量启动。已有真实 SSH 上的 AISBench 受控作业、Harbor 离线原生作业的 Worker 归档与回收、同主机取消隔离，以及 PEIR / AgentX 调度契约记录。[合入 PR][pr9] · [分项验收][r13] | 四数据集并发已用 PostgreSQL 与模拟执行接口验证；真机记录覆盖四个临时预检容器及记录复用。四个正式容器在真机同时运行的时长尚无实测记录。 | 高 | 2026-11-30 |

[main]: https://github.com/llauren48/AutoEval-Platform/tree/a742e86c749259832c7f97eab5f8e8a1b18437ef
[pr7]: https://github.com/llauren48/AutoEval-Platform/pull/7
[pr9]: https://github.com/llauren48/AutoEval-Platform/pull/9
[badui]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/frontend/src/features/reporting/BadcaseComparison.tsx
[badapi]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/backend/src/autoeval/reporting/badcases.py
[export]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/backend/src/autoeval/reporting/badcase_export.py
[probe]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/docs/probe-live-acceptance-2026-11-16.md
[r13]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/docs/r13-acceptance.md
[reports]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/frontend/src/features/reporting/RealReports.tsx
[charts]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/frontend/src/features/reporting/ReportCharts.tsx
[api]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/backend/openapi.json
[workbench]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/docs/data-workbench.md
[monitor]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/docs/aisbench-monitor-validation-2026-11-12.md
[metrics]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/docs/case-metrics-projection.md
[analysis]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/docs/analysis-real-validation-2026-11-13.md
[tasks]: https://github.com/llauren48/AutoEval-Platform/blob/a742e86c749259832c7f97eab5f8e8a1b18437ef/docs/unified-evaluation-tasks.md
[pr25]: https://github.com/llauren48/AutoEval-Platform/pull/25
[perfguide]: https://github.com/llauren48/AutoEval-Platform/blob/347b3352ecfeaeb18f925a30518d9af7298a871d/docs/performance-evaluation.md
[perfaccept]: https://github.com/llauren48/AutoEval-Platform/blob/347b3352ecfeaeb18f925a30518d9af7298a871d/docs/performance-acceptance-2026-11-23.md
[infer]: https://github.com/llauren48/AutoEval-Platform/blob/347b3352ecfeaeb18f925a30518d9af7298a871d/docs/performance-acceptance-2026-11-23.md#普通推理
[agentx]: https://github.com/llauren48/AutoEval-Platform/blob/347b3352ecfeaeb18f925a30518d9af7298a871d/docs/performance-acceptance-2026-11-23.md#agentx-轨迹回放
[filtercheck]: https://github.com/llauren48/AutoEval-Platform/blob/347b3352ecfeaeb18f925a30518d9af7298a871d/backend/tests/browser_checks/test_console_performance.py
[pr10]: https://github.com/llauren48/AutoEval-Platform/pull/10
[resumeapi]: https://github.com/llauren48/AutoEval-Platform/blob/347b3352ecfeaeb18f925a30518d9af7298a871d/backend/src/autoeval/evaluation/evaluation_tasks.py#L135-L203
