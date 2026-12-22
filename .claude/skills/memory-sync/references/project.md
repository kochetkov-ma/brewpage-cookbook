---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-22"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|
| `recipes/rag-guide/content/**` | out | - | manuscript of the recipe; `gen-code-annot.mjs` reads it by line number |
| `recipes/rag-guide/mokups/**` | out | - | kept design history, not published |
| `recipes/rag-guide/AtlasMD.md` | model | recipe-site-architect | design system of the live site, `CLAUDE.md` sends assistants here |
| `.claude/rules/site-architecture.md` | edit | recipe-site-architect | shared library and themes |
| `.claude/rules/content.md` | edit | cookbook-author | voice and recipe content |
| `.claude/rules/github-actions.md` | edit | github-actions-engineer | workflows and custom actions |
| `docs/recipe-authoring.md` | model | cookbook-author | full authoring guide behind `content.md` |
| `docs/cookbook-architecture.md` | model | release-engineer | publish pipeline and release flow |

## Facts

| Claim | How to verify |
|---|---|
| Events that publish a recipe | `sed -n '/^on:/,/^permissions:/p' .github/workflows/publish-recipe.yml` |
| Events that update the mirrors | `sed -n '/^on:/,/^permissions:/p' .github/workflows/mirrors.yml` |
| Pinned actions, exact release tags | `grep -n 'uses:' .github/workflows/*.yml` |
| Runner image and Node version in CI | `grep -n -e 'runs-on:' -e 'node-version:' .github/workflows/*.yml` |
| Staging gate: file count, total size, size per file | `grep -n -e '_COUNT}" -' -e '_BYTES}" -' .github/workflows/publish-recipe.yml` |
| Publish filter | `cat recipes/rag-guide/.brewpageignore` |
| The workflow repeats the publish filter | `grep -n -e '--exclude=' .github/workflows/publish-recipe.yml` |
| Name of the owner token secret | `grep -noE 'BREWPAGE_OWNER_TOKEN_[A-Z_]+' .github/workflows/publish-recipe.yml` |
| Live address and id of the RAG Guide | `jq . recipes/rag-guide/.brewpage-site.json` |
| Latest release tag | `git describe --tags --abbrev=0` |
| `package.json` is metadata: version, no dependencies, no scripts | `jq '[.version, .dependencies, .scripts]' package.json` |
| Tests for URL and version stamping | `node --test .claude/scripts/stamp-url.test.mjs .claude/scripts/stamp-version.test.mjs` |
| Pages of the RAG Guide: the map and the chapters | `ls recipes/rag-guide/*.html` |
| Default page language | `grep -no '<html lang="[a-z]*"' recipes/rag-guide/*.html` |
| Library modules | `ls recipes/rag-guide/shared/js/lib` |
| Page glue modules | `ls recipes/rag-guide/shared/js/pages` |
| Data contracts | `ls recipes/rag-guide/shared/data` |
| Component partials | `ls recipes/rag-guide/shared/components` |
| Themes and section styles | `ls recipes/rag-guide/shared/css/themes recipes/rag-guide/shared/css/sections` |
| Stops of the map route | `jq '[.stopCount, (.stops[].slug)]' recipes/rag-guide/shared/data/nav.json` |
| Pages that get a stamped URL | `sed -n '/^const PAGES = /,/^];/p' .claude/scripts/stamp-url.mjs` |
| Order of pages in the search index | `sed -n '/^PAGE_ORDER = /,/^]/p' recipes/rag-guide/shared/data/build-search-index.py` |
| Agents, their models and tools | `grep -n -e '^model:' -e '^tools:' .claude/agents/*.md` |
| Agents of the team table | `grep -n ' active . 20' .claude/teams/brewpage-cookbook/team.md` |
| Rules | `ls .claude/rules` |
| Layout of the task board | `ls .claude/features .claude/features/tasks` |
| Private paths that Git ignores | `git check-ignore -v .claude/brewpage-history.md posting/CLAUDE.md` |

## House rules

| What | Rule |
|---|---|
| Public repository | no home folder, e-mail address, token, private namespace or platform defence internals: `.claude/rules/privacy.md` |
| Punctuation | plain ASCII in `CLAUDE.md`, `AGENTS.md`, rules and recipes: no smart quotes, long dashes or Unicode signs |
| `[DICT: ...]` header | `CLAUDE.md` and some rules define short names there; keep the line, add a new short name before its first use |
| Section numbers of `CLAUDE.md` | cited by `.claude/agents/intent-guard.md` and `team.md`; never renumber |
| Agent description | domain agents name `.claude/teams/brewpage-cookbook/team.md` in it; keep that link |
| New agent | needs a row in the table of `team.md` and in section 4 of `CLAUDE.md` |
| Task board | `.claude/features/**` changes only through `node .claude/features/tasks.mjs`, never by hand |
| Version numbers | the docs name no version of a CDN dependency; actions are pinned by `vX.Y.Z`, never by commit hash |
| `package.json` version | stamped from the tag in CI, may lag behind the latest tag; not an error, never edit it |
| Back-links | README and recipe pages link to `https://brewpage.app` and `https://github.com/kochetkov-ma/brewpage-openapi`; never drop one |
