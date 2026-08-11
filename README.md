<p align="center">
  <img src="https://img.shields.io/badge/potatoRequirementSkill-v1.0-brightgreen?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/clarify--before--code-blue?style=for-the-badge" alt="Clarify before code">
  <img src="https://img.shields.io/badge/Codex-WorkBuddy-orange?style=for-the-badge" alt="Codex+WorkBuddy">
  <img src="https://img.shields.io/badge/中文-README-8A2BE2?style=for-the-badge" alt="中文">
</p>

<h1 align="center">🥔 potatoRequirementSkill</h1>
<h3 align="center">需求拆解与澄清专家 · 先把想法问清楚，再动手做</h3>

<p align="center">
  <strong>把"我想做个XX"这类模糊想法，通过结构化追问变成一份清晰、可执行的需求清单和任务拆解，</strong><br>
  用对话的方式把产品想清楚，让后续开发不再返工。
</p>

---

## 💡 为什么需要 potatoRequirementSkill？

一句话想法直接让 AI 写代码，是小白用户做产品时最大的坑：**做出来常常不是想要的，返工成本最高**。

**potatoRequirementSkill 强制"先澄清、再拆解、后开发"的流程：**

- **一句话想法没法直接做**："我想做个记账工具"——给谁记、记什么账、手机上还是电脑上、要不要共享？不问清楚，拆出来的任务清单大概率是错的
- **不知道第一步做什么**：想法一堆，分不清值不值得做、先做什么、MVP 是什么
- **零散想法没有优先级**：功能清单没有主次，做完这个做那个，永远看不到"能用了"的那天
- **拆解要么太粗要么太细**：要么"做出整个产品"一个任务，要么列 20 个开发任务吓退小白

---

## 🎯 解决什么问题 / 使用场景

**适合谁**：想用 AI 做产品但需求还模糊的个人开发者，以及需要把想法整理成可执行计划的初学者。

| 场景 | 怎么用 potatoRequirementSkill |
|------|-----------------------------|
| **新项目起步**（"我想做个XX""帮我做一个XX"） | 先澄清后拆解：6 项关键信息（给谁用/解决什么问题/核心功能/平台/参考对象/时间预算）一次只问 1-2 个、口语化追问 → 输出"人话清单 + 结构化 YAML"双层结果 |
| **想法验证**（"这个想法怎么做"） | 先做价值判断：值不值得做、第一步做什么 → 再拆 MVP，第一批只做"没有它用户就不想用"的功能 |
| **已有产品加功能 / 改版** | 先回读用户原话（逐字引用，不转述）、grep 定位现状，再拆解，避免"我以为有"导致改错 |
| **零散想法太多** | 整理成有优先级的功能清单，标注依赖关系和可并行任务，缩短项目关键路径 |
| **多端项目** | 按场景识别项目类型（微信小程序/网页/App/桌面/自动化工具/内容产品），给出对应的落地约束提示（微信生态、备案、商店上架等） |

**不适用**：直接写代码（→ potatoWebSkill 等开发专家）；详细 PRD 撰写（→ potatoPRDSkill）；技术选型与架构设计（→ potatoArchitectureSkill）。

---

## 🚀 快速开始

### 安装

复制整个目录到：

```bash
# Codex
cp -r potatoRequirementSkill ~/.codex/skills/

# WorkBuddy
cp -r potatoRequirementSkill ~/.workbuddy/skills/
```

### 使用

对 AI 说：

```text
用 $potatoRequirementSkill 帮我拆解这个需求：我想做个宠物咖啡店的小程序
```

### 验证

```text
使用 potatoRequirementSkill 简单介绍你能帮我做什么。
```

---

## 🔒 隐私与安全

- **只基于对话内容工作**：默认不读取本地文件，除非用户主动提供
- **示例原创**：输出示例使用原创的通用领域和虚构命名，不复制任何现成产品的宣传文案、帮助文档或第三方文章的整段内容
- **竞品信息只提炼设计意图**：用户提供现有产品描述或竞品信息时，用新的表达呈现，不照搬原文
- **方法论公开可查**：基于业界通用的需求分析方法论（用户故事、MVP、WBS 工作分解结构、用户旅程等公共知识）独立编写；License：MIT

---

## 📚 更多

**Potato 系列全家桶（21 个）**：

| 层 | Skill |
|----|-------|
| 公共层 | potatoMemorySkill（记忆协议）、potatoPRDSkill（PRD 专家）、potatoAssistantSkill（陪跑助手）、potatoOrchestratorSkill（总调度） |
| 网页线 | potatoArchitectureSkill（架构设计）、potatoRequirementSkill（需求澄清）、potatoDesignSkill（UX/UI）、potatoWebSkill（网页开发）、potatoQASkill（测试验收）、potatoDatabaseSkill（数据建模）、potatoAuthSkill（登录认证）、potatoSecuritySkill（安全审计）、potatoPerformanceSkill（性能优化）、potatoPublishSkill（打包发布）、potatoOpsSkill（部署监控） |
| 小程序 | potatoMiniProgramSkill（开发）、potatoMiniProgramPublishSkill（上架教学） |
| App | potatoAppSkill（开发）、potatoAppPublishSkill（上架教学） |
| 桌面 | potatoDesktopSkill（开发）、potatoDesktopPublishSkill（发布教学） |

**License**: [MIT](LICENSE)

---

## English

**potatoRequirementSkill — Requirement Clarification & Decomposition Expert (Chinese)**

A Chinese-language skill for Codex and WorkBuddy that turns vague ideas ("I want to build an X") into a clear, executable requirement checklist and task breakdown, so beginners can think a product through in conversation before any code is written.

- **Clarify before coding**: asks up to 6 key questions (target user, core problem, minimum features, platform, reference products, time/budget), one or two at a time, in plain language
- **Two-layer output**: a plain-language step list for the user + a structured YAML decomposition (sub-tasks with `id`, `type`, `depends_on`, `parallelizable_with`, `output`, `suggested_expert`, `estimated_effort`) for downstream experts
- **MVP-first**: breaks work into phases, prioritizes the minimum usable feature set, and marks unclear items as `pending` instead of pretending they are concrete
- **Dependency & parallelism analysis**: finds independent tracks (e.g. prepare domain/accounts while UI design runs) to shorten the critical path
- **Covers**: web, WeChat mini-programs, iOS/Android apps, desktop software, automation tools, content products — with China-specific constraints (WeChat ecosystem, payment channels, ICP filing, app stores)
- **Explicit anti-patterns**: skipping clarification, over-specifying early, fully serial plans, doing everything in the first batch, and scaring beginners with tech jargon

**Install**: `cp -r potatoRequirementSkill ~/.codex/skills/` and `~/.workbuddy/skills/`

**Usage**: "用 potatoRequirementSkill 帮我拆解这个需求：…"

**Privacy**: works only on the conversation you provide; does not read local files unless you share them; all examples are original/fictional; methodology is public knowledge (user stories, MVP, WBS, user journeys).

Part of the **Potato series** (21 Chinese dev skills). License: MIT
