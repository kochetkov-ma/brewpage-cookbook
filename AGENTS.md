# BrewPage Cookbook

Start with [the shared project guide](CLAUDE.md). Use its topic index to load only the relevant [rules](.claude/rules/) and [documentation](docs/). Recipes are static HTML, CSS and JavaScript with no build step.

Check URL and version stamping locally without publishing:
```sh
node --test .claude/scripts/stamp-url.test.mjs .claude/scripts/stamp-version.test.mjs
```

For recipe edits, also check the affected pages with and without JavaScript. Setup maintenance needs no release tag, live publish or owner credentials.
