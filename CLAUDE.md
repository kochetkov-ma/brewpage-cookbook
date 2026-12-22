# CLAUDE.md

[DICT: BP=BrewPage, CA=cookbook-author, IE=interactive-engineer, RE=release-engineer, SB=site-builder, TT=task-tracker, GAE=github-actions-engineer]

LLM-facing brief + index for **brewpage-cookbook**. Read this first; lazy-load docs below only when task touches their topic. English only. ASCII punctuation only (straight quotes, hyphens, three-dot `...`); no smart quotes / em-dashes / Unicode.

## 1. Identity

**BP Cookbook** (`kochetkov-ma/brewpage-cookbook`, bootstrapped 2026-05-21) -- standalone BP editorial brand (precedents: `anthropic-cookbook`, Stripe Press). Open-source **interactive recipes** for AI artifact workflows (guides, demos, mini-apps, games). Target **~40 recipes**. Each is a self-contained static HTML + vanilla JS site published on `brewpage.app` without a build. First recipe and publish-pipeline dogfood: long-form **RAG Guide**, live at `https://zxlmo54kzt.brewpage.app/` (EN default, RU toggle). Release cadence independent of the BP REST contract. Each unprefixed `vX.Y.Z` tag gets a GitHub Release (latest: `git describe --tags --abbrev=0`).

## 2. Doc Index (lazy-load)

| Doc | Load when | Path |
|-----|-----------|------|
| Platform reference (limits, endpoints, namespaces, publishing, owner-token/TTL, embeds/CSP) | any question about what/how BP hosts or how to publish | `docs/brewpage-platform.md` |
| Ecosystem map (repository links and contract source of truth) | locating sibling repos, action/CLI/MCP routing, cross-link sourcing | `docs/ecosystem.md` |
| Cookbook architecture (stack, repo layout, recipe lifecycle, publish pipeline, release flow) | scaffold/build/stack, pipeline, release decisions | `docs/cookbook-architecture.md` |
| Recipe authoring (voice, structure template, citation, handoff brief, Definition of Done) | writing/editing any recipe content | `docs/recipe-authoring.md` |
| RAG Guide design system (Atlas tokens, component catalog, lib decomposition, as-built module map, do-not rules) | building/editing the RAG Guide site or its theme/components | `recipes/rag-guide/AtlasMD.md` |
| Social-posting assets (channels incl. LinkedIn, per-channel rules, ready-to-publish post drafts) -- git-ignored, not published | writing/editing any social post (LinkedIn etc.) for a recipe | `posting/CLAUDE.md` |

Per-recipe editorial plans live as per-task design specs in `.claude/features/tasks/<TASK-ID>/spec.md` (e.g. `.claude/features/tasks/T-RECIPE-RAG-GUIDE/spec.md`), authored by `CA` and linked from the matching task card.

`AtlasMD.md` is the canonical RAG Guide design-system doc (supersedes `mokups/DESIGN-ATLAS.md`, kept only as the landing derivation note). `RATING.md`, the metro variant, and the rejected mockups were dropped. The live site source is `recipes/rag-guide/`: `index.html` Atlas MAP landing + 11 chapter pages (`what-rag.html`, `why-rag.html`, `search.html`, ...) on the shared `shared/` lib (css themes + component partials + `js/lib` modules + `js/pages` glue).

## 3. Task tracking flow

`.claude/features/board.md` = **canonical task list + status**. Folder == status: `backlog/` -> `todo/` -> `progress/` (task file MANDATORY) -> `closed/`; `tasks/<TASK-ID>/spec.md` holds per-task design specs. No root `TODO.md` -- never create one. Ship-state prose = `.claude/features/STATUS.md` (board links it, no duplication). IDs: UPPER-KEBAB `<PREFIX>-<DOMAIN>-<SLUG>` (`T-`/`BUG-`/`M-`/`EPIC-`; domain in `{RECIPE, PLATFORM, CONTENT, INTERACTIVE, CI, DOCS, SEO}`).

**Bookend rule (`.claude/rules/tasks.md` R1/R2):**
- **R1 / FIRST sub-task -> claim:** move file `todo/ -> progress/`, set `status: progress` + `owner`, bump `updated`, move board row Todo->Progress, fix counts + current focus.
- **R2 / LAST sub-task -> reconcile + close:** move file `progress/ -> closed/`, set `status: closed`, reconcile `board.md` + `STATUS.md`, record **unprefixed `vX.Y.Z` tag + commit SHA** in `## Notes`, fix counts/focus.

**Never hand-edit `.claude/features/**`** -- delegate every board transition to `TT` agent. Full procedure: `.claude/features/TRACKER.md`.

## 4. Agent index

Eight agents under `.claude/agents/`. All model `opus`. `TT` owns the board; `brewpage-platform-expert` is read-only (no Edit/Write); the other six own writes in their domain and delegate every board move to `TT`.

