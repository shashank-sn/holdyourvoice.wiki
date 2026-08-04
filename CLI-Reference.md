# CLI Reference

Build the repository before calling the CLI:

```bash
npm install
npm run build
node dist/cli.js
```

The package is private at this stage. `node dist/cli.js` is the supported local command. Every command reads local files; text inputs may use `-` for standard input where a command expects text.

## `profile`

```bash
node dist/cli.js profile profile.json sample-a.md sample-b.md [sample-c.md]
```

Builds a versioned profile from two or more local samples and writes JSON to the first path. It exits with status `1` for missing arguments, unreadable files, invalid input, or fewer than two samples.

The profile contains `version`, `sampleCount`, `metrics`, and `avoid`. The current CLI exposes no avoid-list flag. Manage explicit avoid phrases in a reviewed local profile JSON, or add a narrowly tested CLI feature through a pull request.

## `analyze`

```bash
node dist/cli.js analyze draft.md profile.json
```

Returns formatted JSON with `voiceDna`, `aiEditor`, and aggregate `passed`. Each engine report includes its own `version`, `score`, `passed`, and sentence-addressable findings. `analyze` reports the result and leaves process status for command errors.

## `rewrite-prompt`

```bash
node dist/cli.js rewrite-prompt draft.md profile.json > rewrite-brief.md
```

Prints the five-tier editing brief to standard output. Redirect it to a file when passing the brief to an editor or model. The command never calls a provider or changes the draft file.

## `verify`

```bash
node dist/cli.js verify original.md candidate.md profile.json
```

Returns formatted verification JSON. It exits `0` when the candidate passes and `2` when it fails the release policy. It exits `1` for usage and runtime errors. In automation, `2` means the candidate needs editorial work; `1` means the command itself failed.

## `patterns`

```bash
node dist/cli.js patterns
```

Returns the AI Editor ruleset version and every currently enabled rule, including its regular-expression source, severity, reason, and suggestion. It is the accurate executable coverage list for that checkout.

## Standard-input example

Use standard input for a draft when it is already available in a shell pipeline:

```bash
printf '%s\n' 'A draft sentence.' | node dist/cli.js analyze - profile.json
```

Use an explicit local output path for `profile`.

## Operational advice

Keep original and candidate files separate. Save machine-readable analysis results when you want an audit trail. Store private samples and profiles outside public directories.
