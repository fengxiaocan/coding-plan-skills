# Dev Analysis Bug Report — 开发问题分析与修复方案报告

本 Skill 用于**在真实代码仓库中调查分析软件缺陷或开发问题，定位证据链与根因，设计可落地的修复方案，并将规范的分析报告写入 `docs/bug-reports/`**。

> **核心原则**：**只做分析，不改业务代码**。未经用户另行明确要求，绝不修改业务代码、配置、依赖或测试源文件，绝不自动提交或执行修复，严格保障代码仓库安全。

---

## 触发命令

在 Claude Code / Antigravity 对话中输入：

```text
/dev-analysis-bug-report
```

或附带故障线索、日志或 Issue 编号：

```text
/dev-analysis-bug-report 用户在弱网环境下重复点击登录按钮导致 Token 刷新死锁崩溃
```

```text
/dev-analysis-bug-report 查看一下 docs/bug-reports/BUG-20261022-token-deadlock.md 对应的问题
```

---

## 核心能力

1. **真实证据定位**：深入代码调用链、日志与 Git 历史，提取包含文件路径、精确行号和符号的证据项（`E-01`、`E-02`...），杜绝凭空捏造。
2. **多假设根因推理**：区分事实、推测与未知，设立主选与备选根因假设，评估“已确认 / 高度可能 / 待验证”置信度。
3. **分层修复方案对比**：至少设计“最小安全修复”与“更稳健修复”两种实施路径，输出逐步骤实施清单与边界防护。
4. **标准化文档落盘**：基于内置报告模板，自动落盘至 `docs/bug-reports/BUG-YYYYMMDD-<slug>.md`，预留复核与变更记录区块。
5. **支持独立复核联动**：报告格式原生兼容 `/dev-review-analysis-report` 独立审查流程，形成闭环。

---

## 工作流程

```text
阶段 1: 锁定上下文与问题 ──→ 解析输入线索，检查项目根目录与已有报告
          │
          ▼
阶段 2: 深入取证与根因定位 ──→ 搜索调用链与状态流转，建立证据索引 E-01..E-xx，构建触发链路
          │
          ▼
阶段 3: 架构方案与边界评估 ──→ 最小修复 vs 稳健方案对比，制定包含边界与回归防护的实施清单
          │
          ▼
阶段 4: 标准报告持久化落盘 ──→ 写入 docs/bug-reports/BUG-YYYYMMDD-<slug>.md 并提示独立复核
```

详细说明见 [USAGE.md](USAGE.md)。

---

## 文件结构

```text
skills/dev-analysis-bug-report/
├── SKILL.md                          # 技能定义（YAML 元数据 + 行为指令）
├── README.md                         # 本文件：快速概览与入口
├── TEMPLATE.md                       # 快速模板导引
├── USAGE.md                          # 详细使用指南与场景范例
└── assets/
    └── bug-report-template.md        # 标准问题分析报告核心模板
```
