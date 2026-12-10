# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

There is no package.json, build step, linter, or test suite. Serve the repo root with a static server and check changes in a browser:

```sh
python -m http.server 8000   # http://localhost:8000
```

Opening `index.html` via `file://` does not work fully: browsers block the `fetch` of `cat-facts.json`.

## Architecture

The whole app is `index.html`: a single React class component (`App`) in an inline `<script type="text/babel">`, compiled in the browser. `cat-facts.json` is a flat array of strings loaded on mount. Photos come from The Cat API (`/v1/images/search`, no API key), which returns JSON containing the image URL, so it can't be used directly as an `<img src>`.

Dark mode lives in `App` state and selects between two module-level MUI themes. The choice is persisted in `localStorage` under `darkMode`, falling back to the OS `prefers-color-scheme`.

## Constraints from the pinned CDN versions

- **No modules.** Libraries are UMD globals (`React`, `ReactDOM`, `MaterialUI`); `import` won't work. Add MUI components to the `const { ... } = MaterialUI` destructuring at the top of the script.
- **Material UI 4.4.0** (v4 API, not `@mui/material`): use `createMuiTheme` and `palette.type`. This UMD bundle exports `ThemeProvider` as `MuiThemeProvider`, hence the alias.
- **Babel standalone 6** with its default presets: newer syntax such as `<>` fragments, optional chaining, object spread, and class properties fails to compile, leaving a blank page. This is why handlers are bound in the constructor.
- **React 16.8.6**: hooks are available, but mounting uses `ReactDOM.render`, not `createRoot`.
- Icons use the Material Icons web font (`<Icon>name</Icon>`); `@material-ui/icons` is not loaded.

The README embeds light and dark screenshots from `docs/`; they go stale when the UI changes visibly.
