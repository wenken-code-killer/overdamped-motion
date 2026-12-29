# Alignment-preserving motion

> How to keep M3 (aligned landing) and M4 (zero geometry shift) true while things move.
> Shares the A1–A5 alignment vocabulary with `frontend-engineering/design/alignment.md`.

---

## 1. The four failure modes of moving UI

| Failure | Cause | Rule |
|---|---|---|
| Overshoot landing | `ζ < 1` or bezier `y > 1` | M1 / A5 |
| Neighbour shift | Animating `width`, `height`, `margin`, `border-width`, or swapping in a wider icon | M4 / A2 |
| Axis drift | Element travels diagonally between two unrelated positions | M3 / A1 |
| Scrollbar jump | Body scroll lock removes the vertical scrollbar and shifts the whole page horizontally | M4 / A2 |

---

## 2. Travel along an alignment axis

Movement should follow an existing structural line, not a free-form arc.

| Pattern | Legal axis | Landing rule |
|---|---|---|
| Drawer from right | Horizontal along the viewport right edge | Stops flush with the right boundary |
| Dropdown / popover | Vertical along the trigger's left or right edge | Shares one edge with the trigger |
| Tab indicator | Horizontal along the tab row baseline | Stops flush with the active tab's edges |
| Modal | Short vertical settle along the screen centre axis | Centred accounting for scrollbar gutter |
| Card reveal | Vertical along the grid's row start, no horizontal drift | Stops on the same column grid |

**Prohibited**: diagonal "fly-in", scale-from-centre that shifts perceived edges, and entrances
that start off-grid and never re-snap to the column system.

---

## 3. Reserve geometry before animating

State changes must not change layout. Reserve the maximum footprint in the resting state:

| Volatile element | Reservation technique |
|---|---|
| Border / focus ring | Transparent 1–2px border at rest, or `outline` (does not affect layout) |
| Loading spinner | Fixed button `min-width`; overlay spinner without removing the label |
| Trailing icon on hover | Reserve icon slot with `visibility: hidden` at rest |
| Badge / tag | Dedicated column or fixed slot so titles keep the same line count |
| Validation message | Fixed-height message area, always present |
| Scrollbar | `scrollbar-gutter: stable` on the scrolling container |

**Rule**: compare bounding boxes of all neighbours before and during the transition. Any
difference is an A2 / M4 violation regardless of how small.

---

## 4. Scrollbar and scroll-lock compensation

When a modal or drawer locks body scrolling:

- Prefer `scrollbar-gutter: stable` on `html` so the gutter never appears or disappears.
- If scroll lock is unavoidable, pad the body by the measured scrollbar width for the duration
  of the lock, using the same value on unlock.
- Never let the page's left alignment axis move by 8–17px when a modal opens.

---

## 5. One-take continuity (一镜到底)

A transition between views should feel like one camera move, not two unrelated screens.

1. Identify **persistent elements** shared by both states (header, active item, shared axis).
2. Keep them mounted where possible; animate their position along the alignment axis.
3. Give every moving element **one time origin** and the same curve from the closed table.
4. Fade only non-structural content; never stagger individual cards in a grid.
5. The final frame must be indistinguishable from navigating directly to the target state.

**Anti-pattern**: unmounting the whole view, then staggering 12 cards with 40ms delays. It
reads as a loading sequence, not a continuous movement.

---

## 6. Acceptance checklist

- [ ] Every moving element travels along a documented alignment axis
- [ ] Settled frame matches the static target frame pixel for pixel (A5)
- [ ] Neighbour bounding boxes are identical at rest, mid-transition and settled (A2 / M4)
- [ ] Scrollbar appearance or scroll lock does not shift the content axis
- [ ] Persistent elements stay continuous across view changes (M2)
- [ ] Only `transform` / `opacity` are animated
