---
last_updated: "2026-12-25"
update_every: 14d
update_compress: standard
---

# Cookbook Architecture & Pipeline

The architecture, build stack, recipe lifecycle, publishing pipeline, and release flow for the **BrewPage Cookbook**. Engineering reference; for writing voice and the per-recipe Definition of Done, see [`docs/recipe-authoring.md`](./recipe-authoring.md).

---

## 1. Identity

The BrewPage Cookbook is a **standalone editorial brand under the BrewPage ecosystem** -- not a docs folder, not a marketing site, but an open-source collection of interactive recipes (guides, demos, mini-apps, games) for AI artifact workflows. Each recipe is a self-contained interactive artifact you can read, play with, and learn from, published live on [brewpage.app](https://brewpage.app).

It has its own release cadence, independent of the BrewPage REST API contract.

**Precedent:** [`anthropic-cookbook`](https://github.com/anthropics/anthropic-cookbook) (interactive AI guides) and Stripe Press (a standalone editorial brand under a developer platform). The cookbook plays the same role for BrewPage: a curated, branded body of work that demonstrates the platform without being the platform.

**Target:** roughly **40 recipes** over time, covering AI artifact patterns, agent workflows, content hosting, and MCP integrations. The first recipe is the long-form interactive **RAG Guide** (plan: [`.claude/features/tasks/T-RECIPE-RAG-GUIDE/spec.md`](../.claude/features/tasks/T-RECIPE-RAG-GUIDE/spec.md)), which doubles as the production dogfood for the publish pipeline.

This repository is **one module** in the BrewPage ecosystem. Its two external surfaces are the [brewpage.app](https://brewpage.app) platform (the publish target) and the [`brewpage-openapi`](https://github.com/kochetkov-ma/brewpage-openapi) coordination repo (the REST contract source of truth). The publish workflow directly uses `brewpage-action`. For other modules, link to public package docs. Never wire cross-repo agent calls.

---

## 2. Stack

About **90% of a recipe is plain HTML**. Add vanilla JavaScript only for interactivity. There is **no framework, bundler or build step**. Publication still requires version stamping, URL stamping for updates and filtered staging (section 5).

| Layer | Choice | Role |
|---|---|---|
| Markup | **Plain static HTML** | One `.html` file per page; the bulk of every recipe |
| Interactivity | **Minimal vanilla JavaScript (ES modules)** | `<script type="module">`; added only where real interactivity is needed |
| Styling | **Small hand-written CSS files** | A shared `base.css`, one theme file of CSS variables and one stylesheet per section under `shared/css/`; no utility framework, no component library |
| Diagrams | **Inline SVG or static images** | Drill-down diagrams drawn by hand or exported once; no diagram build step |
| Client-side search | **Tiny vanilla JS over a small JSON index** | In-browser full-text search across a recipe; no server round-trip, no search build |

No MDX or TypeScript-strict requirement. The root `package.json` contains only metadata (name, version, links), with no dependencies or scripts. Write the shared HTML layout and CSS without installing packages.

For local preview, open `recipes/<slug>/index.html`. If ES modules need an HTTP origin, serve the folder with a pinned server, e.g. `npx -y http-server@14.1.1 recipes/<slug>`. Check every affected page with JavaScript enabled and disabled.

### Version pinning discipline

The repo has no dependency tree of its own. Pin third-party CDN JS/CSS (`<script src>` / `<link href>`) and Docker base images (`FROM`) to exact `X.Y.Z` versions. In every `.github/workflows/` file, pin GitHub Actions `uses:` references to verified full release tags (`vX.Y.Z`), including `brewpage-action`. Commit hashes are forbidden for actions.

**Forbidden anywhere:** `@latest`, `:latest`, `:stable`, `:edge`, `@main`, caret ranges (`^x.y`), tilde ranges (`~x.y`), or any floating / unverified tag.

**Why:** a recipe served today must render identically next month. Floating versions silently break a page when upstream ships a major (a real precedent in the wider BrewPage ecosystem: a `@latest` CDN pin broke a docs site on a Scalar release).

**Procedure when adding or bumping a CDN dependency:** fetch the exact current stable from the canonical registry, then pin that exact `X.Y.Z` in the URL. Re-verify quarterly or on major upstream news.

> This document deliberately names **no concrete version numbers** for any CDN dependency, because they must be resolved against the registry at the time of use. Do **not** guess a version -- verify first (procedure: `.claude/rules/versions.md`).

---

## 3. Repository layout

```
brewpage-cookbook/
  README.md              -- human-facing overview + recipe index
  CLAUDE.md              -- project identity for Claude Code (LLM-facing)
  LICENSE                -- Apache-2.0
  .gitignore
  package.json           -- metadata only; `version` is stamped from the tag in CI
  docs/                  -- engineering & authoring references
    brewpage-platform.md       -- platform reference (publish, limits, embeds)
    ecosystem.md               -- ecosystem & repo map
    cookbook-architecture.md   -- this file
    recipe-authoring.md        -- voice + Definition of Done
  recipes/               -- one self-contained static folder per recipe (HTML/CSS/JS/assets)
    index.json                 -- machine-readable recipe index
    rag-guide/
      index.html
  .github/workflows/
    publish-recipe.yml   -- tag-triggered publish + GitHub Release
  .claude/
    agents/              -- domain agents (cookbook-author, site-builder, interactive-engineer, ...)
    features/            -- task board (canonical work list) + per-task tracking
      tasks/<ID>/spec.md -- per-recipe plans (one design spec per recipe, written before drafting)
    rules/               -- auto-loaded coding/content/version rules
    teams/brewpage-cookbook/
      team.md            -- agent team definition (8 agents)
```

- **`.claude/features/tasks/<TASK-ID>/spec.md`** -- one editorial design spec per recipe (goal, scope, milestones, open questions, Definition of Done). `cookbook-author` writes it before drafting and links it from the matching task card.
- **`.claude/features/`** -- the canonical task board for the whole repo (section 8).

---

## 4. Recipe lifecycle

Each recipe moves through a fixed sequence -- there is no migration or build stage:

```
PLAN                          AUTHOR                       PUBLISH
.claude/features/tasks/   ->  recipes/<slug>/          ->  live on
<TASK-ID>/spec.md             index.html + css/js/svg      brewpage.app
                              (static HTML/CSS/JS)         (multi-file site, no build)
```

1. **Plan** -- write `.claude/features/tasks/<TASK-ID>/spec.md`: goal, audience, scope, interactivity targets, milestones, open questions, Definition of Done.
2. **Author** -- write static files in `recipes/<slug>/`: `index.html`, any further `.html` pages, shared CSS, vanilla-JS modules for interactivity, and inline SVG or image assets. No intermediate build format or compilation is required.
3. **Publish** -- stamp the version and, for updates, the URLs. Stage the filtered files, check the limits and publish the ZIP as a BrewPage multi-file site (section 5).
4. **Mark SHIPPED** -- once live, mark `.claude/features/tasks/<TASK-ID>/spec.md` `SHIPPED` and pin the server-returned `link` in both `README.md` and `recipes/index.json`.

**Drift checklist on ship:** verify the static folder, both index entries and the plan's `SHIPPED` status. Check the CI publish step if the recipe gets its own URL or secret.

---

## 5. Publishing pipeline (WORKING -- as built 2026-06-15)

**Status:** LIVE. The RAG Guide is live at **https://zxlmo54kzt.brewpage.app/** (recreated as a new site in v0.1.12 after old publications became read-only; first published 2026-06-15 at `/public/FsOfbLP4df`), shipped through the working workflow below. The publish path is now **`brewpage-action`**, no longer direct-REST for updates.

**Trigger:** [`.github/workflows/publish-recipe.yml`](../.github/workflows/publish-recipe.yml) runs on an unprefixed **`vX.Y.Z`** tag push or manual `workflow_dispatch` with an existing tag in `version`. A push to `main` updates mirrors only.

The workflow stamps and stages the static HTML/CSS/JS/assets from `recipes/<slug>/` and publishes the filtered ZIP as a BrewPage **multi-file site**. No build or `dist/` is required.

### Publish mechanism (resolved -- action, not REST)

- **[`kochetkov-ma/brewpage-action`](https://github.com/kochetkov-ma/brewpage-action)** handles updates. Use the exact annotated release tag in the [publish workflow](../.github/workflows/publish-recipe.yml), never `@v1`, `@main` or a commit hash. This repo is the action's first production consumer.
- **Direct REST** against `https://brewpage.app` is currently used only for the one-time bootstrap CREATE below.
- If updates need a fallback, verify that the [`brewpage` CLI](https://github.com/kochetkov-ma/brewpage-cli) supports the required site update. Direct REST with `curl` and a masked token is the last resort.

### Bootstrap CREATE (one-time, per recipe)

Run **once** to mint the stable id + link + owner token:

1. `POST /api/sites?ns=public&ttl=30` with a **zip bundle** (the publish-scope set, zipped) -> returns `{ id, link, ownerToken }`.
2. The **owner token** goes straight to repo secret **`BREWPAGE_OWNER_TOKEN_RAG_GUIDE`** -- never committed, never logged, **unrecoverable if lost**.
3. The **non-secret** `{ namespace, id, link }` is committed to **`recipes/rag-guide/.brewpage-site.json`** (feeds stamp-url + the workflow's `update-id`). A private, gitignored `.claude/brewpage-history.md` records the same id/ns/link for human reference.

### Tag-triggered UPDATE flow (every release thereafter)

Pushing a `vX.Y.Z` tag runs the workflow:

1. **stamp-version** (`.claude/scripts/stamp-version.mjs`) from the tag.
2. **read `.brewpage-site.json`** -> `namespace` / `id` / `link` via `$GITHUB_OUTPUT`. No `id` -> the run CREATEs a new site with the same owner token (stamp-url and retention checks skipped) and prints the record to commit.
3. **stamp-url** (`.claude/scripts/stamp-url.mjs`) -- requires the descriptor's server `link` and replaces complete placeholder URL bases across pages + `sitemap.xml`; copies that link to both index URL fields. Root, child, asset and query URLs retain their suffixes for OLD apex links or NEW trailing-slash native roots. Already-published URLs are preserved; repeated stamping is byte-identical.
4. **stage + zip** -- materialise the `.brewpageignore`-filtered set into a staging dir, assert the caps, **ZIP it**.
5. **publish** -- `brewpage-action` publishes the **zip** via PUT, `mode: update`, `update-id: <id>`, `ttl-days: 30`. The link stays stable.
6. **create GitHub Release** -- body uses `steps.brewpage.outputs.url` as its live link, with the recipe manifest and ecosystem cross-links. It refuses an empty output and never reconstructs a link from the ID. `github.ref_name` drives the tag/name; the workflow creates no tags/commits itself.

### Delivery cohorts

The live RAG Guide uses `https://zxlmo54kzt.brewpage.app/`. Preserve the descriptor's server `link` and ID. For OLD publications, preserve existing apex canonical/OG URLs and sitemaps. Compatibility commits do not migrate or republish sites. A `main` push updates mirrors only.

NEW sites require `subdomain` delivery, even in `public`; explicit `path` is rejected. Save the exact server `link`, including its root trailing slash. Native child/asset/directory paths work on the publication host, with 404 for missing files and no SPA fallback. Authored HTML/site documents have no wrapper, injected base or platform navigation, but may receive the enabled read-only attribution badge; other content uses the platform viewer. Never derive the host from the resource ID.

Unlisted, protected or otherwise ineligible NEW native responses carry `noindex`; eligible public HTML, sites and files may permit indexing, without a native sitemap/SEO alias. A public gallery listing does not guarantee indexing. Protected NEW links stay clean and unlock through trusted top-level navigation at `unlock.brewpage.app`; passwords/owner tokens never belong in share URLs. Management stays on the apex API. See [platform delivery compatibility](./brewpage-platform.md#old-and-new-delivery-compatibility).

The API accepts ZIP archives or repeated `files` and matching `paths` multipart fields. After applying the publish exclusions, the cookbook passes a `.zip` to the action pinned in the [publish workflow](../.github/workflows/publish-recipe.yml). The action sends one `archive` field.

### Link permanence / TTL

BrewPage defaults to **15 days** and normally caps requested `ttl` at **30 days**, subject to the owner's effective limits. Site PUT retains the original expiry: the workflow's `ttl-days: 30` does not renew the publication. Treat the returned `expiresAt` as authoritative, including any separately eligible automatic extension. This repository has **no scheduled renewal**.

### Owner tokens & secrets

- Owner token = **secret only** (`BREWPAGE_OWNER_TOKEN_RAG_GUIDE`); never in source, logs, or recipe content; unrecoverable if lost. The action calls `core.setSecret` before any emission, masking its token output.
- id + namespace + link = committed **`.brewpage-site.json`** (non-secret) + the gitignored `.claude/brewpage-history.md` record.

### Publish-scope filter (deterministic bundling)

The repo folder `recipes/<slug>/` carries more than the live site: manuscript (`content/`), mockups (`mokups/`), design docs (`*.md`), build scripts (`*.py`), agent state (`.claude/`), and authoring-time HTML partials (`shared/components/`). `brewpage-action` does **not** filter, so the workflow pre-bundles: the raw folder would publish dev-only files, and the published set must fit the BrewPage site caps (**<= 300 files / 20 MB total / 5 MB per file, video 20 MB**).

- **Filter file:** each recipe carries a **`recipes/<slug>/.brewpageignore`** (gitignore-style globs) listing DEV-ONLY paths to exclude; everything else ships. Excluded files stay in git, they just do not upload. The workflow's `rsync --exclude` set mirrors it 1:1 and also drops the `.brewpageignore` file itself.
- **Procedure (what the workflow applies):** stage the filtered set -> assert caps (**count < 100** -- the workflow's own gate, stricter than the platform's 300 --, **total < 20 MB**, **max single < 5 MB**, and **not empty**); fail loudly otherwise -> **zip the staged set** -> hand the `.zip` to the action.
- **What is excluded** (every depth): `.claude/`, `content/`, `mokups/`, all `*.md`, all `*.py`, `scripts/`, `*.log`, `*.bak`/editor junk, `.gitkeep`, `.brewpageignore`, **`shared/components/`** (authoring-time copy-in partials -- inlined into each page; nothing fetches them at runtime), and design-source `*.svg` whose rasterized counterpart is what the site references (`shared/og/og-rag-guide.svg`; **`favicon.svg` is kept** -- pages reference it).
- **What is kept** (audited against actual runtime imports/fetches): all `*.html` pages, `shared/css/**`, `shared/js/**`, `shared/data/**`, `shared/og/*.png|ico`, `favicon.*`, `sitemap.xml`. The committed non-secret `.brewpage-site.json` descriptor is not excluded, so it ships too.
- When recipe files or `.brewpageignore` change, verify that the staged set includes all required assets. Check the count and sizes in each run's `staged files=...` output.

---

## 6. Release flow

Every publish uses a tagged commit. Even when dispatched from `main`, the workflow checks out the requested tag and never labels untagged branch content as a release. PUT does not renew TTL.

| Event | What happens |
|---|---|
| **Push to `main`, including a merged PR** | Lands content and updates mirrors only. No recipe publish or tag. |
| **`vX.Y.Z` tag pushed** | Runs `publish-recipe.yml`: site UPDATE via `brewpage-action` (stable link, original expiry) + GitHub Release. |
| **Manual dispatch with `version: vX.Y.Z`** | Requires an existing release tag. Republishes that snapshot without creating a GitHub Release. Missing, malformed or mismatched tags fail before publication. |

After committing CI or site changes, verify the expected trigger and successful workflow run when applicable. A mirror update on `main` does not confirm publication. Never report a release as shipped until its publish run succeeds.

**Tag format:** **unprefixed `vX.Y.Z`** (`v0.1.0`, `v1.0.0`), matching the BrewPage ecosystem. Tag pushes use `github.ref_name`. Manual dispatch uses the existing tag supplied in `version`. The workflow creates **no** tags or commits.

**Local tag flow (human/manager, outside CI):** discover tags and select the version, then use one fail-fast chain for staging, commit, push, annotated tag creation on that commit and tag push. Never tag the previous commit before staging the release changes.

**Version handling:** the tag is the single source of truth; the workflow validates the existing tag at HEAD before invoking `stamp-version.mjs --version vX.Y.Z`. The guard lives in the workflow so older tagged stamper snapshots remain compatible. Local use may add `--require-head-tag` for the same tag guard. Do not hand-edit any version file. Local development stamping may still use a dev fallback; production publication cannot.

---

## 7. Interactivity toolkit

Every recipe must include at least one interactive element. Each element is a small piece of vanilla JavaScript wired to plain HTML; reusable snippets are shared as plain JS modules under the recipe folder (organisation settled by the `site-builder` / `interactive-engineer` agents). The toolkit:

- **Drill-down diagrams** -- inline-SVG diagrams the reader can drill from system to container to component level, with vanilla-JS show/hide on click.
- **Mini-games** -- short interactive challenges (e.g. "spot the bug", "tune the parameter" sliders with a live quality score).
- **Calculators** -- live numeric tools that respond to reader input.
- **Sandboxes / code playgrounds** -- runnable, editable code (client-side preferred for cost and privacy).
- **Client-side search** -- in-browser full-text search across the whole recipe (tiny vanilla JS over a small JSON index), no server round-trip.

---

## 8. Canonical work list & authoring reference

- **Task board (canonical work list):** [`.claude/features/board.md`](../.claude/features/board.md). Single source of truth for what work is in flight across the repo; `tasks.mjs` generates it from the `status` field of each task file, and the procedure is in [`.claude/features/TRACKER.md`](../.claude/features/TRACKER.md). Per-recipe editorial plans live as per-task design specs under `.claude/features/tasks/` (`.claude/features/tasks/<TASK-ID>/spec.md`; see section 3).
- **Recipe authoring (voice + Definition of Done):** [`docs/recipe-authoring.md`](./recipe-authoring.md) -- the editorial standard every recipe must meet (concrete-problem opening, real working code, at least one interactive element, cited sources, a "try it yourself" / "next steps" close, and the per-recipe DoD).
