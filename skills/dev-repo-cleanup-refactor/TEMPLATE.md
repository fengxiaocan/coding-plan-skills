# 清理与重构审计清单模板说明

本模板是 `dev-repo-cleanup-refactor` 技能在**第 2 阶段（只读全库审计）**输出结构化清单的标准格式，确保用户能够在任何文件被修改或删除前清晰审阅并精确授权范围。

完整模板内容见 [assets/cleanup-checklist-template.md](assets/cleanup-checklist-template.md)，核心结构包括：

1. **基线信息**：基线快照 Commit SHA、扫描根目录与项目类型（通用仓库 / Godot 项目）。
2. **拟删除文件（`DEL-*`）**：冗余测试文件、低价值测试、灌水文档与模板化免责声明，附删除依据。
3. **拟合并重构的重复逻辑（`DUP-*`）**：跨模块重复/近重复函数位置、重复模式说明与目标统一方案。
4. **拟移除的冗余内部防御代码（`DEF-*`）**：内部调用处的多余判空、`.get()` 默认值、静默兜底与调整方式，同时标注保留的外部边界校验。
5. **Godot 场景与资源引用核查（`GODOT-*`，仅 Godot 项目）**：`.tscn` / `.tres` / 脚本中的信号连接、`@export`、`call()` 与 `call_deferred()` 引用定位与处理方案。
6. **分批执行计划（Execution Batches）**：按模块拆分的 Batch 1 ~ Batch N 实施顺序与确认提示。
