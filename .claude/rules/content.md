---
paths: ["**/*"]
last_updated: "2026-12-22"
update_every: 7d
---

# Recipe content essentials

> Read `docs/recipe-authoring.md` before drafting or editing recipe content. It defines the full Definition of Done.

| Rule | Detail |
|------|--------|
| Teaching artifact | every recipe = interactive teaching artifact; !=blog post |
| Problem-first | Open each recipe and chapter with a concrete problem. Give the runnable solution path before theory. |
| Real code | snippets run as written. Put `# pseudocode` on the line above pseudocode. Label partial samples and link to full source. |
| Interactivity | >=1 interactive element (diagram drill-down, mini-game, calculator, sandbox) |
| Cite claims | link every fact, decision and number inline to a primary source. Reputable secondary sources only as a last resort when no primary exists. Keep a `## Sources` section per recipe. |
| Voice | Default to English. Address the reader as "you", never "the user" or "one". Use "we" only for genuinely shared decisions. ASCII punctuation only (no smart quotes, em-dashes or Unicode dingbats). |
| Close strong | end with "try it yourself" / "next steps": a concrete action and a pointer to a related recipe |
| Cross-links | link to `https://brewpage.app` and `https://github.com/kochetkov-ma/brewpage-openapi` in every published page's **About this recipe** footer, every README and every package/Marketplace listing |
| Role split | `cookbook-author` describes each interaction in prose and leaves a matching HTML-comment brief at its insertion point. Only `interactive-engineer` implements interactive JS. |
