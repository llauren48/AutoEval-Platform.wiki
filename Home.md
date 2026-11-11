he
1. 测试环境（docker）通过autoeval-adaptor构建和启动，环境已部署 在179.214.2.3
2. autoeval-adaptor已接入统一输出的适配，aisbench本身对于llm类数据集也做了改造，支持显示每个case的开始结束时间以及输入输出token等信息
3. autoeval-task-plan 初步实现完成，基于历史测试结果和吞吐估算测试时长，目前还在提供更多数据做验证