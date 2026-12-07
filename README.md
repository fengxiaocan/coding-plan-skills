# Skills 开发工作流库

本项目是一组结构化开发工作流技能，用于规范 AI 辅助开发过程，覆盖 **问题修复 → 需求规划 → 代码理解 → 变更归档 → 提交推送** 完整链路。

---

## 工作流概览

```
[发现问题]    ── /dev-fix    ──→ 信息收集 → 分析 → 修复
[缺陷分析]    ── /dev-analysis-bug-report ──→ 代码取证 → 根因推导 → 方案设计 → 报告落盘
[报告复核]    ── /dev-review-analysis-report ──→ 独立核对 → 清单审查 → 原地修订 → 结论回写
[新需求]      ── /dev-new-needs ──→ 需求采访 → 计划 → 开发
[设计计划]    ── /dev-design-plan ──→ 代码调研 → 任务说明书 → 方案步骤 → 验收回归清单 → 实施
[统一UI设计]  ── /dev-unified-ui-design ──→ 资产扫描 → 规划复用 → 规范实现 → 弹性校验 → 审查交付
[Android设计] ── /dev-android-stitch-design ──→ 资产扫描 → 规划复用 → 规范实现 → 弹性校验 → 审查交付
[代码理解]    ── /dev-analysis ─→ 阅读代码 → 生成文档
[逆向反编译]  ── /dev-decompile ─→ 指纹识别 → 反编译 → 接口与架构沉淀
[清理重构]    ── /dev-repo-cleanup-refactor ──→ Git 快照 → 只读审计清单 → 确认 → 分批重构
[变更记录]    ── /dev-change ──→ 生成 CHANGELOG → 归档
[提交推送]    ── /dev-commit ──→ 暂存 → 规范提交 → 安全推送
```

---

## Skills 列表

| Skill | 触发命令 | 用途 | 阶段/章节 |
|-------|---------|------|----------|
| [dev-fix](skills/dev-fix/) | `/dev-fix` | 修复 Bug 时信息收集 | 7阶段 |
| [dev-analysis-bug-report](skills/dev-analysis-bug-report/) | `/dev-analysis-bug-report` | 深入代码取证与缺陷根因分析，生成标准报告 | 4阶段 |
| [dev-review-analysis-report](skills/dev-review-analysis-report/) | `/dev-review-analysis-report` | 独立工程审计问题分析报告并原地修订 | 4步骤 |
| [dev-new-needs](skills/dev-new-needs/) | `/dev-new-needs` | 新需求开发前规划 | 6阶段 |
| [dev-design-plan](skills/dev-design-plan/) | `/dev-design-plan` | 结合代码调研的结构化任务说明书、技术方案步骤、验收与回归清单及实施 | 4阶段 |
| [dev-unified-ui-design](skills/dev-unified-ui-design/) | `/dev-unified-ui-design` | 跨平台统一 UI/UX 设计系统与页面规范工作流 | 5阶段 |
| [dev-android-stitch-design](skills/dev-android-stitch-design/) | `/dev-android-stitch-design` | 现代 Android Stitch UI/UX 设计系统与页面规范工作流 | 5阶段 |
| [dev-analysis](skills/dev-analysis/) | `/dev-analysis` | 已有代码功能分析与文档沉淀 | 3阶段 |
| [dev-decompile](skills/dev-decompile/) | `/dev-decompile` | 安装包与库反编译、架构分析与接口提取 | 7阶段 |
| [dev-repo-cleanup-refactor](skills/dev-repo-cleanup-refactor/) | `/dev-repo-cleanup-refactor` | Git 快照、只读审计、冗余清理、重复逻辑合并与安全重构（含 Godot） | 4阶段 |
| [dev-change](skills/dev-change/) | `/dev-change` | 任务完成后变更记录 | 10章节 |
| [dev-commit](skills/dev-commit/) | `/dev-commit` | 自动暂存、规范提交并安全推送 | 5阶段 |

---

## 核心设计原则

