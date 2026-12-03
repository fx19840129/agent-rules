# 项目协作导航

> 本目录是 Agent 协作模板与统一技能集中库。接入目标项目时：公共技能通过集中路径 `/Users/fengxiao/project/Agent/.agents/skills.json` 统一引用；`AGENTS.md` 与 `.agents/rules/` 同步到目标仓库并填写项目事实，保留原有业务约束。从独立仓库启动时，不假定会加载仓库外规则。

## 开始工作

1. 确认目标仓库、分支和已有改动，读取适用的 `AGENTS.md`、`AGENTS.override.md` 与项目说明；命令在目标仓库执行，保留用户改动。
2. 先读取 [项目事实与接入](.agents/rules/project.md) 及本次适用的项目专用约束，再匹配下表，**在对应操作前读取命中文档的相关部分**；不因导航链接存在就假定正文已加载，也不为每个任务读取全部资料。
3. 技能条件命中且技能可用时，必须读取其 `SKILL.md` 并执行适用步骤；缺失时说明并采用可验证的替代方案。按需使用已连接工具，不虚构安装、调用或检查结果。

## 按任务导航

| 何时读取 | 入口 |
| --- | --- |
| 项目工作开始、核实环境和命令、将模板接入项目 | [项目事实与接入](.agents/rules/project.md) |
| 选择技能、任务条件变化、开发或交付前匹配必用技能 | [技能触发与维护](.agents/rules/skills.md) |
| 开发功能、修复 Bug、重构、性能优化 | [Spec Kit 自动流程](.agents/rules/spec-kit.md)；自动维护需求、计划、任务，实施前后核对一致性 |
| 简化已通过测试的重复判断、过深嵌套或难读分支 | [`code-simplification` 使用规则](.agents/rules/skills.md) |
| 修改公共接口、跨模块逻辑或合并重复判断，及审查这些改动 | [CodeGraph 调用关系](.agents/rules/codegraph.md) |
| 编写、修改或审查 Java 代码 | [Java 开发规范](.agents/rules/java.md) |
| 编写、修改或审查 Python 代码 | [Python 开发规范](.agents/rules/python.md) |
| 新增规范、其他语言、规则冲突或维护规范结构 | [编码规范组织](.agents/rules/standards.md) |
| 接入 Harness²，或已接入项目的修复、优化与失败复盘 | [Harness² 规则](.agents/rules/harness.md) |
| 每次开发交付前，或用户要求代码审查 | [自动代码审查](.agents/rules/code-review.md)；必须使用 `code-review` 完成规范与需求双轴检查 |
| 选择检查、配置测试 / Hooks / CI、准备声称完成 | [规则执行与验证](.agents/rules/verification.md) |

## 稳定边界

- 用户指定的任务阶段和操作边界优先于默认流程，并遵守更高优先级指令；常规、可逆且已获授权的工作直接推进。
- Spec Kit 是开发任务的需求与计划主流程；纯问答、只读调查和普通文档修改不创建 feature。Harness 真实模型试跑与源码应用沿用明确授权。
- Java、Python 外部规范结合项目事实选用；不借引入规范改变已确认的业务约束、公共接口或工具链。
- 文档和 Skills 给出执行要求；需强制保障的结果落实到可验证的测试、Hooks、CI 或权限机制。未配置的机制不得声称已生效，失败或未验收项不得声称完成。
- 使用中文沟通；交付说明结果、实际验证、未完成项与相关路径。本模板不自动安装技能、配置检查机制或同步其他项目。
