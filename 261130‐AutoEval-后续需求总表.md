### AutoEval 后续需求总表
<html>
<body>
<!--StartFragment--><html xmlns:x="urn:schemas-microsoft-com:office:excel"><head>

<style>
.cl1 {
    vertical-align: middle;
    text-align: general;
    white-space:normal;
    background: #94d0c4;
    font-family: 'Times New Roman';
    color: #000000;
    font-weight: bold;
    border-left:0.5pt solid #000;
    border-right:0.5pt solid #000;
    border-bottom:0.5pt solid #000;
    border-top:0.5pt solid #000
}
.cl2 {
    vertical-align: middle;
    text-align: general;
    white-space:normal;
    background: #DDF0EC;
    font-family: 'Times New Roman';
    color: #000000;
    border-left:0.5pt solid #000;
    border-right:0.5pt solid #000;
    border-bottom:0.5pt solid #000;
    border-top:0.5pt solid #000
}
.cl3 {
    vertical-align: middle;
    text-align: general;
    white-space:normal;
    background: #DDF0EC;
    font-family: 'Times New Roman';
    color: #000000;
    border-left:0.5pt solid #000;
    border-right:0.5pt solid #000;
    border-bottom:0.5pt solid #000;
    border-top:0.5pt solid #000
}
br {
    mso-data-placement:same-cell
}
</style>

</head>
<body>

编号 | 需求 | 现状与待交付内容 | 优先级 | 截止时间
-- | -- | -- | -- | --
R01 | Bad Case 筛选 | 已展示 Case 得分和缺分状态。新增得分为 0 的筛选，单独标识缺测、评分失败和证据不可用。 | 高 | 2026-11-30
R02 | Case 历史结果对比 | 已有 Case 历史列表和详情。新增同一 Case 的历次结果对照，以及当前错误回答与历史正确回答的并排差异展示。无历史结果时，可通过 API 测评建立基准。 | 高 | 2026-11-30
R03 | 全量结果 Excel 导出 | 已有报告及样本归档。新增报告全量 Case 的 .xlsx 导出，包含得分、回答和异常状态。 | 高 | 2026-11-30
R04 | 独立性能测评入口与普通推理性能测评 | 已有统一测评调度和规划用吞吐探测。新增独立性能测评页面和执行流程，支持配置输入长度、输出长度及并发数，优先复用极光现有测试资源。 | 高 | 2026-11-30
R05 | AgentX 性能测评接入 | 当前工作区未发现 AgentX 执行入口。接入 AgentX 性能测评，打通任务提交、进度跟踪和结果回收。 | 高 | 2026-11-30
R06 | 性能报告与任务类型筛选 | 已有报告列表和详情。新增性能测评配置、CSV 数据和指标表格展示，支持按精度、性能及其他任务类型筛选。 | 高 | 2026-11-30
R07 | GitHub、GitCode 账号登录 | 新增 GitHub 和 GitCode 两个授权登录入口，支持任一平台账号登录、退出，并提示取消授权或登录失败。 | 高 | 2026-11-30
R08 | 管理员与普通用户权限 | 设置管理员和普通用户两类角色。建议新账号默认为普通用户，可使用测评及查看授权范围内的报告。管理员可管理用户角色及平台配置，后端校验受保护接口。 | 高 | 2026-11-30
R09 | AISBench 在线异常检测 | 已有任务监控。验证生成过程中获取输出的方式，增加命令行开关。检测到重复乱码或循环输出时终止当前 Case，继续执行后续 Case，并保留异常记录。 | 中 | 2026-11-30，先验证方案
R10 | 精度测评过程的性能指标与图表 | 已有规划阶段吞吐探测。补充精度测评运行时的 TPS、QPS 和端到端耗时采集及展示。TTFT 按流式输出能力采集，TPOT 先评估采集成本。 | 低 | 待定，一期非重点
R11 | Bad Case 资产沉淀及自动归因能力 |   | 低 | 待定，一期非重点



</body></html><!--EndFragment-->
</body>
</html>