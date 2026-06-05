# CSS Theory 

## Q1 — What is CSS and how do you add it to an HTML page?

### What is CSS?

**CSS** stands for **Cascading Style Sheets**. It is a stylesheet language used to control the **visual appearance** of HTML elements on a webpage — things like colors, fonts, spacing, layout, and animations.

Without CSS, every webpage would look like a plain text document — black text on a white background with no design at all. CSS solves that problem by letting you separate your **content** (HTML) from your **presentation** (how it looks).

Think of it this way: HTML is the skeleton of a webpage, and CSS is the clothes, makeup, and styling it wears.

---

### Three Ways to Add CSS to HTML

#### 1. External CSS

You write CSS in a separate `.css` file and link it to your HTML using a `<link>` tag inside `<head>`.

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My Page</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <h1>Hello World</h1>
  </body>
</html>
```

```css
/* style.css */
h1 {
  color: navy;
  font-size: 2rem;
}
```

#### 2. Internal CSS

You write CSS inside a `<style>` tag, placed in the `<head>` of your HTML file.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <style>
      h1 {
        color: darkgreen;
        font-size: 2rem;
      }
    </style>
  </head>
  <body>
    <h1>Hello World</h1>
  </body>
</html>
```

#### 3. Inline CSS

You write CSS directly on the HTML element using the `style` attribute.

```html
<h1 style="color: red; font-size: 2rem;">Hello World</h1>
```

---

### Why is External CSS Preferred?

| Method   | Reusable | Maintainable | Recommended          |
|----------|----------|--------------|----------------------|
| External | Yes      | Yes          | Yes                  |
| Internal | No       | Okay         | Only for small tests |
| Inline   | No       | No           | Avoid                |

- **External CSS** keeps your code clean and organized. You write styles once and they apply to every page that links that file.
- **Inline CSS** is the worst for real projects because it mixes content with style, is very hard to maintain, and has the highest specificity — which causes bugs.
- **External CSS** is the industry standard in every professional project.

---

## Q2 — Explain CSS Selectors with examples

### What are CSS Selectors?

CSS selectors are patterns used to **target** specific HTML elements so you can apply styles to them. They are the "who" in "who gets this style?"

---

### The 7 Selector Types

#### 1. Element Selector

Targets all elements of a given tag name.

```css
p {
  color: gray;
  line-height: 1.6;
}
```

#### 2. Class Selector

Targets any element with a specific class. Uses a dot (`.`). You can use the same class on multiple elements.

```css
.card {
  background: white;
  border-radius: 8px;
  padding: 16px;
}
```

```html
<div class="card">Card 1</div>
<div class="card">Card 2</div>
```

#### 3. ID Selector

Targets a single unique element. Uses a hash (`#`). IDs must be unique — you cannot reuse the same ID on multiple elements.

```css
#hero {
  background: navy;
  color: white;
  height: 100vh;
}
```

```html
<section id="hero">Welcome</section>
```

#### 4. Group Selector

Targets multiple elements at once using commas. Avoids repeating the same styles.

```css
h1, h2, h3 {
  font-family: Georgia, serif;
  color: #111;
}
```

#### 5. Descendant Selector

Targets an element **anywhere inside** another element (not necessarily a direct child).

```css
nav a {
  text-decoration: none;
  color: white;
}
```

#### 6. Child Selector (`>`)

Targets only **direct children** of an element — not grandchildren or deeper.

```css
/* Only <li> elements that are DIRECT children of <ul> */
ul > li {
  list-style: square;
  color: darkblue;
}
```

```html
<ul>
  <li>Direct child — gets styled</li>
  <li>
    Direct child
    <ol>
      <li>Grandchild — NOT targeted by ul > li</li>
    </ol>
  </li>
</ul>
```

#### 7. Universal Selector

Targets **every single element** on the page. Used carefully, usually for CSS resets.

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

---

### Class vs ID — When to Use Which?

|            | Class                        | ID                                  |
|------------|------------------------------|-------------------------------------|
| Syntax     | `.name`                      | `#name`                             |
| Reusable?  | Yes — use on many elements   | No — must be unique per page        |
| Specificity| Lower                        | Higher                              |
| Use for    | Styling groups of elements   | Unique elements (navbar, hero, footer) |