| Agent | Role | When to use |
|-------|------|-------------|
| `CA` | Recipe content -- plans, drafts, edits, ships `recipes/**` + `.claude/features/tasks/*/spec.md`; voice + citations | recipe content, draft, outline, edit, voice, source, citation, editorial pass |
| `SB` | Site scaffold + shared static structure; shared layout HTML, the base CSS, search wiring, CDN deps | scaffold, layout, shared html, css, client-side search, dependency, cdn, css-variables decision |
| `recipe-site-architect` | Shared-lib + theme-as-a-file site work once the scaffold exists; composes pages from component partials, `base.css` classes and lib `init(root, config)` modules; owns `recipes/<slug>/{shared,variants,content}` | shared lib, base.css, theme, css token, component partial, page glue, data contract, no-js fallback, add section, add theme |
| `IE` | Builds every interactive element (C4 drill-down, mini-games, sandboxes, visualisers); reusable vanilla-JS snippets | interactive, component, c4, svg, drill-down, mini-game, sandbox, visualiser, slider, playground |
| `brewpage-platform-expert` | **Read-only adviser** on BP REST/CLI/MCP/action, namespaces, owner-tokens, TTL, SEO/growth; routes edits to write agents | publish-site, namespace, owner-token, password, ttl, brewpage-action, brewpage cli, mcp, anchor cluster, seo |
| `RE` | CI/CD -- `.github/workflows/*.yml`, tag flow, brewpage-action integration, secret masking, version sync; COOKBOOK recipe-publish to brewpage.app | publish step, tag-triggered publish, owner-token publish, recipe publish pipeline |
| `GAE` | Deep GHA / CI-CD authoring across brewpage-* -- workflows, custom node24 actions (`action.yml`+dist/), reusable/composite, matrix, release/tag flow, Marketplace; owns `brewpage-action` machinery | github actions, workflow, action.yml, composite/reusable workflow, workflow_call, matrix, cache, concurrency, permissions, GITHUB_OUTPUT, OIDC, check-dist, dist drift, release.yml, marketplace, semver tag |
| `TT` | **Owns `.claude/features/**` board** (scoped writer: writes only inside `features/`) -- claim/move/close, groom backlog, keep `board.md` in sync | add/move/close task, claim, ship recipe, groom backlog, board status, tracker |

Team definition (source of truth for roles, build order, expansion): `.claude/teams/brewpage-cookbook/team.md`. Cross-team / cross-repo agent calls are forbidden.

## 5. Stack (simplest plain-HTML; no build step)

About **90% of a recipe is plain HTML**. Add vanilla JS only for interactivity. No framework, bundler, build step, MDX or TypeScript-strict requirement.

| Layer | Choice |
|-------|--------|
| Markup | Plain static HTML (one file per page) |
| Interactivity | Minimal vanilla JavaScript, ES modules (`<script type="module">`) |
| Styling | Small hand-written CSS files under `shared/css/`: `base.css`, one theme file of CSS variables, one stylesheet per section |
| Diagrams | Inline SVG or static images |
| Client-side search (if any) | Tiny vanilla JS over a small JSON index |
| Build | None -- no compilation or `dist/`. See section 6 for stamping and staging. |

Each `recipes/<slug>/` supplies a self-contained multi-file BP site. Platform limits: 20 MB total / 300 files / 5 MB per file (video 20 MB).

**Shared-lib + theme-as-a-file model (proven by `recipes/rag-guide/`):** one shared library per recipe site (`shared/css|components|data|js`); a variant/theme is ONE CSS-variables file (`shared/css/themes/<name>.css`) and swapping it is a one-`<link>` reskin -- `base.css` is never forked. `base.css` holds structure + shared component/utility classes and references vars only for color/space/motion; themes supply the values. Lib JS = single-responsibility ES modules under `shared/js/lib/` each exporting `init(rootEl, config) => { destroy() }`; page glue under `shared/js/pages/` wires them onto documented hosts. Inline-SVG diagrams, transform/opacity-only motion gated by IntersectionObserver + `prefers-reduced-motion`, full no-JS degradation. Prose is md-as-source (`content/<lang>/*.md`), hand-ported to static HTML (strategy A). Authoritative spec: `.claude/rules/site-architecture.md`.

**Third-party JS/CSS:** load from a CDN pinned to an **exact `X.Y.Z`**. Forbidden anywhere: `@latest`, `:latest`, `:stable`, `:edge`, `@main`, caret `^x.y`, tilde `~x.y`, any floating tag. No version numbers pinned here yet -- resolve each from its registry before use (procedure: `.claude/rules/versions.md`). Do **not** guess a version. (Precedent: a Scalar `@latest` CDN pin broke a sibling docs site.)

## 6. Publishing pipeline + release flow

For setup maintenance, run the [local URL and version stamping tests](AGENTS.md) from the repository root. Recipe edits also need checks with and without JavaScript. These checks need no release tag, live publication or owner credentials.

