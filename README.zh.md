# Fractal Skills

[English](./README.md) | [简体中文](./README.zh.md)

[![skills.sh](https://skills.sh/b/yaukwan/fractal-skills)](https://skills.sh/yaukwan/fractal-skills)

面向 coding agent 项目的 AI-native 文档与约束编排技能组——采用稀疏两层上下文协议（L1 根级导航 / L2 限界上下文约束），配合业务语义 `decision-*` 技能与「漂移即升格门禁」机制。

## 快速开始

```bash
npx skills add yaukwan/fractal-skills
```

`npx skills add` 将所有 Fractal Skills 安装到你的 coding agent 中。

## 为什么需要 Fractal Skills

### 问题

Coding agent 需要项目上下文来做正确的架构与业务决策。但在实践中，用自然语言镜像代码结构（按目录罗列 `Members`/`Docs`、或在源码顶部写复述 `import`/`export` 的文件头）会白烧 token、必然漂移，甚至主动误导 agent；与此同时，只靠散文写下的可机械化规则会在多轮会话中反复失效。

### 方案

Fractal Skills 通过 **Code-First Gate（三分类准入）** 约束**稀疏两层上下文协议**与**可路由决策技能**：

1. **代码或类型已表达** → 直接删除散文（代码、类型与目录树即真值）。
2. **可机械化校验** → 升格为类型 API、Lint 规则、仓库不变量脚本或契约测试并接入 CI，随后删除散文。
3. **不可化约判断** → 仅保留极简散文，锚定其约束的代码或外部依赖，并以实证消融验证其上下文收益。

| 层级 | 作用域 | 承载内容 |
|------|--------|----------|
| **Level 1** | 项目根目录（`AGENTS.md`） | 极简顶层拓扑、指向现存 L2 的 `Local Maps`、不可化约的全局约束 |
| **Level 2** | 稀疏限界上下文根目录（`<context>/AGENTS.md`） | 必填 `## Constraints`（不可化约的局部不变量与外部库/厂商怪癖）；可选 `Exceptions`、`Language`、`Skills`。禁止 `Scope`、`Members`、`Docs` 与空占位模板 |
| **Decisions** | 跨模块权威（`.agents/skills/decision-*/`） | 无法 Lint 化的跨文件业务语义与权衡；可机械化规则改走 `ENFORCE` 门禁 |

> Level 3 源码文件头（`[INPUT]/[OUTPUT]/[ROLE]`）已退役。在强类型仓库中它会重复 `import`/`export`、静默漂移并浪费读取 token；`fractal-sync` 遇到遗留 L3 头及遗留 L2 章节（`Scope` / `Members` / `Docs`）时会执行清理与迁移，而非继续维护。

八个源码 skill 覆盖构建与维护生命周期：

1. **建仓**：搭建按需使用的 `docs/` 通道结构（`fractal-setup`）
2. **抽取**：仅为存在不可化约约束的限界上下文抽取稀疏 L2 `## Constraints`（`fractal-agents-fill`）
3. **同步与升格**：对齐 L2/L1 约束、将复发漂移升格为可执行 CI 门禁，并清理死散文与遗留 L2/L3（`fractal-sync`）
4. **决策**：通过 `ENFORCE` 固化可机械化规则，或维护跨模块业务语义决策 skill（`decision-capture`）
5. **规格**：从已解决上下文或 PRD 生成可执行任务规格文档（`to-task-specs`）
6. **执行**：按已批准的 spec 实施，验证后回写进度与状态（`impl-task-spec`）
7. **复盘**：为可复用或跨模块缺陷产出结构化根因记录，优先将防复发措施沉淀为测试或 CI 门禁（`postmortem`）
8. **设计**：维护 skill 编写、三分类 Code-First Gate、提示税控制、盲测消融剪枝与结构校验准则（`skill-design-guidelines`）

不安装任何项目本地 runtime 或配置。写入资格由项目自身决定：现存 L2 `AGENTS.md`（含 `## Constraints`）会被对齐或在清空后剪枝，新建仅在请求且存在不可化约约束时发生，删除文件即停止维护。若要排除特定路径，在项目指令（如根 `AGENTS.md` 的 `Global Constraints`）中加一条排除规则即可。

### 核心优势

- **门禁优先于散文。** 复发漂移与可机械化规范直接升格为类型、Lint 规则、不变量脚本或 CI 测试，随后删掉对应文本。
- **零镜像噪音。** 没有逐文件 L3 头，没有 `Members` / `Docs` 目录清单，也不产生空占位 `AGENTS.md`。
- **高信噪比决策权威。** `decision-capture` 将 `.agents/skills/decision-*/SKILL.md` 严格限定为无法 Lint 化的跨文件业务语义，退役时彻底删除目录并留存 `docs/archive/decisions/{slug}.md` 墓碑。
- **单一职责，低提示税。** 每个 skill 只做一件事，可通过 `FILL → DECIDE → SPEC → BUILD → POSTMORTEM` 编排；非自动触发的工作流 skill 标记 `disable-model-invocation: true`，避免零打开率下的每轮系统提示词开销。

## 与执行类 skill 生态组合

Fractal Skills 是**知识与不变量基底层**：维护稀疏 `AGENTS.md` 约束、当前业务语义决策权威、任务规格与复盘记录。它不试图接管实现、TDD、诊断或 review 循环。

执行类 skill 生态消费 Fractal 维护的上下文。用 Fractal 保持限界上下文约束精炼、把可重复校验的规则升格进 CI、在写 spec 前确认决策真相、在可复用缺陷修复后记录复盘；随后用你的执行类 skill 完成构建、测试、诊断与 review。

`BUILD` 阶段可以使用 `impl-task-spec` 作为薄执行协议：跟踪经验证的任务完成情况、记录证据、更新 spec 状态，同时复用项目已有的实现、测试、诊断与 review 流程。

## 源码 Skills

- **[fractal-setup](./skills/fractal-setup/SKILL.md)** — 搭建按需使用的 `docs/` 布局（空目录放 `.gitkeep`），并可写入领域语言 bridge。不安装 runtime 或配置。
- **[fractal-agents-fill](./skills/fractal-agents-fill/SKILL.md)** — 抽取、新建、刷新或迁移稀疏限界上下文 L2 `## Constraints` 清单。丢弃复述代码的事实，把可机械化规则分流到 `Gate candidates`，剥离遗留 `Scope`/`Members`/`Docs`，对零不可化约约束的目录跳过建档。
- **[fractal-sync](./skills/fractal-sync/SKILL.md)** — 对齐现存 L2/L1 上下文与仓库生命周期，将复发漂移升格为可执行 CI 门禁，清理遗留 L3 头与遗留 L2 章节，并剪枝空清单。其 report-only 模式执行只读的三分类审计与门禁建议。
- **[decision-capture](./skills/decision-capture/SKILL.md)** — 完整决策生命周期：用 `ENFORCE` 将可机械化规则沉淀为 CI/Lint/测试门禁，或创建、更新、取代、合并与退役跨文件业务语义 `.agents/skills/decision-*/SKILL.md`。
- **[to-task-specs](./skills/to-task-specs/SKILL.md)** — 从 PRD、已解决上下文或对话上下文中生成可执行的任务规格文档。按功能域分组任务，继承决策约束，产出可验证的验收标准。
- **[impl-task-spec](./skills/impl-task-spec/SKILL.md)** — 实施或续做已批准的任务规格，逐项验证后勾选任务，并将执行证据和文档状态回写到 spec。
- **[postmortem](./skills/postmortem/SKILL.md)** — 为可复用或跨模块缺陷产出结构化根因记录，防复发优先升格为回归测试、类型或 Lint/CI 门禁，不再往局部 `AGENTS.md` 写 `## Docs` 链接。
- **[skill-design-guidelines](./skills/skill-design-guidelines/SKILL.md)** — 独立的 Agent Skills 编写与维护准则，覆盖三分类 Code-First Gate、提示税控制、盲测消融剪枝、路由设计、渐进披露与可移植结构检查。

## 编排流程

```
FILL → DECIDE → SPEC → BUILD → POSTMORTEM
```

- **SETUP** — `fractal-setup`：搭建按需 `docs/` 布局，不在主流程中。
- **FILL** — `fractal-agents-fill`：为限界上下文抽取稀疏 `## Constraints` 写入局部 `AGENTS.md`（并将可机械化规则分流为门禁候选）。
- **DECIDE** — `decision-capture`：将可机械化规则固化为 `ENFORCE` 门禁，并维护跨模块业务语义决策 skill。
- **SPEC** — `to-task-specs`：将已解决上下文转化为可执行的任务文档。
- **BUILD** — `impl-task-spec`：复用常规实现、TDD、诊断和 review skills 按已确认的 spec 实施，同步维护 spec 进度与状态。
- **POSTMORTEM** — `postmortem`：记录可复用或跨模块根因，并将防复发措施沉淀为可执行校验。
- **辅助** — `fractal-sync`：在主流程阶段之外对齐 L2/L1 真相、将漂移升格为门禁并清理死散文。