**ID has higher specificity than class.** This means if both target the same element, the ID style wins.

---

## Q3 — What is the CSS Box Model? Explain each layer.

### The Box Model

Every HTML element is a rectangular box. The CSS Box Model describes the **four layers** that make up the total space an element takes on the page, from the inside out:

```
┌──────────────────────────────┐  ← Margin (outside space)
│   ┌──────────────────────┐   │
│   │  Border              │   │
│   │  ┌────────────────┐  │   │
│   │  │  Padding       │  │   │
│   │  │  ┌──────────┐  │  │   │
│   │  │  │ Content  │  │  │   │
│   │  │  └──────────┘  │  │   │
│   │  └────────────────┘  │   │
│   └──────────────────────┘   │
└──────────────────────────────┘
```

---

### The Four Layers Explained

#### 1. Content (Innermost)

This is where your actual text, images, or child elements live. Its size is controlled by `width` and `height`.

#### 2. Padding

The **space between the content and the border**. Padding is **inside** the border. It adds breathing room around the content. Background color fills padding.

```css
padding: 20px;
padding: 10px 20px;
```

#### 3. Border

A visible line that wraps around the padding and content. Can have thickness, style, and color.

```css
border: 2px solid #333;
border-radius: 8px;
```

#### 4. Margin

The **space outside the border** — between this element and other elements. Margin is transparent (never shows background color).

```css
margin: 16px;
margin: 0 auto;
```

> `margin: 0 auto` sets top/bottom margin to 0 and left/right margin to automatic equal values, which centers a block element inside its parent.

---

### `content-box` vs `border-box`

#### `box-sizing: content-box` (Browser Default)

`width` only applies to the **content area**. Padding and border are **added on top** of the width. So a 300px element with 20px padding becomes 340px wide — surprising!

#### `box-sizing: border-box` (Professional Standard)

`width` includes the content, padding, and border. A 300px element with 20px padding is still 300px wide — much more predictable!

---

### Code Example

```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  margin: 16px;
  box-sizing: border-box;
}
```

> Almost every professional project starts with `* { box-sizing: border-box; }` to apply this globally.

---

## Q4 — Explain CSS Colors. What are the different ways to define a color?

### Five Color Formats in CSS

All examples below represent the same orange color: `#F97316`

---

#### 1. Named Colors

CSS has 140+ built-in color names. Great for quick testing, not precise enough for real designs.

```css
.box { color: orange; }
```

#### 2. HEX (Most Common)

A 6-digit hexadecimal code. `#RRGGBB` — Red, Green, Blue each from `00` to `FF`.

```css
.box { color: #F97316; }
```

HEX is the most commonly used format by developers because it's compact and universally supported.

#### 3. RGB

Defines color using **Red, Green, Blue** values from 0 to 255.

```css
.box { color: rgb(249, 115, 22); }
```

#### 4. RGBA

Same as RGB but with a 4th value — **Alpha** (transparency). Ranges from `0` (fully transparent) to `1` (fully opaque).

```css
.box             { color: rgba(249, 115, 22, 1);   }
.box-transparent { color: rgba(249, 115, 22, 0.5); }
```

#### 5. HSL

Stands for **Hue, Saturation, Lightness**. More human-readable and great for creating color variations.

```css
.box { color: hsl(24, 95%, 53%); }
```

---

### `opacity` vs `rgba` — What's the Difference?

|                         | `opacity: 0.5`                          | `rgba(0,0,0,0.5)`                          |
|-------------------------|-----------------------------------------|--------------------------------------------|
| What it affects         | The **entire element** including children | Only the **specific color property**     |
| Affects child elements? | Yes — children become transparent too   | No — only that one color is affected       |

```css
/* Makes the element AND its children semi-transparent */
.parent { opacity: 0.5; }

/* Only makes the BACKGROUND semi-transparent, text stays solid */
.parent { background-color: rgba(249, 115, 22, 0.5); }
```

> **Rule of thumb:** Use `rgba` when you want a semi-transparent background but solid text. Use `opacity` when you want the whole element to fade (like a loading overlay).

---

## Q5 — What are CSS Units? Explain px, %, rem, em, vh, and vw

### CSS Units Overview