1. **禁止提前编码**：未完成信息收集/规划前，禁止写任何代码
2. **逐步确认**：每阶段结束需用户确认后才能进入下一阶段
3. **诚实记录**：禁止编造验证结果，未验证内容必须标记
4. **渐进式提问**：每轮最多 2~3 个问题，逐步推进
5. **安全提交推送**：规范化提交信息，杜绝强推破坏代码历史

---

## 安装

将需要的 skill 目录复制到 Claude Code 的 skills 目录：

```bash
# Claude Code skills 目录（全局）
~/.claude/skills/

# 或项目级 skills 目录
./.claude/skills/
```

可以只安装需要的 skill，也可以全部安装：

```bash
cp -r dev-fix dev-analysis-bug-report dev-review-analysis-report dev-new-needs dev-design-plan dev-unified-ui-design dev-android-stitch-design dev-analysis dev-decompile dev-repo-cleanup-refactor dev-change dev-commit ~/.claude/skills/
```

---

## 使用方式

在对话中输入对应命令触发：

```
/dev-fix                    # 开始修复问题的信息收集流程
/dev-analysis-bug-report    # 深入代码取证与缺陷根因分析，生成标准报告
/dev-review-analysis-report # 独立工程审计问题分析报告并原地修订
/dev-new-needs              # 开始新需求的规划流程
/dev-design-plan            # 调研代码并生成任务说明书、技术方案、验收清单后实施
/dev-unified-ui-design      # 开始跨平台统一 UI 设计系统与规范审查流程
/dev-android-stitch-design  # 开始 Android Stitch UI 设计系统与规范审查流程
/dev-analysis               # 开始分析已有功能并生成功能文档
/dev-decompile              # 开始安装包/依赖库反编译与逆向分析
/dev-repo-cleanup-refactor  # Git 快照 → 只读审计清单 → 确认后按模块分批清理重构
/dev-change                 # 生成本次变更的 CHANGELOG
/dev-commit                 # 自动暂存、生成规范 Commit 并安全推送
```

---

## 目录结构

```
skills/
├── README.md                 # 本文档
├── GITHUB_INTRO.md           # GitHub 英文简介
├── dev-fix/
│   ├── SKILL.md              # 技能定义
│   └── USAGE.md              # 使用文档
├── dev-analysis-bug-report/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   ├── TEMPLATE.md           # 报告模板导引
│   └── assets/
│       └── bug-report-template.md # 标准问题分析报告模板
├── dev-review-analysis-report/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   └── assets/
│       └── review-checklist.md    # 独立复核检查清单与分级标准
├── dev-new-needs/
│   ├── SKILL.md              # 技能定义
│   └── USAGE.md              # 使用文档
├── dev-design-plan/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   ├── TEMPLATE.md           # 模板结构导引
│   └── assets/
│       └── design-plan-template.md # 标准开发设计计划模板
├── dev-unified-ui-design/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   └── TEMPLATE.md           # 交付与核对模板
├── dev-android-stitch-design/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   └── TEMPLATE.md           # 交付与核对模板
├── dev-analysis/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   └── TEMPLATE.md           # 文档模板
├── dev-decompile/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   ├── TEMPLATE.md           # 文档模板
│   ├── scripts/              # 跨平台逆向工具脚本
│   └── references/           # 逆向参考手册与规则库
├── dev-repo-cleanup-refactor/
│   ├── SKILL.md              # 技能定义
│   ├── README.md             # 快速入口
│   ├── USAGE.md              # 使用文档
│   ├── TEMPLATE.md           # 审计清单模板导引
│   └── assets/
│       └── cleanup-checklist-template.md # 只读审计与重构清单模板
├── dev-change/
│   ├── SKILL.md              # 技能定义
│   └── USAGE.md              # 使用文档
└── dev-commit/
    ├── SKILL.md              # 技能定义
    ├── README.md             # 快速入口
    └── USAGE.md              # 使用文档
```

---

## 适用场景

- **团队开发**：统一 AI 辅助开发的工作流程
- **代码审计**：变更记录可追溯、可审计
- **新成员交接**：通过 CHANGELOG 快速了解历史变更
- **问题追踪**：结构化的调试访谈确保不遗漏关键信息
