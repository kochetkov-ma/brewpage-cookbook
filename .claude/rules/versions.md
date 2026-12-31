---
paths: ["**/*"]
last_updated: "2026-12-22"
update_every: 7d
---

# Versions -- pinning discipline (highest-priority rule)

Pin verified, exact versions in EVERY artifact. Never use floating or unverified tags (`@latest`, `latest`, `:latest`, `:stable`, `:edge`, `@main`), caret `^x.y` or tilde `~x.y` ranges, or major-only action refs (`@v4`).

## Stack note -- where pins actually live

Static HTML + minimal vanilla JavaScript (ES modules) + hand-written CSS (`base.css`, theme and section styles). No framework, bundler or build step. Third-party CDN URLs are the main pin surface. Never hand-edit the cookbook's `package.json` version. The [publish pipeline](../../docs/cookbook-architecture.md) stamps it from the `vX.Y.Z` tag in CI without committing it back, stamps URLs for updates and stages a filtered ZIP for each BrewPage multi-file site.

## Pin in every artifact

| Artifact | Form |
|----------|------|
| CDN `<script src>` / `<link href>` URLs (e.g. charting lib) | `.../pkg@X.Y.Z/...` |
| Docker `FROM` | exact `X.Y.Z` image tag |
| GitHub Actions `uses:` (including `brewpage-action`) | `owner/action@vX.Y.Z` only. No commit hashes. |
| GitHub-hosted Ubuntu `runs-on` | explicit OS release, e.g. `ubuntu-24.04`, never `ubuntu-latest` |
| Any small npm tool (e.g. a static preview server) | `"pkg": "X.Y.Z"` (no `^`/`~`) |

## Procedure (before pinning anything)

1. Resolve the latest stable version from the relevant registry. For GitHub Actions, verify the release tag per `.claude/rules/github-actions.md`.
2. For npm use `curl -s https://registry.npmjs.org/<pkg>/latest | jq -r .version`. For scoped packages URL-encode `@` + `/` (e.g. `@scope%2Fpkg`).
3. Pin the exact resolved version in the artifact's format above. Re-verify quarterly + on major upstream news.

Reason: reproducibility -- today's build must match next month's. Precedent: Scalar CDN `@latest` broke brewpage-openapi.
