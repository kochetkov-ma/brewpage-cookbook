---
paths: ["**/*"]
last_updated: "2026-12-25"
update_every: 7d
---

[DICT: SB=site-builder, CA=cookbook-author, IE=interactive-engineer, lib=shared/js/lib module, theme=CSS-variables tokens file, host=DOM mount selector]

# Site architecture -- shared-lib + theme-as-a-file

Read before scaffolding or extending ANY recipe. Use static HTML, vanilla ES modules and hand-written CSS under `shared/css/` (`base.css`, one theme file, one stylesheet per section). No framework, bundler or build step.

The RAG Guide 3-variant prototype established this model. For the live Atlas site in `recipes/rag-guide/`, follow `recipes/rag-guide/AtlasMD.md`.

## 1. Core model -- one shared lib, theme is one file

| Principle | Detail |
|-----------|--------|
| Shared lib | One `shared/` library (css + components + js + data) per recipe. Never fork per page or variant. |
| Theme | ONE `shared/css/themes/<name>.css` per theme. Same `:root` tokens, different VALUES only. |
| Swap | Change only the target page's theme `<link>`. Prototype variant `index.html` files MUST otherwise match, including the `base.css` link and page-glue `<script>`. |
| Shared base | Never copy/fork `base.css` per theme. Prototype themes: `ink.css` (dark), `paper.css` (light), `blueprint.css`. |

## 2. CSS contract -- structure vs tokens

| Layer | Owns | Forbidden |
|-------|------|-----------|
| `shared/css/base.css` | layout, container, component shells + utility classes (`.site-header`, `.card`, `.diagram-host`, `.timeline`, `.search-box`, `.popover`, `.term`, `.node`/`.edge`, `.stack`, `.visually-hidden`, `.skip-link`, `.js-only`/`.no-js-only`) | NO literal color / size / font / duration -- color/space/motion come via `var(--...)` ONLY |
| `shared/css/themes/<name>.css` | the VALUES for the full token set on `:root` | NO structure, NO selectors beyond `:root` |

Token namespace each theme MUST supply (full list in `base.css` header): color `--c-bg --c-surface --c-surface-2 --c-text --c-text-muted --c-border --c-link --c-link-hover --c-focus --c-accent-1..4 --c-accent-1-soft..4-soft`; space `--sp-0..6`; radius `--radius-sm/md/lg`; type `--font-body --font-mono --fs-0..4 --lh-tight --lh-body --fw-normal --fw-bold`; border `--bw-1/2`; shadow `--shadow-1/2`; motion `--dur-1/2 --ease-1`; layout `--container-max`. SVG node/edge color comes from theme accents only (`.node--accent-N { stroke: var(--c-accent-N) }`).

## 3. HTML -- minimal semantic, partials are source of truth

- Minimal semantic HTML: real landmarks (`header`/`nav`/`main`/`footer`), headings, `figure`/`figcaption`. No div-soup, no noise, no inline styles, class hooks only.
- `shared/components/` holds the canonical partials and is excluded from publication. Inline `header.html` and `footer.html` on every page, plus `nav.html`, `drilldown-host.html` and `search-box.html` where used.
- Host contract carried on the markup via `data-*`: `data-component="<name>"` (lib mount target), `data-slot="<name>"` (sub-region: `nav`/`svg`/`toolbar`/`results`/`anim`), plus `data-*-src` for the data path. Page glue finds hosts by these selectors.

## 4. JS -- single-responsibility lib + page glue

| Tier | Path | Contract |
|------|------|----------|
| lib | `shared/js/lib/<name>.js` | one responsibility per module; each exports the factory `export function init(rootEl, config) { ...; return { destroy() {} }; }` (a renderer may also return `render(step)`). No global state; IE owns internals. |
| page glue | `shared/js/pages/<page>.js` | SB scaffolds the site. After scaffolding, `recipe-site-architect` owns wiring. Load as `<script type="module">`. Import required lib modules, find hosts by documented selectors, call `init(host, config)`, collect instances and call `destroy()` on `pagehide`. Set `document.documentElement.classList.add("has-js")` to flip `.js-only`/`.no-js-only`. |

Prototype modules + mounts: `dom.js` (DOM/fetch-json helpers), `a11y.js` (focus, roving-tabindex, live region, reduced-motion query), `i18n.js` (active-lang labels), `drilldown.js` (`[data-component="drilldown-host"]`), `timeline.js` (`.timeline`), `process-anim.js` (one worked-example step in `[data-slot="anim"]`), `glossary.js` (`[data-term]`/`.term` over `document.body`), `search.js` (`[data-component="search-box"]`). All 3 prototype variants share `pages/landing.js`. The single stage page uses `pages/stage.js`. See `recipes/rag-guide/AtlasMD.md` for the live module map.

## 5. Diagrams + motion

