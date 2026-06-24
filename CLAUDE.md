# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static personal portfolio site for S M Raihan Azim, hosted on GitHub Pages at `rizvi322.github.io`. There is no build pipeline or package manager — everything runs client-side in the browser.

## Development

**To preview the site locally**, serve it with any static file server from the project root:

```bash
python3 -m http.server 8080
# or
npx serve .
```

The site requires a local server (not `file://`) because it uses `fetch()` to load templates and data.

**CSS compilation** — `css/main.css` is compiled from `css/main.scss`. Edit the SCSS and recompile:

```bash
sass css/main.scss css/main.css
```

There are no tests, no linting scripts, and no `package.json`.

**Code style**: single quotes (enforced by `.prettierrc`).

## Architecture

The rendering pipeline works as follows:

1. `js/main.js` — entry point. Fetches `assets/data.json` and the GitHub API (`/users/rizvi322`), merges the data, then calls Twig.js to render `templates/index.twig` into `#container`.
2. `templates/index.twig` — root layout. Includes fragment templates from `templates/fragments/`.
3. After the Twig template renders, `js/ui.js` is injected into the DOM (only once). It handles all post-render interactivity: hamburger menu, theme toggle, IntersectionObserver animations, and Markdown loading.

**Data flow:**
- Profile name and avatar come from the GitHub API; all other content (bio, experience, education) comes from `assets/data.json`.
- GitHub API responses are cached in `localStorage` via lscache and expire daily.
- Experience entries with an `expFile` field in `data.json` load their content from `assets/markdowns/<filename>.md` and render it via Showdown.js. Entries without `expFile` use the `responsibility` string directly.

**Theme system:** Dark/light mode is toggled by setting `data-theme="dark"` on `<body>`. The preference is persisted in `localStorage`.

**CSS structure:** `css/main.scss` imports fragments in order: `_variables`, `_top`, `_site-menu`, `_main`, `_footer`. The `_variables.scss` file defines the color palette (`$bg_color_1`–`5` for the animated experience card gradients) and font variables.

## Key Constraints

- All JS is wrapped in IIFEs to avoid polluting the global scope.
- `ui.js` is loaded dynamically after template render, not in `index.html`, because it queries DOM elements that don't exist until Twig renders.
- The site has no router — it is a single scrollable page with anchor-link navigation (`#home`, `#experience`, `#education`, `#about`).
- Mobile breakpoint is `max-width: 1024px`; desktop is `min-width: 1025px`.
