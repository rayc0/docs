# OpenClaw Cookbook: Payment Security Patterns

**Submission author:** Raymond Chau Yik-Chun ([@rayc0210](https://github.com/rayc0210))
**Submitted upstream:** 2026-05-05 via PR to openclaw/docs
**PR status:** Awaiting merge (PR submission blocked by upstream GitHub PR settings)
**Commit:** 6897f17
**Full content live at:** https://pqsafe.xyz/cookbook/payment-security-patterns

---

## What This Is

A cookbook entry for the [OpenClaw](https://openclaw.ai) skill ecosystem covering
**cryptographic payment mandate patterns** for AI agent frameworks. It implements
the FIDO Alliance AP2-PQ profile published April 28, 2026.

## Why It's Here

The upstream OpenClaw docs repository has PR submissions disabled. This fork branch
preserves the contribution with a timestamp-verified commit so the work is
independently auditable even if the upstream merge never happens.

## Content

The cookbook entry covers:
- **Threat model**: hallucinated recipients, prompt-injected amounts, replayed mandates, ClawHavoc supply-chain vector
- **SpendEnvelope primitive**: the cryptographic mandate struct (fields, canonical serialization, ML-DSA-65 signature)
- **before_tool_call interception**: how OpenClaw's hook system enforces the mandate layer
- **Reference implementation**: `@pqsafe/openclaw` (TypeScript) — full walkthrough + internal hook code
- **Framework recipes**: LangChain, CrewAI, OpenClaw (Python + TypeScript)
- **Migration guide**: from ECDSA-only to hybrid ML-DSA-65, compatible skills (Alipay AI Pay, CashClaw, ClawRouter)
- **Standards alignment**: FIDO Alliance Agentic Authentication TWG, AP2-PQ profile

## Packages Referenced

| Package | Language | Install |
|---|---|---|
| `@pqsafe/openclaw` | TypeScript | `npm install @pqsafe/openclaw` |
| `langchain-pqsafe` | Python | `pip install langchain-pqsafe` |
| `pqsafe-pay` (ClawHub skill) | Any | `clawhub install pqsafe-pay` |

## Read the Cookbook

- **Live rendered:** https://pqsafe.xyz/cookbook/payment-security-patterns
- **Raw markdown:** https://pqsafe.xyz/cookbook/payment-security-patterns/index.md
- **This branch:** [docs/cookbook/payment-security-patterns.md](./docs/cookbook/payment-security-patterns.md)

## License

MIT (consistent with openclaw/docs). The `@pqsafe/openclaw` SDK is Apache-2.0.
