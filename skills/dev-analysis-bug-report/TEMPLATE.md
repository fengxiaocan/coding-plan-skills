# 开发问题分析报告模板

本模板是 `dev-analysis-bug-report` 技能生成分析文档的规范格式，对应落盘至各项目的 `docs/bug-reports/BUG-YYYYMMDD-<slug>.md`。

完整模板内容已沉淀至 [assets/bug-report-template.md](assets/bug-report-template.md)，主要章节如下：

1. **YAML 元数据**（`issue_id`, `status: 待复核`, `review_count`, `severity` 等）
2. **故障概述**（预期表现 vs 实际表现、复现前置、影响面评估）
3. **证据清单与索引**（`E-01`, `E-02`... 路径、行号、符号、真实验证状态）
4. **故障触发链与根因分析**（触发调用链流程图、根因假设矩阵与置信度对比）
5. **修复方案设计与对比**（最小安全修复方案 vs 稳健治理方案、步骤分解实施清单）
6. **边界情况与潜在副作用评估**（异常边界、并发生命周期、兼容性、性能、安全性、回归）
7. **验证与测试计划**（复现命令、验收测试矩阵、发布回滚预案）
8. **待验证问题与已知限制**（标记未运行的命令或环境受限项）
9. **复核记录**（预留供 `/dev-review-analysis-report` 写入独立审计记录与判定结论）
10. **文档变更记录**（维护文档版本流转历史）

详情请参阅完整模板：[assets/bug-report-template.md](assets/bug-report-template.md)。
