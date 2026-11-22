# CSS `:has()` Selector — Complete Developer Cheat Sheet
> **CascadeDev Golden Standard v3.0 Companion Reference**  
> Companion to **CascadeDev Episode 05**: *CSS `:has()` Tutorial — 4 Real UI Patterns (Goodbye JavaScript!)*  
> Channel: `https://www.youtube.com/@cascadedev` | Code Vault: `https://github.com/muneebali500/cascadedev-code-vault`

---

## 1. What is CSS `:has()`?

CSS `:has()` is a relational pseudo-class that allows you to style an element based on its **descendants**, **children**, or **following siblings**. 

For over 20 years, CSS could only style downwards or forwards (`.parent .child`, `.item + .sibling`). With `:has()`, CSS can now query upwards to parents and backwards to previous siblings natively in the browser's render engine—with **zero JavaScript event listeners**.

```css
/* Traditional CSS (Downwards Only) */
.parent .child { ... }

/* CSS :has() (Upwards & Relational) */
.parent:has(.child) { ... }
```

---

## 2. The 4 Essential Production Patterns

### Pattern 1: Dynamic Parent Card (Content-Aware Layouts)
Conditionally adjust card layouts or elevate containers when internal elements exist or are selected.

```css
/* 1. Media card layout switches to 2 columns only when an image exists */
.card:has(img) {
  display: grid;
  grid-template-columns: 140px 1fr;
  gap: 16px;
}

/* 2. Interactive card lifts and glows when its internal radio or checkbox is checked */
.card:has(input:checked) {
  border-color: #38bdf8;
  transform: translateY(-4px);
  box-shadow: 0 12px 24px -8px rgba(56, 189, 248, 0.3);
}
```

### Pattern 2: Previous Sibling Spotlight (Bidirectional Navigation)
Style the element *before* an active or hovered sibling.

```css
/* Dim the previous sibling when the next sibling is hovered */
.nav-item:has(+ .nav-item:hover) {
  opacity: 0.4;
  transform: scale(0.96);
}

/* Combine with standard + sibling selector for full bidirectional dimming */
.nav:has(.nav-item:hover) .nav-item:not(:hover) {
  opacity: 0.35;
}
```

### Pattern 3: Dynamic Form Validation
Style entire form containers, headers, or submit buttons based on validation state.

```css
/* Disable and dim the submit button when any required input is invalid */
form:has(:invalid) button[type="submit"] {
  opacity: 0.4;
  pointer-events: none;
  cursor: not-allowed;
}

/* Glow the entire form wrapper when any input has focus */
form:has(input:focus-visible) {
  border-color: #38bdf8;
  box-shadow: 0 0 24px rgba(56, 189, 248, 0.15);
}
```

### Pattern 4: Page-Level State & Scroll Locking
Control `body` or root container styles from deeply nested native UI components like `<dialog>`.

```css
/* Freeze body scroll and blur background when a native modal dialog is open */
body:has(dialog[open]) {
  overflow: hidden;
  filter: blur(2px);
}
```

---

## 3. Vital Production Rules & Performance Guidelines

| Rule | Bad Practice ❌ | Best Practice ✅ | Why? |
| :--- | :--- | :--- | :--- |
| **1. Always Scope** | `*:has(.badge)` | `.card:has(.badge)` | Unscoped universal selectors force the browser to evaluate the selector against every single DOM node. |
| **2. No Nested `:has()`** | `.card:has(:has(.x))` | `.card:has(.parent .x)` | The CSS specification explicitly disallows nesting `:has()` inside `:has()` to prevent infinite cycles. |
| **3. Prefer Specific Descendants** | `.list:has(*)` | `.list:has(> li)` | Direct child combinators (`>`) are faster for browser layout engines to resolve than deep recursive searches. |

---

## 4. Browser Support (Baseline 2023)

| Browser | Version Supported | Status |
| :--- | :--- | :--- |
| **Google Chrome** | 105+ | ✅ Full Native Support |
| **Apple Safari** | 15.4+ | ✅ Full Native Support |
| **Mozilla Firefox** | 121+ | ✅ Full Native Support |
| **Microsoft Edge** | 105+ | ✅ Full Native Support |

> [!NOTE]
> CSS `:has()` reached **100% Baseline support across all major desktop and mobile browsers** in December 2023. It is completely safe to use in production today without polyfills.

---

## 5. Viewer Coding Challenge

1. Open `starter-challenge.html` in your browser.
2. Write a 2-line CSS rule using `:has()` to elevate the selected pricing card when a radio button is clicked.
3. Test with zero JavaScript!
4. Compare your result with `solution.html` and drop your solution in the [CascadeDev YouTube comments](https://www.youtube.com/@cascadedev)!
