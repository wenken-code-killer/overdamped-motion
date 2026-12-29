# Before / after pairs

> Concrete anti-pattern and fix pairs. All examples are framework-agnostic CSS.

---

## 1. Bouncy drawer → overdamped drawer

**Before (M1 / M3 violation)**

```css
.drawer {
  width: 420px;
  transition: width 320ms cubic-bezier(0.34, 1.56, 0.64, 1);
}
.drawer[data-open="true"] { width: 0; }
```

Problems: `y2 = 1.56` overshoots; animating `width` reflows neighbours; right edge drifts
during travel.

**After**

```css
html { scrollbar-gutter: stable; }
.drawer {
  width: 420px;
  transform: translateX(100%);
  transition: transform 320ms cubic-bezier(0.22, 1, 0.36, 1);
}
.drawer[data-open="true"] { transform: translateX(0); }
```

Equivalent spring (`m = 1`): `k = 120, c = 24` → `ζ ≈ 1.10`, monotonic.

---

## 2. Staggered card entrance → one-take composition

**Before (M2 violation)**

```css
.card { opacity: 0; transform: translateY(24px); }
.card[data-visible="true"] {
  opacity: 1; transform: translateY(0);
  transition: 400ms cubic-bezier(0.34, 1.56, 0.64, 1);
  transition-delay: calc(var(--index) * 60ms);
}
```

Problems: 12 cards become a 1.1s wave; bounce overshoots the row grid; reads as loading.

**After**

```css
.collection { opacity: 0; transform: translateY(12px); }
.collection[data-visible="true"] {
  opacity: 1; transform: translateY(0);
  transition:
    opacity 380ms cubic-bezier(0.16, 1, 0.3, 1),
    transform 380ms cubic-bezier(0.16, 1, 0.3, 1);
}
```

One time origin, one curve, aligned landing.

---

## 3. Jumping submit button → reserved geometry

**Before (M4 / A2 violation)**

```css
.btn { padding: 8px 12px; }
.btn[data-loading="true"] .label { display: none; }
.btn[data-loading="true"] .spinner { display: inline-block; }
```

Problems: spinner is narrower than label, button shrinks, form footer shifts up.

**After**

```css
.btn {
  min-width: 96px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  transition: background-color 200ms cubic-bezier(0.22, 1, 0.36, 1);
}
.btn .spinner {
  position: absolute;
  opacity: 0;
  transition: opacity 180ms cubic-bezier(0.22, 1, 0.36, 1);
}
.btn[data-loading="true"] .spinner { opacity: 1; }
.btn[data-loading="true"] .label { opacity: 0; }
```

Bounding box identical across all states; no layout shift.

---

## 4. Hover icon shift → reserved slot

**Before (A1 / A2 violation)**

```css
.row:hover .arrow { display: inline-block; }
```

**After**

```css
.row .arrow {
  display: inline-block;
  width: 16px;
  opacity: 0;
  transform: translateX(-4px);
  transition:
    opacity 200ms cubic-bezier(0.22, 1, 0.36, 1),
    transform 200ms cubic-bezier(0.22, 1, 0.36, 1);
}
.row:hover .arrow { opacity: 1; transform: translateX(0); }
```

Slot always occupied; text never moves horizontally; arrow lands on its alignment axis.

---

## 5. Tab indicator overshoot → axis-locked slide

**Before (M1 / M3 violation)**

```css
.tab-indicator {
  left: var(--active-x);
  transition: left 300ms cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

**After**

```css
.tab-indicator {
  transform: translateX(var(--active-x));
  transition: transform 280ms cubic-bezier(0.22, 1, 0.36, 1);
}
```

`transform` only; monotonic; stops flush with the active tab.