CSS units fall into two categories:
- **Absolute** — fixed, don't change (e.g., `px`)
- **Relative** — change based on something else (e.g., `rem`, `%`, `vh`)

---

### Each Unit Explained

#### `px` — Pixels (Absolute)

A fixed unit. 1px = 1 dot on screen. Not responsive — doesn't scale with user settings.

```css
.box {
  width: 400px;
  border: 2px solid black;
}
```

**Use for:** Borders, shadows, small fixed sizes.

---

#### `%` — Percentage (Relative to Parent)

Relative to the **parent element's** size.

```css
.child { width: 50%; }
```

**Use for:** Fluid layouts, responsive widths.

---

#### `rem` — Root Em (Relative to Root `<html>`)

**1rem = 16px by default.** Unlike `em`, it never compounds — always relative to the root.

```css
html { font-size: 16px; }

h1 { font-size: 2rem; }  /* 32px */
p  { font-size: 1rem; }  /* 16px */
```

**Use for:** Font sizes — `rem` respects the user's browser font settings (accessibility). If a user sets their browser font to 20px, `1rem` becomes `20px` automatically. With `px`, it stays fixed and ignores the user's preference.

---

#### `em` — Em (Relative to Parent's Font Size)

Relative to the **current element's or parent's** font size. It compounds, which can be confusing.

```css
.parent     { font-size: 16px; }
.child      { font-size: 1.5em; }   /* 24px */
.grandchild { font-size: 1.5em; }   /* 36px — compounds! */
```

**Use for:** Padding/margin relative to the element's own font size (e.g., button padding that scales with button text).

---

#### `vh` — Viewport Height

`1vh = 1%` of the visible browser window's height. `100vh = full screen height`.

```css
.hero { height: 100vh; }
```

**Use for:** Full-screen sections, hero banners, modals.

---

#### `vw` — Viewport Width

`1vw = 1%` of the browser window's width. `100vw = full screen width`.

```css
.banner { width: 100vw; }
```

**Use for:** Full-width banners, fluid typography.

---

### The Golden Rules

| Purpose                            | Preferred Unit                  |
|------------------------------------|---------------------------------|
| Font sizes                         | `rem` (accessible, consistent)  |
| Widths / layouts                   | `%` or `rem` with `max-width`   |
| Full-screen sections               | `vh` and `vw`                   |
| Borders, shadows                   | `px`                            |
| Component spacing relative to text | `em`                            |

---

### Code Example — Hero Section

```css
.hero {
  height: 100vh;
  width: 100%;
  max-width: 75rem;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  font-size: clamp(1rem, 2.5vw, 2rem);
  background: linear-gradient(135deg, #1e3a5f, #0f172a);
  color: white;
}
```

---

## Q6 — What is CSS Specificity and how does the Cascade work?

### What is Specificity?

When multiple CSS rules target the same element, **specificity** is the scoring system the browser uses to decide **which rule wins**. Think of it as a points system.

---

### Specificity Score Chart

| Selector Type                    | Score  | Example              |
|----------------------------------|--------|----------------------|
| Inline style                     | 1000   | `style="color: red"` |
| ID selector                      | 100    | `#intro`             |
| Class / Attribute / Pseudo-class | 10     | `.text`, `[type]`, `:hover` |
| Element / Pseudo-element         | 1      | `p`, `h1`, `::before` |
| Universal selector               | 0      | `*`                  |

Scores are calculated as `(inline, IDs, classes, elements)` — e.g., `#intro .text p` = `0, 1, 1, 1` = **111 points**.

---

### How the Cascade Works

"Cascading" means styles fall down from multiple sources and the browser resolves conflicts using these rules **in order**:

1. **`!important` declarations** — highest priority, overrides everything
2. **Specificity** — higher score wins
3. **Source order** — if two rules have equal specificity, the one that comes later in the code wins
4. **Inheritance** — some properties like `color` and `font-family` are inherited from parent to child

---

### What does `!important` do?

It forces a declaration to win regardless of specificity. But it's considered bad practice because:
- It breaks the natural cascade
- It makes debugging very hard
- You end up needing `!important` to override other `!important`s

```css
p { color: green !important; } /* wins even over inline styles */
```

---

### Code Example — Which Color Wins?

