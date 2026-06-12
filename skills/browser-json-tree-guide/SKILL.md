---
name: browser-json-tree-guide
description: >-
  Guide for working in the lambdasistemi/browser-json-tree repository — a
  PureScript + Halogen library that renders a Data.Argonaut.Core.Json value
  as a collapsible JSON tree. Load when a task mentions browser-json-tree,
  JsonTree.render / renderWith / Config / LinkSpec / defaultConfig,
  JsonTree.Cardano.resolve, JsonTree.Behaviour.install, JsonTree.JS
  mount / mountFromString, the dist/browser-json-tree.js ES module bundle,
  dist/json-tree.css or its --jt-* theming variables, the .v-txid / .v-txin
  / .v-addr / .v-policy / .v-copy / .v-key-toggle / .v-sep-toggle CSS
  classes, cardanoscan link resolution for Cardano txids/txins/addresses/
  policy ids, the CAD-style array index bracket, spago build / spago bundle,
  the just build / lint / js-bundle / example / docs / ci recipes, the
  mkdocs docs site, or release/version-consistency questions. Also load when
  asked how to embed, theme, configure, or extend this JSON tree renderer.
---

# browser-json-tree guide

A typed Halogen renderer for `Data.Argonaut.Core.Json` plus a small
JS behaviour shim. Four source modules, one FFI file, one stylesheet.

## Repository map

| Path | Purpose |
| --- | --- |
| `src/JsonTree.purs` | The renderer: `render`, `renderWith`, `Config`, `LinkSpec`, `defaultConfig`. Walks a `Json` via `caseJson` and emits `Halogen.HTML`. |
| `src/JsonTree/Cardano.purs` | Default string-leaf resolver `resolve` + detectors `isTxidHex`, `isBech32Addr`, `isPolicyHex`, `parseTxin`, `shortHex`, `shortAddr`. |
| `src/JsonTree/Behaviour.purs` | `install :: Effect Unit` — a foreign import. |
| `src/JsonTree/Behaviour.js` | The actual click / dblclick / copy DOM handlers. |
| `src/JsonTree/JS.purs` | Vanilla-JS adaptor: `mount`, `mountFromString`, `install` (bundle entry module). |
| `dist/json-tree.css` | Canonical, self-contained stylesheet; theme via `--jt-*` variables. |
| `examples/` | Standalone Halogen demo app (`Main.purs`, `Samples.purs`). Also an end-to-end smoke. |
| `docs/` + `mkdocs.yml` | MkDocs Material site (index, demo, installation, usage, architecture, theming, api). |
| `nix/project.nix`, `nix/apps.nix`, `flake.nix` | Build derivations: `library`, `jsBundle`, `example`, `docsSite`, `lint`. |
| `scripts/release/` | `check-version-consistency`, `get-spago-version`, `extract-notes`, `plan`. |

## Build, test, run

Work inside `nix develop`. Commands (all wrapped by the `justfile`):

```sh
just build       # spago build — compile-check the library (no bundle)
just lint        # purs-tidy check 'src/**/*.purs'
just format      # purs-tidy format-in-place (src + examples)
just js-bundle   # spago bundle --module JsonTree.JS --outfile dist/browser-json-tree.js
just example     # bundle the examples/ Halogen app
just docs        # build the full mkdocs site into ./_site
just ci          # nix flake check --no-eval-cache (full local CI mirror)
```

There is **no test suite** — verification is build-based via
`nix flake check` (library + jsBundle + example + docsSite + lint).
`dist/browser-json-tree.js` and the docs `assets/` are git-ignored
build artefacts; only `dist/json-tree.css` is source-tracked.

## Navigating the code

- **Rendering entry point:** `JsonTree.render = renderWith defaultConfig`;
  `renderWith = renderValue`. `renderValue` (`src/JsonTree.purs`) is the
  six-way `caseJson` dispatch over null / bool / number / string / array
  / object. Compound (non-empty) nodes render inside `<details>`; leaves
  render inline.
- **Config knobs:** `Config = { initiallyOpen, hideEmpty, resolveString }`.
  Defaults: `initiallyOpen=false`, `hideEmpty=true`,
  `resolveString=JsonTree.Cardano.resolve`. `hideEmpty` drops `null`/`[]`/`{}`
  object entries; `initiallyOpen` sets the `open` attribute.
- **String resolution:** `JsonTree.Cardano.resolve` checks, in order,
  txid (64-char lowercase hex) → txin (`<txid>#<ix>`) → address
  (`addr1…`) → policy id (56-char lowercase hex), each mapped to a
  `cardanoscan.io` URL. Returning `Nothing` yields a plain `.v-str` leaf.
- **Behaviour:** `src/JsonTree/Behaviour.js` — `handleClick` (one-level
  toggle, cascade-close), `handleDblClick` (recursive expand),
  `handleCopyClick` (capture-phase `.v-copy` clipboard write +
  `.v-copy--ok` flash). Summary handlers filter on `.v-key-toggle` /
  `.v-sep-toggle`.
- **CSS contract:** the class taxonomy is documented at the top of
  `dist/json-tree.css` and in `docs/usage.md`; theming variables are in
  `docs/theming.md`.

## Using browser-json-tree

**PureScript / Halogen** — render directly, install once:

```purescript
import JsonTree as JsonTree
import JsonTree.Behaviour as Behaviour

main = HA.runHalogenAff do
  body <- HA.awaitBody
  _ <- runUI rootComponent unit body
  H.liftEffect Behaviour.install

view someJson =
  HH.div [ HP.class_ (HH.ClassName "json-tree-wrapper") ]
    [ JsonTree.render someJson ]
```

**Custom resolver** — override `resolveString`:

```purescript
import JsonTree (Config, LinkSpec, defaultConfig, renderWith)

myConfig :: Config
myConfig = defaultConfig { resolveString = \s -> Nothing }  -- plain text leaves
```

`LinkSpec = { cls :: String, href :: String, short :: String }`; the
`cls` you return becomes the `<a>` class so you can style it.

**Vanilla JavaScript** — import the bundled ES module:

```html
<link rel="stylesheet" href="./json-tree.css" />
<div id="tree" class="json-tree-wrapper"></div>
<script type="module">
  import { mount, install } from "./browser-json-tree.js";
  install();
  mount(document.getElementById("tree"), { hello: "world" });
</script>
```

`mountFromString(el, jsonText)` parses first and throws a JS `Error` on
bad input. The JS surface always uses the default `Config` — for a
custom resolver, render through PureScript instead.

## Answering questions

- **"What does it do / what is it?"** → README "What is this", or
  `docs/index.md`. It is a JSON-tree renderer, not a generic JSON
  viewer framework.
- **"How do I install / add it?"** → `docs/installation.md` (PureScript
  spago `extraPackage` at tag `v0.2.0`, or the JS bundle / CSS from the
  GitHub Release).
- **"How do I configure / use it?"** → `docs/usage.md` and
  `docs/api.md`; the `Config` type and class taxonomy live there.
- **"How do I theme it?"** → `docs/theming.md` (the `--jt-*` variable
  surface and worked light/dark + Material examples).
- **"How does it fit together / how is it built?"** → `docs/architecture.md`
  (module layout, render pipeline, build outputs).
- **"What Cardano shapes are linked?"** → `src/JsonTree/Cardano.purs`
  (txid / txin / address / policy id → cardanoscan).
- **"What's the latest version / what changed?"** → `CHANGELOG.md` and
  `spago.yaml` `publish.version` (currently `0.2.0`).
- Always confirm a claim against the source before stating it; the docs
  are kept code-accurate but the code is the source of truth.
