# Beginner code notes - PE6 CSS and Flexbox

Use these notes to study, then practice explaining the ideas in your own words. This page is a learning aid, not a substitute for completing The Odin Project lessons or activities.

## HTML page structure

- `<!doctype html>` selects modern HTML. The `lang="en"` attribute identifies the page language. The viewport `<meta>` lets a phone use its real device width instead of shrinking a desktop-sized page.
- `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` describe meaningful areas of the page. The single main `<h1>` states the page's topic.
- A link such as `href="#how-it-works"` jumps to the element whose `id` is `how-it-works`. This is why buttons can guide visitors to another section without JavaScript.
- The `<link rel="stylesheet" href="styles.css">` connects the HTML to the separate CSS file.

## The cascade and reusable CSS

- CSS rules select elements and give them declarations such as `color` or `padding`. More specific rules and later rules can override earlier rules; this is the cascade.
- `:root` stores reusable colors and fonts such as `--forest` and `--cream`. `var(--forest)` reuses the same color so one change updates multiple parts consistently.
- `* { box-sizing: border-box; }` makes width calculations easier because padding and borders fit inside the declared size.
- The page uses a serif display font for large headings and a system sans-serif stack for body copy. If those fonts are unavailable, the browser uses a fallback.

## Flexbox in this project

- `display: flex` creates a flexible row or column. The hero begins as a row, so the text and image sit side-by-side on desktop.
- `align-items` controls alignment across the cross axis. `justify-content` distributes items along the main axis. The main axis depends on whether `flex-direction` is `row` or `column`.
- `gap` adds space between flex items without adding margins to every child.
- `flex: 1 1 48%` is shorthand for grow, shrink, and basis. The hero copy can grow, can shrink when space gets tight, and starts near 48% of the row.
- The feature cards use a wrapping flex row at larger widths. At the narrow-screen breakpoint, the direction changes to a column so cards stack.

## Responsive and accessible behavior

- `@media (max-width: 800px)` and `@media (max-width: 560px)` apply layout changes only when the viewport is narrow enough.
- `clamp()` lets some sizes scale smoothly while keeping a minimum and maximum. Fixed `max-width` values stop paragraphs from becoming overly long on wide screens.
- The skip link lets keyboard users bypass repeated navigation. `:focus-visible` provides a clear keyboard outline. Image alt text describes the photo, while decorative icons use `aria-hidden="true"` so they do not add noise.
- The `prefers-reduced-motion` query turns off smooth scrolling and transitions for people who request less motion.
- The page uses local relative image paths, so the same links work when the folder is hosted at the root of GitHub Pages.

## How to experiment

Open `index.html`, or run `python -m http.server 8000` from this folder and visit `http://localhost:8000`. In the browser inspector, change the viewport from desktop width to 390 px. Try changing `flex-direction`, `gap`, or a color variable, then reload and observe the result. Explain what the main axis is before and after you change `flex-direction`.