```html
<p id="intro" class="text">Hello</p>
```

```css
/* Rule 1 — Element selector — Specificity: 1 */
p { color: blue; }

/* Rule 2 — Class selector — Specificity: 10 */
.text { color: green; }

/* Rule 3 — ID selector — Specificity: 100 */
#intro { color: red; }
```

**Winner: `color: red`** — from `#intro` with a specificity score of 100.

Even though `color: blue` and `color: green` are set, the ID selector outranks both. If the ID rule didn't exist, green would win over blue.

---

## Q7 — Explain CSS Flexbox. How does it differ from block layout?

### Block Layout (The Old Way)

By default, block elements (`div`, `p`, `section`) stack **vertically**, one on top of another. Making things sit side by side or centering them required floats or hacks.

### Flexbox (The Modern Way)

When you add `display: flex` to a **container element**, its direct children become **flex items**. Flexbox is a **1-dimensional** layout system — it works along one axis at a time (either row or column).

---

### Core Flexbox Properties

#### `flex-direction`

Sets the **main axis** — the direction items flow.

```css
.container {
  display: flex;
  flex-direction: row;    /* default — left to right */
  /* flex-direction: column; — top to bottom */
}
```

#### `justify-content`

Controls alignment **along the main axis**.

```css
justify-content: flex-start;    /* items at the start (default) */
justify-content: flex-end;      /* items at the end */
justify-content: center;        /* items centered */
justify-content: space-between; /* equal space between items */
justify-content: space-around;  /* equal space around items */
```

#### `align-items`

Controls alignment **along the cross axis** (perpendicular to main axis).

```css
align-items: stretch;    /* default — items fill the container height */
align-items: center;     /* items centered vertically */
align-items: flex-start; /* items at the top */
align-items: flex-end;   /* items at the bottom */
```

> `justify-content` = main axis | `align-items` = cross axis

#### `flex-wrap`

By default, flex items fit on one line. `flex-wrap: wrap` lets them wrap to the next line.

```css
flex-wrap: wrap;   /* items wrap to new lines */
flex-wrap: nowrap; /* default — force one line */
```

#### `gap`

Sets the space between flex items.

```css
gap: 16px;
gap: 8px 16px; /* row-gap column-gap */
```

#### `flex: 1`

Tells the item to **grow and fill all available space equally** with other `flex: 1` items.

```css
.item { flex: 1; }
```

---

### Centering Perfectly with Flexbox

```css
.centered-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

---

### Code Example — Flexbox Navbar

```html
<nav class="navbar">
  <div class="logo">MyBrand</div>
  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Projects</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>
```

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 2rem;
  height: 64px;
  background: #0f172a;
  color: white;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
  color: #f97316;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav-links a {
  color: white;
  text-decoration: none;
  font-size: 0.95rem;
  transition: color 0.2s;
}

.nav-links a:hover {
  color: #f97316;
}
```

---

## Q8 — What are CSS Pseudo-classes and Pseudo-elements?

### Pseudo-classes (Single Colon `:`)

A **pseudo-class** targets an element based on its **state** or **position** — something that isn't reflected in the HTML markup itself but exists dynamically.

#### `:hover`

Applied when the user's mouse is over an element.

```css
button:hover {
  background-color: orange;
  cursor: pointer;
}
```

#### `:focus`

Applied when an element has keyboard or click focus. Critical for accessibility.

```css
input:focus {
  outline: 2px solid #f97316;
  border-color: #f97316;
}
```

#### `:nth-child()`

Targets elements based on their position among siblings.

```css
li:nth-child(2n) { color: blue; }  /* every even item */
li:nth-child(3)  { color: red; }   /* only the 3rd item */
li:nth-child(3n) { color: green; } /* every 3rd item */
```

#### `:not()`

Targets elements that do **not** match a given selector.

```css
button:not([disabled]) {
  background: #f97316;
}
```

---

### Pseudo-elements (Double Colon `::`)

A **pseudo-element** targets a **virtual part** of an element — something that doesn't exist as a real HTML element but the browser can create and style.

**Key difference:** Pseudo-classes are about **state**. Pseudo-elements are about **virtual content or parts**.

#### `::before` and `::after`

Insert virtual content **before** or **after** an element's content. The `content` property is **required** for them to appear.

