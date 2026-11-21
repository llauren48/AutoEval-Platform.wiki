### AutoEval 后续需求总表

更新于 **2026-11-21**，目标版本 **1.0.0**。开发进度依据远程 [`main@a742e86`][main]；验证范围引用仓库已有记录。本次更新未重新执行测评。

| 编号 | 需求 | 开发状态 | 主线已有能力与验证 | 待交付或验收范围 | 优先级 | 截止时间 |
| --- | --- | --- | --- | --- | --- | --- |
| R01 | Bad Case 筛选 | 已实现 | 报告的 Badcase 对比页可筛选得分恰为 0 的 Case，分别标识清单内缺测、评分失败和证据不可用。缺分保留为空。[页面实现][badui] | 零分筛选与异常标识已合入。 | 高 | 2026-11-30 |
| R02 | Case 历史结果对比 | 已实现 | 可查看同一 Case 在同配置、已审核报告中的历次得分，并排查看当前回答与历史正确回答。无有效历史时可通过现有 API 发起同配置测评，报告审核后可作为基准。[对比页面][badui] · [同配置匹配][badapi] | 使用历史回答对照时，需要有可回读的回答证据。[合入与验证记录][pr7] | 高 | 2026-11-30 |
| R03 | 全量结果 Excel 导出 | 部分实现 | 页面支持导出全部 Case；现有产物为 ZIP 分析包，包含 `scores.csv` 和按 Case 组织的证据。[导出实现][export] | 交付报告级 `.xlsx`，在工作簿中逐条呈现得分、回答及异常状态，核对行数与报告清单一致。 | 高 | 2026-11-30 |
| R04 | 独立性能测评入口与普通推理性能测评 | 待实现 | 控制台已有规划用吞吐探测，可设置输入长度、最大输出长度和并发档位；已有真实探测记录。[探测验收][probe] | 增加独立性能测评页面及任务执行流程，支持配置输入长度、输出长度、并发数，优先复用极光测试资源。 | 高 | 2026-11-30 |
| R05 | AgentX 性能测评接入 | 契约已验证 | AgentX 固定输出适配器已在真实 SSH 节点验证启动、状态查询、取消、受控失败及产物回收。[R13 验收][r13] | 接入真实 AgentX 性能作业，验证提交、进度、终态及原生性能结果回收。 | 高 | 2026-11-30 |
| R06 | 性能报告与任务类型筛选 | 待实现 | 报告可按模型和分析状态筛选；性能面板显示「未接入」。[报告列表][reports] · [性能面板][charts] | 展示性能任务配置、CSV 数据与指标表，增加精度、性能及其他任务类型筛选。 | 高 | 2026-11-30 |
| R07 | GitHub、GitCode 账号登录 | 待实现 | 主线为单工作空间模式，公开接口中未见两个平台的授权登录与回调。[平台说明][main] · [接口清单][api] | 接入两种授权登录、退出，以及取消授权和失败提示。 | 高 | 2026-11-30 |
| R08 | 管理员与普通用户权限 | 待实现 | 开发工作台使用固定操作员；部分维护接口已有环境限制，报告已有审核与撤销动作。[工作台权限现状][workbench] · [报告审核][pr7] | 设置管理员和普通用户角色，落实后端接口及报告访问范围校验，支持管理员管理角色和平台配置。原建议为新账号默认普通用户。 | 高 | 2026-11-30 |
| R09 | AISBench 在线异常检测 | 待验证方案 | 已有 AISBench 任务状态、日志及终态监控；仓库验证记录覆盖监控协议及任务级取消。[监控记录][monitor] | 先确认能否在生成过程中读取单 Case 输出，再验证命令行开关、重复乱码或循环输出检测、仅终止异常 Case、保留记录并继续后续 Case。 | 中 | 2026-11-30，先验证方案 |
| R10 | 精度测评过程的性能指标与图表 | 部分实现 | 已展示原生记录提供的 Case 耗时及输入/输出 Token，缺失值显示「未采集」。[Case 指标口径][metrics] | 补齐精度测评运行时的 TPS、QPS、端到端耗时采集及图表；按流式能力采集 TTFT，先评估 TPOT 采集成本。 | 低 | 待定，一期非重点 |
| R11 | Bad Case 资产沉淀及自动归因能力 | 部分实现 | 已支持按可疑度筛选、查看判定信号，并导出当前及历史证据分析包；报告级手动分析有独立验证记录。[Badcase 分析包][pr7] · [报告分析验收][analysis] | 原表未规定资产管理及自动归因的验收口径；待明确资产如何保存复用、归因结果如何核验。 | 低 | 待定，一期非重点 |
| R12 | 取消后续跑测评 | 续跑未合入 | 主线已有统一任务取消接口与状态恢复机制，公开接口清单中尚无统一测评续跑入口。[统一任务][tasks] · [接口清单][api] | 确认取消并释放资源后由用户发起续跑；沿用冻结模型、配置及清单，复用证据可用的成功样本，只调度剩余项。验收须核对结果未知样本、取消及尝试历史、结果完整性和重复请求幂等。 | 高 | 2026-11-30 |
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
