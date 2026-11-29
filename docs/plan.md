# Plan

1. [Roadmap](#roadmap)
2. [v0.1 features](#v01-features)
3. [Open questions](#open-questions)
4. [Decisions](#decisions)

Technical details live in [design.md](design.md).

---

## Roadmap

### v0.1 — first version (personal use, about 1.5–2 weeks)

**Goal:** none of your keys can reach GitHub, whether you or an agent commits them. Zero token cost.

**Scope:** Git / GitHub exit only (D15) · vault stores fingerprints + metadata only, keys stay in `.env` (D14) · 4 commands: `sa install`, `sa import`, `sa ui`, `sa hook` (D16).

| Step | Work | Done when | Estimate |
|---|---|---|---|
| **0. Repo skeleton** | `go.mod`, `Makefile`, `.mise.toml`, minimal CI. `testdata/`: fake keys in real formats, false-positive bait (UUIDs, git hashes, base64), sample cassettes/snapshots, sample Claude Code hook JSON | `make test` runs | 1 day |
| **1. Scanner** (`scan`) | `rules.toml` with ~25 rules (OpenAI, Anthropic, GitHub, Stripe, AWS, Google, Slack…), candidate extraction, fingerprint matching, skipping false positives and public keys | Catches every fake key; ignores the bait; 1 MB < 50 ms | 2 days |
| **2. Vault** (`vault`, `audit`) + `sa import` | Read `.env*`, detect keys, store fingerprint + name + provider + last 4 characters; JSONL log | Correct catalog from `sa import .env`; vault file holds no key values | 1 day |
| **3. Global git hooks** (`githook`) + `sa install` | pre-commit, pre-push, `.env` in `.gitignore`, chaining to repo hooks (husky…) | A commit/push containing a key is blocked in **any repo**, with a one-line reason | 1.5 days |
| **4. Claude Code plugin** (`cchook`, `sa-hook`) | Watch `git commit`, `git push`, `gh …`; block `--no-verify`, `-c core.hooksPath=`; fail-closed wrapper | Other commands: 0 tokens, < 10 ms. Binary removed → hook **blocks** | 2 days |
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

## v0.1 features

**In one sentence:** sa v0.1 is about 45 small, test-first features that stop any key you own from reaching GitHub, whether you or an agent pushes it.

The roadmap steps broken into features. Use the IDs (F1.3…) in commits and issues. Before building a feature, write its detailed plan in `docs/features/<ID>.md` (D18), e.g. [F0.1](features/F0.1.md). **Test:** says what the acceptance test checks. Write that test first.

### Step 0: Repo skeleton

| ID | Feature | Test |
|---|---|---|
| F0.1 | `go.mod` (`github.com/3ch4j/sa`), `main.go` routes subcommands with `flag`; an unknown command prints usage and exits 2 | `sa foo` → exit 2 |
| F0.2 | `Makefile` with `build` (`CGO_ENABLED=0 -trimpath`), `test`, `lint` (`gofmt -l`, `go vet`) and `install`; `.mise.toml` pins Go | `make lint test` passes on a clean tree |
| F0.3 | CI workflow: build, vet and test on Linux, plus a `GOOS=darwin` compile check | Green on push |
| F0.4 | `testdata/` with false-positive bait, cassettes, snapshots and Claude Code hook JSON. **Fake keys are generated at test time** from split parts and never stored as whole strings (Q4) | `git grep` finds no full fake key |

### Step 1: Scanner (`scan`)

| ID | Feature | Test |
|---|---|---|
| F1.1 | Load `rules.toml` (embedded, gitleaks subset: `id`, `regex`, `keywords`, `secretGroup`, `public`); compile each regex the first time it's needed | A bad regex fails at test time, not inside a hook |
| F1.2 | ~25 provider rules taken from gitleaks (credited), each with a `public` flag (Stripe `pk_`…) | One positive and one negative case per rule |
| F1.3 | Fingerprint matching: split into candidates, keep 16+ chars, SHA-256, look up in the vault set | Finds a vault key in an unknown format; ignores 15-char values |
| F1.4 | `Detection{path, line, rule or vault key name, match fingerprint}`. **Never holds the value** | No field contains the matched text |
| F1.5 | Apply false positives: by match fingerprint, or by rule + path glob | An allowed match passes; the same key in another file is still blocked when the entry is path-scoped |
| F1.6 | Sensitive file names: `.env*`, `*.pem`, `id_rsa*`, `*.tfstate*`, `credentials*`; exceptions `.env.example`, `.env.sample`, `.env.template` | `.env.local` blocked, `.env.example` allowed |
| F1.7 | Test-artifact rules: `Authorization:` / `x-api-key` headers and `api_key=` in URLs inside cassette, HAR and snapshot paths | Sample cassette blocked; the same file with `[REDACTED]` passes |
| F1.8 | Workflow rule: literal values under `env:` in `.github/workflows/*.yml` with key-like names (`*_KEY`, `*_TOKEN`, `*_SECRET`) that aren't `${{ … }}` | `OPENAI_API_KEY: sk-…` blocked, `${{ secrets.X }}` allowed |
| F1.9 | Skip binary files (NUL in the first 8 KB); per-repo `.sa.toml` ignored paths; size limit (Q5) | |
| F1.10 | Keyword pre-filter before regexes; benchmark | 1 MB < 50 ms in `go test -bench` |

### Step 2: Vault, audit, `sa import`

| ID | Feature | Test |
|---|---|---|
| F2.1 | Data dir: XDG / macOS paths, `0700`/`0600`, temp file + rename, **file lock** (UI and hooks can write at the same time) | Two writers running together don't lose an entry |
| F2.2 | `vault.json` and `allow.json` with a `version` field | Loading an unknown version fails clearly |
| F2.3 | `.env` parser: `KEY=VAL`, `export`, single/double quotes, comments, blank lines | Table test over the common shapes |
| F2.4 | `sa import [file…]`: detect provider, skip < 16 chars, dedupe by fingerprint, apply the rule's `public` label; print counts only, e.g. `sa: imported 5, skipped 2 short, 1 already known` | The vault file and stdout contain no key value |
| F2.5 | `audit.jsonl` events: `key_added`, `key_removed`, `blocked`, `fp_marked`; no values | Every write path logs exactly one event |

### Step 3: Global git hooks (`githook`), `sa install`

| ID | Feature | Test |
|---|---|---|
| F3.1 | `sh` hook scripts call `sa` by absolute path; a missing or failing binary blocks | Delete the binary → commit blocked |
| F3.2 | pre-commit: added lines of staged changes (`git diff --cached -U0`) plus names of newly added files (Q6) | A staged key blocks with a one-line reason; an unstaged one doesn't |
| F3.3 | `.env*` must be ignored (Q3) | |
| F3.4 | pre-push: read refs from stdin; range `remote..local`, for a new branch `local --not --remotes`; skip deletions; scan the added lines of each commit | A key committed earlier, then deleted, still blocks the push |
| F3.5 | Chain to the repo's own `.git/hooks/<name>` with the same args, replaying stdin for pre-push | The repo hook runs after `sa` passes and is skipped when `sa` blocks |
| F3.6 | **Pass-through scripts for every other git hook** (`commit-msg`, `post-checkout`…). A global `core.hooksPath` turns off all of `.git/hooks`, not just the two `sa` uses | An existing repo's `commit-msg` hook still runs after `sa install` |
| F3.7 | `sa install`: set global `core.hooksPath`, idempotent; refuse to overwrite a different existing value and say so; print the plugin install steps | Running it twice changes nothing |

### Step 4: Claude Code plugin (`cchook`), estimate raised to 2 days

| ID | Feature | Test |
|---|---|---|
| F4.1 | Parse PreToolUse JSON (`tool_name`, `tool_input`, `cwd`); anything other than a watched command → exit 0, silent | < 10 ms p95 |
| F4.2 | Split commands on `&&`, `\|\|`, `;`, `\|` and newlines; unwrap `bash -c` / `sh -c` / `env VAR=…`; follow `git -C <dir>`. If a command mentions `git`/`gh` and can't be parsed, block | `cd x && bash -c "git push"` is recognised |
| F4.3 | Watched-command list in embedded config | Adding a command is a TOML change only |
| F4.4 | `git commit` / `git push`: run the same scan as the git hook in the right directory, so repos that override `core.hooksPath` (husky…) are still covered | Husky repo + staged key → agent's commit blocked |
| F4.5 | Block bypasses: `--no-verify`, `commit -n`, `-c core.hooksPath=`, `git config … core.hooksPath`, `GIT_CONFIG_COUNT` / `GIT_CONFIG_PARAMETERS`, writing to the `sa` data dir (Q1) | Each bypass in a table test |
| F4.6 | `gh`: scan `--title/-t`, `--body/-b`, `--body-file/-F`, gist and release-upload files, and **`gh api` with `-f/-F/--input`** | Key in a PR body blocked; key in `gh api … -f content=` blocked |
| F4.7 | Fail-closed `sa-hook` wrapper; `hooks.json` with a short timeout | Missing binary → exit 2 |

### Step 5: Web UI (`ui`)

| ID | Feature | Test |
|---|---|---|
| F5.1 | Server on `127.0.0.1:0`; Host/Origin checks; strict CSP; shuts down after heartbeats stop | Wrong Host or Origin → 403 |
| F5.2 | Login: the browser gets a **one-time code** that is exchanged for an `HttpOnly` cookie on first load, then dies (Q2) | Reusing the code → 403 |
| F5.3 | JSON API: list/add/delete/relabel keys, list blocks, mark a false positive; every change writes an audit event | Handler tests with `httptest` |
| F5.4 | Pages: key list (name, provider, `…last4`, label, times blocked); add key (Web Crypto hash and last 4 computed in the browser); block history with a **False positive** button | Manual checklist; the network tab shows no key value |

### Step 6: Real-world trial

| ID | Feature | Test |
|---|---|---|
| F6.1 | One week on real repos; every false block gets a rule fix or a test | No unresolved false block |
| F6.2 | README: install and use in 5 minutes; known limits from design.md § Not defended | A fresh read-through works |

---

## Open questions

Gaps found while breaking the roadmap down. Each one becomes a decision (D18…) once answered.

| # | Question | Recommendation |
|---|---|---|
| Q1 | An agent can get around D16 without any CLI: edit `allow.json` with its Write tool, or run `git config --global --unset core.hooksPath`. Guard this? | Yes. Also match `Write`/`Edit` in the plugin for paths in the `sa` data dir, and have `sa hook claude` block hooksPath changes (F4.5). Make every git hook check that `core.hooksPath` still points at `sa` |
| Q2 | The UI token in the URL fragment is visible to any local process through the browser's command line (`ps`) | One-time code exchanged for a cookie (F5.2) |
| Q3 | `.env*` not in `.gitignore`: block the commit, or have `sa` add the line? | Block only when a `.env*` file is staged (F1.6 already does this). Don't edit users' files |
| Q4 | Fake keys in `testdata/` would get blocked by `sa`'s own hook and by GitHub push protection when pushing this repo | Generate them at test time (F0.4) |
| Q5 | Files over a size limit: skip them or block? | Scan up to 10 MB per file. Block larger text files unless `.sa.toml` lists them (fail-closed) |
| Q6 | pre-commit: scan only added lines, or whole staged files? | Added lines. It's faster, and an existing key elsewhere in the file is caught when it was first committed, or by `sa scan` in v0.2 |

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
| D18 | 2026-11-30 | Before implementing a feature, write `docs/features/<ID>.md` (goal, scope, design, behaviour, tests, done-when); the only docs allowed outside D17 | Plan each feature in detail just before building it, while the roadmap stays short |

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
