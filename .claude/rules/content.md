---
paths: ["**/*"]
last_updated: "2026-12-22"
update_every: 7d
---

[DICT: DoD=definition of done, IE=interactive-engineer agent, CA=cookbook-author agent]

# Recipe content essentials

> Read `docs/recipe-authoring.md` before drafting. It defines the full DoD.

| Rule | Detail |
|------|--------|
| Teaching artifact | every recipe = interactive teaching artifact; !=blog post |
| Problem-first | open with concrete problem + runnable solution path BEFORE theory |
| Real code | snippets run as written. Put `# pseudocode` on the line above pseudocode. Label partial samples and link to full source. |
| Interactivity | >=1 interactive element (diagram drill-down, mini-game, calculator, sandbox) |
| Cite claims | link every fact, decision and number inline to a primary source. Reputable secondary sources only as a last resort when no primary exists. Keep a `## Sources` section per recipe. |
| ASCII only | ASCII punctuation -- !=smart quotes / em-dash / unicode dingbats |
| Close strong | end with "try it yourself" / "next steps": a concrete action and a pointer to a related recipe |
| Cross-links | link to `https://brewpage.app` and `https://github.com/kochetkov-ma/brewpage-openapi` in every published page's **About this recipe** footer, every README and every package/Marketplace listing |
| Role split | CA describes each interaction in prose and leaves a matching HTML-comment brief at its insertion point. Only IE implements the interactive JS. |
