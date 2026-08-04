# Contributing

Contributions are welcome under the project’s MIT license, provided they preserve the local-first, auditable, privacy-conscious design.

## Development loop

```bash
npm install
npm test
npm run check:release
```

Start from a focused branch. Keep a change narrow: one behavior, its tests, and its documentation. Do not refactor unrelated code while changing a rule or metric.

## Adding or changing an AI Editor rule

1. Read the relevant entry in the public pattern catalog and its exception.
2. Add a narrow rule with a stable ID, severity, reason, and suggested repair.
3. Add a matching test and a counterexample that must not match.
4. Re-evaluate score impact and update the version/documentation.
5. Run tests and the release audit before opening a pull request.

Never move a catalog item into the executable ruleset solely because it “sounds AI.” The automation must be specific enough to be useful and honest about its limits.

## Adding or changing VoiceDNA

VoiceDNA changes affect profile compatibility and the rewrite brief. Define the metric in `VoiceDnaMetrics`, calculate it locally, decide whether it is evidence-only or enforced, and explain the threshold or exception policy. Add tests for representative and boundary cases. Bump relevant versions when behavior changes.

Avoid turning every measured style tendency into a hard score penalty. A profile is context-dependent evidence, not a license to erase a writer’s range.

## Documentation standards

Documentation should distinguish:

- What the current code demonstrably does.
- What the 220-pattern catalog recommends for editorial review.
- What historical articles or benchmarks report.
- What remains a proposed direction.

Use generic, rights-cleared examples. Never add client material, private corpora, prompts containing confidential data, account information, or secret configuration to issues, pull requests, tests, or docs.

## Pull requests

Explain the problem, the intended behavior, tests run, documentation changes, and any privacy or compatibility implications. Reviewers should be able to trace every changed line to the stated goal. A green test suite is necessary but does not replace a scope, privacy, and documentation review.

## Release checklist

1. `npm test` passes.
2. `npm run check:release` passes.
3. Public docs match actual runtime behavior.
4. No sample, client, secret, or unlicensed data appears in the diff.
5. Version changes and migration notes are explicit where behavior changed.
