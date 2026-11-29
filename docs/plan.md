# Plan

1. [Roadmap](#roadmap)
2. [Decisions](#decisions)

Technical details live in [design.md](design.md).

---

## Roadmap

### v0.1 — first version (personal use, about 1–1.5 weeks)

**Goal:** none of your keys can reach GitHub, whether you or an agent commits them. Zero token cost.

**Scope:** Git / GitHub exit only (D15) · vault stores fingerprints + metadata only, keys stay in `.env` (D14) · 4 commands: `sa install`, `sa import`, `sa ui`, `sa hook` (D16).

| Step | Work | Done when | Estimate |
|---|---|---|---|
| **0. Repo skeleton** | `go.mod`, `Makefile`, `.mise.toml`, minimal CI. `testdata/`: fake keys in real formats, false-positive bait (UUIDs, git hashes, base64), sample cassettes/snapshots, sample Claude Code hook JSON | `make test` runs | 1 day |
| **1. Scanner** (`scan`) | `rules.toml` with ~25 rules (OpenAI, Anthropic, GitHub, Stripe, AWS, Google, Slack…), candidate extraction, fingerprint matching, skipping false positives and public keys | Catches every fake key; ignores the bait; 1 MB < 50 ms | 2 days |
| **2. Vault** (`vault`, `audit`) + `sa import` | Read `.env*`, detect keys, store fingerprint + name + provider + last 4 characters; JSONL log | Correct catalog from `sa import .env`; vault file holds no key values | 1 day |
| **3. Global git hooks** (`githook`) + `sa install` | pre-commit, pre-push, `.env` in `.gitignore`, chaining to repo hooks (husky…) | A commit/push containing a key is blocked in **any repo**, with a one-line reason | 1.5 days |
| **4. Claude Code plugin** (`cchook`, `sa-hook`) | Watch `git commit`, `git push`, `gh …`; block `--no-verify`, `-c core.hooksPath=`; fail-closed wrapper | Other commands: 0 tokens, < 10 ms. Binary removed → hook **blocks** | 1 day |
| **5. Web UI** (`sa ui`) | Key list, add key (hashed in the browser), block history, **False positive** button | Catalog and false positives fully manageable without the CLI | 2 days |
| **6. Real-world trial** | Run on your real repos, fix false positives | One week with no unresolvable false block | 2–3 days |

**Definition of done:**

- [ ] Steps 0–6 meet their "Done when" column
- [ ] Performance targets in [design.md](design.md#performance-targets-p95-measured-in-ci) are met
- [ ] An **agent** has no way to bypass checks (false positives only in the web UI)
- [ ] The README explains install and use in 5 minutes

### v0.2 — remaining exits

Frontend, Docker, deploy / infrastructure, package publishing (see [design.md § v0.2](design.md#v02--remaining-exits-every-platform-generic-scanning--d8)) · `sa scan` · `sa doctor` · fuzzing.

### v0.3 — full vault (only if needed)

Encrypted key values with a master password, view/copy in the web UI · expiry dates, rotation links, rotation reminders.

### Later — community release

Full macOS, Windows · GitLab · other agents (Codex, OpenCode…) · one-command install, signed releases · old git history and Docker layer scanning.

---

## Decisions

Recorded so they don't get re-argued. To change one, edit it here with the reason.

| # | Date | Decision | Reason |
|---|---|---|---|
| D1 | 2026-11-29 | Name **sa**: binary `sa`, repo `sa` (renamed from `security-agent` on 2026-11-30) | Short, easy to type |
| D2 | 2026-11-29 | Written in **Go** | Single binary, fast startup (hooks run often), easy to distribute |
| D3 | 2026-11-29 | **Claude Code** only in v0.1 | Do one agent well; keep an adapter boundary for others |
| D4 | 2026-11-29 | **Small and personal first**, community product later | Avoid scope creep; prove it on real work |
| D5 | 2026-11-29 | **Agents may read and use keys on the machine.** No blocking reads, no proxy, no `vault://`, no approval prompts | Agents must run tests with real keys fully automatically; blocking reads breaks that and can't be enforced anyway |
| D6 | 2026-11-29 | Guard the **exits**: git/GitHub, test artifacts, frontend, Docker, deploy, publishing | A key only leaks when it leaves the machine |
| D7 | 2026-11-29 | Detections are **blocked**; the only override is a false-positive mark in the web UI | "Extreme" requirement; no bypass env variable an agent could set |
| D8 | 2026-11-29 | **Every deploy platform**, through generic scanning instead of per-platform integrations | Platform-independent |
| D9 | 2026-11-29 | **GitHub** only in v0.1 | The platform in use |
| D10 | 2026-11-29 | Keep a **key vault + localhost web UI** (`sa ui`); in v0.1 a fingerprint catalog (D14) | Track keys; fingerprints for exact matching; public/secret labels against false positives |
| D11 | 2026-11-29 | **Fewest tokens:** no long md in context, no MCP, silent hooks | Goal from the start |
| D12 | 2026-11-29 | Drop "token compression across the repo" | A different problem |
| D13 | 2026-11-29 | Stack: Go + POSIX `sh` + plain HTML/CSS/JS; v0.1 has one external library (`BurntSushi/toml`), `x/crypto` in v0.3 | Less supply-chain risk; token cost doesn't depend on language |
| D14 | 2026-11-30 | v0.1 vault stores **only SHA-256 fingerprints + metadata**, never key values; keys stay in `.env` | No password or crypto needed; a stolen vault file is harmless; blocking works just as well |
| D15 | 2026-11-30 | v0.1 guards only **Git / GitHub**; other exits in v0.2 | Most common leak path; test artifacts are covered since they must be committed to leak |
| D16 | 2026-11-30 | v0.1 commands: `install`, `import`, `ui`, `hook`; false positives **only** in the web UI | No CLI path for an agent to bypass checks |
| D17 | 2026-11-30 | Docs consolidated into `README.md`, `docs/design.md`, `docs/plan.md` | Seven overlapping files were hard to keep in sync |

### Considered and rejected

| Option | Why |
|---|---|
| A single `.md` reminder file | Advice only: forgettable, overridable by prompt injection, costs tokens every turn |
| Blocking agents from reading `.env` / key files | Breaks automated testing; bypassable with a script |
| `vault://` + `sa run` with a password prompt | Agents can't run tests on their own |
| Approving each key use in the web UI | Can't be automated |
| Proxy swapping a fake key for the real one | Strong but complex; unnecessary given D5 |
| Encrypted key values already in v0.1 | Adds password, crypto, lock screen without better blocking; moved to v0.3 |
| Mixing in Rust/Python/Node/TypeScript | No token or meaningful speed gain; more tooling |
