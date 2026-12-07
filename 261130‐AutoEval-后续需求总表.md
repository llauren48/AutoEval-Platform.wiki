### AutoEval 后续需求总表

目标版本 **1.0.0**。截至 **2026-12-07**，[主线 `f9d0853`][main1207] 已合入[前端 v1.0.0][pr93]。GitHub / GitCode 登录与三级角色权限已进入主线；AISBench 已支持对原生预测记录中的循环、复读标记做监控，单 Case 流式早停仍待验收。下表按 R01–R13 分别列出实现与验收范围。

| 编号 | 需求 | 开发状态 | 主线已有能力与验证 | 待交付或验收范围 | 优先级 | 截止时间 |
| --- | --- | --- | --- | --- | --- | --- |
| R01 | Bad Case 筛选 | 已实现 | 报告的 Badcase 对比页可筛选得分恰为 0 的 Case，分别标识清单内缺测、评分失败和证据不可用。缺分保留为空。[页面实现][badui] | 报告页改版后的浏览器回归已覆盖零分与缺测。[PR #54][pr54] | 高 | 2026-11-30 |
| R02 | Case 历史结果对比 | 已实现 | 可查看同一 Case 在同配置、已审核报告中的历次得分，并排查看当前回答与历史正确回答。无有效历史时可通过现有 API 发起同配置测评，报告审核后可作为基准。[对比页面][badui] · [同配置匹配][badapi] | 使用历史回答对照时，需要有可回读的回答证据。[合入与验证记录][pr7] | 高 | 2026-11-30 |
| R03 | 全量结果 Excel 导出 | 部分实现 | 报告页可按全部 Case 导出 ZIP 分析包，内含 `scores.csv` 和逐条证据。[导出实现][export1207] | 报告级 `.xlsx` 仍待交付；验收时逐行核对回答、得分和异常状态，并与报告清单核对行数。 | 高 | 2026-11-30 |
| R04 | 独立性能测评入口与普通推理性能测评 | 已合入，普通推理真机验收通过 | 控制台新增「性能测评」页签，可配置目标输入长度、最大输出长度、并发数和请求数。真实 SSH 作业以并发 2 完成 2 个请求，最大输出设为 4096 token，实测最长输出 279 token。[操作指南][perfguide] · [普通推理验收][infer] | 本期使用已登记的 SSH 节点。极光资源接入与实测另行排期。 | 高 | 2026-11-30 |
| R05 | AgentX 性能测评接入 | 已合入，真实 SSH smoke 验收通过 | Weka `256k` 单档 smoke 已完成提交、运行中观测、终态查证和归档。从对象存储回读的原生 CSV 与下载文件逐字节一致，TTFT P90 为 877.87 ms，`comparison_scope=smoke`。[作业 ID、观测与产物][agentx] | 11 月 30 日要求的 smoke 闭环已完成。多档回放已有固定产物回归；每档至少 900 秒的正式 benchmark 和 Weka full 尚待真机实测。 | 高 | 2026-11-30 |
| R06 | 性能报告与任务类型筛选 | 已合入，报告与筛选已验证 | 「报告管理 → 任务类型」支持全部、精度、性能和其他，可与模型、分析状态组合筛选后分页。两类性能报告均展示冻结配置、带单位和统计口径的指标、原生 CSV 预览与下载；AgentX 按并发档位展示可比范围。[报告指南][perfguide] · [筛选与分页回归][filtercheck] | 已核对普通推理 68 个指标值、AgentX smoke 386 个统计值及单位。AgentX 多档提前失败和后续档位缺结果由固定产物回归覆盖。[指标与验收范围][perfaccept] | 高 | 2026-11-30 |
| R07 | GitHub、GitCode 账号登录 | 已合入，双平台实登待验收 | GitHub、GitCode 均已接入 OAuth 登录、回调和退出。首次登录按账号建立身份，退出时吊销服务端会话。生产配置要求前端与回调使用同一主机名的 HTTPS 地址。[登录实现][pr42] · [主线合入][pr63] · [部署配置][authguide] | 在目标部署用两家提供方分别核验登录、退出、取消授权和失败提示，并留存结果。 | 高 | 2026-11-30 |
| R08 | 管理员与普通用户权限 | 已合入，角色管理专项通过 | 支持超级管理员、管理员和普通用户，新注册账号默认普通用户。后端按角色校验用户和平台配置管理，并保护最后一位可登录超管。隔离 PostgreSQL 的认证与用户管理专项 63 项通过。[角色规则][pr42] · [专项验收][pr89] | 登录用户可查看同一工作空间的报告，「只看我」按创建人筛选。[列表筛选][pr84] 生产验收仍需核对管理配置的受信目标及诊断作业的访问限制。 | 高 | 2026-11-30 |
| R09 | AISBench 在线异常检测 | 部分实现，打标与监控已合入 | GPQA、MMMU-Pro 可按子任务开启检测，默认关闭。启用后以 `abort=false` 记录循环或复读命中，监控按冻结样本标识展示；混合数据集提交和 Lite 切片映射已有回归。[合入 PR][pr19] · [修复与回归记录][r09checks] | 现有验收使用预测文件和模拟观测。待在目标 AISBench 镜像核对检测器版本、命令行开关及生成中输出，验证乱码或循环命中后仅中止该 Case、保留记录且下一条正常完成。 | 中 | 2026-11-30，先验证方案 |
| R10 | 精度测评过程的性能指标与图表 | 部分实现 | 已展示原生记录提供的 Case 耗时及输入/输出 Token，缺失值显示「未采集」。[Case 指标口径][metrics] | 补齐精度测评运行时的 TPS、QPS、端到端耗时采集及图表；按流式能力采集 TTFT，先评估 TPOT 采集成本。 | 低 | 待定，一期非重点 |
| R11 | Bad Case 资产沉淀及自动归因能力 | 部分实现 | 已支持按可疑度筛选、查看判定信号，并导出当前及历史证据分析包；报告级手动分析有独立验证记录。[Badcase 分析包][pr7] · [报告分析验收][analysis] | 原表未规定资产管理及自动归因的验收口径；待明确资产如何保存复用、归因结果如何核验。 | 低 | 待定，一期非重点 |
| R12 | 取消后续跑测评 | 已合入，续跑与重试受控验收通过 | 取消后可在原任务预览、确认剩余样本，也可跨数据集勾选 Case 或按历史作业重试。新轮次沿用冻结输入，承接未选样本，旧报告可回查。[续跑验收][pr10] · [批量重试][pr35] · [按作业重试][pr85] | 作业重试、历史数据和归档专项用固定产物验证，7 项通过。此前线上 Case 因资源变化及样本状态未决返回 409；真实模型取消后成功续跑仍待留证。 | 高 | 2026-11-30 |
| R13 | 按任务创建独立执行容器 | 已合入，容器隔离与并行预检专项通过 | 每个数据集子任务使用独立容器。真实 SSH 上两个 AISBench 作业并发时，取消一侧后另一侧完成；Harbor 离线作业已验证归档与回收。PEIR / AgentX 已验证调度契约。[分项验收][r13current] | 同机预检默认并行 2 项，回环 SSH、真实 Docker 等并发与恢复专项 13 项通过。[并行预检][pr87] 四数据集正式作业的并发已有模拟验证，四个正式容器在真机同时运行的时长仍待实测。 | 高 | 2026-11-30 |

#### 2026-11-30 PR 检视记录

- **R07、R08 · [PR #42][pr42]（`9ff6432`）**　前后端 CI 均通过。本地身份、角色及报告权限专项 24 项通过，19 项因真实 PostgreSQL 或隔离库前置条件跳过。配置核对确认，前端与回调主机不同时 Cookie 无法随回调发送；仅启用 GitHub 时，填写 GitCode 超管条目仍能通过启动校验。运行时新增的 8 条登录与管理路径均缺于仓库 OpenAPI。本次未连接真实 OAuth 提供方。[登录回调][oauthcallback] · [启动校验][bootstrap42] · [配置项][config42] · [诊断路由挂载][diag42]
- **R09 · [PR #19][pr19]（`1d6d94b`）**　前后端 CI 均通过，与当前主线有 6 个文件冲突。本地专项 25 项通过，1 项因 PostgreSQL 和对象存储前置条件跳过。已验收的 AISBench 版本 `698ff2d` 缺少检测器。用同一条带标记记录核对，执行期 `tmp/` 文件和顶层多行记录均得到 0 次命中，顶层单行对照得到 1 次。精度与 Agent 混选会被整体拒绝；Lite 切片明细尚未映射回冻结清单中的样本。本次未调用真实模型。[执行版本记录][tool19] · [采集器][observer19] · [任务参数][task19]

[main1207]: https://github.com/llauren48/AutoEval-Platform/tree/f9d0853a90cc0f2c66329b8db9503ae83442742a
[pr93]: https://github.com/llauren48/AutoEval-Platform/pull/93
[pr54]: https://github.com/llauren48/AutoEval-Platform/pull/54
[export1207]: https://github.com/llauren48/AutoEval-Platform/blob/f9d0853a90cc0f2c66329b8db9503ae83442742a/backend/src/autoeval/reporting/badcase_export.py
[pr63]: https://github.com/llauren48/AutoEval-Platform/pull/63
[authguide]: https://github.com/llauren48/AutoEval-Platform/blob/f9d0853a90cc0f2c66329b8db9503ae83442742a/docs/aiclusterhub-auth-mode.md
[pr89]: https://github.com/llauren48/AutoEval-Platform/pull/89
[pr84]: https://github.com/llauren48/AutoEval-Platform/pull/84
[r09checks]: https://github.com/llauren48/AutoEval-Platform/pull/19#issuecomment-7276835952
[pr35]: https://github.com/llauren48/AutoEval-Platform/pull/35
[pr85]: https://github.com/llauren48/AutoEval-Platform/pull/85
[r13current]: https://github.com/llauren48/AutoEval-Platform/blob/f9d0853a90cc0f2c66329b8db9503ae83442742a/docs/r13-acceptance.md
[pr87]: https://github.com/llauren48/AutoEval-Platform/pull/87
[pr42]: https://github.com/llauren48/AutoEval-Platform/pull/42
[pr19]: https://github.com/llauren48/AutoEval-Platform/pull/19
[oauthcallback]: https://github.com/llauren48/AutoEval-Platform/blob/9ff64322fd399d19dc1bf2815a037d10714856bc/backend/src/autoeval/identity/routes.py#L98-L128
[bootstrap42]: https://github.com/llauren48/AutoEval-Platform/blob/9ff64322fd399d19dc1bf2815a037d10714856bc/backend/src/autoeval/identity/__init__.py#L41-L60
[config42]: https://github.com/llauren48/AutoEval-Platform/blob/9ff64322fd399d19dc1bf2815a037d10714856bc/backend/src/autoeval/infrastructure/platform_config.py#L49-L57
[diag42]: https://github.com/llauren48/AutoEval-Platform/blob/9ff64322fd399d19dc1bf2815a037d10714856bc/backend/src/autoeval/entrypoints/api.py#L124-L132
[tool19]: https://github.com/llauren48/AutoEval-Platform/blob/1d6d94bffee496b7970e25713c0c7e4e22bf9309/docs/task-planning.md#L129
[observer19]: https://github.com/llauren48/AutoEval-Platform/blob/1d6d94bffee496b7970e25713c0c7e4e22bf9309/backend/src/autoeval_runtime/planning_runtime.py#L559-L651
[task19]: https://github.com/llauren48/AutoEval-Platform/blob/1d6d94bffee496b7970e25713c0c7e4e22bf9309/frontend/src/features/planning/TaskPlanning.tsx#L130-L141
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
