# One-take choreography recipes

> Framework-agnostic recipes for M2 (one-take) and M3 (aligned landing).
> Syntax follows standard CSS / Web Animations concepts; consult the repository's actual
> framework version and official docs for integration.

---

## 1. Shared timing contract

Define one timing contract per interface, not per component:

```css
:root {
  --motion-ease: cubic-bezier(0.22, 1, 0.36, 1);
  --motion-fast: 200ms;
  --motion-base: 280ms;
  --motion-panel: 320ms;
  --motion-enter: 380ms;
}
```

Every animated element in one state change uses the same `--motion-ease` and one time origin.
Durations differ only by distance, never by personal preference.

---

## 2. Drawer / side panel

**Goal**: enter from the right edge, stop flush, no overshoot, no page shift.

```css
html { scrollbar-gutter: stable; }

.drawer {
  position: fixed;
  inset-block: 0;
  inset-inline-end: 0;
  width: min(420px, 100vw);
  transform: translateX(100%);
  transition: transform var(--motion-panel) var(--motion-ease);
  will-change: transform;
}
.drawer[data-open="true"] {
  transform: translateX(0);
}
```

Checklist: no width animation; right edge flush at rest; content axis unchanged when opened;
spring equivalent `k=120, c=24` (`ζ≈1.10`).

---

## 3. Dropdown / popover

**Goal**: travel vertically along the trigger's left edge, tiny displacement, calm settle.

```css
.popover {
  transform: translateY(-8px);
  opacity: 0;
  transition:
    transform var(--motion-fast) var(--motion-ease),
    opacity var(--motion-fast) var(--motion-ease);
}
.popover[data-open="true"] {
  transform: translateY(0);
  opacity: 1;
}
```

Checklist: left edge shared with trigger; no horizontal drift; `opacity` completes with
`transform`; no bounce.

---

## 4. Tab indicator

**Goal**: slide horizontally along the tab baseline, stop flush with active tab edges.

```css
.tab-indicator {
  transition: transform var(--motion-base) var(--motion-ease);
  transform: translateX(var(--active-x));
}
```

Checklist: indicator uses `transform` only (never `left`); target offset comes from the
active tab's measured geometry; no overshoot past the active tab.

---

## 5. List / grid entrance (one composition)

**Goal**: one movement for the whole collection, not a staggered wave.

```css
.collection[data-entering="true"] {
  opacity: 0;
  transform: translateY(12px);
  transition:
    opacity var(--motion-enter) var(--motion-ease),
    transform var(--motion-enter) var(--motion-ease);
}
.collection[data-entering="false"] {
  opacity: 1;
  transform: translateY(0);
}
```

**Prohibited**: `transition-delay: calc(var(--index) * 40ms)` per card. That turns a state
change into a loading animation and breaks M2.

---

## 6. Loading → content skeleton

**Goal**: no geometry shift when real content arrives.

```css
.skeleton-line { height: 16px; margin-block: 8px; }
.content-title { min-height: 16px; line-height: 1.5; }
```

Checklist: skeleton and content share the same box dimensions; swap is instant or a short
opacity-only crossfade; no spinner that replaces a label and shrinks a button.

---

## 7. Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

If a displacement is purely decorative, disabling it preserves the complete final state.
Never hide content or remove focus indicators under reduced motion.

---

## 8. Frame-by-frame verification

1. Capture 25% / 50% / 75% / 100% frames plus the static target.
2. Confirm monotonic approach: no frame passes the target coordinate.
3. Confirm settled frame equals static target frame (pixel diff = 0).
4. Confirm neighbouring bounding boxes are unchanged at every captured frame.
5. Repeat with two interactions 80ms apart to test cancellation.
