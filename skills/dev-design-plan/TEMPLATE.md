# 开发设计计划文档模板

本模板是 `dev-design-plan` 技能生成结构化开发设计计划的规范格式，对应落盘至各项目根目录下的 `docs/design-plans/PLAN-YYYYMMDD-<slug>.md`。

完整模板内容已沉淀至 [assets/design-plan-template.md](assets/design-plan-template.md)，核心结构如下：

1. **YAML 元数据**（`plan_id`, `title`, `doc_type: dev-design-plan`, `status`, `created`, `updated`, `affected_modules`）
2. **结构化任务说明书**（任务背景与代码现状、任务目标与完成标准、实施范围 / 非目标范围 / 受保护区域）
3. **技术方案与实施步骤**（候选方案比选、推荐方案架构与文件变更清单、分步实施步骤、风险评估与回滚方案）
4. **功能验收与回归验证清单**（功能验收 `AC-*`、回归验证 `REG-*`、验证命令与测试矩阵、整体验收完成判定）
5. **实施记录与交付摘要**（阶段 4 实施完成后如实回写实际变更文件、验证实录与未完成项）
6. **文档变更记录**（记录计划创建、确认与实施回写历史）

详情请参阅完整模板：[assets/design-plan-template.md](assets/design-plan-template.md)。
