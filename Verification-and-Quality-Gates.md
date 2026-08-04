# Verification and Quality Gates

The first analysis finds issues in the existing draft. Verification answers a different question: did the candidate improve the relevant constraints without introducing new blockers or discarding too much of the original?

## The verification contract

`verify(original, candidate, profile)` does the following:

1. Analyzes the original to establish the baseline findings.
2. Analyzes the candidate with the same VoiceDNA profile and AI Editor ruleset.
3. Marks candidate findings not present in the baseline as regressions, keyed by engine, rule ID, and sentence number.
4. Calculates preservation from retained original words longer than four characters.
5. Passes only if both engine reports pass, no new red regression exists, and preservation is at least 70.

The CLI returns a non-zero exit code on failure. Shell scripts and CI should rely on the exit code rather than trying to parse prose output.

## Read the fields independently

| Field | Meaning | Do not mistake it for |
| --- | --- | --- |
| `voiceDna.score` | Current candidate fit against the local profile | A measure of prose quality |
| `aiEditor.score` | Current candidate result against enabled editorial rules | AI authorship probability |
| `regressions` | New candidate findings relative to the baseline | Every change or every problem |
| `preservationScore` | Coarse retained-vocabulary ratio | Semantic equivalence |
| `passed` | Composite release decision under current policy | Human editorial approval |

## Example release decision

A candidate can fix a red avoid-list phrase yet still fail if it adds a new red pattern elsewhere. It can also pass both engines but fail preservation if it replaces too much of the original vocabulary. Both outcomes are intentional: an edit must satisfy the dual program and remain close enough to the source to warrant review rather than a wholesale replacement.

## Quality gates beyond the CLI

Before publishing important work, add checks that Hold Your Voice does not perform:

- Verify names, numbers, quotations, and source links against primary material.
- Read the candidate aloud for clarity and intended tone.
- Confirm permissions for samples, client material, testimonials, and claims.
- Check that citations, legal language, and accessibility requirements remain correct.

## Tests and release audit

The repository includes tests for the independent-score contract, all 13 VoiceDNA measurements, tier ordering, and AI-rule regression behavior.

```bash
npm test
npm run check:release
```

`check:release` is a public-safety audit. Run it before a release or a documentation claim that expands product scope. It helps prevent accidental inclusion of private operational material or disallowed public-surface patterns.

## When a verification failure is right

Do not tune thresholds just to turn a candidate green. First inspect the reported sentence, decide whether the profile is representative, and make the smallest justified repair. If a policy is truly wrong, change code, tests, documentation, and the version together.