```css
.featured::before {
  content: "★ ";  /* content property is required! */
  color: gold;
}
```

#### `::placeholder`

Styles the placeholder text inside `<input>` or `<textarea>` elements.

```css
input::placeholder {
  color: #9ca3af;
  font-style: italic;
}
```

---

### Code Example

```html
<button class="btn">Click Me</button>

<ul>
  <li class="featured">Design Patterns</li>
  <li>Clean Code</li>
  <li class="featured">Refactoring</li>
</ul>

<input type="text" placeholder="Enter your name..." />
```

```css
.btn {
  background: #1e3a5f;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn:hover {
  background: orange;
}

li.featured::before {
  content: "★ ";
  color: gold;
}

input::placeholder {
  color: #9ca3af;
  font-style: italic;
}
```

---

## Q9 — Explain CSS Transitions and Animations

### Transitions vs Animations — What's the Difference?

|                       | Transitions                               | Animations (`@keyframes`)              |
|-----------------------|-------------------------------------------|----------------------------------------|
| Needs a trigger?      | Yes (`:hover`, `:focus`, JS class change) | No — can play automatically on load   |
| Control over steps?   | No — just start → end                     | Yes — you define every keyframe        |
| Use case              | Simple state changes                      | Complex multi-step motion              |

---

### CSS Transitions

The `transition` shorthand takes four values:

```css
transition: property  duration  timing-function  delay;
transition: background 0.3s    ease              0s;
```

- **property** — which CSS property to animate (`all` or specific like `background`)
- **duration** — how long the transition takes (`0.3s`, `500ms`)
- **timing-function** — the speed curve:
  - `ease` — starts slow, speeds up, slows down (natural feel — default)
  - `ease-in` — starts slow, then fast (like accelerating)
  - `ease-out` — starts fast, then slows (great for dropdowns)
  - `linear` — constant speed (good for spinners)
- **delay** — wait before the transition starts

Multiple transitions on one element:

```css
transition: background 0.3s ease, transform 0.2s ease-out;
```

---

### CSS Animations with `@keyframes`

`@keyframes` lets you define a named animation with multiple steps.

```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

Apply it with the `animation` shorthand:

```css
.card {
  animation: fadeInUp 0.6s ease-out forwards;
  /*         name     dur  timing    fill-mode */
}
```

- **`animation-fill-mode: forwards`** — element stays at the final keyframe state after the animation ends. Without it, it snaps back.
- **`animation-iteration-count: infinite`** — makes the animation loop forever (great for loaders).

---

### Why Prefer `transform` and `opacity`?

Animating `transform` and `opacity` is **much faster** than animating `width`, `margin`, or `top` because:
- `transform` and `opacity` are handled by the **GPU** — smooth 60fps
- Animating `width` forces the browser to **recalculate layout** (reflow) for every frame — slow and janky

---

### Code Example — Card with Hover Lift and Fade-In

```html
<div class="card">
  <h2>Featured Article</h2>
  <p>This card smoothly lifts on hover and fades in on page load.</p>
</div>
```

```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  width: 320px;
  padding: 2rem;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  animation: fadeInUp 0.6s ease-out forwards;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 32px rgba(0, 0, 0, 0.15);
}
```

---

## Q10 — What is Responsive Web Design? Media Queries, CSS Variables, and Mobile-First

### Part A — Media Queries

A **media query** is a CSS rule that applies styles **only when certain conditions about the screen are true** — most commonly screen width.

```css
@media (condition) {
  /* CSS rules that only apply when condition is true */
}
```

#### Standard Industry Breakpoints

```css
/* Mobile: default styles (no media query needed in mobile-first) */

/* Tablet: 768px and above */
@media (min-width: 768px) { ... }

/* Laptop: 1024px and above */
@media (min-width: 1024px) { ... }

/* Desktop: 1280px and above */
@media (min-width: 1280px) { ... }

