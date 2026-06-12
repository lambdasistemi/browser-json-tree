# browser-json-tree — agent guide

## What this repo is

`browser-json-tree` is a PureScript library that renders a
`Data.Argonaut.Core.Json` value as a collapsible
`Halogen.HTML.HTML` tree, with native `<details>` fold state, a
CAD-style array index bracket, a pluggable string-leaf link resolver
(Cardano txid / txin / address / policy id by default, linked to
`cardanoscan.io`), and a small document-level click/copy behaviour
shim. It ships two consumption paths: PureScript/Halogen apps call
`JsonTree.render` directly; vanilla JS apps import the bundled ES
module `dist/browser-json-tree.js` (built from `JsonTree.JS`). The
self-contained stylesheet `dist/json-tree.css` is themable via
`--jt-*` custom properties.

## How to work here

All commands run inside the Nix dev shell (`nix develop`), which
provides `purs`, `spago`, `purs-tidy`, `esbuild`, `nodejs`, `mkdocs`,
and `just`. The `justfile` wraps every task:

- Build (compile-check): `just build` (`spago build`)
- Lint formatting: `just lint` (`purs-tidy check 'src/**/*.purs'`)
- Format in place: `just format`
- JS bundle: `just js-bundle` → `dist/browser-json-tree.js`
- Example app bundle: `just example`
- Docs site: `just docs` → `./_site`
- Full CI mirror: `just ci` (`nix flake check --no-eval-cache`)

There is no test suite. Verification is build-based: `nix flake check`
builds the library, the JS bundle, the example app, and the docs site,
and runs the `purs-tidy` lint gate. Releases are tag-driven
(`v*` tags); `spago.yaml`'s `publish.version` is the source of truth
and `scripts/release/check-version-consistency` enforces tag ⇄
`spago.yaml` ⇄ `CHANGELOG.md` agreement.

This is a docs/library repo: keep diffs scoped, do not invent features,
and verify any documented command, flag, or type against the source.

## Skills

Activatable procedures live under `skills/`. Load the one whose
description matches your task.

- `skills/browser-json-tree-guide/` — how the repo is laid out, how to
  build/test/run it, where the renderer / resolver / behaviour logic
  lives, how to use the PureScript and vanilla-JS surfaces, and where
  the answers to common user questions live.
