# CLAUDE.md

Static one-page homepage for https://hyojun.me, served by GitHub Pages from `main`.
No build step: `index.html` (markup, data, JS) and `static/index.css`.

Design intent, content rules and past mistakes are in the development guide.
Read it before changing layout, copy or styles:

@docs/development-guide.md

## Commands

- Preview: serve the repo root with any static server, e.g. `python3 -m http.server`.
  - Paths are relative, so it also works under a sub-path.
- Deploy: push to `main`; GitHub Pages publishes in about a minute.
  - `origin` is HTTPS without stored credentials; push over SSH: `git push git@github.com:devinjeon/devinjeon.github.io.git main`
  - Check the build: `gh api repos/devinjeon/devinjeon.github.io/pages/builds/latest`

## Checks before finishing

- View the page at desktop width and at 375px, in both light and dark themes.
- Exercise Writing "Show more" and "Show less", and the Directed toggle.
- If `static/index.css` changed, bump `?v=` on its link in `index.html`.

## Conventions

- Content lives in the `TEXT`, `TALKS`, `DIRECTED` and `WRITING` arrays in `index.html`.
- Every outbound link needs a unique `data-event` label.
- Keep `README.md` to a few lines; details belong in `docs/`.
