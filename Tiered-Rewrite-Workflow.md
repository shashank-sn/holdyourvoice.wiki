# Tiered Rewrite Workflow

Hold Your Voice makes an editing brief, not a generative rewrite. Its prompt is structured as tiers of importance so a useful lower-level improvement never overrides a higher-level obligation.

## Priority order

| Tier | Priority | Non-negotiable rule |
| --- | --- | --- |
| 0 | Preservation | Keep facts, names, numbers, claims, and every unflagged sentence exactly. |
| 1 | Release blockers | Resolve avoid-list and red findings. |
| 2 | VoiceDNA fidelity | Use the 13-element profile as the writer-specific target. |
| 3 | AI Editor improvements | Address yellow findings only where the repair improves the line. |
| 4 | Output contract | Return only replacement sentences keyed by sentence number. |

Lower tiers never overrule higher ones. The tool explicitly prohibits invented examples, new sections, hooks, CTAs, and extra commentary because those are common sources of factual drift and voice loss.

## What `rewrite-prompt` contains

The generated markdown brief contains:

1. The preservation contract.
2. Separate VoiceDNA and AI Editor scores and pass states.
3. The profile’s avoid list and all red sentence findings.
4. VoiceDNA profile evidence—sentence length, variation, rhythm, paragraph length, case style, point of view, openings, vocabulary, and transitions.
5. Yellow AI Editor findings, then the sentence-only output contract and the original draft.

It does not claim to be a full model prompt for every use case. It is a disciplined set of constraints you can pass to your chosen model or human editor.

## Recommended human workflow

1. Run `analyze` and read both reports.
2. Generate the brief with `rewrite-prompt`.
3. For each flagged sentence, decide whether the finding is valid in context.
4. Make only needed replacement sentences.
5. Run `verify` and manually check facts, meaning, citations, and reader usefulness.

## Recommended model workflow

Paste the tiered brief into the model you choose. Ask it to obey the output contract exactly. Then keep the original draft and candidate as separate files:

```bash
npx holdyourvoice verify draft.md candidate.md profile.json
```

If verification fails, do not ask for a wholesale rewrite. Repair the reported sentences, retain clean ones, and verify again.

## Why sentence keys matter

Sentence numbers reduce ambiguity. A reviewer can see exactly which line changed, compare the candidate with the original, and reject a replacement without touching the rest of the draft. This makes it easier to preserve roughness that carries a writer’s real voice.

## What the rewrite gate cannot protect

The preservation score is a lexical overlap heuristic. It cannot prove that a paraphrase preserved meaning, and it cannot validate factual claims or sources. For consequential writing, require a human factual pass after the technical gate.
