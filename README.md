# AI 工程脚手架 — 渐进式 Spec Coding 框架

> **Code is Cheap, Context is Expensive** — 代码是廉价的消耗品，文档（Spec）才是昂贵的核心资产。

## 📖 这是什么

这是一套基于「渐进式 Spec Coding」理念的 AI 辅助编码框架脚手架。它定义了一套结构化的协作流程，让人和 AI 高效配合完成软件开发。

核心理念来自《人月神话》的洞察：
- **本质复杂度**（业务逻辑本身）不可消除，但可以高效应对
- **偶然复杂度**（工具/流程引入的额外负担）应该被压缩到最低

## 🎯 三条铁律

1. **No Spec, No Code** — 没有文档，不准写代码
2. **Spec is Truth** — 文档和代码冲突时，错的一定是代码
3. **Reverse Sync** — 发现 Bug，先修文档，再修代码

## 🔄 渐进式复杂度 — 核心设计

不同复杂度的需求，暴露不同深度的流程：

| 复杂度 | 场景示例 | 流程 |
|--------|----------|------|
| 🟢 简单（≤1 人日） | 改字段、修 Bug、加日志 | Rules 自动生效 → 直接编码 |
| 🟡 中等（2-5 人日） | 新增接口、重构模块 | Rules + Spec → 拆 Tasks → 编码 |
| 🔴 复杂（>5 人日） | 跨模块迁移、核心链路改造 | Rules + Spec + Knowledge + 两阶段 Review |

**关键原则**：简单需求不承担复杂流程的成本。流程是可选增强，而非强制前提。

## 🔧 工作流

```
/propose → /apply → /fix → /review → /archive
  提案       执行     修正     审查      归档
```

1. **Propose（提案）**— 人主导，AI 辅助：Research 现状 → 逐个提问 → 分段生成 Spec → HARD-GATE 确认
2. **Apply（执行）**— AI 主导，人审查：逐 Task 执行 → 展示验证证据 → 自动 Commit
3. **Fix（修正）**— 增量修正 + 文档同步
4. **Review（审查）**— 两阶段 Sub Agent：Spec 合规 → 代码质量
5. **Archive（归档）**— 知识沉淀到 knowledge/

## 📁 项目结构

```
.
├── CLAUDE.md                 # Claude Code 桥接配置（自动加载）
├── GEMINI.md                 # Gemini CLI 桥接配置（自动加载）
├── AGENTS.md                 # OpenAI Codex 桥接配置（自动加载）
├── README.md                 # 本文件
└── code_copilot/             # 框架核心
    ├── agents/               # Agent 配置与提示词
    │   ├── copilot-prompt.md     # 主 Agent 完整提示词（核心）
    │   ├── spec-reviewer.md      # Spec 合规审查 Agent
    │   └── code-quality-reviewer.md  # 代码质量审查 Agent
    ├── rules/                # 项目约束（始终生效）
    │   ├── project-context.md    # 工程结构与依赖
    │   ├── coding-style.md       # 编码规范
    │   ├── security.md           # 安全红线
    │   └── domain-rules.md       # 业务领域约束
    ├── knowledge/            # 领域知识（按需加载）
    │   └── index.md              # 知识索引
    ├── changes/              # 变更管理
    │   └── templates/            # 模板目录
    │       ├── spec.md           # Spec 模板
    │       ├── tasks.md          # Tasks 模板
    │       ├── test-spec.md      # 单测 Spec 模板
    │       └── log.md            # Log 模板
    └── archives/             # 已完成变更的归档
```

## 🚀 快速开始

1. 将本仓库克隆到你的项目中（或复制 `code_copilot/` 目录 + 桥接文件到项目根目录）
2. 根据你使用的 AI 编码工具，确保对应的桥接文件存在：
   - **Claude Code** → `CLAUDE.md`（会话启动时自动加载）
   - **Gemini CLI** → `GEMINI.md`（会话启动时自动加载）
   - **OpenAI Codex** → `AGENTS.md`（会话启动时自动加载）
3. 执行 `/init` 让 AI 分析工程结构，自动填充 `rules/project-context.md`
4. 根据项目实际情况完善 `rules/` 下的规则文件
5. 开始使用 `/propose` 提交需求

## 🛠 工具适配

框架通过根目录的桥接文件实现**一套框架，多工具共用**：

```
CLAUDE.md  ──┐
GEMINI.md  ──┼──→  code_copilot/agents/copilot-prompt.md（核心逻辑）
AGENTS.md  ──┘
```

每个桥接文件只做引导（不重复规则），包含：
- 身份声明
- 启动指令（5 步加载流程）
- 关键路径表（指向 `copilot-prompt.md` 等核心文件）

| 工具 | 桥接文件 | 加载方式 |
|------|----------|----------|
| Claude Code | `CLAUDE.md` | 自动读取项目根目录 |
| Gemini CLI | `GEMINI.md` | 自动读取项目根目录 |
| OpenAI Codex | `AGENTS.md` | 自动读取项目根目录 |

**核心原则**：工具是手段，方法论是不变的。`rules/` + `knowledge/` + `changes/` 可以适配任何编码工具。

## 🧠 知识飞轮

```
需求实践 → 踩坑 → 沉淀 knowledge / 更新 prompt / 修改模板 → AI 更准 → 更好的实践
    ↑                                                                          |
    └──────────────────────────────────────────────────────────────────────────┘
```

## 📚 参考

- [Superpowers — agentic skills 框架](https://github.com/obra/superpowers)
- [Agentic Engineering Patterns - Simon Willison](https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/)
- [opencode 官方文档](https://opencode.ai/docs/)
- [Claude Code 文档](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)
- Frederick Brooks,《人月神话》
