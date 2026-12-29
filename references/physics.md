# Overdamped physics reference

> Physical model, parameter derivation and curve selection for M1 (overdamped, never bouncy).

---

## 1. Damping ratio

A damped harmonic spring with mass `m`, stiffness `k` and damping `c`:

```
ζ = c / (2 * sqrt(k * m))
```

| `ζ` | Regime | Visual behaviour | Verdict |
|---|---|---|---|
| `< 1` | Under-damped | Crosses the target, oscillates, settles | **Prohibited** |
| `= 1` | Critical damping | Fastest approach with zero overshoot | **Default for controls** |
| `1.0 – 1.3` | Mild over-damping | Calm, still responsive | **Default for panels** |
| `1.3 – 1.8` | Over-damping | Heavy, deliberate | Large surfaces only |
| `> 1.8` | Heavy over-damping | Sluggish, feels broken | Avoid |

**Why ζ ≥ 1 matters for UI**: an overshoot is visually indistinguishable from a landing error.
It breaks A5 (aligned landing) and makes the interface feel less trustworthy even when the
overshoot is only 4–8px.

---

## 2. Safe spring presets (`m = 1`)

| Name | `k` (stiffness) | `c` (damping) | `ζ` | Use |
|---|---:|---:|---:|---|
| Control | 170 | 26 | ≈ 1.00 | Buttons, indicators, small chips |
| Panel | 120 | 24 | ≈ 1.10 | Drawers, popovers, cards |
| Surface | 200 | 30 | ≈ 1.06 | Crisp, fast panels on high-refresh screens |
| Heavy surface | 140 | 30 | ≈ 1.27 | Full-width overlays, side sheets |

**Rejected presets** (do not copy from popular libraries without checking ζ):

| Preset | `k` | `c` | `ζ` | Problem |
|---|---:|---:|---:|---|
| Typical "snappy" | 180 | 12 | ≈ 0.45 | Visible bounce |
| "Playful" | 300 | 14 | ≈ 0.40 | Fast oscillation |
| "Gentle bounce" | 100 | 10 | ≈ 0.50 | Overshoot + slow wobble |

When changing `m`, keep `c ≥ 2 * sqrt(k * m)` as the hard floor.

---

## 3. CSS bezier safety

A cubic-bezier `cubic-bezier(x1, y1, x2, y2)` overshoots when `y1 > 1` or `y2 > 1`.

| Curve | Safe? | Notes |
|---|---|---|
| `cubic-bezier(0.22, 1, 0.36, 1)` | Yes | Default ease-out; monotonic |
| `cubic-bezier(0.16, 1, 0.3, 1)` | Yes | Sharper start, long calm tail |
| `cubic-bezier(0.25, 1, 0.5, 1)` | Yes | Soft, even settle |
| `cubic-bezier(0.34, 1.56, 0.64, 1)` | **No** | y2 = 1.56 → back-out bounce |
| `cubic-bezier(0.68, -0.55, 0.27, 1.55)` | **No** | Anticipation + overshoot |

**Hard check**: both `y1` and `y2` must be in `0..1`. Reject any curve that fails.

---

## 4. Distance-to-duration mapping

Overdamped motion takes slightly longer than a bouncy curve to feel settled, because it never
"borrows" time from an overshoot. Use these closed steps rather than per-element guesses.

| Travel distance | Duration | Typical pattern |
|---|---|---|
| 0px (colour only) | 180–300ms | Hover, active, focus ring |
| ≤ 8px | 160–200ms | Chevron rotate, small offset |
| 8–16px | 200–240ms | Tooltip, chip, press return |
| 16–48px | 240–320ms | Dropdown, popover, tab indicator |
| 48–160px | 300–420ms | Drawer, panel, accordion |
| ≥ 160px | 360–500ms | Full-view one-take transition |

Hard bounds: hover colour **never < 200ms**; interactive feedback **never > 500ms**.

---

## 5. Cancellation and interruption

A spring or bezier must be **interceptable**: on a new interaction, start from the current
visual state (`getComputedStyle` / current transform), not from the previous keyframe origin.

- Never queue animations so a rapid double-click plays twice.
- Never let an interrupted animation settle at an intermediate offset.
- When reduced motion is enabled, snap to the final state or use an opacity-only fade ≤ 150ms;
  final geometry, focus and content are unchanged.

---

## 6. Verification

1. Record the animation at 60fps (or step through frames in DevTools).
2. Check that the animated value **never passes** the target value on any frame.
3. Check the settled frame against the static target frame — pixel diff must be empty.
4. Repeat with rapid re-entry (two interactions 80ms apart) and with reduced motion enabled.
