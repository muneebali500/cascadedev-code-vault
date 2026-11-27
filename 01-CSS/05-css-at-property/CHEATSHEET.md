# Native CSS `@property` Cheat Sheet & Quick Reference

> **Series**: Modern CSS Snippets • Episode 05  
> **Channel**: CascadeDev (`@cascadedev`)  
> **Code Vault**: `https://github.com/muneebali500/cascadedev-code-vault`  
> **YouTube Video**: [Watch Episode 05 on YouTube](https://www.youtube.com/watch?v=FjP3Dv2cArk)  
> **Browser Support**: Baseline Supported Across Google Chrome 85+, Microsoft Edge 85+, Apple Safari 16.4+, and Mozilla Firefox 128+!

---

## 1. Why `@property` Exists (The Problem)

Without `@property`, the CSS engine treats all custom properties (`--variable`) as **raw, untyped string tokens**. Because the browser cannot calculate mathematical steps between two text strings, animations and transitions on gradients, custom numeric properties, or angles snap abruptly or fail entirely.

`@property` allows developers to register custom properties with a **strict type syntax**, an **inheritance rule**, and an **initial fallback value**.

---

## 2. Syntax Blueprint (All 3 Descriptors are Required!)

```css
@property --custom-variable-name {
  syntax: '<type>';        /* The data type in quotes (e.g. '<angle>', '<color>', '<integer>') */
  inherits: true | false;  /* Whether child DOM elements inherit this property */
  initial-value: <value>;  /* Guaranteed fallback value if an invalid override is set */
}
```

> **Rules & Gotchas**:
> 1. Custom property names **must start with two dashes** (`--`).
> 2. `syntax`, `inherits`, and `initial-value` are **mandatory**. If any is omitted, the rule is discarded.
> 3. `initial-value` must be computationally independent (cannot contain `var()` or `calc()` that depends on parent styles).

---

## 3. The 4 Future-Proof Production Patterns

### Pattern 1: Smooth 60fps Rotating Conic-Gradient Border (`<angle>`)
```css
@property --angle {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}

.glow-card {
  background: conic-gradient(from var(--angle), #38BDF8, #A855F7, #EC4899, #38BDF8);
  animation: spin 3s linear infinite;
}

@keyframes spin {
  to {
    --angle: 360deg;
  }
}
```

### Pattern 2: Smooth Linear-Gradient Transition on Hover (`<color>`)
```css
@property --grad-stop {
  syntax: '<color>';
  inherits: false;
  initial-value: #A855F7;
}

.hero-btn {
  background: linear-gradient(135deg, #38BDF8, var(--grad-stop));
  transition: --grad-stop 0.5s ease;
}

.hero-btn:hover {
  --grad-stop: #34D399; /* Smoothly morphs RGB channels! */
}
```

### Pattern 3: Pure CSS Animated Integer Counter (`<integer>`)
```css
@property --percent {
  syntax: '<integer>';
  inherits: false;
  initial-value: 0;
}

.score-card {
  transition: --percent 1.2s ease-out;
  counter-reset: num var(--percent);
}

.score-card::after {
  content: counter(num) "%";
}

.score-card.active {
  --percent: 85; /* Ticks up integer-by-integer: 0% → 1% → 2% ... → 85%! */
}
```

### Pattern 4: Type-Safe Design Token Guard (`<color>` & `initial-value`)
```css
@property --brand-accent {
  syntax: '<color>';
  inherits: true;
  initial-value: #38BDF8; /* Guaranteed fallback */
}

/* Valid override: passes type check */
.valid-card {
  --brand-accent: #34D399;
  background-color: var(--brand-accent);
}

/* Invalid override: blocked at parse time, restores initial-value! */
.broken-card {
  --brand-accent: 50px; /* 50px is a <length>, not a <color>! */
  background-color: var(--brand-accent); /* Safely renders #38BDF8 */
}
```

---

## 4. Supported Syntax Data Types Matrix

| Type Descriptor | Description | Example Values |
| :--- | :--- | :--- |
| `'<angle>'` | Angles for rotations & conic gradients | `0deg`, `180deg`, `0.5turn`, `3.14rad` |
| `'<color>'` | Colors, hex, rgb, oklch | `#38BDF8`, `rgb(255 0 0)`, `oklch(0.7 0.2 150)` |
| `'<integer>'` | Whole numbers (used with `counter-reset`) | `0`, `42`, `100` (no decimals) |
| `'<number>'` | Decimals and floating-point numbers | `0`, `1.5`, `3.14159` |
| `'<percentage>'` | Percentages | `0%`, `50%`, `100%` |
| `'<length>'` | Explicit sizing units | `0px`, `16px`, `2rem`, `5vw` |
| `'<length-percentage>'` | Sizing units or percentages | `50%`, `100px`, `calc(50% + 10px)` |
| `'*'` | Universal / untyped (acts like normal var) | Any valid CSS token |

---

## 5. JavaScript CSS Houdini API Equivalence

You can also register `@property` via JavaScript if generating properties dynamically:

```javascript
window.CSS.registerProperty({
  name: '--angle',
  syntax: '<angle>',
  inherits: false,
  initialValue: '0deg',
});
```

*Prefer native CSS `@property` syntax whenever possible for zero-JS runtime performance!*
