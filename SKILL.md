---
name: overdamped-motion
description: "Design and audit UI motion with overdamped physics (zero overshoot), one-take choreography and alignment-preserving landings. Triggers on transitions, springs and bounce removal."
category: design
risk: safe
source: community
source_repo: wenken-code-killer/overdamped-motion
source_type: community
date_added: "2026-12-29"
author: wenken-code-killer
tags: [motion, animation, visual-alignment, spring-physics, ui-design, agent-skill]
tools: [claude, cursor, gemini]
---

# Overdamped Motion

**Movement that feels alive without bouncing, and lands exactly on the grid.**

A UI motion discipline built on three non-negotiable ideas: **overdamped physics (ζ ≥ 1)**,
**one-take choreography**, and **alignment-preserving landing**. It is framework-agnostic and
ships no framework API summaries — motion facts are expressed in CSS / Web Animations concepts
and physical parameters, then applied to whatever stack the repository actually uses.

---

## When to Use

Use this skill when the task involves:

- Adding or reviewing transitions, entrances, hover/press feedback, drawers, modals, tabs or page changes
- Replacing bouncy / elastic / spring-overshoot animations with calm, monotonic settling
- Fixing a layout jump, shift or off-grid landing caused by animation
- Designing a "one-take" (一镜到底) transition between states or views
- Auditing `prefers-reduced-motion` behaviour and animation cancellation

Do **not** use this skill for static layout audits with no motion (use `frontend-engineering`'s
`design/alignment.md`), or for choosing a visual style.

---

## Operating principles

| # | Principle | Requirement |
|---|---|---|
| **M1** | **Overdamped, never bouncy** | Damping ratio `ζ ≥ 1`. The value approaches its target monotonically; no overshoot, no elastic settle, no back-out curve. |
| **M2** | **One-take choreography** | A state change is one continuous movement from one time origin. No staggered per-card `fade-up` cascades. |
| **M3** | **Alignment-preserving landing** | Motion travels along an alignment axis; the settled frame matches the static target frame pixel for pixel. |
| **M4** | **Zero geometry shift** | Only `transform` and `opacity` are animated. Neighbouring bounding boxes stay constant throughout (A2). |
| **M5** | **Cancellable and complete** | A rapid second interaction cancels and redirects from the current frame. Reduced motion removes displacement but keeps full content, semantics and focus. |

**Clarity rule**: motion explains a state change. If the state change is not clearer with motion,
remove the motion.

---

## Physical model (summary)

For a spring with mass `m`, stiffness `k` and damping `c`:

```
ζ = c / (2 * sqrt(k * m))
```

| Range | Behaviour | Verdict |
|---|---|---|
| `ζ < 1` | Under-damped, overshoots and oscillates | **Prohibited** in product UI |
| `ζ = 1` | Critical damping — fastest monotonic settle | **Preferred** for controls |
| `1 < ζ ≤ 1.3` | Slight over-damping — calm, still responsive | Preferred for panels |
| `ζ > 1.8` | Heavy over-damping — sluggish | Avoid unless deliberately calm |

Worked examples (`m = 1`):

| Preset | `k` | `c` | `ζ` | Verdict |
|---|---:|---:|---:|---|
| Responsive control | 170 | 26 | ≈ 1.00 | Critical, no overshoot |
| Calm panel | 120 | 24 | ≈ 1.10 | Overdamped, soft |
| Large surface | 200 | 30 | ≈ 1.06 | Overdamped, crisp |
| Typical "bouncy" preset | 180 | 12 | ≈ 0.45 | Reject — visible bounce |

CSS bezier equivalents **must** keep both control-point y values within `0..1`:
`cubic-bezier(0.22, 1, 0.36, 1)` and `cubic-bezier(0.16, 1, 0.3, 1)` are safe.
`cubic-bezier(0.34, 1.56, 0.64, 1)` is a back-out curve and is **prohibited**.

Full derivation, distance-to-duration mapping and conversion notes:
[`references/physics.md`](references/physics.md).

