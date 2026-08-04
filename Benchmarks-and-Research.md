# Benchmarks and Research

Hold Your Voice separates reproducible code behavior from editorial research claims. The CLI’s tests prove specific local contracts. They do not prove a universal claim about generated writing, model authorship, or every writer’s voice.

## Historical reference material

The repository preserves a product-era comparison in [docs/BENCHMARKS.md](https://github.com/shashank-sn/holdyourvoice/blob/main/docs/BENCHMARKS.md), with related public articles:

- [Voice Memory Composer](https://holdyourvoice.com/blog/voice-memory-composer)
- [Hold Your Voice vs GPT-5.6 writing](https://holdyourvoice.com/blog/hold-your-voice-vs-gpt-5-6-writing)

Read those as dated reference material. They are not a live leaderboard and should not be presented as a reproducible, model-independent benchmark unless all inputs, permissions, prompts, model versions, settings, and evaluation process are available for rerun.

## What a credible future benchmark needs

| Requirement | Why it matters |
| --- | --- |
| Rights-cleared corpus | A benchmark cannot be open if its source writing is not. |
| Frozen task set | Prevents selection after results are known. |
| Exact model and editor settings | Outputs change with versions, system prompts, temperature, and tools. |
| Published rubric | Makes “better” inspectable rather than impressionistic. |
| Blind or independently reviewed scoring | Reduces preference for the product under test. |
| Per-dimension results | Voice fidelity, AI-pattern residue, factual preservation, and edit scope are different outcomes. |
| Failure cases | A credible report shows where the approach did not work. |

## Recommended evaluation design

1. Define the unit of evaluation and the target writer before generating anything.
2. Obtain explicit rights for every sample and publish only material cleared for public release.
3. Freeze prompts, profiles, editing policies, and model versions.
4. Score the output separately for VoiceDNA fit, AI Editor residue, factual preservation, and human editorial preference.
5. Publish aggregate results with confidence/uncertainty where meaningful, plus representative failures that are safe to share.

Do not use one aggregate score to make claims about voice fidelity and factual preservation together. A candidate can score well on one while failing the other.

## Reproducible code checks

The current repository provides the following direct evidence:

```bash
npm test
npm run check:release
```

These checks verify contracts such as independent engine scoring, 13-element profile creation, tier order, and rule regression behavior. They are necessary for maintainability, but they are not substitutes for a research study.
