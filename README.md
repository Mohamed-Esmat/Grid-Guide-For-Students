# CSS Grid — Beginner Step-by-Step Guide

> A focused, step-by-step README to teach beginners CSS Grid. Intended for frontend mentors and students: clear concepts, practical examples, and classroom-friendly exercises.

---

## Table of contents

1. [Introduction — what and when](#introduction)
2. [Prerequisites](#prerequisites)
3. [Quick setup — a minimal example](#quick-setup)
4. [Core concepts (step-by-step)](#core-concepts)

   * Grid container
   * Columns & rows (grid-template-\*)
   * `gap`
   * Placing items (grid-column / grid-row)
   * Lines, named lines, and indexes
   * Implicit vs explicit grid
   * Auto-placement & `grid-auto-flow`
   * `grid-template-areas`
   * Alignment & justification
   * Useful functions: `repeat()`, `minmax()`, `auto-fit`/`auto-fill`, `fr` unit
5. [Responsive grids](#responsive-grids)
6. [Practical examples (copy-paste)](#practical-examples)

   * Simple card gallery
   * Two-column blog layout
   * Holy Grail layout with grid-template-areas
7. [Teaching plan & exercises](#teaching-plan--exercises)
8. [Common pitfalls & tips](#common-pitfalls--tips)
9. [Cheat-sheet (quick ref)](#cheat-sheet)
10. [Further resources](#further-resources)

---

## Introduction

CSS Grid is a layout system designed for two-dimensional layouts (both rows and columns). While Flexbox is ideal for one-dimensional layouts (row *or* column), Grid shines for complex page layouts such as dashboards, galleries, multi-column articles, or any design that requires control in both axes.

**Why teach Grid first (or early)?**

* Expressive: you can declare the whole layout structure in one place.
* Predictable: placing items by line numbers or named areas is explicit.
* Works well with responsive techniques such as `minmax()` and `auto-fit`.

---

## Prerequisites

Students should already know:

* Basic HTML structure (elements, divs, semantic tags)
* CSS basics (selectors, box model, margin/padding)
* Flexbox basics are helpful but not required

---

## Quick setup — a minimal example

**HTML**

```html
<!-- index.html -->
<div class="grid">
  <div>1</div>
  <div>2</div>
  <div>3</div>
  <div>4</div>
</div>
```

**CSS**

```css
.grid {
  display: grid;              /* 1. turn the container into a grid */
  grid-template-columns: repeat(3, 1fr); /* 3 equal columns */
  gap: 12px;                  /* space between cells */
}
.grid > div {
  background: #f3f4f6;
  padding: 16px;
  border-radius: 6px;
  text-align: center;
}
```

This creates a grid with 3 equal columns and items flow into those cells automatically.

---

## Core concepts

### 1. Grid container

Make an element a grid container with `display: grid` (or `inline-grid`). This enables grid features for its direct children (grid items).

```css
.container { display: grid; }
```

### 2. Defining columns & rows

* `grid-template-columns` and `grid-template-rows` define the explicit grid (the tracks).
* Units: `px`, `%`, `fr` (fraction), `em`, `rem`.

```css
.grid { grid-template-columns: 200px 1fr 2fr; }
/* or */
.grid { grid-template-columns: repeat(3, 1fr); }
```

**`fr` unit:** a flexible fraction of the leftover space. `1fr 2fr` means the second column is twice as wide.

**`repeat()` helper:** `repeat(4, 100px)` or `repeat(3, 1fr)`.

### 3. `gap`

Shorthand for spacing between columns and rows.

```css
.grid { gap: 16px; }           /* both row and column gap */
.grid { column-gap: 8px; row-gap: 16px; }
```

### 4. Placing items

Use line numbers or `span` to control where items sit.

```css
.item-a { grid-column: 1 / 3; } /* from column line 1 to line 3 (spans 2 columns) */
.item-b { grid-row: 2 / 4; }    /* spans rows 2 and 3 */

/* shorthand */
.item-c { grid-column: 2 / span 2; } /* start at line 2, span 2 columns */
```

Important notes:

* Line numbers start at `1`.
* Negative indices count from the end: `-1` is the last line.

### 5. Lines, names, and indexes

You can name lines in `grid-template-columns` and `grid-template-rows`:

```css
.grid {
  grid-template-columns: [left] 200px [content-start] 1fr [right];
}
.item { grid-column: content-start / right; }
```

This helps when you want semantic placement instead of numeric lines.

### 6. Implicit vs explicit grid

The **explicit grid** is what you define with `grid-template-*`. When items are placed outside it, the browser creates **implicit tracks**. Control them with `grid-auto-rows` and `grid-auto-columns`.

```css
.grid { grid-template-columns: repeat(3, 1fr); grid-auto-rows: 100px; }
```

### 7. Auto-placement & `grid-auto-flow`

By default, items are placed row by row into the implicit grid. `grid-auto-flow` controls placement direction and whether the layout allows dense packing.

* `row` (default): fill rows left-to-right
* `column`: fill columns top-to-bottom
* `dense`: attempt to fill holes (may reorder items visually)

```css
.grid { grid-auto-flow: row dense; }
```

### 8. `grid-template-areas`

A human-friendly way to declare layout regions. Useful for readable templates like header/sidebar/content/footer.

```css
.grid {
  grid-template-columns: 200px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
}
.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

Use `.` to leave empty cells: `"header header"` — both columns are 'header'.

### 9. Alignment & justification

* `justify-items` controls inline axis alignment of items within their grid cell (left/center/right/stretch).
* `align-items` controls block-axis alignment (start/center/end/stretch).
* `justify-content` and `align-content` affect the whole grid when it is smaller than the container.
* `justify-self` and `align-self` set alignment for a single item.

```css
.grid { justify-items: center; align-items: start; }
.item { justify-self: end; }
```

### 10. Useful functions: `minmax()`, `auto-fit`/`auto-fill`

**`minmax(min, max)`**: defines a track size that can grow/shrink.

```css
.grid { grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); }
```

**`auto-fit` vs `auto-fill`** — both work with `repeat()` and `minmax()`:

* `auto-fill` fills the row with as many tracks as will fit (keeps empty tracks if container grows).
* `auto-fit` collapses empty tracks so items stretch.

A common responsive pattern:

```css
.gallery { grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); }
```

This creates a responsive grid that makes each column at least `200px` and expands to fill available space.

---

## Responsive grids

Techniques:

* `repeat(auto-fit, minmax(200px, 1fr))` for fluid cards
* Change `grid-template-columns` in a media query (classic approach)
* Combine `grid-auto-flow: dense` + `grid-auto-rows` for masonry-like effects (simple but not perfect)

**Example:**

```css
.container {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
}
```

This gives 1 column on small screens (because 220px won't fit multiple columns) and multiple on larger screens.

---

## Practical examples (copy-paste)

### Example 1 — Simple responsive gallery

**HTML**

```html
<div class="gallery">
  <figure class="card">...</figure>
  <figure class="card">...</figure>
  <!-- repeat -->
</div>
```

**CSS**

```css
.gallery {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
}
.card { padding: 12px; background:#fff; border-radius:8px; }
```

### Example 2 — Two-column blog layout

```html
<div class="layout">
  <main class="content">...</main>
  <aside class="sidebar">...</aside>
</div>
```

```css
.layout {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
}
@media (max-width: 720px) {
  .layout { grid-template-columns: 1fr; }
}
```

### Example 3 — Holy Grail (header, nav, main, aside, footer)

```html
<div class="page">
  <header class="header">Header</header>
  <nav class="nav">Nav</nav>
  <main class="main">Main</main>
  <aside class="aside">Aside</aside>
  <footer class="footer">Footer</footer>
</div>
```

```css
.page {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header header"
    "nav main aside"
    "footer footer footer";
  gap: 16px;
  min-height: 100vh;
}
.header { grid-area: header; }
.nav { grid-area: nav; }
.main { grid-area: main; }
.aside { grid-area: aside; }
.footer { grid-area: footer; }

@media (max-width: 900px) {
  .page { grid-template-columns: 1fr; grid-template-areas:
    "header" "nav" "main" "aside" "footer"; }
}
```

---

## Teaching plan & exercises

### 60–90 minute lesson plan (suggested)

1. **10 min — Intro & motivation**: show real layouts built with Grid (dashboards, portfolios)
2. **10 min — Basic demo**: create a 3-column grid, explain `display: grid`, `grid-template-columns`, `gap`
3. **15 min — Item placement**: demonstrate `grid-column`, `grid-row`, `span`
4. **15 min — Grid areas & layout**: build a simple header/main/sidebar/footer with `grid-template-areas`
5. **15–30 min — Hands-on exercises**: students build a responsive gallery and a basic page layout
6. **5–10 min — Recap & tips**

### Exercises (beginner)

1. Create a responsive 1–4 column card grid that changes based on viewport width.
2. Build a blog layout with header, article, sidebar, and footer using `grid-template-areas`.
3. Given 6 items, place item 1 to span 2 columns and item 4 to span 2 rows.

**Hints & Solutions** (short)

* For exercise 1: use `repeat(auto-fit, minmax(180px, 1fr))`.
* For exercise 2: use a 3-row, 2-column `grid-template-areas` and assign `grid-area` to elements.
* For exercise 3: use `grid-column: 1 / span 2; grid-row: 1 / span 2;` where appropriate.

---

## Common pitfalls & tips

* **Don't confuse Grid and Flexbox** — Grid for 2D, Flex for 1D (but they often complement each other).
* **Be careful with visual order** — `grid-auto-flow: dense` and manual placements can create a different DOM order; screen readers follow DOM order, not visual order.
* **Negative line numbers are handy** (`grid-column: 1 / -1` spans full width).
* **Use `grid-template-areas` for readability** when creating named regions.
* **Test across viewports** — Grid is powerful but responsive behavior still needs planning.

---

## Cheat-sheet (quick ref)

* `display: grid | inline-grid`
* `grid-template-columns: ...` / `grid-template-rows: ...`
* `grid-column: start / end` or `grid-column: start / span n`
* `grid-row: start / end`
* `gap: <row-gap> <col-gap>`
* `grid-auto-rows`, `grid-auto-columns`
* `grid-auto-flow: row | column | dense`
* `grid-template-areas` + `grid-area`
* `justify-items`, `align-items`, `justify-self`, `align-self`, `justify-content`, `align-content`
* `repeat()`, `minmax()`, `fr`, `auto-fit`, `auto-fill`

---

## Further resources

* MDN Web Docs — CSS Grid Layout (recommended for deeper reading)
* CSS-Tricks — A Complete Guide to Grid
* Rachel Andrew — articles and talks about Grid

---

## Final notes for mentors

* Start simple: let students manipulate `grid-template-columns` and `gap` first.
* Use live-coding and quick exercises — Grid's visual feedback is great for learning.
* Provide starter HTML and incremental tasks — e.g., start with a 3-column gallery and add complexity.

---