---

## Closed parameter table

| Usage | Duration | Curve / model |
|---|---|---|
| Colour / hover feedback | 180–300ms (hover never < 200ms) | `cubic-bezier(0.22, 1, 0.36, 1)` |
| Small displacement (≤ 16px) | 180–240ms | Overdamped ease-out |
| Panel / drawer / one-take entrance | 260–500ms | Single choreography along alignment axis |
| Press feedback | 90–140ms | `scale(0.97)`, monotonic return |
| Loading | Indefinite skeleton | Skeleton screens; no layout shift |

Distance-to-duration mapping and frame-by-frame acceptance rules:
[`references/choreography.md`](references/choreography.md).

---

## Workflow

1. **Record the resting state** — bounding boxes of the target and every neighbouring element.
2. **Classify the change** — colour only, small displacement, panel, or view transition.
3. **Choose one curve from the closed table** — never invent a per-element duration.
4. **Design the path** — displacement follows an existing alignment axis; reserve space for
   borders, icons, badges and scrollbars before animating.
5. **Write the choreography** — one time origin, one composition, cancellable on re-entry.
6. **Verify against the checklist** — zero overshoot, zero geometry shift, identical settled frame.

---

## Example

**User request**: "Our drawer slides in, overshoots by 8px and bounces back. Fix the feel."

1. Read this `SKILL.md` → `references/physics.md` for ζ and `references/alignment.md` for axis rules
2. Report before editing:
   - M1: spring preset `k=180, c=12` gives `ζ≈0.45` → overshoot
   - M3: overshoot lands off the right-edge alignment axis
   - M4: drawer width animation also reflows the content beneath
3. Fix: replace with `k=120, c=24` (`ζ≈1.10`) or `cubic-bezier(0.22, 1, 0.36, 1)` at 320ms;
   animate `transform: translateX(...)` only, with `scrollbar-gutter: stable` on the body
4. Verify: capture frames at 25/50/75/100% and the settled frame — no frame passes the target,
   neighbours' bounding boxes are unchanged, settled frame equals the static target

See [`examples/before-after.md`](examples/before-after.md) for code-level before/after pairs.

---

## Limitations

- Does **not** bundle framework APIs (Vue / React / uni-app / Web Animations library wrappers);
  consult the repository's dependency version and official docs for implementation syntax.
- Does **not** replace visual design decisions (colour, typography, layout structure).
- Does **not** require installation of `frontend-engineering`; the two skills are independent
  and may be used separately or together.
- Screen recording or geometry inspection is required for full verification; static code review
  alone can only establish intent, not the absence of overshoot.

---

## Pre-delivery checklist

- [ ] **M1** No frame passes the target position; `ζ ≥ 1` or bezier y ∈ `0..1`
- [ ] **M2** Related elements share one time origin; no staggered per-card fade-up
- [ ] **M3** Settled frame matches the static target frame pixel for pixel
- [ ] **M4** Only `transform` / `opacity` animated; all neighbour bounding boxes constant
- [ ] **M5** Rapid re-entry cancels cleanly; `prefers-reduced-motion: reduce` keeps full content and focus

---

## Relationship to `frontend-engineering`

`frontend-engineering` ships a compact motion baseline in `design/motion.md` and alignment
red lines A1–A5 in `design/alignment.md`. This skill is the **optional deep layer**:
zero hard dependency, no invocation cycle, no duplicated instruction body. Either skill works
alone; together they cover discipline + alignment + physical motion.

---

## References

- [`references/physics.md`](references/physics.md) — damping ratio, spring presets, bezier safety, distance-to-duration
- [`references/alignment.md`](references/alignment.md) — alignment-preserving motion, geometry stability, scrollbar compensation
- [`references/choreography.md`](references/choreography.md) — one-take recipes for lists, drawers, tabs, modals and skeletons
- [`examples/before-after.md`](examples/before-after.md) — concrete anti-pattern / fix pairs
