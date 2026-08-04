# Getting Started

## Prerequisites

Use Node.js 20 or newer and npm. The project is TypeScript. It is currently a private npm package, so ordinary use from source happens through the locally built CLI.

```bash
git clone https://github.com/shashank-sn/holdyourvoice.git
cd holdyourvoice
npm install
npm test
npm run build
```

`npm test` compiles the TypeScript and runs the regression suite. `npm run build` creates `dist/cli.js`, the local CLI used below. Do not rely on `npx holdyourvoice` from a fresh machine until a public npm release exists.

## Prepare your local files

Create a directory that never enters source control:

```text
samples/
  one.md
  two.md
draft.md
```

The profile is only as useful as its samples. Prefer complete pieces from one writer. Do not mix ghostwritten, heavily edited, translated, or radically different-format samples unless that blend is genuinely the voice you want to reproduce.

## 1. Build a profile

```bash
node dist/cli.js profile profile.json samples/one.md samples/two.md
```

This calculates a portable JSON profile. It records the number of samples, a schema version, 13 aggregate VoiceDNA measurements, and an optional avoid list. `profile` requires at least two sample paths; it fails clearly with fewer.

Keep `profile.json` local when it derives from private writing. A profile contains aggregates, not source text, but vocabulary and style signals can still be sensitive.

## 2. Inspect a draft

```bash
node dist/cli.js analyze draft.md profile.json
```

The JSON result has two independent reports:

```json
{
  "voiceDna": { "score": 93, "passed": true, "findings": [] },
  "aiEditor": { "score": 88, "passed": true, "findings": [] },
  "passed": true
}
```

Read each report before looking at the aggregate `passed` field. A good AI Editor result does not establish voice fidelity; a good VoiceDNA result does not excuse a red editorial problem.

## 3. Produce an editing brief

```bash
node dist/cli.js rewrite-prompt draft.md profile.json > rewrite-brief.md
```

Give the resulting brief and draft to a human editor or the model you choose. The tool does not call that model. The brief says which sentences were flagged, why, and which constraints outrank others.

Do not request a “better version of everything.” Ask for only the replacement sentences keyed by sentence number. This makes the candidate reviewable and protects clean copy.

## 4. Verify a candidate

```bash
node dist/cli.js verify draft.md candidate.md profile.json
```

`verify` reruns VoiceDNA and AI Editor on the candidate, compares it to the baseline draft, and calculates a coarse preservation score. It exits non-zero if either engine fails, a new red finding appears, or preservation drops below 70. Treat that exit code as a release gate in scripts and CI.

## Useful commands

| Command | Use it when |
| --- | --- |
| `profile <out.json> <samples...>` | You need a new local VoiceDNA profile. |
| `analyze <draft> <profile.json>` | You need independent reports before editing. |
| `rewrite-prompt <draft> <profile.json>` | You need a tiered, line-targeted brief. |
| `verify <original> <candidate> <profile.json>` | You need the candidate gate. |
| `patterns` | You need the exact currently executable AI Editor rules. |

## First-run mistakes

1. **Using one sample.** Add a second representative sample; the CLI intentionally rejects this.
2. **Publishing inputs by accident.** Add `samples/`, drafts, and profiles to your personal `.gitignore`.
3. **Treating yellow as an automatic rewrite.** Yellow is a review cue. Preserve a clean sentence if the suggested change would make it worse.
4. **Skipping verification.** The rewrite brief is the first check; `verify` is the release check.
