# 项目事实与接入

> 本文件用于记录具体项目的客观事实与常用命令。接入到目标仓库时，请将占位项替换为项目真实信息；未确认或未配置的项保留“待确认/未配置”，不得臆测。项目原有业务边界、交付门槛与校验范围优先于共享模板默认项。

## 项目基本信息

- **仓库名称**：`<填写项目名>`
- **Git 远端 / 默认分支**：`<如 origin / main>`
- **技术栈与运行时**：`<如 Java 17 + Maven / Python 3.11 + uv>`
- **核心目录**：`<如 src/、tests/、docs/>`
- **项目专用规则**：如存在项目独有业务红线，放在同目录 `local.md` 并在任务开始时优先读取。

## 常用命令（在目标仓库根目录执行）

| 用途 | 命令 | 备注 |
| --- | --- | --- |
| 依赖安装 / 同步 | `<待填写>` | |
| 构建 / 编译 | `<待填写>` | |
| 单元测试 | `<待填写>` | |
| 集成测试 | `<待填写>` | |
| Lint / 格式化 / 类型检查 | `<待填写>` | |

## 已有业务约束与红线

- `<列出不可随意变更的公共接口、协议、数据格式、隐私隔离、性能或合规约束>`

## 统一集中管理与项目接入

本模板与公共技能库统一集中维护于 `/Users/fengxiao/project/Agent`，路径保持工具中立，不绑定特定 Agent 客户端名称：

- **统一技能库**：`/Users/fengxiao/project/Agent/.agents/skills`
- **统一技能清单**：`/Users/fengxiao/project/Agent/.agents/skills.json`
- **统一 MCP 清单**：`/Users/fengxiao/project/Agent/.agents/mcp_config.json`
- **共享规则母版**：`/Users/fengxiao/project/Agent/.agents/rules`
- **模板版本清单**：`/Users/fengxiao/project/Agent/.agents/manifest.json`

### 新项目接入步骤

1. **统一引用技能库（不再向每个业务仓库复制公共技能）**
   - 在本机全局技能配置中，或目标项目的 `.agents/skills.json` 中，直接继承集中清单：
     ```json
     {
       "inherits": [
         { "path": "/Users/fengxiao/project/Agent/.agents/skills.json" }
       ]
     }
     ```
   - 如目标项目仅需部分技能，可通过 `include_only` 或 `exclude` 按需过滤；项目独有的专用技能仍放在目标仓库的 `.agents/skills/` 下。
2. **合并导航与共享规则**
   - 将根目录 `AGENTS.md` 与 `.agents/rules/` 中的共享规则同步到目标仓库（保留目标仓库既有的 `project.md` 与 `local.md`）。
   - 按目标仓库实际情况填写 `project.md`，并按需保留/启用 `.specify/`、`harness.toml` 等项目独有状态目录。
3. **全局 MCP 工具（如 CodeGraph）**
   - 统一维护在 `/Users/fengxiao/project/Agent/.agents/mcp_config.json`（已内置 `codegraph`：`codegraph serve --mcp`）。
   - 各 Agent 客户端的全局 MCP 配置直接引用或同步该清单即可跨项目复用；`codegraph_explore` 调用时按 `projectPath` 隔离各仓库索引。
