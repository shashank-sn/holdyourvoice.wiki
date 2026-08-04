# Hold Your Voice Wiki

Hold Your Voice is a local-first writing gate for people who want to revise with evidence rather than a single opaque “AI score.” It is MIT licensed, works from your machine, and does not call an API, start an MCP server, create an account, collect payment, or send your text anywhere.

It evaluates a draft through two deliberately separate programs:

1. **VoiceDNA** compares observable writing characteristics against a profile built from your own local samples.
2. **AI Editor** detects a small, versioned set of deterministic editorial patterns associated with generic, inflated, or formulaic prose.

The programs keep their own findings, score, and pass state. A rewrite is only accepted after it is checked again by both programs and the verification gate finds no new red regressions.

## Start here

```bash
npm install
npm test
npm run build
node dist/cli.js profile profile.json samples/one.md samples/two.md
node dist/cli.js analyze draft.md profile.json
node dist/cli.js rewrite-prompt draft.md profile.json > rewrite-brief.md
node dist/cli.js verify draft.md candidate.md profile.json
```

The repository is currently a private npm package. These local commands are the supported path; `npx holdyourvoice` is not a public install path yet.

Use at least two samples written by the same person, for a similar audience and format where possible. Keep those samples private unless you have clear rights to publish them.

## What Hold Your Voice is—and is not

| It is | It is not |
| --- | --- |
| A portable local CLI and TypeScript library | A hosted writing model or chat product |
| A profile-based style signal plus a rule-based editorial signal | An AI-authorship detector |
| A priority-ordered brief for a human or model you choose | An instruction to rewrite every sentence |
| A regression gate for a candidate rewrite | A truth, citation, legal, or plagiarism checker |

## Product flow

```mermaid
flowchart LR
  S[Local writing samples] --> P[profile]
  P --> D[VoiceDNA JSON profile]
  T[Draft] --> A[analyze]
  D --> A
  A --> V[VoiceDNA report]
  A --> E[AI Editor report]
  V --> R[rewrite-prompt]
  E --> R
  R --> C[Human or chosen model creates candidate]
  T --> G[verify]
  C --> G
  D --> G
  G --> O[Dual-engine release decision]
```

## Documentation map

- [Getting Started](Getting-Started) — installation, commands, and a first run.
- [CLI Reference](CLI-Reference) — argument shapes, standard input, output, and exit codes.
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting) — common questions and failure states.
- [Core Concepts](Core-Concepts) — why the scores remain separate and how a pass works.
- [VoiceDNA](VoiceDNA) — all 13 profile elements, what is measured, and what is enforced today.
- [AI Editor](AI-Editor) — deterministic rules, severity, and the boundary with the 220-pattern catalog.
- [Tiered Rewrite Workflow](Tiered-Rewrite-Workflow) — the exact priority order for human and model edits.
- [Verification and Quality Gates](Verification-and-Quality-Gates) — regression and preservation checks.
- [Pattern Catalog](Pattern-Catalog) — safe use of the public editorial taxonomy.
- [Architecture](Architecture) — source map, contracts, and extension seams.
- [Privacy and Data Rights](Privacy-and-Data-Rights) — data boundaries for local profiles and contributions.
- [Benchmarks and Research](Benchmarks-and-Research) — how to read and reproduce evaluation claims.
- [Contributing](Contributing) — code, test, documentation, and governance workflow.
- [Support](Support) — sponsor maintenance without changing the open-source contract.

The repository’s [README](https://github.com/shashank-sn/holdyourvoice#readme) is the short entry point. This wiki is the operational manual.
