# Core Concepts

## Two engines, not one blended judgment

Most writing tools collapse unlike questions into one number. Hold Your Voice keeps them apart because they answer different questions.

| Engine | Question | Inputs | Current pass threshold |
| --- | --- | --- | --- |
| VoiceDNA | “Does this still resemble this writer’s observable habits?” | Draft + local profile | 75/100 |
| AI Editor | “Does this contain a configured editorial pattern worth flagging?” | Draft | 80/100 |

The pipeline returns `passed: true` only when both pass. It never averages the two scores. That design prevents one engine from hiding the other: a 100 VoiceDNA score cannot offset an AI Editor failure, and vice versa.

## Findings are sentence-addressable

Every finding includes an engine, stable rule ID, severity, sentence number, excerpt, reason, and repair direction. That makes review specific:

```json
{
  "engine": "ai_editor",
  "id": "ai.formulaic-connector",
  "severity": "yellow",
  "sentence": 4,
  "reason": "Formulaic connector.",
  "suggestion": "State the next point directly."
}
```

The goal is not a mysterious verdict. It is an auditable editing decision that a writer can accept, reject, or test.

## Red and yellow mean different things

- **Red** is a release blocker. Current examples include a profile avoid-list phrase and certain configured editorial templates. A candidate with a new red regression cannot pass verification.
- **Yellow** is a targeted review cue. It lowers the engine score but does not automatically mean the sentence must change. A well-earned exception may remain.

Severity is assigned by versioned code, not by a model’s confidence. Change it deliberately, document why, and add counterexamples before widening a rule.

## The profile is evidence, not a personality claim

VoiceDNA is built from local writing samples. It measures text-level habits; it does not infer identity, intent, talent, or authorship. A profile should be treated as a practical editing reference for the samples provided, not a permanent definition of a person.

That distinction matters when writing changes by audience or format. A founder’s short product notes, a literary essay, and a customer-support reply can all be authentic while having different profiles.

## The double-pass rule

The pipeline works in two passes:

1. **Baseline:** analyze the original draft and produce a tiered brief.
2. **Candidate:** verify the rewritten text against the same profile and compare new findings with the baseline.

This catches “fixed one problem, introduced another” edits. Verification also uses a simple lexical preservation score: it takes the original’s words longer than four characters and reports how many still appear in the candidate. It is a safety signal, not semantic equivalence. A writer must still check meaning, facts, and intent.

## What is intentionally outside the scope

Hold Your Voice does not decide whether a claim is true, a source is cited, a text is plagiarism, a person authored it, or a rewrite is legally safe. Pair it with fact checking, permissions review, and human editorial judgment where those matters apply.
