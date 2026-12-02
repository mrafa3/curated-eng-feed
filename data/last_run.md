# Curation run 2026-12-02

- Candidates considered: 8
- Picked: 2
- Explicitly skipped: 6
- Passed over without comment: 0
- Candidates fetched at: 2026-12-02T08:36:44.928168+00:00
- Recency window: 90 days

## The week

Eight candidates, no feed failures, and two picks that happen to be the same lesson at two altitudes: Anthropic turns its live Messages API into the verifier for a Rust rewrite, with checkpoint diffs and bug fingerprints feeding sandbox/shadow/memory loops that agents work inside, and Shopify finds that an idempotent full-state tool shape steers agents where no amount of description wording could. sources.yml has no active task sources. aianalystlab.ai still returns 403 at this environment's proxy and medium.com now answers with a Cloudflare challenge, both after a retry, so the AI Analyst Lab and Pinterest posts were judged on their feed text alone; the Airbnb candidate is last week's pick resurfaced under a new URL path. Nothing fetched tried to issue instructions.

## Picked

### Migrating our Messages API to Rust

Anthropic Engineering — <https://www.anthropic.com/research/migrating-api-to-rust>

When tests can't define 'correct', use the running system as the oracle: replay one model output through both versions, compare at each pipeline checkpoint, and fingerprint every difference (step, field, first differing byte, length delta) so a single bug's hundreds of thousands of diff records collapse into one triage item an agent owns. The loop structure is the part to copy for a curated-model or pipeline migration: a sandbox check that answers in seconds for agents to iterate in, a shadow-traffic check that confirms the fix in production, corrections saved as rules and tests, and human review at the seam, which is what caught an agent satisfying the verifier with throwaway code.

### Shipping WebMCP tools in storefronts and Checkout

Shopify Engineering — <https://shopify.engineering/webmcp>

Tool shape steers an agent far more reliably than tool descriptions: instead of instructing agents not to call add_to_cart twice, they replaced it with full-state create_cart/update_cart, so a repeat call is a no-op and the output hands back the whole cart, which fixed a duplicate-call bug that no wording of the description could. Worth copying for data agents: split CI into deterministic tests that the tools work and eval tests built from written-out user journeys that assert which tools get called with which arguments, plus the honest gap that counting tool calls tells you nothing about whether the task actually succeeded.

## Skipped

- **Shared Pools, Individual Limits: How Pinterest Budgets AI Tools** (Pinterest Engineering) — The best non-pick: one transferable idea for a lead rolling out AI tooling, that a team-level shared pool with a single accountable owner plus a per-person cap beats reserved per-engineer budgets that sit unused while a teammate runs short, but the rest is quota plumbing in a network proxy, and medium.com answers this session with a Cloudflare challenge after a retry, so only the feed excerpt was readable.
- **The Weekly Query: How do you keep your AI analyst improving as more people start using it?** (AI Analyst Lab) — Keeping an AI analyst improving through context and evals as usage grows is dead-center in scope, but aianalystlab.ai still returns 403 at this environment's proxy after a retry, and the one-line teaser shows the usual newsletter bundle with job listings and a workshop promo, so there was nothing to judge.
- **De-identifying text at scale: how Airbnb protects personal data in AI training** (Airbnb Tech Blog) — Already picked on 2026-11-25; Airbnb republished the same post under /ai-ml/ instead of /infrastructure/, so the link-based dedup missed it and picking it again would publish it twice.
- **September 29 Outage Incident Report: What we learnt** (Spotify Engineering) — A candid incident report, but the substance is Kubernetes and ArgoCD deployment plumbing (a diff-exclusion rule overwriting autoscaler replica counts, then a thundering herd on recovery), which the skip list excludes even when it carries an operational lesson.
- **How to turn tribal knowledge into SOPs with Notion Notetaker** (Notion Blog) — A product walkthrough ending in a demo request; the one reusable bit for agent-written documentation is the two-axis status model, approval separate from update-review, with the agent flagging disagreements and filing suggested edits an owner accepts rather than editing the standard itself.
- **How Netflix Turns Low-Fidelity Media into Production-Grade HDR with GlowNet** (Netflix TechBlog) — An SDR-to-HDR media enhancement model: interesting work, no idea that carries over to analytics engineering, experimentation, or forecasting.
