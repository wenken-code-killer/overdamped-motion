# Overdamped Motion

> **English** · [中文](#中文)

<p align="center">
  <img src="assets/hero.svg" alt="Overdamped motion: alive without bouncing" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Agent-Skill-000000" alt="Agent Skill"></a>
  <a href="references/physics.md"><img src="https://img.shields.io/badge/physics-%CE%B6%20%E2%89%A5%201-teal" alt="Zero Overshoot"></a>
  <a href="references/alignment.md"><img src="https://img.shields.io/badge/alignment--preserving-A5-purple" alt="Alignment Safe"></a>
</p>

<h3 align="center">Movement that feels alive without bouncing, and lands exactly on the grid.</h3>

<p align="center">
  An Agent Skill for UI motion with <strong>overdamped physics (ζ ≥ 1)</strong>,
  <strong>one-take choreography</strong> and <strong>alignment-preserving landings</strong>.<br>
  Framework-agnostic, zero hard dependencies.
</p>

> [!NOTE]
> This README is written for **humans**. Agents read [SKILL.md](SKILL.md) as the single
> authoritative instruction file.

<details>
<summary><strong>Contents</strong></summary>

- [At a glance](#at-a-glance)
- [The three ideas](#the-three-ideas)
- [Parameter cheat sheet](#parameter-cheat-sheet)
- [Before / After](#before--after)
- [Install](#install)
- [Example prompt](#example-prompt)
- [Relationship to `frontend-engineering`](#relationship-to-frontend-engineering)
- [Layout](#layout)

</details>

---

## At a glance

| Question | Answer |
|---|---|
| What is it? | A motion discipline for AI coding agents: no bounce, no staggered fade-up, no off-grid landing |
| Why "overdamped"? | `ζ ≥ 1` approaches the target monotonically — calm, fast, and physically stable |
| What makes it different? | Ties motion directly to **visual alignment** (A5) and **zero geometry shift** (A2) |
| Framework knowledge? | None. CSS / Web Animations concepts and physical parameters only |
| Dependencies? | Zero. Works alone or alongside `frontend-engineering` |

---

## The three ideas

```
M1  Overdamped, never bouncy     → ζ ≥ 1, no overshoot, no back-out curve
M2  One-take choreography        → one time origin, no per-card fade-up wave
M3  Alignment-preserving landing → settled frame == static target frame
```

Plus two guards: **M4** only `transform` / `opacity` animate (no neighbour geometry shift),
and **M5** transitions are cancellable and honour `prefers-reduced-motion`.

---

## Parameter cheat sheet

| Usage | Duration | Curve / model |
|---|---|---|
| Hover / colour feedback | 180–300ms (hover ≥ 200ms) | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Small displacement ≤ 16px | 180–240ms | Overdamped ease-out |
| Panel / drawer / one-take | 260–500ms | `cubic-bezier(0.16, 1, 0.3, 1)` or spring `ζ ≈ 1.0–1.3` |
| Press feedback | 90–140ms | `scale(0.97)`, monotonic return |
| Loading | Indefinite skeleton | Skeleton screens, reserved space |

**Safe spring presets** (`m = 1`): `k=170, c=26` (`ζ≈1.00`), `k=120, c=24` (`ζ≈1.10`),
`k=200, c=30` (`ζ≈1.06`).
**Rejected**: `k=180, c=12` (`ζ≈0.45`, bounces), `cubic-bezier(0.34, 1.56, 0.64, 1)` (back-out).

---

## Before / After

| Situation | Without this skill | With this skill |
|---|---|---|
| Drawer entrance | Slides past the edge by 8px, bounces back | `ζ≈1.10`, 320ms, stops exactly on the right axis |
| List entrance | 12 cards fade up one by one over 600ms | One time origin, one composition, 260–420ms |
| Submit button | Spinner replaces label, form jumps 4px, hover bounces | Space reserved, zero geometry shift, 180–240ms settle |
| Tab switch | Indicator overshoots and lands off-centre | Indicator travels along the shared axis, zero overshoot |

---

## Install

```bash
gh skill install wenken-code-killer/overdamped-motion .claude/skills/overdamped-motion
```

| Agent | Target directory |
|---|---|
| Claude Code | `~/.claude/skills/overdamped-motion` |
| Cursor | `~/.cursor/skills/overdamped-motion` |
| Codex / OpenCode / generic | `~/.agents/skills/overdamped-motion` |
| Windsurf | `~/.codeium/windsurf/skills/overdamped-motion` |
| GitHub Copilot | `~/.copilot/skills/overdamped-motion` |

```bash
git clone https://github.com/wenken-code-killer/overdamped-motion.git \
  ~/.claude/skills/overdamped-motion
```

Verify the path ends with `.../skills/overdamped-motion/SKILL.md`, without a nested duplicate
directory.

---

## Example prompt

```text
Use overdamped-motion. Audit this drawer and list entrance for overshoot, staggered
fade-up, neighbour geometry shift and off-grid landing. Report M1–M5 findings before
editing, then replace the curves with the closed parameter table.
```

---

## Relationship to `frontend-engineering`

[frontend-engineering](https://github.com/wenken-code-killer/frontend-engineering) provides the
broader engineering discipline, visual alignment spec (A1–A5) and a compact motion baseline
(`design/motion.md`). This repository is the **optional deep motion layer**. Zero hard
dependency, no invocation cycle, no duplicated instruction body — either skill works alone.

---

## Layout

```
overdamped-motion/
├── SKILL.md                     Authoritative agent instructions (M1–M5, Quality Bar compliant)
├── README.md                    This file (bilingual)
├── references/
│   ├── physics.md               ζ, spring presets, bezier safety, distance-to-duration
│   ├── alignment.md             Alignment-preserving motion, geometry stability
│   └── choreography.md          One-take recipes by component pattern
├── examples/
│   └── before-after.md          Anti-pattern / fix pairs
├── CONTRIBUTING.md
├── DISCLAIMER.md
└── LICENSE                      MIT © 2026 wenken-code-killer
```

---

## License

[MIT](LICENSE) © 2026 wenken-code-killer. Please read [DISCLAIMER.md](DISCLAIMER.md) before use.

---
---

# 中文

> [English](#overdamped-motion) · **中文**

<p align="center">
  <img src="assets/hero.svg" alt="过阻尼动效：有生命感但不弹跳" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Agent-Skill-000000" alt="Agent Skill"></a>
  <a href="references/physics.md"><img src="https://img.shields.io/badge/physics-%CE%B6%20%E2%89%A5%201-teal" alt="Zero Overshoot"></a>
  <a href="references/alignment.md"><img src="https://img.shields.io/badge/alignment--preserving-A5-purple" alt="Alignment Safe"></a>
</p>

<h3 align="center">动效要有生命感，但不弹跳；落点必须精确回到网格。</h3>

<p align="center">
  给 AI 编码 Agent 的 UI 动效纪律：<strong>过阻尼物理（ζ ≥ 1）+ 一镜到底编排 + 落点保对齐</strong>。<br>
  框架无关，零强制依赖。
</p>

> [!NOTE]
> 这份 README 给**人**看。Agent 执行时读 [SKILL.md](SKILL.md)。

<details>
<summary><strong>目录</strong></summary>

- [30 秒速览](#30-秒速览)
- [三条核心原则](#三条核心原则)
- [参数速查](#参数速查)
- [前后对照](#前后对照)
- [安装](#安装)
- [示例提示词](#示例提示词)
- [与 frontend-engineering 的关系](#与-frontend-engineering-的关系)

</details>

---

## 30 秒速览

| 问题 | 答案 |
|---|---|
| 它是什么？ | 一份动效 Agent Skill：不弹跳、不逐卡淡入、不停在网格之外 |
| 为什么叫「过阻尼」？ | `ζ ≥ 1` 单调逼近目标，稳、快、不越过终点 |
| 凭什么不一样？ | 把动效直接绑定到**视觉对齐 A5** 与**状态零几何跳变 A2** |
| 有框架知识吗？ | 没有。只讲 CSS / Web Animations 概念与物理参数 |
| 有依赖吗？ | 零依赖，可单独用，也可与 `frontend-engineering` 搭配 |

---

## 三条核心原则

```
M1 过阻尼，绝不弹跳     → ζ ≥ 1，无过冲、无 back-out 曲线
M2 一镜到底编排        → 单一时间原点，禁止逐卡 fade-up
M3 落点保对齐          → 稳定帧 == 静态目标帧
```

另有两条护栏：**M4** 只动 `transform` / `opacity`（邻居几何不变），
**M5** 过渡可取消并尊重 `prefers-reduced-motion`。

---

## 参数速查

| 用途 | 时长 | 曲线 / 模型 |
|---|---|---|
| hover / 颜色反馈 | 180–300ms（hover ≥ 200ms） | `cubic-bezier(0.22, 1, 0.36, 1)` |
| 小幅位移 ≤ 16px | 180–240ms | 过阻尼 ease-out |
| 面板 / 抽屉 / 一镜到底 | 260–500ms | `cubic-bezier(0.16, 1, 0.3, 1)` 或 `ζ ≈ 1.0–1.3` |
| 按压反馈 | 90–140ms | `scale(0.97)`，单调回位 |
| 加载 | 持续骨架屏 | 预先占位，零布局跳动 |

**可用弹簧档**（`m = 1`）：`k=170, c=26`（`ζ≈1.00`）、`k=120, c=24`（`ζ≈1.10`）、
`k=200, c=30`（`ζ≈1.06`）。
**禁用**：`k=180, c=12`（`ζ≈0.45`，明显回弹）、`cubic-bezier(0.34, 1.56, 0.64, 1)`（回弹曲线）。

---

## 前后对照

| 场景 | 没有本 Skill | 有本 Skill |
|---|---|---|
| 抽屉进入 | 滑过右边界 8px 再弹回 | `ζ≈1.10`，320ms，精确停在右对齐轴 |
| 列表进入 | 12 张卡片逐个上浮淡入，共 600ms | 单一时间原点，一个整体动作，260–420ms |
| 提交按钮 | spinner 顶掉文字、表单跳 4px、hover 回弹 | 预先占位、零几何跳变、180–240ms 落位 |
| Tab 切换 | 指示条过冲后停在偏右 | 沿共享轴线移动，零过冲 |

---

## 安装

```bash
gh skill install wenken-code-killer/overdamped-motion .claude/skills/overdamped-motion
```

| Agent | 目标目录 |
|---|---|
| Claude Code | `~/.claude/skills/overdamped-motion` |
| Cursor | `~/.cursor/skills/overdamped-motion` |
| Codex / OpenCode / 通用 | `~/.agents/skills/overdamped-motion` |
| Windsurf | `~/.codeium/windsurf/skills/overdamped-motion` |
| GitHub Copilot | `~/.copilot/skills/overdamped-motion` |

```bash
git clone https://github.com/wenken-code-killer/overdamped-motion.git \
  ~/.claude/skills/overdamped-motion
```

验证路径以 `.../skills/overdamped-motion/SKILL.md` 结尾，不要多套一层同名目录。

---

## 示例提示词

```text
用 overdamped-motion 审计这个抽屉和列表入场：过冲、逐卡淡入、邻居几何跳变、
偏离网格落点。改动前先按 M1–M5 列问题，再用封闭参数表替换曲线。
```

---

## 与 frontend-engineering 的关系

[frontend-engineering](https://github.com/wenken-code-killer/frontend-engineering) 提供完整前端工程纪律、
视觉对齐规约（A1–A5）与精简动效基线（`design/motion.md`）。本仓库是**可选的深度动效层**：
零强制依赖、不形成调用环、不复制对方正文，两者可单独使用。

---

## 许可

[MIT](LICENSE) © 2026 wenken-code-killer。使用前请阅读 [DISCLAIMER.md](DISCLAIMER.md)。
