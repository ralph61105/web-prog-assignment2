# Wadi: Responsive Landing Page

Assignment 2: a landing page for Wadi, a made-up hiking app for trails in
Lebanon. The page is built mobile-first with CSS Grid for the sections and
Flexbox for the content inside them.

## How to run

Open `index.html` in a browser. No packages, build tools, or JavaScript are
needed.

## Sections

1. Header with the logo and navigation
2. Hero with the main message, two buttons, and a few numbers
3. Features (four cards)
4. Popular trails (three cards with a difficulty tag)
5. How it works (three steps)
6. Download call to action
7. Footer

## Layout

- **Grid:** `.page` is a grid with `grid-template-areas`. On phones every
  section is one row in one column. From 1024px the grid has two columns,
  and "How it works" sits next to the download section.
- **Flexbox:** the nav bar, hero, button groups, stats, card rows, steps,
  and footer all use Flexbox. Cards stack in a column on phones and become
  rows from 600px.
- **Mobile-first:** the base styles are for small screens. The two media
  queries use `min-width` (600px for tablets, 1024px for desktops).

## Design system

All colors are custom properties in `:root`, named by role (`--surface`,
`--brand`, `--text`, `--muted`, `--accent`, ...). Spacing uses a scale from
`--space-1` (0.25rem) to `--space-7` (4rem). Headings use Georgia and the
body uses Arial. Buttons and cards have a 200ms hover transition.

`style.css` is ordered as: design tokens, base styles, page grid,
components, then media queries.

## Screenshots

- `screenshots/mobile.png`: the full page at 390px wide
- `screenshots/desktop.png`: the full page at 1440px wide

## Files

- `index.html`: the page content
- `style.css`: all the styles
- `images/mountains.svg`: the hero illustration
- `screenshots/`: mobile and desktop screenshots
