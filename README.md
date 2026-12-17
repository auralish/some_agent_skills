# Agent & Skill 集合

个人 AI 助手配置集合，**持续扩充中**：既包含特定项目的专用组件，也包含可跨项目复用的通用组件。
当前收录的组件围绕 **C++ GenTL Producer** 项目的代码审查，以及一个通用的 Git commit message 生成器。

## 目录结构

```text
Agent&Skill/
├── agents/
│   └── gentl-reviewer.agent.md        # [GenTL 专用] 代码审查 Agent
└── skills/
    ├── gentl-review-commit/           # [GenTL 专用] 审查最近一次 Git commit
    │   └── SKILL.md
    ├── gentl-review-full/             # [GenTL 专用] 全仓库系统性审查
    │   └── SKILL.md
    └── git-commit-message/            # [通用] 生成规范的 commit message
        └── SKILL.md
```

> 后续新增其他项目的组件时，沿用同一结构：Agent 放 `agents/`，Skill 放 `skills/<名称>/SKILL.md`，并在清单中标明适用范围。

## 组件清单

### Agents

| 名称 | 适用范围 | 说明 | 适用场景 |
|---|---|---|---|
| `gentl-reviewer` | GenTL 项目 | 资深 C++ / GenTL Producer 代码审查专家，**只读审查、不修改代码** | 最新提交审查、全库审计、GenTL 1.6 合规检查、Buffer 生命周期、并发安全、HALCON 兼容性 |

审查覆盖范围：

- C++ 正确性与内存安全（空指针、悬垂指针、越界、未初始化、类型转换、未定义行为）
- GenTL 1.6 API 语义，System / Interface / Device / DataStream / Buffer / Event 模块
- GigE Vision（GEV）、USB3 Vision（U3V）、RDMA / RoCE
- 缓冲区管理与采集流水线、多线程同步、对象所有权与资源生命周期
- Windows / Linux 双平台
- 第三方 GenTL Consumer 兼容性，尤其是 HALCON 与 Harvester

### Skills

| 名称 | 适用范围 | 说明 | 触发方式 |
|---|---|---|---|
| `gentl-review-commit` | GenTL 项目 | 严格审查最近一次 Git commit，聚焦**该提交引入的缺陷**：C++ 正确性、内存安全、并发、Buffer 生命周期、GenTL 合规、协议行为、Consumer 兼容性 | "审查最新提交"、"审查最近的改动"、指定 commit hash |
| `gentl-review-full` | GenTL 项目 | 全仓库系统性审查：架构、模块依赖、GenTL 1.6 合规、Buffer 状态机、资源生命周期、并发、GEV / U3V / RDMA 实现、性能、HALCON 兼容性。**非 Git diff 审查** | 全库审计、发版审查、架构风险评估 |
| `git-commit-message` | **通用（不限项目）** | 分析 Git 改动并生成简洁准确的 commit message，按用户本地语言输出。不修改源码、不执行 commit | "生成 / 优化 commit message" |

`git-commit-message` 不依赖任何 GenTL 或 C++ 特定知识，适用于任意语言、任意项目；新增项目后可直接复用，无需改动。

## 安装

文件采用 Claude Code 的 Agent / Skill 格式（frontmatter 中的 `name`、`description`、`tools` 字段）：

- **Agents**：将 `agents/*.agent.md` 复制到项目级 `.claude/agents/`，或用户级 `~/.claude/agents/`。
- **Skills**：将 `skills/<名称>/` 整个目录复制到项目级 `.claude/skills/`，或用户级 `~/.claude/skills/`。

放置后重启会话即可被自动识别。Skill 会依据 description 由模型自动触发，也可显式指定调用。

**通用 vs 专用的放置建议**：

- 通用组件（如 `git-commit-message`）→ 放**用户级** `~/.claude/`，所有项目都能用，一次安装到处生效。
- 项目专用组件（如三个 GenTL 组件）→ 放对应项目的 `.claude/`，或按需复制到目标项目，避免在其他项目里误触发。

## 使用约定

**GenTL 审查组件**（`gentl-reviewer`、`gentl-review-commit`、`gentl-review-full`）：

- 审查报告一律**中文输出**（除非显式要求其他语言）。
- 均为**只读审查**，不改动代码。
- 每条问题须给出**文件路径与行号**，并区分「已确认缺陷 / 潜在风险 / 设计建议」，说明触发条件与实际影响。
- 不臆造标准要求、实现细节或测试结果；未经核实不得声称已完成全量审查。

**通用组件**（`git-commit-message`）：

- commit message 按用户本地语言输出。
- 只分析改动、生成信息，不修改源码、不执行 commit 操作。

## 典型工作流

以 GenTL 项目为例：

1. **提交前** — `git-commit-message` 根据改动生成 commit message（通用组件，其他项目同样适用）。
2. **提交后** — `gentl-review-commit` 审查本次提交引入的问题。
3. **发版前** — `gentl-review-full` 做一次全库审计与架构风险评估。
