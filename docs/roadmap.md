# Roadmap

## First version — v0.1 (personal use, about 1–1.5 weeks)

**Goal:** none of your keys can reach GitHub, whether you or an agent commits them. Zero token cost.

**Scope:**
- Exits: **Git / GitHub only** (D15). Frontend, Docker, deploy, npm in v0.2.
- Vault: **fingerprints (SHA-256) + metadata only**, no key values (D14). Keys stay in `.env`.
- 4 commands: `sa install`, `sa import`, `sa ui`, `sa hook`.

### Steps

| Step | Work | Done when | Estimate |
|---|---|---|---|
| **0. Repo skeleton** | `go.mod`, `Makefile`, `.mise.toml`, minimal CI (build + test + vet). `testdata/`: fake keys in real formats, false-positive bait (UUIDs, git hashes, base64), sample cassettes/snapshots, sample Claude Code hook JSON | `make test` runs on the empty data set | 1 day |
| **1. Scanner** (`scan`) | `rules.toml` with ~25 rules (OpenAI, Anthropic, GitHub, Stripe, AWS, Google, Slack…), candidate string extraction, fingerprint matching, skipping false positives and public-labelled keys | Catches every fake key; ignores the false-positive bait; 1 MB < 50 ms | 2 days |
| **2. Vault** (`vault`, `audit`) + `sa import` | Read `.env*`, detect keys, store fingerprint + name + provider + last 4 characters; JSONL log | `sa import .env` produces the right catalog; the vault file contains no key values | 1 day |
| **3. Global git hooks** (`githook`) + `sa install` | pre-commit (staged changes, sensitive file names, `.env` in `.gitignore`), pre-push (every commit about to be pushed); chain to the repo's own hooks (husky…) | A commit/push containing a key is blocked in **any repo**, with a one-line reason | 1.5 days |
| **4. Claude Code plugin** (`cchook`, `sa-hook`) | Watch `git commit`, `git push`, `gh pr/issue/gist/release`; block `--no-verify`, `-c core.hooksPath=`; fail-closed wrapper | Other commands: 0 tokens, < 10 ms. Binary removed → hook **blocks** | 1 day |
| **5. Web UI** (`sa ui`) | Key list (name, provider, …last 4 characters, public/secret label, times blocked); add key (hashed in the browser, value never sent anywhere); block history; **False positive** button | The whole catalog and false positives can be managed without the CLI | 2 days |
| **6. Real-world trial** | Run on your real repos for a few days, fix false positives | One week without an unresolvable false block | 2–3 days |

### Definition of done for v0.1

- [ ] Steps 0–6 all meet their "Done when" column
- [ ] Performance targets in [stack.md](stack.md) are met
- [ ] An **agent** has no way to bypass checks on its own (false positives only in the web UI)
- [ ] The README explains install and use in 5 minutes

## v0.2 — the remaining exits

- Web frontend: `VITE_` / `NEXT_PUBLIC_`… variables holding secret keys, scanning build output and source maps
- Docker: Dockerfile, `.dockerignore`, compose, images before push
- Deploy / infrastructure: Kubernetes, Helm, Terraform (`tfstate`), platform config files, CI
- `npm publish`
- `sa doctor`: find repos overriding hooks, check the installation

## v0.3 — full vault (only if needed)

- Store encrypted key values (Argon2id + XChaCha20-Poly1305), master password, view/copy in the web UI
- Expiry dates, rotation links, rotation reminders

## Later (when growing into a community project)

- Full macOS support, Windows; GitLab; other agents (Codex, OpenCode…)
- Public release: one-command install, signed releases
- Scanning old git history, scanning Docker images layer by layer
