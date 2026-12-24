# Research Kit (`research-kit`)

> **面向日常科研与工程的精简、省 Token Agent Skills 套件：单一总入口路由 + 防淹没学习模式 + 科研工作流闸门。**
>
> *A curated, token-conscious Agent Skills bundle for researchers and engineers—combining high-ROI skills from [`mattpocock/skills`](https://github.com/mattpocock/skills) and [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) with a single-entry router (`research-mode`), an anti-overwhelm study skill (`learn-mode`), and a lightweight Research Workflow Gate (`rules/AGENTS.md`).*

---

## 设计理念（Why Research Kit?）

直接全量安装大型 Skill 仓库（接近 100 个 skills）会带来三个实际问题：**命令记不住、重复冲突、以及高昂的 Token 消耗**（尤其是多模型评审团和并行 swarm 类重型工作流）。

`research-kit` 做了四件事：
1. **精简去重 + 省 Token 裁剪**：只保留对个人科研 ROI 最高的 16 个上游 skills，剔除高耗能的多并行重武器（如 `arena`、`swarm`、`interrogate`、`autopilot-full`），并**原样保留上游 `disable-model-invocation` 配置**避免误触浪费上下文。
2. **单一总入口降维（`research-mode`）**：不用背十几个斜杠命令，只需说一句「按科研模式走」，由路由器按「需求设计 → 实验验证 → 复盘固化」三阶段按需读取并调用对应 skill。
3. **内置防淹没学习模式（`learn-mode`）**：学习新概念/读论文时自动触发——首轮一次给齐完整定义与数学公式建骨架，追问期用「问题停车场 + 单题 ≤150 字短答 + 侧栏笔记分离」保护工作记忆。（独立版见 [nathanshang/learn-mode](https://github.com/nathanshang/learn-mode)）
4. **轻量常驻闸门（`rules/AGENTS.md`）**：仅约 400 字的 4 条规则，把「靠人脑记技能」反转为「由 AI 在关键节点主动把关」。

```mermaid
flowchart LR
    G["常驻闸门 rules/AGENTS.md<br/>动工先对齐 · 证据先行 · 指标自审 · 复盘提醒"] --> R["单一总入口 research-mode"]
    R --> P1["① 设计与学习<br/>learn-mode · in-your-own-words<br/>grill-me · reframe · sharpen · research"]
    R --> P2["② 实施与验证<br/>create-verification-skill · hillclimb<br/>benchmark-checklist · handoff · bro"]
    R --> P3["③ 复盘与固化<br/>retro · correct · no-prose"]
    P3 -.->|"把踩坑沉淀为可执行检查"| G
```

---

## 内置 18 个 Skills 总览

| 阶段 | Skill | 来源 | 触发方式 | 核心用途 |
| :--- | :--- | :--- | :--- | :--- |
| **总入口** | [`research-mode`](./skills/research-mode/SKILL.md) | 原创（含 `hillclimb` playbook） | **自动可触发** | 单一路由入口，按阶段自动调度下列 skills |
| **① 设计与学习** | [`learn-mode`](./skills/learn-mode/SKILL.md) | 原创 | **自动可触发** | 首轮完整概念与数学公式 + 追问期问题停车场与单题短答 |
| | [`in-your-own-words`](./skills/in-your-own-words/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 先让 AI 复述你的目标与问题，防理解跑偏 |
| | [`grill-me`](./skills/grill-me/SKILL.md) / [`grilling`](./skills/grilling/SKILL.md) | mattpocock | `grilling` 自动 / `grill-me` 手动 | 设计树逐轮选择题追问，收敛模糊方案 |
| | [`grill-with-docs`](./skills/grill-with-docs/SKILL.md) + [`domain-modeling`](./skills/domain-modeling/SKILL.md) | mattpocock | `domain-modeling` 自动 / 另者手动 | 带术语表（GLOSSARY）与 ADR 沉淀的架构追问 |
| | [`reframe`](./skills/reframe/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 提炼 8–12 个领域专家术语重述模糊问题 |
| | [`sharpen`](./skills/sharpen/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 站在专家视角把粗浅提示词打磨深 |
| | [`research`](./skills/research/SKILL.md) | mattpocock | **自动可触发** | 独立上下文溯源一手源码/文档并写带引用的 Markdown |
| **② 实施与验证** | [`create-verification-skill`](./skills/create-verification-skill/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 为科研项目打造 0-Token 本地自动化验证闭环 |
| | [`benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 7 连问核查实验指标、消融结果与加速比，防假阳性 |
| | [`show-me-your-work`](./skills/show-me-your-work/SKILL.md) | pstack | 手动 / 配合 `hillclimb` | 维护 `decision.tsv` 单变量实验决策日志 |
| | [`handoff`](./skills/handoff/SKILL.md) | mattpocock | 手动 / 经由 `research-mode` | 压缩长对话为交接文档，开新对话省 60%+ Token |
| | [`bro`](./skills/bro/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 用大白话简明同步复杂代码改动进度 |
| **③ 复盘与固化** | [`retro`](./skills/retro/SKILL.md) | mattpocock | 手动 / 经由 `research-mode` | 复盘会话踩坑，改进工作环境而非只改单次代码 |
| | [`correct`](./skills/correct/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 按倒金字塔（架构 > 类型 > 检查 > 测试 > 文档）根治重复错误 |
| | [`no-prose`](./skills/no-prose/SKILL.md) | pstack | 手动 / 经由 `research-mode` | 删除面向 Agent 的废话文字规则，降低每轮固定 Token 税 |

---

## 跨 Agent 快速导入指南（Import to Other Agents）

本仓库同时兼容主流 Agent 生态，可按你使用的工具一键导入：

### 1. Cursor / Claude Code / Codex / Windsurf / OpenCode（推荐 `skills.sh` 一键导入）

```bash
# 交互式选择目标 Agent 并导入全部或部分 skills
npx skills@latest add nathanshang/research-kit

# 或直接指定 Agent（例如 cursor / claude-code / codex / windsurf）
npx skills@latest add nathanshang/research-kit -a cursor
```

> **导入全局科研工作流闸门规则**：将 [`rules/AGENTS.md`](./rules/AGENTS.md) 的内容复制到目标 Agent 的规则文件即可：
> * **Codex / 通用仓库**：项目根目录 `AGENTS.md`
> * **Claude Code**：`~/.claude/CLAUDE.md` 或项目根目录 `CLAUDE.md`
> * **Cursor**：`.cursor/rules/research-gate.mdc`（设为 Always Apply）

### 2. Antigravity（原生完整插件，一键开箱即用）

直接将本仓库克隆或复制到全局插件目录即可同时加载全部 18 个 skills + `rules/AGENTS.md`：

```bash
# macOS / Linux
git clone https://github.com/nathanshang/research-kit.git ~/.gemini/config/plugins/research-kit

# Windows (PowerShell)
git clone https://github.com/nathanshang/research-kit.git "$env:USERPROFILE\.gemini\config\plugins\research-kit"
```

### 3. Gemini CLI

```bash
gemini skills install https://github.com/nathanshang/research-kit.git --path skills
```

并将 [`rules/AGENTS.md`](./rules/AGENTS.md) 内容添加到 `~/.gemini/GEMINI.md` 或项目 `GEMINI.md`。

---

## 日常省 Token 使用建议

* **高频净省 Token 组合**：日常最推荐反复用 `handoff`（10–15 轮必砍断重开）、`in-your-own-words` + 1–2 轮 `grill-me`（防返工）、`create-verification-skill`（用免费本地脚本验代码）、`benchmark-checklist`（防对着假指标白调参）、`learn-mode`、`no-prose`。
* **按需降配使用**：`reframe` 可指定“只需核心术语与重写，免逐条抓外链”；`hillclimb` 建议借用其「冻结评测 + 单变量 + `decision.tsv`」纪律并由人工把关每一步假设，而非放任高价模型无人值守空转。

---

## 仓库结构（Repository Layout）

```text
research-kit/
├── plugin.json                         # Antigravity 原生插件清单
├── rules/
│   └── AGENTS.md                       # 全局科研工作流闸门（~400 字轻量常驻规则）
├── skills/
│   ├── research-mode/                  # 单一总入口路由器（含 references/hillclimb.md）
│   ├── learn-mode/                     # 防淹没学习模式（骨架先行 + 问题停车场）
│   └── ... (16 curated upstream skills)
├── LICENSE                             # MIT License
├── THIRD_PARTY_NOTICES.md              # 上游作者完整 MIT 版权与出处声明
└── README.md
```

---

## 致谢与协议（Credits & License）

* 原创部分（`research-mode`、`learn-mode`、`rules/AGENTS.md`、`plugin.json`、`README.md`）采用 [MIT License](./LICENSE) © 2026 [nathanshang](https://github.com/nathanshang)。
* 内置精选上游 skills 分别源自 [Matt Pocock (`mattpocock/skills`)](https://github.com/mattpocock/skills) 与 [Lauren Tan / `@poteto` (`cursor/plugins/pstack`)](https://github.com/cursor/plugins/tree/main/pstack)，均遵循 MIT 协议，完整版权声明见 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)。
