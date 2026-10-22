# Dev Review Analysis Report — 复核开发问题分析报告并原地修订

本 Skill 用于**对现有的开发问题分析报告（通常位于 `docs/bug-reports/` 下）进行独立的工程复核与事实审计，并将经过核实的修订意见与复核结论原地写回同一份 Markdown 报告**。

> **核心原则**：
> 1. **独立复核**：绝不盲信既有报告结论，重新核对源码、符号、调用链、真实日志与测试证据。
> 2. **原地修订**：将修改意见直接写入原 Markdown 报告，不另建替代报告文件，不只在聊天中评论。
> 3. **只改文档，不改源码**：未经用户另行明确要求，绝不修改业务代码、配置、依赖或测试源文件，绝不提交或推送代码。

---

## 触发命令

在 Claude Code / Antigravity 对话中输入：

```text
/dev-review-analysis-report
```

或附带明确的报告路径、问题描述或 Issue 编号：

```text
/dev-review-analysis-report docs/bug-reports/BUG-20261022-token-lock-anr.md
```

```text
/dev-review-analysis-report 复核刚才关于登录死锁的问题分析报告
```

---

## 核心能力

1. **唯一目标匹配定位**：优先精准识别传入的 Markdown 报告路径；输入文字时智能扫描 `docs/bug-reports/` 进行多维匹配，仅在唯一明确匹配时执行编辑，避免误修改。
2. **8 维严格审计清单**：对照 `assets/review-checklist.md`，全方位审查现象范围、证据可靠性、因果链条、方案可行性、边界副作用、测试可操作性、实施成本及信息安全。
3. **结构化问题分级**：发现项统一编号（`R-01`、`R-02`...）并标记等级（`阻断` / `重要` / `建议`），提供清晰的事实依据与修改建议。
4. **原地修订与历史留痕**：直接修订原报告中的错漏行号与方案步骤，同时在报告尾部追加 `## 复核记录` 与更新 `## 文档变更记录`，自增 `review_count` 并刷新 `status`。

---

## 工作流程

```text
阶段 1: 查找与唯一匹配 ──→ 精确解析报告路径或扫描 docs/bug-reports/，确保目标唯一且安全
          │
          ▼
阶段 2: 独立取证与交叉比对 ──→ 对照源码独立推导，运行只读安全检查，逐项对照 review-checklist
          │
          ▼
阶段 3: 发现分级与原地修订 ──→ 编号 R-01..R-xx（阻断/重要/建议），直接修改原报告错误章节
          │
          ▼
阶段 4: 追加复核记录与元数据 ──→ 更新 ## 复核记录、## 文档变更记录 与 YAML 元数据（status/updated）
```

详细说明见 [USAGE.md](USAGE.md)。

---

## 文件结构

```text
skills/dev-review-analysis-report/
├── SKILL.md                          # 技能定义（YAML 元数据 + 行为指令）
├── README.md                         # 本文件：快速概览与入口
├── USAGE.md                          # 详细使用文档与审阅范式
└── assets/
    └── review-checklist.md           # 独立复核检查清单与分级标准
```
