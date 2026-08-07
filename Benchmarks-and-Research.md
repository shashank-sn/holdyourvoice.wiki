# benchmarks and research

the project may link to the public Voice Memory Composer and Hold Your Voice versus GPT-5.6 articles. treat them as dated historical reference material rather than a live leaderboard or universal performance claim.

a reproducible benchmark needs a rights-cleared corpus, frozen tasks, exact model and editor settings, a published rubric, separate VoiceDNA-fit, AI-pattern-residue, factual-preservation, and human-preference dimensions, plus failure cases and limitations.

## constrained rewrite harness

the rewrite harness tests a narrower question than a model leaderboard: can a captured lower-tier response revise only the flagged sentences in a frozen task, preserve the factual plane, and reach the same editorial decision under a declared routing policy?

the task packet records the source draft, eligible sentence numbers, VoiceDNA brief, and optional CopySpec. the package never calls a provider. a caller chooses whether to forward the packet, then submits the captured response for local validation.

the path has hard stops:

- unknown, duplicate, or clean-sentence replacements fail before a candidate exists;
- only two transparent response repairs exist: a stringified replacement list and an exact outer JSON code fence;
- VoiceDNA, AI Editor, regression, lexical-preservation, and CopySpec checks run before semantic review;
- three independent semantic evaluators must unanimously return a clean, schema-valid verdict. disagreement, action drift, dropped objects, weakened constraints, unsupported claims, and clarity regressions all escalate to an editor.

a deterministic pass records that a candidate survived the local contract. the evaluator rule decides whether it can move beyond semantic review.

the included synthetic case and live model trials document the implementation. a lower-tier route is eligible for promotion only after a pre-registered, rights-cleared locked benchmark records its model settings, evaluator verdicts, escalation rate, factual failures, and all-in cost.
