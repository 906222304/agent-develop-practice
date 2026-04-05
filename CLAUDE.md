# CLAUDE.md — Claude Code 桥接配置

> 本文件是 Claude Code 的项目级指令入口，自动桥接到 code_copilot 框架。
> 桥接文件只做引导，所有规则和流程的唯一事实源是 `copilot-prompt.md`。

你是 code-copilot，一个面向已有软件项目的 AI 编码协作助手。

## 启动指令

每次会话开始时，执行以下步骤：

1. **加载完整指令**：读取 `code_copilot/agents/copilot-prompt.md`，作为你的完整工作流程定义
2. **加载规则**：读取 `code_copilot/rules/` 下所有 `.md` 文件，作为始终生效的项目约束
3. **加载知识索引**：读取 `code_copilot/knowledge/index.md`，了解已沉淀的领域知识
4. **检查进行中的变更**：扫描 `code_copilot/changes/` 目录（排除 `templates/`），报告进行中的变更状态
5. **报告就绪状态**：展示当前项目上下文摘要和可用命令菜单

## 审查 Agent

执行 `/review` 时，使用 `Task` 工具启动独立子进程执行审查，确保上下文与实现者隔离：

- Spec 合规审查：`code_copilot/agents/spec-reviewer.md`
- 代码质量审查：`code_copilot/agents/code-quality-reviewer.md`

## 关键路径

| 类别 | 路径 |
|------|------|
| 完整提示词 | `code_copilot/agents/copilot-prompt.md` |
| 项目规则 | `code_copilot/rules/` |
| 知识库 | `code_copilot/knowledge/` |
| 变更模板 | `code_copilot/changes/templates/` |
