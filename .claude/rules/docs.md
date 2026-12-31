---
paths: ["**/*"]
last_updated: "2026-12-23"
update_every: 7d
---

# Docs & artifact hygiene

| Rule | Detail |
|------|--------|
| One doc per topic | Edit the canonical file in place. Avoid competing `topic-v2` / `topic-final` / `topic-new` copies. Preserve narrower details, scoped exceptions, subtree overrides and instruction copies required by tools that do not load the canonical file. |
| LLM-friendly + dense | terse table/bullet style, no filler prose; write for fast model reads |
| Run artifacts | sweep / QA / report output -> `.claude/reports/<YYYYMMDD-HHMMSS>_<name>/` |
| Screenshots | -> `.claude/reports/<YYYYMMDD-HHMMSS>_<name>/screenshots/`; !=drop `*.png` at repo root |
| Task board | Route board/status changes through `task-tracker`. Never hand-edit `.claude/features/**` to avoid board/task drift. |
| New doc | Register it in the relevant index/README. When a recipe ships, pin its live URL in both `README.md` and `recipes/index.json` in the same change. |

Timestamp fmt: `YYYYMMDD-HHMMSS` (e.g. `20260604-150052_seo-audit`).