**Pipeline** (`.github/workflows/publish-recipe.yml`):
- Push an unprefixed `vX.Y.Z` tag -> publish the multi-file site update and create a GitHub Release.
- Manual `workflow_dispatch` requires an existing `vX.Y.Z` tag in `version` -> republish that tagged snapshot without a GitHub Release.
- Push to `main` -> update mirrors only. No recipe publication.

Stamp the version from the tag and, for updates, URLs from the descriptor's server `link`. Stage the `.brewpageignore`-filtered static files without a build or `dist/`. Require 1-99 files, < 20 MB total and < 5 MB per file before zipping the staged set. The workflow's file limit is stricter than BP's 300. See [publishing checks](docs/cookbook-architecture.md#5-publishing-pipeline-working----as-built-2026-06-15).

Use the workflow's exact `brewpage-action` release tag. No floating refs or commit hashes. If an alternative is needed, verify the [CLI](https://github.com/kochetkov-ma/brewpage-cli) supports the required site update. Direct REST with `curl` and a masked token is the last resort.

**User-Agent:** every request to brewpage.app sends User-Agent `<client>/<version>` (workflow fetch: `brewpage-cookbook/<package.json version> (+https://brewpage.app)`; the action sends its own).

**Owner tokens:** each recipe has its own BP owner token, stored as GitHub repo secret `BREWPAGE_OWNER_TOKEN_<RECIPE>`, injected at CI time, masked in logs. **Never commit owner tokens** (never in source, logs, or recipe content); not recoverable.

**Release flow:** every publish uses a tagged commit. BP tags are **unprefixed `vX.Y.Z`** (`v0.1.0`, `v1.0.0`). Do **not** hand-edit `package.json` `version`. CI runs `.claude/scripts/stamp-version.mjs` from the tag in its checkout without committing back, so the committed version can lag the latest tag.

## 7. Ecosystem & links

The cookbook is **one module** in the BP ecosystem with **two external surfaces**: the **live platform** (`https://brewpage.app`) and the **coordination repo** `brewpage-openapi` (REST contract source of truth at `openapi/openapi.yaml`). Never wire cross-repo agent calls, never assume a sibling local clone exists. See `docs/ecosystem.md` for the repo map and the [cookbook module](https://github.com/kochetkov-ma/brewpage-openapi/tree/main/modules/cookbook) for coordination.

## 8. Rules pointer

Auto-loaded from `.claude/rules/`:

| Rule | Covers |
|------|--------|
| `site-architecture.md` | shared-lib + theme-as-a-file model; base.css structure-vs-tokens, lib/page-glue JS contract, data contracts, no-JS + motion policy, folder layout, how-to playbook |
| `versions.md` | pin-exact discipline (npm/CDN/Docker/GHA); registry-verify procedure |
| `github-actions.md` | GHA workflow + custom-action discipline; `uses:` exact-pin + verified action pins, secret masking + `$GITHUB_OUTPUT`, least-privilege permissions + concurrency, node24 dist/-drift, tag-based unprefixed release + major-tag move, inputs/outputs three-file drift; brewpage-action canonical refs |
| `content.md` | recipe content essentials (pointer-level; full guide in `docs/recipe-authoring.md`) |
| `docs.md` | one-doc-per-topic, LLM-dense style, run-artifact + screenshot paths, board-via-`TT` |
| `tasks.md` | condensed task-board rules (board = canonical, folder==status, bookend R1/R2, unprefixed tags) |
| `privacy.md` | public repo -- no platform abuse-defence/anti-spam/moderation internals; UF-level only; `public/` NS shareable only |

**Disclosure protocol (public repo, hard rule):** Never reveal the algorithms or internal logic of the platform's content analysis / abuse defence at ANY level (every scan, check, or moderation layer -- no exception). Describe such behaviour only in general, user-facing terms: no algorithms, no heuristics, no scoring, no thresholds, no numbers, no internal structure (not even how many layers exist). When unsure, omit. Enforced by `.claude/rules/privacy.md`.

## 9. Voice

Recipes are **interactive teaching artifacts**, not blog posts: open with a concrete problem then the runnable solution path, use real working code (no unlabelled pseudocode), include >=1 interactive element, cite every claim to a primary source, close with "try it yourself" / "next steps", ASCII punctuation only, English default. Full voice + structure template + Definition of Done: `docs/recipe-authoring.md`. (`CA` describes interactivity in prose + a handoff brief; `IE` implements it -- do not blur the boundary.)

## 10. Mandatory cross-link rule

Hard rule from `ECOSYSTEM-PLAN.md` (coordination repo): **every `README`, every published recipe page, every package/marketplace listing must back-link to both**:

- https://brewpage.app
- https://github.com/kochetkov-ma/brewpage-openapi

A page missing either link is not done.

After every finished large task run `/memory-sync`.
