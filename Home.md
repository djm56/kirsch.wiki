# Kirsch

Kirsch is an open-source, **terminal-native coding agent written in Go**. It works inside a Git repository, investigates your code, proposes small reviewable patches, and runs commands under a policy you control. Every patch waits for your approval; nothing is written without it.

**Current release:** v0.1.1 (19 November 2026) — security release, Go 1.26.11, fixes GO-2026-6859 (net/http).

## Links

- **User documentation:** [maidens.co.za/kirsch/docs/](https://maidens.co.za/kirsch/docs/)
- **Releases:** [github.com/djm56/kirsch/releases](https://github.com/djm56/kirsch/releases)
- **Issues:** [github.com/djm56/kirsch/issues](https://github.com/djm56/kirsch/issues)

## Quick start

```bash
go install github.com/djm56/kirsch/cmd/kirsch@latest
kirsch doctor
```

Or download a release archive from the [releases page](https://github.com/djm56/kirsch/releases). The [install page](https://maidens.co.za/kirsch/docs/install/) has the full walkthrough including checksum verification.

## What it does

- Investigates code: reads, lists, searches files, shows diffs
- Proposes small unified-diff patches — every patch waits for your approval
- Runs commands under a policy: exact-match allowlist, session grants, or explicit approval
- Keeps a durable, resumable local JSONL session log
- Compacts long conversations to stay within the model's context window
- Shows session token counts and cost in the status bar
- Checks the install with `kirsch doctor`

## This wiki

| Page | Contents |
|------|----------|
| [Development setup](Development-setup) | Requirements, build, test, run from source |
| [Architecture](Architecture) | Package layout, dependency rules, design principles |
| [Contributing](Contributing) | How to contribute, PR process, code standards |
| [Release process](Release-process) | How to tag and publish a release |
