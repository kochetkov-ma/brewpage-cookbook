---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Reference patterns

## Page glue

| Work | Copy from | Keep / trap |
|---|---|---|
| New chapter page glue | `recipes/rag-guide/shared/js/pages/what-rag.js::boot` | all 11 chapters start with site-version, prose-i18n (slug), site-search; wiring is copied per page, no shared bootstrap exists |
| Language toggle | `recipes/rag-guide/shared/js/pages/search.js::wireLangToggle` | wire it before any `if (!host) return`, else a missing host leaves the toggle dead; the block and `rewriteStaticText` are copied into all 12 glue files, so a fix goes to each |
| React to a language switch | `recipes/rag-guide/shared/js/lib/i18n.js::setLocale` | subscribers run first, the `lang:change` event second: update a module's language in `subscribe`, the drill camera re-renders on the event after it |
| Find a plate or drill host | `recipes/rag-guide/shared/js/pages/chunking.js::boot` | use `~=`: 3 pages put `plate drilldown-host` on one element and `=` finds nothing there, silently |
| Chapter progress that the map shows | `recipes/rag-guide/shared/js/pages/what-rag.js::CHAPTER_SLUG` | `progress.js` alone is session-only; persist in `onChange` with `setProgress` and `markDone`; only ids in `mainPath` count |

## Drill panels

| Work | Copy from | Keep / trap |
|---|---|---|
| Camera labels in two languages | `recipes/rag-guide/shared/js/pages/what-rag.js::labelsFor` | labels are read once at init: call `camera.setLabels` in the subscriber |
| Interactive module inside a drill panel | `recipes/rag-guide/shared/js/pages/assemble-context.js::destroyActiveModule` | `renderPanel` runs again on every open and every language switch: destroy the previous instance first and on pagehide |
| Animation that measures its panel | `recipes/rag-guide/shared/js/pages/chunking.js::renderPanel` | the panel is attached after `renderPanel` returns: mount in `requestAnimationFrame` and check `isConnected` |
| Panel markup | `recipes/rag-guide/shared/js/lib/drilldown-zoom.js::init` | needs an `h2`-`h4` or `[data-panel-heading]`, else focus stays behind; an inline panel is `role="group"` (three pages still set `dialog`, see Do not copy); only the focus-trapped modal in `recipes/rag-guide/why-rag.html` is a dialog |

## Lib modules

| Work | Copy from | Keep / trap |
|---|---|---|
| Build DOM | `recipes/rag-guide/shared/js/lib/dom.js::el` | plain props become DOM properties: `aria-*`, `role`, `data-*` go into `attrs`; in `svg()` plain props become attributes; `html` is raw innerHTML |
| Escape text for an HTML string | `recipes/rag-guide/shared/js/lib/code-highlight.js::escapeHtml` | the exported owner; or avoid the string with `el(..., { text })` |
| Text in the active language | `recipes/rag-guide/shared/js/pages/search.js::loc` | fall back to `en`, the primary language; many older resolvers fall back to `ru` |
| Module with its own language state | `recipes/rag-guide/shared/js/lib/vector-map.js::setLang` | reads the i18n store by default; `cost-calculator.js`, `eval-calculator.js` and `chunk-anim.js` default to `ru`, so always pass `lang` |
| Fetch a JSON contract | `recipes/rag-guide/shared/js/lib/dom.js::fetchJson` | revalidates by `no-cache`, so no query-string buster; guard a late resolve after `destroy` as `site-version.js` does |
| Stepped animation | `recipes/rag-guide/shared/js/lib/timeline.js::init` | give it `steps` and `render`; under reduced motion it applies only the last step once, so `render` at the end must set the full end state (see `process-anim.js`) |
| Reduced-motion check | `recipes/rag-guide/shared/js/lib/a11y.js::prefersReducedMotion` | single owner, 10 lib modules import it; no own `matchMedia` |
| Browser storage | `recipes/rag-guide/shared/js/lib/chapter-state.js::safeStorage` | probe once, degrade to no-op; keys start with `ragguide:`; a stored fraction never shrinks while `total` is unchanged, a new total overwrites it; `done` is final |

## Content and data

| Work | Copy from | Keep / trap |
|---|---|---|
| Edit chapter prose | `recipes/rag-guide/shared/js/lib/prose-i18n.js::init` | English lives in the page HTML, Russian in `prose-ru.js` under the same `data-pk`; a missing key silently shows English; then rebuild the search index |
| Prose leaf with inline tags | `recipes/rag-guide/shared/data/prose-ru.js` | `{ html }` for tags, `{ t }` for plain text: tags inside `t` show literally; never put `data-pk` on or around an interactive host |
| Prose section that search finds | `recipes/rag-guide/search.html` | the indexer matches `<h2 id="pr-..." data-pk="...">` with `id` as first attribute; any other order drops the section without an error |
| Chapter data module | `recipes/rag-guide/shared/data/vector-store.js` | default export imported by the glue, not a `data-*-src` fetch; shape and rules in the file header |
| Source text cut into chunks | `recipes/rag-guide/shared/data/embedding.js` | `doc.text` must equal the joined chunk texts per language, else the split highlight drifts |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `recipes/rag-guide/shared/js/pages/search.js::escAttr`, `recipes/rag-guide/shared/js/pages/vector-store.js::esc`, `recipes/rag-guide/shared/js/pages/embedding.js::esc` | named like escapers but only call `String()`; safe for trusted static copy only | `recipes/rag-guide/shared/js/lib/code-highlight.js::escapeHtml` |
| `recipes/rag-guide/shared/js/pages/search.js::boot`, `recipes/rag-guide/shared/js/pages/vector-store.js::boot` | camera labels are Russian literals on an English-first page | `recipes/rag-guide/shared/js/pages/what-rag.js::labelsFor` |
| `recipes/rag-guide/shared/js/pages/payload-anatomy.js::boot` | `[data-component="plate"]` misses its own `plate drilldown-host` element, so the plate never grows | `~=` as in `recipes/rag-guide/shared/js/pages/chunking.js::boot` |
| `recipes/rag-guide/shared/js/pages/embedding.js::renderPanel` | `role="dialog"` on an inline panel without focus trap (also search, vector-store) | `role="group"` as in `recipes/rag-guide/shared/js/pages/chunking.js::renderPanel` |
| `recipes/rag-guide/shared/components/nav.html` | prototype leftover: links to `variants/`, no script reads it | `recipes/rag-guide/shared/components/page-toolbar.html` |
