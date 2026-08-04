# FAQ and Troubleshooting

## Does it call a model?

Hold Your Voice generates a local, tiered editing brief. You choose whether to give that brief to a human editor, a model, or nobody. Bring the candidate back to `verify` for the dual-engine check.

## Does it tell me whether writing was made by AI?

AI Editor flags configured editorial patterns. VoiceDNA compares a draft with selected writing samples. Authorship sits outside both systems’ scope.

## Why does the README use `node dist/cli.js` instead of `npx`?

The npm package is currently private. Build the source locally with `npm run build`, then invoke the generated CLI. A future public package needs its own documented release path.

## Why did `profile` fail?

It needs an output path and at least two readable samples. Use complete, representative writing from one person. If files are private, keep them outside the repository and out of commits.

## Why did my VoiceDNA score drop?

The candidate differs from the profile in one or more enforced checks: sentence length, avoid-list language, question rate, case style, or dominant point of view. Read the sentence findings and decide whether the profile fits this assignment.

## Why did `verify` exit with `2`?

The candidate missed the release policy. One or both engines may have failed, it may have introduced a new red finding, or lexical preservation may be under 70. Inspect the JSON fields instead of treating the exit code as vague failure.

## Why can a clean AI Editor result still need review?

The ruleset is intentionally small and deterministic. Factual accuracy, citations, reader comprehension, and many editorial problems need a human pass. A clean result means zero current rules fired.

## Why might a catalog pattern be absent from `patterns`?

The 220-pattern catalog is editorial research. A deterministic rule needs a narrower definition, counterexamples, a severity policy, and tests. Keeping the two layers separate prevents documentation claims from outrunning code.

## Can I use a profile for every kind of writing?

You can, but it will be less useful if the samples and draft belong to different contexts. A short social post, a technical tutorial, and a personal essay can all be authentic while having different rhythms, vocabulary, and point of view. Build profiles that match the work you are doing.

## What should I do if a finding is a legitimate exception?

Keep the sentence when the exception is real. Yellow findings are review cues. For a repeated false positive, contribute a counterexample and a narrow policy improvement instead of silently weakening the rule.
