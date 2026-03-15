# AGENTS.md

## Cursor Cloud specific instructions

This is a **Simple 8-bit Assembler Simulator** — a purely client-side browser app (AngularJS 1.3.10 + Bootstrap 3.3.2 from CDN). There is no backend, database, or Docker.

### Key commands

| Task | Command |
|---|---|
| Install deps | `npm install` |
| Lint (JSHint) | `npx grunt jshint` |
| Build (lint + concat + minify) | `npx grunt` |
| Watch (auto-lint + concat on save) | `npx grunt watch` |
| Serve locally | `npx http-server -p 8080` (or any static file server) |

### Notes

- `grunt-cli` is not listed in `package.json` devDependencies — if `npx grunt` fails, run `npm install --save-dev grunt-cli` first.
- The pre-built `assets/asmsimulator.js` and `assets/asmsimulator.min.js` are committed; the app can be served without rebuilding.
- AngularJS and Bootstrap CSS are loaded from CDNs at runtime, so internet access is needed for the app to fully render.
- The output area starts at memory address 232 (0xE8). Writing ASCII values to addresses 232–255 renders characters in the Output panel.
