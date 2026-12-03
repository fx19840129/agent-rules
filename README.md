# agent-rules

统一维护的 Agent 协作规范模板、公共技能库与 MCP 配置清单（工具中立，不绑定特定客户端路径）。

## 目录结构

- [AGENTS.md](AGENTS.md)：项目协作总导航与稳定边界
- `.agents/rules/`：10 份共享规则母版（含项目事实模板、技能触发、Spec Kit、CodeGraph、自动代码审查、Java/Python 规范、Harness² 与验证规则）
- `.agents/skills/`：36 个统一维护的公共技能
- [.agents/skills.json](.agents/skills.json)：集中技能索引清单
- [.agents/mcp_config.json](.agents/mcp_config.json)：集中 MCP 配置清单（含 `codegraph`）
- [.agents/manifest.json](.agents/manifest.json)：共享模板与技能 `sha256` 版本清单

## 新项目接入

1. **统一引用技能库**：在目标项目的 `.agents/skills.json` 中继承集中清单：
   ```json
   {
     "inherits": [
       { "path": "/Users/fengxiao/project/Agent/.agents/skills.json" }
     ]
   }
   ```
2. **同步导航与共享规则**：将 `AGENTS.md` 与 `.agents/rules/` 中的共享规则同步到目标仓库，并按项目实际维护 `.agents/rules/project.md` 与 `local.md`（保留项目原有业务约束）。
3. **CodeGraph（按需）**：全局 MCP 复用 `.agents/mcp_config.json`，在需要调用图分析的业务仓库根目录运行一次 `codegraph init` 即可。
