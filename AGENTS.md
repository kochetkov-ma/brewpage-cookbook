---
last_updated: "2026-12-27"
update_every: 10d
---

# BrewPage Cookbook

Start with [the shared project guide](CLAUDE.md). Use its topic index to load only the relevant [rules](.claude/rules/) and [documentation](docs/). Recipes are static HTML, CSS and JavaScript with no build step.

For setup maintenance, run the URL and version stamping tests locally from the repository root without publishing. No release tag or owner credentials needed.
```sh
node --test .claude/scripts/stamp-url.test.mjs .claude/scripts/stamp-version.test.mjs
```

For recipe edits, also [check every affected page with and without JavaScript](.claude/rules/site-architecture.md). When recipe files or `.brewpageignore` change, follow the [staging checks](docs/cookbook-architecture.md) and verify that the filtered set includes all required assets.
