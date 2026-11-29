# Architecture (v0.1)

v0.1 scope: the Git/GitHub exit, and a vault that stores only fingerprints. Parts for v0.2 onward are listed at the end.

## Overview

```
                            ┌──────────── binary: sa ─────────────┐
 git commit / push ────────▶│ githook ─┐                          │
 (every repo, global hook)  │          ├─▶ scan ◀── rules.toml    │
 Claude Code (Bash) ───────▶│ cchook  ─┘     ▲                    │
                            │                └── vault (fingerprints, false positives)
 sa import .env ───────────▶│ cli ──────────▶ vault               │
                            │                                     │
 browser ◀──── http ────────│ ui ──▶ vault, audit                 │
 (127.0.0.1)                └─────────────────────────────────────┘
```

## Components

| Package | Job |
|---|---|
| `scan` | Takes content, returns detections (file, line, provider, which vault key). Two detection methods: per-provider regex rules, and fingerprint matching. Skips keys labelled public and entries marked as false positives |
| `githook` | Global git hooks: pre-commit, pre-push; chains to the repo's own hooks if any |
| `cchook` | Reads JSON from Claude Code, recognises git/gh commands that need checking, returns block or allow |
| `vault` | Key catalog: fingerprints + metadata; false-positive list |
| `audit` | Log: keys added/removed, every block (repo, file, line, which key), every false-positive mark |
| `ui` | Localhost web server + UI embedded in the binary |
| `cli` | The 4 commands below |

## Commands

| Command | Job |
|---|---|
| `sa install` | Enable the global git hooks (`git config --global core.hooksPath`), print instructions for installing the Claude Code plugin |
| `sa import [file…]` | Read `.env*`, detect keys, store their fingerprints in the vault. Defaults to `.env*` in the current directory |
| `sa ui` | Open the management web UI (opens the browser automatically) |
| `sa hook git <pre-commit\|pre-push>` · `sa hook claude` | Internal, called only by hooks |

There is no CLI command for marking false positives: it is done only in the web UI, so the agent can't bypass checks (D16).

## Blocking flow

1. You or an agent run `git commit` / `git push` / `gh …`.
2. The git hook (or the Claude Code hook) collects what to scan: staged changes, commits about to be pushed, or the `gh` command's content.
3. `scan` scans it.
4. Nothing found → exit 0, **print nothing** (0 tokens).
5. Something found → **block**, one line per detection:
   `sa: BLOCKED — tests/recording.json:8 contains key openai-prod. Remove it, or mark a false positive in sa ui.`
6. Log it; the web UI shows it.

## Fingerprint detection

- The vault stores the **SHA-256** of each key, never the value.
- When scanning: split content into candidate strings (cutting at characters that can't be part of a key, such as whitespace, quotes, `=`, `:`), keep strings of 16+ characters, hash them and look them up in the fingerprint set.
- Catches your exact keys, including ones with unusual formats that regex rules don't know.
- Limitation: only safe for long random keys (API keys). `sa import` skips values shorter than 16 characters, because short passwords could be guessed back from their fingerprint.

## Data

| File | Contents |
|---|---|
| `~/.local/share/sa/vault.json` | Per key: name, provider, fingerprint, last 4 characters, public/secret label, date added |
| `~/.local/share/sa/allow.json` | False-positive entries (fingerprint, or rule + path) |
| `~/.local/share/sa/audit.jsonl` | Append-only log |
| `~/.local/share/sa/githooks/` | Global git hook scripts |
| `.sa.toml` (repo root, optional) | Extra ignored paths for that repo |

Files are `0600`, directories `0700`. Writes go to a temp file and are then renamed, so a file is never left half-written.

## Web UI (`sa ui`)

- Listens only on `127.0.0.1`, random port, session token in the URL `#fragment` (never printed to the terminal), Host/Origin checks, strict CSP; shuts down when the tab is closed.
- No password: the vault holds no key values (D14).
- Screens:
  - **Key list:** name, provider, `…last 4 characters`, public/secret label, times blocked; add / remove / relabel.
  - **Add key:** paste the key; the browser computes the SHA-256 itself (Web Crypto) and sends only the fingerprint to the server. The key value never leaves the page.
  - **Block history:** time, repo, file, line, which key; a **False positive** button.

## Claude Code plugin

```
plugin/
├── .claude-plugin/plugin.json
└── hooks/
    ├── hooks.json      PreToolUse, matcher "Bash", short timeout
    └── sa-hook         sh wrapper: binary missing or failing → exit 2 (block)
```

Commands checked in v0.1: `git commit`, `git push`, `gh pr|issue|gist|release`, and any git command with `--no-verify` or `-c core.hooksPath=` (always blocked).
No skill, no md file in context, no MCP → no fixed token cost.

## Repo layout

```
sa/
├── main.go
├── scan/  githook/  cchook/  vault/  audit/  ui/
├── rules.toml
├── plugin/
├── testdata/
├── Makefile  .mise.toml  go.mod
└── docs/
```

## From v0.2 on

- Package `exits`: frontend, Docker, deploy, npm (see [exits.md](exits.md) sections 3–6); commands `sa scan`, `sa doctor`.
- v0.3: store encrypted key values → adds a master password, lock screen, `x/crypto`.

Tech stack: see [stack.md](stack.md).
