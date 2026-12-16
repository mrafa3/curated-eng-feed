# Curation run 2026-12-16

- Candidates considered: 11
- Picked: 3
- Explicitly skipped: 8
- Passed over without comment: 0
- Candidates fetched at: 2026-12-16T04:58:39.144762+00:00
- Recency window: 90 days

## The week

Eleven candidates, no feed failures, and three picks: Pinterest on an internal data science agent built to follow an analyst's sequence, Booking.com on adaptive best arm identification as the alternative to an even A/B/n split, and Netflix on capturing GenAI requests at the shared gateway without making capture a dependency of serving. sources.yml has no active task sources. Every medium.com-hosted post (Netflix, Pinterest, Lyft, Booking) answers this session with a Cloudflare challenge after a retry, and aianalystlab.ai is refused at this environment's proxy, so those posts were judged on their feed text alone; only the Notion post could be read in full. Nothing fetched tried to issue instructions.

## Picked

### Building an internal data science agent at Pinterest

Pinterest Engineering — <https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4>

Dash is organized around imitating the analyst's sequence rather than answering in one shot: gather context, state assumptions out loud, break the pull into discrete SQL steps, interpret, then write up the finding. The six-layer split (execution, context, and the layers above) is a useful decomposition for the reader's own documentation and triage agents, and the trajectory from one person's side project to 350 users and an official productionized tool is a realistic adoption path for an internal analytics assistant.

### Robust best arm identification

Booking.com ML & DS — <https://booking.ai/robust-best-arm-identification-c1ba4a33c0a0>

Names the cost most teams absorb silently when they test four ranking policies or six banner variants at once: an even A/B/n split needs at least n times the sample plus multiple-testing correction, and sends equal traffic to the variants that are hurting customers. Best arm identification reallocates traffic adaptively toward the leaders instead, which is the right frame when the question is 'which of these candidates wins' rather than 'does this one change help'.

### How Netflix Sees Inside GenAI Requests

Netflix TechBlog — <https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a>

The structural choice worth copying is capturing what was sent to and returned from a model at the shared gateway, not inside each application, so one capture path turns every interaction into analytical records usable for evals and debugging. Their governing constraint is the one to adopt alongside it: capture is budgeted so that if it is slow or down the model request still completes, which keeps an observability pipeline from becoming a dependency of serving.

## Skipped

- **Research on the shape of AI at work** (Notion Blog) — The best non-pick: the finding that non-executive managers and coordination-heavy roles (support, HR, ops, product) are adopting AI fastest while the executives writing AI strategy lag is a genuinely useful pointer on where to seed agent adoption, but it is drawn from Notion's own product-usage counts with no methodology beyond 'aggregated and anonymized', and the advice stops at 'look at what those teams manage'.
- **Meet the Builder: Introducing the Applied Scientist Role at Lyft Data Science** (Lyft Engineering) — Adding a third archetype because bespoke-algorithm-to-production work fit neither the Decisions nor the Algorithms track is a real ownership-boundary decision, but the post is written for candidates and spends itself on the interview loop rather than on how the split changed the team's work.
- **Are your metrics making your product worse?** (AI Analyst Lab) — Simpson's paradox and metric design are on topic, but this is the weekly roundup format built around ten job postings and upcoming free lessons, and aianalystlab.ai is refused at this environment's proxy so the metrics section could not be read.
- **The Weekly Query: What does a data leader actually do to roll out reliable AI Analytics?** (AI Analyst Lab) — Metric ownership and an AI-analytics rollout guide are squarely in scope, but the post is a link roundup wrapped around eight job listings and a workshop promo, and the site is refused at this environment's proxy, so there was no way to confirm a usable idea underneath.
- **Isolating, observing and controlling AI agents** (Netflix TechBlog) — Agent identity, sandboxing and credential scoping across arbitrary harnesses is security plumbing, which the skip list excludes.
- **Beyond the MLP: Sequence modeling for search filter ranking at Airbnb** (Airbnb Tech Blog) — Two generations of a filter-ranking model architecture, with the lesson about sequence modeling rather than evaluation or experimentation.
- **Inference in Netflix’s Model Serving: From Classical ML to LLMs** (Netflix TechBlog) — Moving inference out of the JVM onto Triton and the Open Inference Protocol; model-serving infrastructure with nothing that carries into analytics engineering or experimentation.
- **Rebuilding Notion Calendar for iOS** (Notion Blog) — A native iOS app rebuild, which is mobile work the skip list excludes even though it draws a lesson about a small team working alongside agents.
