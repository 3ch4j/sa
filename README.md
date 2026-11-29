# sa

> Your agents can use API keys freely on your machine. `sa` makes sure those keys **never leave it** for anywhere public.

**Status:** design phase (no code yet). The first version is for personal use; it will scale later.

## The problem

When you give an AI agent API keys so it can write and run tests, the agent will read those keys. Forbidding that is not realistic.
A key only truly **leaks** when it goes out: committed to GitHub, bundled into a website's JavaScript, baked into a Docker image, written into deploy config, or captured in a test recording.

## How `sa` works

1. **Blocks at the exits** — first version (v0.1): git commit/push and GitHub, for every repo on the machine. Later: frontend builds, Docker, deploys, package publishing. A detected key is **blocked**, not just warned about.
2. **Key catalog + web UI** (`sa ui`) — see which keys you have, public/secret labels, the history of blocked leaks, and a "false positive" button.
3. **Exact matching by fingerprint** — `sa` stores only the SHA-256 of each key (never the key itself), so it catches your exact keys anywhere, even ones with unusual formats.
4. **Zero tokens** — the Claude Code hook only reacts to commands that send data out and never adds anything to the context.

## Usage (v0.1)

```
sa install        enable git protection for every repo
sa import .env    tell sa which keys you have (stores fingerprints only)
sa ui             open the management web UI
```

## Documentation

| File | Contents |
|---|---|
| [docs/design.md](docs/design.md) | Threat model, exits, architecture, tech stack |
| [docs/plan.md](docs/plan.md) | Roadmap and decisions |
