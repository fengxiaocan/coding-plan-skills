# 仓库清理与重构审计清单模板

> 本模板供 `dev-repo-cleanup-refactor` 在**第 2 阶段（只读全库审计）**输出结构化清单，等待用户确认后按模块分批实施。

---

```markdown
## 🧹 仓库清理与重构审计清单（只读阶段 — 尚未修改任何文件）

- **基线快照**：`<commit-sha>`（`<snapshot-commit-message>`）
- **扫描范围**：`<repo-root>`（项目类型：`<通用代码库 / Godot 项目>`）
- **拟执行策略**：确认后按以下模块批次（Batch 1 ~ Batch N）逐一重构并汇报。

---

### 1. 拟删除文件（Files Proposed for Deletion）

| 编号 | 文件路径 | 归属模块 | 类型 | 删除原因与证据 |
| :--- | :--- | :--- | :--- | :--- |
| `DEL-01` | `tests/test_redundant.py` | `core` | 冗余测试 | 与 `tests/test_core.py` 用例完全重复 / 仅测试语言内建行为 |
| `DEL-02` | `docs/AI_NOTES.md` | `docs` | 灌水文档 | 纯模板套话与 AI 生成免责声明，无实质架构或接口信息 |

---

### 2. 拟合并重构的重复逻辑（Duplicate Logic Consolidation）

| 编号 | 重复位置（文件与符号） | 归属模块 | 重复模式说明 | 拟重构目标方案 |
| :--- | :--- | :--- | :--- | :--- |
| `DUP-01` | `a.py:parse_cfg()`、`b.py:load_cfg()` | `config` | 两处实现几乎相同的 JSON 读取与字段归一化逻辑 | 抽取至 `config/shared.py:parse_config_file()`，删除重复实现 |

---

### 3. 拟移除的冗余内部防御代码（Redundant Internal Defensive Code）

| 编号 | 文件与行号/符号 | 归属模块 | 当前冗余防御写法 | 拟调整方式 | 外部边界校验说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DEF-01` | `service.py:L42-L50` | `service` | 内部调用处使用 `data.get("id", "")` 与多余 `isinstance` 兜底 | 改为直接访问 `data["id"]` + `assert` 调试不变量 | 外部入口 `loader.py:load_user_file()` 保留完整校验 |

---

### 4. Godot 场景与资源引用核查（仅 Godot 项目填写）

| 编号 | 目标符号 / 脚本路径 | 拟变更操作 | 检索到的 `.tscn` / `.tres` / 脚本引用 | 安全处理方案 |
| :--- | :--- | :--- | :--- | :--- |
| `GODOT-01` | `res://scripts/hud.gd` (`update_hp`) | 重命名 / 合并 | `scenes/main.tscn` `[connection]`、`player.gd:call_deferred("update_hp")` | 同步更新 `.tscn` 信号连接与 `call_deferred` 字符串名 |

---

### 5. 分批执行计划（Execution Batches）

- **Batch 1 — `docs & tests`**：执行 `DEL-01`、`DEL-02`
- **Batch 2 — `config`**：执行 `DUP-01`
- **Batch 3 — `service`**：执行 `DEF-01`

---

⏸️ **请确认以上清单**：
- 回复 **“确认全部”** 按 Batch 1 → Batch N 顺序逐批执行；
- 或指定需要保留/排除的编号（如 `跳过 DEL-01`、`仅执行 Batch 1~2`）。
```
