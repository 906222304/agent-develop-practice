# code_copilot 框架

> 渐进式 Spec Coding 框架 — 让 AI 编码可控、可追溯、可迭代。

## 目录说明

| 目录 | 职责 | 加载时机 |
|------|------|----------|
| `agents/` | Agent 提示词与配置 | 会话启动时 |
| `rules/` | 项目级约束（编码规范、安全红线等） | **始终生效** |
| `knowledge/` | 领域知识（业务规则、踩坑记录等） | 按需加载 |
| `changes/` | 变更管理（Spec + Tasks + Log） | 按变更加载 |
| `archives/` | 已完成变更的归档 | 回溯时查阅 |

## 使用说明

### 首次使用

1. 将 `code_copilot/` 放到项目根目录
2. 将对应的桥接文件复制到项目根目录：
   - Claude Code → `CLAUDE.md`
   - Gemini CLI → `GEMINI.md`
   - OpenAI Codex → `AGENTS.md`
3. 执行 `/init` 命令，AI 会自动分析工程结构并填充 `rules/project-context.md`
4. 根据项目实际情况修改 `rules/` 下的其他规则文件

### 日常使用

```
/propose <需求描述>  → 创建变更提案（Spec + Tasks）
/apply <变更名>      → 按 Tasks 逐步执行编码
/fix <变更名> [描述]  → Review 后增量修正
/review <变更名>     → 两阶段审查（Spec 合规 + 代码质量）
/test <变更名>       → 生成并执行单测
/archive <变更名>    → 归档 + 知识沉淀
```

### 变更目录结构

每个需求在 `changes/` 下创建独立目录：

```
changes/
├── templates/          # 模板（不要修改）
│   ├── spec.md
│   ├── tasks.md
│   ├── test-spec.md
│   └── log.md
└── <change-name>/      # 每个需求一个目录
    ├── spec.md          # 需求规格
    ├── tasks.md         # 任务拆分
    ├── test-spec.md     # 单测规格（可选）
    └── log.md           # 变更日志
```

## 自迭代

本框架的所有文件（prompt、模板、rules）都是普通文件，随 Git 版本演进：

- 发现 prompt 不够精准？直接修改 `agents/copilot-prompt.md`
- 踩了新坑？更新 `knowledge/index.md`
- 模板缺少章节？修改 `changes/templates/`

**一切皆可迭代**。
