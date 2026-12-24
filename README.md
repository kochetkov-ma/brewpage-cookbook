# BrewPage Cookbook

<p>
<a href="https://github.com/kochetkov-ma/brewpage-cookbook/actions/workflows/publish-recipe.yml"><img height="18" alt="Publish recipe" src="https://github.com/kochetkov-ma/brewpage-cookbook/actions/workflows/publish-recipe.yml/badge.svg?event=push"></a>
<a href="https://github.com/kochetkov-ma/brewpage-cookbook/releases"><img height="18" alt="Release" src="https://img.shields.io/github/v/release/kochetkov-ma/brewpage-cookbook?sort=semver"></a>
<a href="https://github.com/kochetkov-ma/brewpage-cookbook/blob/main/LICENSE"><img height="18" alt="License Apache-2.0" src="https://img.shields.io/badge/license-Apache%202.0-blue"></a>
</p>

Interactive recipes for AI artifact workflows -- guides, demos, mini-apps and games, each built as a self-contained interactive artifact and published live on [brewpage.app](https://brewpage.app). It is a standalone editorial brand under the BrewPage ecosystem (in the spirit of the [anthropic-cookbook](https://github.com/anthropics/anthropic-cookbook) and Stripe Press), not a docs folder or a marketing site. The target is roughly 40 recipes over time. Status: **LIVE** -- the first recipe is published, and each release is an unprefixed `vX.Y.Z` tag ([releases](https://github.com/kochetkov-ma/brewpage-cookbook/releases)). Bootstrapped 2026-05-21.

## Recipe index

The machine-readable index is [`recipes/index.json`](./recipes/index.json).

| Recipe | Status | Languages | Live URL | Source |
|--------|--------|-----------|----------|--------|
| **RAG Guide** | Live | EN (default), RU | https://zxlmo54kzt.brewpage.app/ | [`recipes/rag-guide/`](./recipes/rag-guide/) |

[RAG Guide](./recipes/rag-guide/) -- a long-form interactive walkthrough of retrieval-augmented generation: one route from 0% to 100% across 12 pages, with inline-SVG drill-down diagrams, mini-games, calculators and client-side search. Bilingual (EN default, RU via the language toggle). It doubles as the production dogfood for the publish pipeline. It is live at https://zxlmo54kzt.brewpage.app/ and is republished on every release tag.

Every recipe page back-links to both ecosystem surfaces (mandatory cross-link rule):

- BrewPage platform -- https://brewpage.app
- Ecosystem coordination / contract repo -- https://github.com/kochetkov-ma/brewpage-openapi

The editorial plan for it lives as a per-task design spec in the board: [`.claude/features/tasks/T-RECIPE-RAG-GUIDE/spec.md`](./.claude/features/tasks/T-RECIPE-RAG-GUIDE/spec.md).

## What this is

Each recipe is a thing the reader *uses*, not a thing they *read*: it opens with a concrete problem, gives a runnable solution path, includes at least one interactive element, cites every claim to a primary source, and closes with "try it yourself" and "next steps." Recipes are authored here as plain static HTML with a little vanilla JavaScript, and published to BrewPage as multi-file sites -- no build step, the files ship exactly as authored. The cookbook keeps its own release cadence, independent of the BrewPage REST contract.

## Documentation

The deeper references live in [`docs/`](./docs/) -- read the one whose topic you are touching:

- [`docs/brewpage-platform.md`](./docs/brewpage-platform.md) -- what the BrewPage platform hosts and how to publish to it: content types, endpoints, namespaces and the privacy boundary, limits, rate limits, owner tokens, and the trusted-embed rules a recipe must live within.
- [`docs/ecosystem.md`](./docs/ecosystem.md) -- the full ecosystem map: every sibling module with its local path and GitHub URL, the contract source of truth, and where the cookbook fits in the build order.
- [`docs/cookbook-architecture.md`](./docs/cookbook-architecture.md) -- the engineering reference: stack, repository layout, recipe lifecycle, the publish pipeline, and the release flow.
- [`docs/recipe-authoring.md`](./docs/recipe-authoring.md) -- the editorial standard: voice and style rules, the structure template, the author/engineer handoff, citation format, and the per-recipe Definition of Done.

## How work is tracked

The canonical work list is the task board at [`.claude/features/board.md`](./.claude/features/board.md). Every task keeps one folder, `.claude/features/tasks/<TASK-ID>/`; its status (`backlog`, `todo`, `progress`, `closed`) is a field in the task file, and a script generates the board from it. There is no root `TODO.md`. Board transitions (claiming, moving, closing, recording the release tag and commit) go through the `task-tracker` agent so the board and the task files always agree; they are not hand-edited. The full procedure is in [`.claude/features/TRACKER.md`](./.claude/features/TRACKER.md). Per-recipe editorial plans live as per-task design specs in [`.claude/features/tasks/`](./.claude/features/tasks/) (`.claude/features/tasks/<TASK-ID>/spec.md`), authored by the `cookbook-author` agent and linked from the matching task card.

## Agents

Eight domain agents live under [`.claude/agents/`](./.claude/agents/), each owning one slice of the work:

- [`cookbook-author`](./.claude/agents/cookbook-author.md) -- recipe content owner: plans, drafts, edits and ships recipe prose, voice and citations.
- [`site-builder`](./.claude/agents/site-builder.md) -- builds and owns the site platform: scaffold, shared layouts, content schema, search wiring and dependencies.
- [`interactive-engineer`](./.claude/agents/interactive-engineer.md) -- builds every interactive element (C4 drill-downs, mini-games, sandboxes, visualisers) and the reusable component library.
- [`recipe-site-architect`](./.claude/agents/recipe-site-architect.md) -- builds recipe sites on the shared library: component partials, themes, page glue and data contracts.
- [`release-engineer`](./.claude/agents/release-engineer.md) -- owns CI/CD: GitHub Actions workflows, the tag flow, the publish step and secret masking.
- [`github-actions-engineer`](./.claude/agents/github-actions-engineer.md) -- deep GitHub Actions authoring: workflows, custom actions, release and tag flows.
- [`brewpage-platform-expert`](./.claude/agents/brewpage-platform-expert.md) -- read-only adviser on the BrewPage REST/CLI/MCP/action surfaces, namespaces, owner tokens and TTL; routes edits to the write agents.
- [`task-tracker`](./.claude/agents/task-tracker.md) -- owns the task board: claims, moves and closes tasks, grooms the backlog, and keeps everything in sync.

The team definition (roles, build order, expansion) is in [`.claude/teams/brewpage-cookbook/team.md`](./.claude/teams/brewpage-cookbook/team.md).

## Stack

Deliberately the simplest stack -- plain static HTML, no framework, no build step:

- **Plain static HTML** -- one file per page; about 90% of a recipe is just HTML.
- **Minimal vanilla JavaScript (ES modules)** -- added only where real interactivity is needed.
- **Small hand-written CSS files** -- a shared base, a theme file of CSS variables and one stylesheet per section; no Tailwind, no component library.
- **Inline SVG or static images** -- for diagrams, drawn by hand or exported once, not generated at build time.
- **Tiny vanilla JS over a small JSON index** -- in-browser client-side search, if a recipe needs it.

There is no bundler, no compile step, and no `dist/`: a recipe is a self-contained folder of static files that ships exactly as authored. Any third-party JS or CSS is loaded from a CDN pinned to an exact `X.Y.Z` -- no floating versions (`@latest`, `^x.y`, `~x.y`, `:latest` and friends are forbidden anywhere). The concrete version numbers are resolved against the registry before use, not guessed here.

## Publishing

Pushing an unprefixed `vX.Y.Z` tag runs the [publish workflow](./.github/workflows/publish-recipe.yml), which publishes the recipe's static folder directly to BrewPage as a multi-file site and creates a GitHub Release -- there is no build step (a recipe is a multi-file bundle, so it must fit 20 MB total / 300 files / 5 MB per file, 20 MB for a video). A push to `main` publishes nothing. The publish mechanism is chosen in preference order, falling back only as needed:

1. **`brewpage-action`** -- in use; this repo is its first production consumer (dogfood). [`kochetkov-ma/brewpage-action`](https://github.com/kochetkov-ma/brewpage-action), pinned to an exact version in the workflow.
2. **`brewpage` CLI** -- on [npm](https://www.npmjs.com/package/brewpage), publishes one file (`npx brewpage@0.1.1 page.html`); it cannot publish a multi-file site, so a recipe needs 1 or 3.
3. **Direct REST** against `https://brewpage.app` -- last resort.

Each recipe has its own BrewPage owner token, stored as a masked GitHub repo secret and injected at CI time. Owner tokens are never committed and are not recoverable. Merging to `main` only lands content; the live URL changes when a tag (unprefixed `vX.Y.Z`) is pushed.

## Where this fits

This repository is **one module** in the BrewPage ecosystem. It knows about only two external surfaces: the live platform at [brewpage.app](https://brewpage.app) (the publish target) and the coordination repo [`brewpage-openapi`](https://github.com/kochetkov-ma/brewpage-openapi), which holds the REST contract (the source of truth) and the master ecosystem plan every module consumes. All other modules -- CLIs, extensions, clients, the MCP server -- are coordinated through `brewpage-openapi` and are intentionally invisible from here; the one exception is the Action, which the publish workflow uses. A reference stub for this module lives in the coordination repo at [`modules/cookbook/`](https://github.com/kochetkov-ma/brewpage-openapi/tree/main/modules/cookbook). The full repo map is in [`docs/ecosystem.md`](./docs/ecosystem.md).

## Layout

```
brewpage-cookbook/
  README.md              -- this file (humans)
  CLAUDE.md              -- project identity for Claude Code (LLM-facing)
  LICENSE                -- Apache-2.0
  docs/                  -- engineering & authoring references
    brewpage-platform.md       -- platform reference (publish, limits, embeds)
    ecosystem.md               -- ecosystem & repo map
    cookbook-architecture.md   -- stack, layout, pipeline, release flow
    recipe-authoring.md        -- voice, structure, Definition of Done
  recipes/               -- one self-contained static folder per recipe (HTML/CSS/JS/assets)
    index.json                 -- machine-readable recipe index
    rag-guide/                 -- first recipe (the live site source)
    rag-guide.md               -- first recipe's prose draft
  .github/workflows/
    publish-recipe.yml   -- tag-triggered publish + GitHub Release
  .claude/
    agents/              -- eight domain agents
    features/            -- task board (canonical work list) + tracking procedure
    rules/               -- auto-loaded version/content/docs/task/privacy rules
    teams/brewpage-cookbook/
      team.md            -- agent team definition
```

## License

Apache-2.0. See [LICENSE](./LICENSE).

## Related

- [brewpage.app](https://brewpage.app): the hosting service; [API guide](https://brewpage.app/api); [OpenAPI docs](https://kochetkov-ma.github.io/brewpage-openapi/)
- [brewpage-openapi](https://github.com/kochetkov-ma/brewpage-openapi): OpenAPI contract and the `brewpage-mcp` MCP server ([npm](https://www.npmjs.com/package/brewpage-mcp))
- [brewpage-action](https://github.com/kochetkov-ma/brewpage-action): GitHub Action that publishes CI artifacts ([Marketplace](https://github.com/marketplace/actions/publish-to-brewpage))
- [brewpage-templates](https://github.com/kochetkov-ma/brewpage-templates): code of the 27 official templates, one HTML file each, such as games, forms, polls and planners that save what visitors enter
- [brewpage-obsidian](https://github.com/kochetkov-ma/brewpage-obsidian): Obsidian plugin that publishes notes ([Obsidian community](https://community.obsidian.md/plugins/brewpage-publisher))
- [brewpage-browser-extension](https://github.com/kochetkov-ma/brewpage-browser-extension): browser extension that publishes pages, selections and files
- [brewpage-codex-plugin](https://github.com/kochetkov-ma/brewpage-codex-plugin): Codex plugin with the publishing skill and remote MCP
- [brewpage-publish-plugins](https://github.com/kochetkov-ma/brewpage-publish-plugins): publishing plugins for AI coding tools and the n8n node ([npm](https://www.npmjs.com/package/n8n-nodes-brewpage))
- [langchain-brewpage](https://github.com/kochetkov-ma/langchain-brewpage): LangChain tools ([PyPI](https://pypi.org/project/langchain-brewpage/))
- [llama-index-tools-brewpage](https://github.com/kochetkov-ma/llama-index-tools-brewpage): LlamaIndex tool spec ([PyPI](https://pypi.org/project/llama-index-tools-brewpage/))
- [Reference stub](https://github.com/kochetkov-ma/brewpage-openapi/tree/main/modules/cookbook) for this module in the contract repo
- [Issues](https://github.com/kochetkov-ma/brewpage-cookbook/issues)

Support: [info@brewpage.app](mailto:info@brewpage.app)

Also by the author: [Yasna](https://yasna.bot) -- a personal AI assistant for work and family in Telegram and MAX.

---

_Bootstrapped: 2026-05-21._
