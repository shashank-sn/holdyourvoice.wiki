# AI Editor

AI Editor is the deterministic editorial half of Hold Your Voice. It looks for a versioned, intentionally small ruleset of patterns that often make prose generic, overinflated, formulaic, or less direct.

It is not an AI detector. A pattern can appear in excellent human writing, and a text with no configured pattern can still be weak. The tool flags an edit opportunity; the writer makes the judgment.

## What the program does

For each local sentence, AI Editor tests each enabled regular expression. A match emits a finding with `engine: "ai_editor"`, a stable ID, sentence number, severity, excerpt, reason, and a concrete repair direction. It begins at 100, subtracts 18 for each red finding and 6 for each yellow finding, and passes at 80.

The ruleset has its own version (`RULESET_VERSION`). That version appears in the report so results are traceable as rules change.

## Current rule families

The shipped rules target patterns such as:

| Family | Examples of current IDs | Typical response |
| --- | --- | --- |
| Generic or corporate defaults | `ai.delve`, `ai.leverage`, `ai.holistic`, `ai.robust` | Use the actual verb, mechanism, or evidence. |
| Promotional clichés | `ai.game-changer` | Explain the concrete change. |
| Formulaic structure | `ai.formulaic-connector`, `ai.signpost`, `ai.truth-setup` | State the point directly. |
| Hedging and templates | `ai.hedging`, `ai.not-just` | Make the claim plainly or remove it. |
| Surface patterns | `ai.em-dash`, `ai.question-hook`, `ai.abstract-cluster` | Review context before changing. |

Run `node dist/cli.js patterns` after `npm run build` for the exact executable list in your checkout. That command, not this page, is the operational source of truth.

## Severity policy

Red is reserved for patterns the project currently treats as a hard release concern. Yellow means “inspect this sentence.” Neither severity says who wrote the text or whether the sentence is definitely wrong. The severity policy must remain narrow because false positives damage good writing.

## The public 220-pattern catalog

The project also publishes a much broader [220-pattern editorial catalog](https://github.com/shashank-sn/holdyourvoice/blob/main/docs/patterns/AI-WRITING-PATTERNS-1-220.md). It contains spotting tests, escalation examples, exceptions, and rewrite directions. It is a research and editorial reference, not a claim that all 220 patterns run as regexes.

That separation is a core design rule:

```text
Catalog pattern → deduplicate → define counterexamples → review provenance → write tests → consider executable rule
```

Do not advertise catalog coverage as executable coverage. The CLI should say exactly what it runs.

## Add a rule without creating noise

1. Find the pattern’s catalog entry and legitimate exception.
2. Write a narrow rule with a stable `ai.*` ID, severity, reason, and repair direction.
3. Add a positive test and at least one ordinary counterexample that must not match.
4. Update the ruleset version and relevant docs.
5. Run the full test and release-audit commands.

If a rule requires semantic interpretation, broad genre knowledge, or context the regex cannot see, keep it catalog-only or build a separately tested analysis approach. Do not hide an unreliable judgment behind a definitive score.
