# Architecture

Hold Your Voice is a compact TypeScript package. Its architecture is intentionally small so users can inspect the rules, reproduce a result locally, and change behavior with tests.

## Source map

| File | Responsibility |
| --- | --- |
| `src/contracts.ts` | Public data shapes: profiles, findings, engine reports, analysis, verification. |
| `src/text.ts` | Local sentence, paragraph, word, and basic statistical helpers. |
| `src/voice-dna.ts` | Builds 13-element profiles and generates VoiceDNA findings. |
| `src/ai-editor.ts` | Holds the versioned deterministic AI Editor rules and scoring. |
| `src/pipeline.ts` | Runs both engines, builds tiered prompts, and verifies candidates. |
| `src/cli.ts` | Maps shell commands to local file reads and JSON/markdown output. |
| `src/pipeline.test.ts` | Contract and regression tests. |
| `scripts/release-audit.mjs` | Public release-safety audit. |

## Data contracts

`Finding` is the common currency between engines. It identifies the engine, stable rule ID, severity, sentence, excerpt, reason, and repair suggestion. `EngineReport` wraps a version, score, pass state, and findings. `Analysis` has one report per engine and an explicit composite pass state.

`Verification` extends `Analysis` with `preservationScore` and `regressions`. This keeps verification result data machine-readable rather than hiding it inside a string prompt.

## Runtime flow

```mermaid
flowchart TD
  CLI[CLI command] --> Files[Read local text files]
  Files --> Profile[Profile JSON]
  Files --> Pipeline
  Profile --> Pipeline
  Pipeline --> DNA[analyzeVoiceDna]
  Pipeline --> Editor[analyzeAiEditor]
  DNA --> Analysis[Separate engine reports]
  Editor --> Analysis
  Analysis --> Prompt[rewritePrompt]
  Analysis --> Verify[verify]
  Verify --> Output[JSON and exit status]
```

There is no network client in this path. The CLI reads paths supplied by the user, runs local functions, and prints results. A generative model belongs outside the package: the user may take a generated brief to any editor, then bring the candidate back for verification.

The package is currently private on npm. Build a repository checkout with `npm run build`, then invoke `node dist/cli.js`; this is the supported path until a published package is deliberately released.

## Scoring and pass composition

Each engine owns its scoring formula and threshold. `pipeline.analyze` calls both and calculates `passed` with logical AND. It never turns scores into one weighted average.

`pipeline.verify` analyzes original and candidate independently, identifies newly introduced findings by `engine:id:sentence`, measures lexical preservation, and applies its release policy. The original is not assumed perfect; baseline findings remain visible rather than being called regressions.

## Safe extension seams

- **New editorial rule:** add a `Rule` in `ai-editor.ts`, keep its stable ID, and add positive and negative tests.
- **New VoiceDNA metric:** add it to `VoiceDnaMetrics`, calculate it in `profileMetrics`, document its interpretation, and decide whether it is evidence-only or a finding policy.
- **New CLI command:** keep file I/O in `cli.ts`; keep analysis logic in the domain modules.
- **Prompt policy change:** edit `rewritePrompt` and tests together. Tier 0 through Tier 4 order is a public contract.

Avoid adding remote calls, opaque model decisions, or automatic file mutations without an explicit product decision. They would change the local-first and auditable core.

## Versioning

The profile schema and overall analysis use a version string. AI Editor exposes a separate ruleset version. If a behavior change affects comparable results, update the relevant version and state the migration or compatibility effect in release notes.
