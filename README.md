# openclaw-docs — PQSafe Cookbook Contribution

> **Submitted for upstream merge: 2026-05-14**
> Commit: [6897f17](https://github.com/rayc0/docs/commit/6897f17912406bc63709e4c2c8a00e9f0e4bd173)
> Branch: `cookbook/payment-security-patterns`
> Upstream compare: https://github.com/openclaw/docs/compare/main...rayc0:docs:cookbook/payment-security-patterns
> Author: Raymond Chau (PQSafe) — raymond@pqsafe.xyz
>
> The added file `docs/cookbook/payment-security-patterns.md` (~400 lines) documents
> the SpendEnvelope + `before_tool_call` interception pattern for payment-capable
> OpenClaw skills, with a reference implementation in `@pqsafe/openclaw`.
> A PR was submitted to `openclaw/docs` but PRs are currently disabled at repo level —
> this fork serves as the public, timestamped record of the contribution pending merge.

---

# openclaw-docs

Mirror repo for the published OpenClaw docs site.

Source of truth lives in [`openclaw/openclaw`](https://github.com/openclaw/openclaw), under `docs/`.

## How it works

1. English docs are authored in `openclaw/openclaw`.
2. `openclaw/openclaw/.github/workflows/docs-sync-publish.yml` mirrors the docs tree into this repo.
3. This repo stores the published docs tree plus generated locale output.
4. `openclaw/docs/.github/workflows/translate-zh-cn.yml` and `translate-uk.yml` run on push, schedule, and release dispatch to refresh `docs/zh-CN/**` and `docs/uk/**`.

## Translation behavior

- zh-CN and uk pages are generated output.
- Each translated page stores `x-i18n.source_hash`.
- The translate workflow computes a pending file list before calling the model.
- If no English source hashes changed, the workflow skips the expensive translation step entirely.
- If files changed, only the pending files are translated.
