# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project overview

This repository is a simple static landing page for "Mestre Camp", built with plain HTML and CSS only. There is no build step, framework, or backend; the browser is the runtime.

- Entry point: `index.html` (Portuguese `pt-BR` content)
- Global styles: `styles.css`
- No JavaScript, bundler, or package manager configuration is present.

## Code structure and architecture

### HTML layout (`index.html`)

The HTML uses semantic sections and class names that map directly to CSS rules:

- `<header class="hero">` — Hero section with main title, marketing copy, and primary call-to-action button linking to the sign-up area (`#inscricao`).
- `<main>` — Main content, with three key sections:
  - `section#sobre.section` — "Sobre o Mestre Camp" description block (high-level explanation of the camp experience).
  - `section.section.highlights` — Three-column (on larger screens) highlights grid describing trails, workshops, and "conexão real".
  - `section#inscricao.section.cta` — Call-to-action section containing an email capture form (`.cta-form`) with `nome` and `email` fields.
- `<footer class="footer">` — Simple footer with copyright text.

Anchors and IDs are coordinated so that the hero button scrolls to the CTA form via `href="#inscricao"`.

### Styling and layout (`styles.css`)

All visual design and layout are centralized in `styles.css`:

- Global reset: universal selector (`*`) resets margin/padding and sets `box-sizing: border-box`.
- Body theme: dark background (`#0b1120` / `#020617`), system UI font stack, and light text colors.
- `.hero` and `.hero-content`:
  - Full-width hero with minimum viewport height (`min-height: 70vh`), flexbox centering, and gradient background (linear + radial) to create a glowing top highlight.
  - Text is centered with constrained width via `.hero-content p { max-width: 32rem; margin: 0 auto; }`.
- `.btn-primary`:
  - Reusable primary button style used both for the hero CTA link and the form submit button.
  - Capsule shape (large `border-radius`), green accent background, and hover state with translation and box shadow.
- `.section`:
  - Shared container for all main sections: centers content, constrains max width to `960px`, and applies consistent padding.
- `.highlights` and `.highlight`:
  - CSS Grid layout with `repeat(auto-fit, minmax(220px, 1fr))` for a responsive card grid.
  - Each `.highlight` card uses rounded corners and a semi-transparent border to stand out on the dark background.
- `.cta` and `.cta-form`:
  - `.cta` centers text; `.cta-form` stacks inputs on small screens and switches to a horizontal layout on wider screens via a media query.
  - Inputs styled to match the dark theme with pill-shaped fields and subtle placeholder coloring.
- `.footer`:
  - Centered, small text with muted gray color on the same dark background as the main content.

A single media query at `@media (min-width: 640px)` adjusts hero padding and switches the `.cta-form` from column to row layout for better use of horizontal space on larger screens.

## Development workflow and commands

This project does not use a build tool, package manager, or test framework. Everything runs directly in the browser.

### Running the site locally

Common options to view the page while editing:

- Open `index.html` directly in a browser (double-click the file or use the browser's "Open file" option).
- Or, serve the directory with a simple static server from the project root:
  - Using Python (if installed):
    - On Python 3:
      - `python -m http.server 8000`
    - Then open `http://localhost:8000/` in a browser.

### Linting, formatting, and tests

No automated linting, formatting, or test tooling is configured in this repository. If you introduce tooling (e.g., HTML/CSS linters or a JS test runner), document the commands in this file alongside any new scripts.

## Notes for future changes

- Keep the language consistent with the existing content (`pt-BR`).
- When adding interactivity, prefer creating a dedicated JavaScript file (e.g., `main.js`) and linking it from `index.html` rather than embedding large script blocks inline.
- If the project grows into a multi-page or framework-based site, update this file with the new build, dev, and test commands, and describe any higher-level routing or component structure you introduce.
