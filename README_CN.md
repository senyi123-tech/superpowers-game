<div align="center">

# 🎮 游戏开发 Skills 工作流

### 面向游戏开发的 Claude Code Skills 体系

[![Claude Code](https://img.shields.io/badge/Claude-Code-7C3AED?style=flat-square&logo=anthropic)](https://claude.ai/code)
[![Vanilla JS](https://img.shields.io/badge/Vanilla-JS-F7DF1E?style=flat-square&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vite](https://img.shields.io/badge/Vite-6.4-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js)](https://expressjs.com/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=flat-square)](LICENSE)

**结构化的 AI 游戏开发工作流 — 从创意到验证通过的代码。**

[English](README.md) | **简体中文**

</div>

---

## 简介

这是一套为游戏开发设计的 [Claude Code](https://claude.ai/code) Skills 体系。参照 [superpowers](https://github.com/nichochar/superpowers) skills 系统构建，提供从游戏设计到代码验证的完整开发流水线。

工作流针对**明末·力挽狂澜**项目（Vanilla JS + Vite + Express + Leaflet + sql.js）定制，但同样适用于任何浏览器端游戏开发。

每个 Skill 都有一条**铁律（Iron Law）** — 不可违反的核心规则。

## 工作流总览

```
用户想法/需求
    │
    ▼
┌──────────────────────┐
│  using-game-workflow  │  ← 元路由：自动选择正确的 Skill
└──────────┬───────────┘
           │
     ┌─────┼─────┬──────────┐
     ▼     ▼     ▼          ▼
    设计   架构   实现       验证
   Skill  Skill  Skill     Skill
     │     │      │          │
     ▼     ▼      ▼          ▼
    GDD   蓝图   代码+测试   通过/
    文档   文档   +知识库    打回修改
```

## 5 个核心 Skills

| # | Skill | 对应角色 | 铁律 (Iron Law) | 输入 → 输出 |
|---|-------|---------|----------------|-------------|
| 0 | [`mingdev`](using-game-workflow/SKILL.md) | 元技能 | GAME SKILL 必须被调用 | 任务 → 路由到正确 Skill |
| 1 | [`mingdev:game-brainstorming`](game-brainstorming/SKILL.md) | 策划 | 机制重于点子 | 想法 → `docs/game-specs/` GDD 文档 |
| 2 | [`mingdev:game-architecture`](game-architecture/SKILL.md) | 架构师 | 机器间强契约 | GDD → `docs/game-blueprints/` 技术蓝图 |
| 3 | [`mingdev:game-implementation`](game-implementation/SKILL.md) | 主程 | 先读后写 | 蓝图 → 代码 + 测试 + 知识库 |
| 4 | [`mingdev:game-verification`](game-verification/SKILL.md) | QA | 无验证证据不得声称完成 | 代码 → 验证通过 / 打回修改 |

## 目录结构

```
游戏开发skills/
├── README.md                              ← 英文介绍
├── README_CN.md                           ← 你在这里
├── 参考命令.md                              ← 角色定义（策划/架构师/主程）
│
├── using-game-workflow/
│   └── SKILL.md                           ← 元路由 Skill
│
├── game-brainstorming/
│   ├── SKILL.md                           ← 设计 Skill（苏格拉底式问答 → GDD）
│   └── references/
│       └── gdd-template.md               ← GDD 文档模板
│
├── game-architecture/
│   ├── SKILL.md                           ← 架构 Skill（GDD → 技术蓝图）
│   └── references/
│       └── architecture-patterns.md       ← 项目架构模式参考
│
├── game-implementation/
│   ├── SKILL.md                           ← 实现 Skill（蓝图 → 代码）
│   └── references/
│       └── coding-standards.md            ← 项目编码规范
│
└── game-verification/
    └── SKILL.md                           ← 验证门控（测试 + 平衡 + 安全）
```

## 快速开始

### 前置条件

- [Claude Code](https://claude.ai/code) CLI、桌面应用或 VS Code 扩展
- 项目根目录下有 `游戏开发skills/` 文件夹

### 两种调用方式

**1. 显式 `/` 命令：**
```
/mingdev:game-brainstorming
> 我想新增一个「弹劾系统」，让大臣可以互相弹劾
```

**2. 自动路由（描述需求即可）：**
```
> 我想加一个新的大臣弹劾系统
Claude 自动检测游戏开发任务 → 加载 mingdev:game-brainstorming
```

两种方式均可。`/` 命令更直接；自动路由更自然。

## 标准工作流

### Step 1: 设计阶段 (`game-brainstorming`)

Claude 以苏格拉底式提问逐步理清需求：
- 这个系统的玩家体验目标是什么？
- 玩家具体做什么操作？
- 与现有系统如何交互？
- MVP 范围是什么？

**产出：** `docs/game-specs/YYYY-MM-DD-功能名-gdd.md`

**你必须审阅 GDD 后确认，才能进入下一步。**

### Step 2: 架构阶段 (`game-architecture`)

Claude 读取 GDD，生成技术蓝图：
- 模块划分 + 文件清单
- 接口契约（函数签名、数据结构）
- 数据流序列图（Mermaid）
- 与现有系统的集成点

**产出：** `docs/game-blueprints/YYYY-MM-DD-功能名-blueprint.md`

**你必须审阅蓝图后确认，才能进入下一步。**

### Step 3: 实现阶段 (`game-implementation`)

Claude 按蓝图实现代码。**选择执行模式：**

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **Subagent-Driven**（推荐） | 每任务独立子 Agent，双阶段审查 | 多文件、模块独立的功能 |
| **Inline** | 当前会话顺序执行，审查检查点 | 紧密耦合的改动、小功能 |

**每个任务的双阶段审查：**
1. Spec Compliance — 代码是否匹配蓝图？
2. Code Quality — 输入校验、LLM 安全、测试覆盖、代码风格

两阶段都通过才进入下一任务。

**产出：** 代码文件 + 测试文件 + `docs/game-memory.md` 更新

### Step 4: 验证阶段 (`game-verification`)

合并前的最终门控：
- 运行全部测试（vitest + jest）
- 代码质量审查（正确性、防御性编码、性能、风格）
- 游戏专项检查（数值平衡、漏洞检测、LLM 安全）
- 安全审查（API key、XSS、存档校验）

**产出：** 分级问题报告（P0-P3），P0/P1 必须修复才能合并。

### Step 5: 完成

```
验证完成。全部测试通过，无关键问题。可以合并。
```

## 场景速查

| 场景 | 使用的 Skill |
|------|-------------|
| "我想新增一个游戏系统" | `mingdev:game-brainstorming` |
| "设计 X 的架构" | `mingdev:game-architecture` |
| "实现这个功能" | `mingdev:game-implementation` |
| "修复这个 Bug" | `mingdev:game-implementation`（Debug 模式） |
| "审查/平衡/测试这段代码" | `mingdev:game-verification` |
| "可以合并了吗？" | `mingdev:game-verification` |
| "游戏平衡感不对" | `mingdev:game-verification`（Balance Check） |
| "X 的代码该怎么组织？" | `mingdev:game-architecture`（探索模式） |

## 执行模式详解

实现阶段支持两种执行模式，对应 superpowers 的 `subagent-driven-development` 和 `executing-plans`：

| 模式 | superpowers 对应 | 说明 |
|------|-----------------|------|
| **Subagent-Driven** | `subagent-driven-development` | 每任务独立子 Agent，隔离上下文，双阶段审查 |
| **Inline** | `executing-plans` | 当前会话顺序执行，审查检查点 |

### Per-Task 审查（Subagent-Driven 模式）

每个任务完成后自动触发双阶段审查，通过后才进入下一任务：

```
任务 N：实现者 → Spec 审查 → Quality 审查 → ✅ 完成
                                                │
任务 N+1：实现者 → Spec 审查 → Quality 审查 → ✅ 完成
```

### 最终验证门控

所有任务完成后，`game-verification` 运行跨模块检查：

| 审查层 | 位置 | 捕获的问题 |
|--------|------|-----------|
| Per-task spec 审查 | `game-implementation` | 接口不对、需求遗漏 |
| Per-task quality 审查 | `game-implementation` | 校验缺失、风格问题、测试不足 |
| **最终验证** | **`game-verification`** | **跨模块 Bug、数值失衡、漏洞、安全** |

## 技术栈

| 层级 | 技术 | 用途 |
|------|------|------|
| 前端 | Vanilla JavaScript ES6+ | 模块化架构，无框架 |
| 后端 | Node.js + Express | LLM API 代理服务器 |
| AI 引擎 | 小米 MiMo v2.5-pro | 动态叙事生成 |
| 构建工具 | Vite 6.4.2 | 开发服务器、HMR、构建 |
| 测试 | Vitest 3.0 / Jest 30.3 / Playwright 1.60 | 单元 + 集成 + E2E |
| 地图 | Leaflet.js 1.9.4 + TopoJSON 3.1.0 | 交互式矢量地图 |
| 数据库 | sql.js (SQLite) + localStorage | 存档持久化 |
| 数据 | 静态 JSON 文件 | 人物、政策、省份、剧情 |

## 与 superpowers 的关系

本工作流**完全独立**于 superpowers skills 体系。两套系统可以共存：

- **游戏开发任务** → 使用 `游戏开发skills/` 下的 Skills
- **通用开发任务**（git worktree、TDD 纪律、代码审查流程等）→ 使用 superpowers Skills

## 许可证

游戏开发 Skills 工作流属于明末·力挽狂澜项目。

二次开发内容：**保留所有权利**（Copyright 2026, kenson）。
未经授权禁止商业使用、修改和再分发。