/* Large Desktop: 1536px and above */
@media (min-width: 1536px) { ... }
```

---

### Part B — Mobile-First Approach

**Mobile-first** means you write your **base CSS for small screens** and use `min-width` media queries to add or override styles for larger screens.

|                   | Mobile-First   | Desktop-First  |
|-------------------|----------------|----------------|
| Base styles for   | Small screens  | Large screens  |
| Media query type  | `min-width`    | `max-width`    |
| Industry standard | Yes            | No             |

**Why is mobile-first the industry standard?**

1. Over 60% of web traffic comes from mobile devices
2. Mobile users get only the essential CSS — better performance
3. Forces better design thinking — you prioritize content over decoration
4. Better progressive enhancement — you build up, not strip down

---

### Part C — CSS Variables (Custom Properties)

**CSS variables** let you store reusable values in one place and reference them throughout your stylesheet.

```css
/* Define variables in :root (globally available) */
:root {
  --color-primary: #f97316;
  --color-bg: #ffffff;
  --color-text: #111827;
}

/* Use them with var() */
body   { background: var(--color-bg); color: var(--color-text); }
button { background: var(--color-primary); }
```

#### Fallback values

```css
color: var(--color-primary);           /* uses variable; if undefined, no value */
color: var(--color-primary, #f97316);  /* uses variable; if undefined, uses #f97316 */
```

#### JavaScript can read and change CSS variables

```js
const root = document.documentElement;

// Read a CSS variable
const primary = getComputedStyle(root).getPropertyValue('--color-primary');

// Change a CSS variable (triggers instant re-render sitewide)
root.style.setProperty('--color-primary', '#10b981');
```

#### `@media (prefers-color-scheme: dark)`

Detects whether the user has set their OS to dark mode.

```css
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #0f172a;
    --color-text: #f1f5f9;
  }
}
```

---

### Code Example — Design System with Dark Mode and Mobile-First

```css
/* Root design system — light mode defaults */
:root {
  --color-bg: #ffffff;
  --color-surface: #f8fafc;
  --color-text: #111827;
  --color-text-muted: #6b7280;
  --color-primary: #f97316;
  --color-primary-hover: #ea6c0c;
  --color-border: #e5e7eb;

  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
  --font-size-xl: 1.5rem;
  --font-size-2xl: 2rem;

  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --space-2xl: 4rem;

  --container-max: 75rem;
  --border-radius: 8px;
}

/* Dark mode — manual toggle via [data-theme="dark"] */
[data-theme="dark"] {
  --color-bg: #0f172a;
  --color-surface: #1e293b;
  --color-text: #f1f5f9;
  --color-text-muted: #94a3b8;
  --color-primary: #fb923c;
  --color-primary-hover: #f97316;
  --color-border: #334155;
}

/* Dark mode — OS preference (auto) */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #0f172a;
    --color-surface: #1e293b;
    --color-text: #f1f5f9;
    --color-text-muted: #94a3b8;
    --color-primary: #fb923c;
    --color-border: #334155;
  }
}

/* Base styles — mobile first */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: var(--color-bg);
  color: var(--color-text);
  font-size: var(--font-size-base);
  line-height: 1.6;
  font-family: system-ui, sans-serif;
  transition: background 0.3s ease, color 0.3s ease;
}

.container {
  width: 100%;
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-md);
}

.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  padding: var(--space-md);
  margin-bottom: var(--space-md);
}

.grid {
  display: flex;
  flex-direction: column;
  gap: var(--space-md);
}

h1 { font-size: var(--font-size-xl); }
h2 { font-size: var(--font-size-lg); }

button {
  background: var(--color-primary);
  color: white;
  border: none;
  border-radius: var(--border-radius);
  padding: var(--space-sm) var(--space-lg);
  cursor: pointer;
  font-size: var(--font-size-base);
  width: 100%;
  transition: background 0.2s ease;
}

button:hover { background: var(--color-primary-hover); }

/* Tablet — 768px and above */
@media (min-width: 768px) {
  .container { padding: 0 var(--space-xl); }
  .card      { padding: var(--space-lg); }

  .grid {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .grid > * { flex: 1 1 calc(50% - var(--space-md)); }

  h1     { font-size: var(--font-size-2xl); }
  button { width: auto; }
}

/* Desktop — 1024px and above */
@media (min-width: 1024px) {
  .container { padding: 0 var(--space-2xl); }
  .grid > *  { flex: 1 1 calc(33.33% - var(--space-md)); }
  h1         { font-size: clamp(2rem, 3vw, 3rem); }
}
```

---