| Rule | Detail |
|------|--------|
| Inline SVG only | Diagrams are hand-written inline SVG with `.node`/`.edge`/`.node__label` class hooks. NO diagram library. |
| transform/opacity only | Animate transform + opacity only (compositor-safe). One rAF clock drives sequencing (timeline.js). |
| Gated motion | Run animation only when on-screen (IntersectionObserver) AND `prefers-reduced-motion: no-preference`. Reduced-motion => manual stepper over the SAME DOM (snap to end state, identical markup). |
| No-JS degradation | Each host includes a meaningful static inline-SVG/flat schematic + full prose in `.no-js-only` and a live mount in `.js-only`. The page MUST work without JS. For recipe edits, check every affected page with JS enabled and disabled. |

## 6. Content -- md-as-source, agent-rendered static (strategy A)

- `content/<lang>/*.md` (e.g. `content/ru/`) is the sole editorial manuscript. CA hand-ports it into committed static HTML, the authored artifact. Keep both. No build step or runtime fetch of `.md`.
- Section hosts in the page wait as empty `<div data-content="<slug>">` until prose is ported in; the host is present (and the page valid) before content lands.

## 7. Data contracts (`shared/data/`)

| File | Type | Carries |
|------|------|---------|
| `diagram-data.js` | JS default export | C4 drill-down tree, keyed by stage; node `{ id, label, level(system\|container\|component), parent, children[], summary, "data-term"? }`; exactly one `level:"system"` root per stage. Schema in the file header. |
| `glossary.json` | JSON | term-key -> `{ ru, en }` definitions; referenced by `[data-term]`/`.term`. |
| `worked-example.json` | JSON | `{ doc, chunks[], vectors[], steps[] }`; step `{ id, kind(split\|embed\|store), caption, targets[], duration }`. |
| `nav.json` | JSON | `{ sections: [{ slug, title, href }] }` in display order. |

Rules: every contract documents its schema in-file. JSON files carry a `_schema` metadata block (purpose/shape/rules). Consumers MUST skip every `_`-prefixed key. Do not rename fields without a PR note so CA/IE match without guessing.

## 8. i18n-ready

- `i18n.js` holds an active-lang store, EN default (`<html lang="en">`; RU through the toggle or `?lang=ru`). Labels are data-driven (glossary + data contracts carry `{ ru, en }`); prose hooks via `[data-term]`.
- "i18n-ready" = the data + lang store exist and consumers resolve by active lang. Full EN page-doubling is a later build-out, NOT required for ready state.

## 9. Dependencies + versions

Prefer ZERO CDN dependencies. Load unavoidable third-party JS/CSS from a CDN at an EXACT `X.Y.Z` (`.../pkg@X.Y.Z/...`). Never `@latest`/caret/tilde/`@main`. Resolve + pin per `.claude/rules/versions.md`.

## 10. Folder layout (as built)

```
recipes/<slug>/
  index.html                        # recipe entry page
  *.html                            # additional pages as needed
  variants/<name>/index.html        # prototypes; only theme <link> differs
  content/<lang>/*.md               # editorial md source (manuscript)
  shared/
    css/
      base.css                      # structure + components, vars only for color/space/motion
      <section>.css                 # one stylesheet per section
      themes/<name>.css             # ONE tokens file per theme
    components/*.html               # copy-in HTML partials (source of truth)
    data/                           # diagram-data.js, glossary.json, worked-example.json, nav.json
    js/
      lib/*.js                      # single-responsibility modules (init factory)
      pages/*.js                    # page glue (wires lib onto hosts)
```

Each `recipes/<slug>/` supplies a static BrewPage multi-file site. No build or `dist/`. `release-engineer` owns the [publish pipeline](../../docs/cookbook-architecture.md). When recipe files or `.brewpageignore` change, verify the filtered set includes all required assets. Before zipping, require 1-99 files, < 20 MB total and < 5 MB per file. Check each run's `staged files=...` output for count and sizes. See [CLAUDE.md, section 5](../../CLAUDE.md#5-stack-simplest-plain-html-no-build-step) for platform caps, including the video exception.

## 11. HOW-TO playbook

| Task | Steps |
|------|-------|
| Add a section | CA writes `content/<lang>/<slug>.md` and hand-ports it to a `<section>`/`<div data-content="<slug>">` host. Add `{ slug, title, href }` to `nav.json`. For interactivity, `recipe-site-architect` wires the page-glue module. |
| Add interactivity | IE adds `shared/js/lib/<name>.js` exporting `init(rootEl, config) { return { destroy() {} } }`. CA/SB add host markup with `data-component`/`data-slot`. After scaffolding, `recipe-site-architect` imports and instantiates the module in page glue on the documented selector. CA describes each interaction in prose and names the host selector, config and data source in its [HTML-comment brief](content.md#recipe-content-essentials) at the insertion point. Only IE implements interactive JS. |
| Add a theme | Copy `shared/css/themes/<name>.css`, change ONLY token values, save as `themes/<new>.css` and switch the target page's theme `<link>`. Never touch `base.css`. |
| Add a prototype variant | Copy a variant `index.html` and change ONLY its theme `<link>`. Keep the `base.css` link and page-glue `<script>` identical. |
