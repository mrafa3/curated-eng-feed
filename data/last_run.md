# Curation run 2026-12-09

- Candidates considered: 10
- Picked: 4
- Explicitly skipped: 6
- Passed over without comment: 0
- Candidates fetched at: 2026-12-08T22:15:56.566755+00:00
- Recency window: 90 days

## The week

Ten candidates, no feed failures, and four picks that each land in a different part of the profile: Airbnb on building coding-agent benchmarks out of real steering corrections and grading them blind across model families, Shopify on extending a product taxonomy from observed usage behind four calibrated single-question LLM judges, Pinterest on reusing one calibration to measure a guardrail metric across hundreds of experiment arms, and Netflix on ghost ads as the fix for exposure dilution. sources.yml has no active task sources. medium.com answers this session with a Cloudflare challenge and craft.faire.com is refused at this environment's proxy, both after a retry, so the Pinterest, Netflix and Faire posts were judged on their feed text alone. Nothing fetched tried to issue instructions.

## Picked

### How Airbnb evaluates coding models

Airbnb Tech Blog — <https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/>

The transferable machinery is how the eval set and the grader get built: cases come from donated agent sessions where an engineer had to step in and correct a run, that correction becomes a test phrased in the engineer's own words, and no case joins a suite until the known-good solution earns full credit, the untouched starting code scores zero, and a second reviewer approves it. Two results worth carrying into any agent eval: an unblinded grader from the model's own family spread one model's scores across 38 points where a blind grader from another family held them within 11, and their cost-per-task figure was correct while spend per engineer still rose 9x once engineers trusted the model with longer autonomous work, so production cost per finished unit of work has to be tracked after a switch, not just the eval number.

### Product option standardization: Making product choices clear to AI

Shopify Engineering — <https://shopify.engineering/option-standardization>

A semantic-layer governance pattern worth borrowing: extend an existing taxonomy from observed usage instead of generating a vocabulary from scratch, settle which property an attribute represents before interpreting its values (a size field on clothing and on a storage device should not compete for one meaning), keep each source system's original wording as an alias so the mapping back to real usage survives a merge, and refuse to treat a smaller vocabulary as the objective. The quality gate is the copyable part: four single-question LLM judges, attribute precision, attribute uniqueness, value precision and value uniqueness, each calibrated against expert human labels to 90-95% agreement, with construction of the vocabulary kept separate from its application so the two layers can fail and be measured independently.

### How Pinterest Scales Safety Measurement Across Thousands of A/B Experiments

Pinterest Engineering — <https://medium.com/pinterest-engineering/how-pinterest-scales-safety-measurement-across-thousands-of-a-b-experiments-1d588b772f1e>

The idea is to stop making every experiment fund its own expensive metric: calibrate a cheap model score once against the labels the platform-level prevalence pipeline already produces, then reuse that single calibration to estimate prevalence daily across hundreds of experiment arms and segments without adding labeling cost. Directly adaptable wherever a guardrail metric is too expensive to measure per experiment, the pattern being one centrally maintained mapping from a cheap signal to the trusted estimate, reused as an experiment metric rather than re-derived each time.

### To Catch an Uplift: Measuring the Impact of Ads on Netflix

Netflix TechBlog — <https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d>

The useful piece is the dilution problem and its fix: when only a fraction of the randomized population is actually exposed to the treatment, comparing all of treatment against all of control buries the effect among people who never saw it, so the ghost ads framework records for each control member the moment the focal ad would have won the auction and compares exposed against counterfactually-exposed. Worth adapting for any experiment where the change reaches only a triggered subset, since logging counterfactual eligibility in the control arm at decision time is what makes a precise readout possible without falling back to a slow geo test.

## Skipped

- **90 days to Black Friday: Rewriting Shopify’s Storefront Renderer in Rust** (Shopify Engineering) — The best non-pick: two real harness mechanisms, a ratchet where a spec marked known_failure fails the build the moment it starts passing so the mark must come off in the same change that fixes it, and a merge gate that puts yes/no questions to a small classifier model and asks each question again with the code's comments stripped so a comment cannot argue the verdict. But the post is an infrastructure rewrite at its core, with half of it on circuit breakers, admission control and autoscaler pressure signals, and the underlying lesson of using the running system as the verifier was already delivered by last week's Anthropic Rust migration pick.
- **Understood, unaligned, or unrouted? Three failures behind one multilingual refusal rate** (Airbnb Tech Blog) — A clean methodological point, that one refusal rate hides three different failures (the model never understood the prompt, understood it without recognizing harm, or recognized it and answered anyway) and each needs a different fix, so every headline metric should be paired with upstream checks on the same items. The domain is multilingual LLM safety rather than data work, and the closest transferable advice, atomic single-question criteria and paired comparisons on the same items, was already carried by the 2026-11-18 Anthropic safety-evaluations pick.
- **Maestro: How Faire personalizes in-app banners with a real-time contextual bandit** (Faire Engineering (The Craft)) — Contextual-bandit personalization architecture, which the skip list excludes; the subtitle's promise of knowing a new model is better before it ships might have carried an off-policy evaluation lesson, but craft.faire.com is refused at this environment's proxy after a retry, so only the opening of the post was readable.
- **Inside Shopify's BFCM war room** (Shopify Engineering) — A look at the people and dashboards behind the Black Friday peak; event coverage rather than a practice the reader could adapt.
- **Shopify’s 2026 BFCM skate game** (Shopify Engineering) — A multiplayer browser game squeezed under 20 MB, which is frontend work the skip list excludes.
- **TreeWalker: Avoiding redundant work across rows and trees** (Shopify Engineering) — A Rust inference engine that scores decision trees faster by avoiding redundant work across rows and trees; low-level performance engineering with nothing that carries into analytics engineering, experimentation or forecasting.
