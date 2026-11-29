# Decisions

Recorded so they don't get re-argued. To change a decision, edit it here and give the reason.

| # | Date | Decision | Reason |
|---|---|---|---|
| D1 | 2026-11-29 | Project name **sa**. Binary `sa`, repo `sa` (renamed from `security-agent` on 2026-11-30) | Short, easy to type |
| D2 | 2026-11-29 | Written in **Go** | Single binary, fast startup (hooks run often), easy to distribute later |
| D3 | 2026-11-29 | **Claude Code** only in v0.1 | Do one agent well first; keep an adapter boundary so other agents can be added later |
| D4 | 2026-11-29 | **Small and personal first**, grow into a community product later | Avoid scope creep; prove it on real work first |
| D5 | 2026-11-29 | **Accept that agents read and use keys on the machine.** No blocking reads, no proxy, no `vault://`, no approval prompts | Agents must run tests with real keys **fully automatically**; blocking reads breaks automation and can't be enforced completely anyway |
| D6 | 2026-11-29 | Guard the **exits**: git/GitHub, test artifacts, frontend, Docker, deploy, publishing | A key only truly leaks when it leaves the machine for somewhere public |
| D7 | 2026-11-29 | A detected key is **blocked outright**. The only override is marking a false positive in the web UI | The "extreme" requirement; no bypass environment variable, because an agent could set it too |
| D8 | 2026-11-29 | Support **every deploy platform** through generic scanning (config files, build output, env) rather than per-platform integrations | Not tied to any specific platform |
| D9 | 2026-11-29 | **GitHub** only (no GitLab) in v0.1 | The platform in use |
| D10 | 2026-11-29 | **Key vault + localhost web UI** (`sa ui`) stays (in v0.1 it is a fingerprint catalog, see D14) | Keep track of keys; provide fingerprints for exact matching; public/secret labels to reduce false positives |
| D11 | 2026-11-29 | **Fewest tokens possible:** no long md file in context, no MCP; hooks are silent when nothing is wrong | A goal from the start |
| D12 | 2026-11-29 | Drop "token compression across the repo" from this project | A different problem; keep it out of a security tool |
| D13 | 2026-11-29 | Stack per [stack.md](stack.md): Go + POSIX `sh` + plain HTML/CSS/JS, no other languages. v0.1 has a single external library (`BurntSushi/toml`); `x/crypto` arrives in v0.3 | Fewer dependencies = less supply-chain risk; token cost doesn't depend on language |
| D14 | 2026-11-30 | v0.1: the vault stores **only fingerprints (SHA-256) + metadata**, never key values. Keys stay in `.env`. The web UI can't show or copy keys | No password and no crypto needed; a stolen vault file is harmless; leak blocking works just as well |
| D15 | 2026-11-30 | v0.1 guards only the **Git / GitHub** exit. Frontend, Docker, deploy, npm come in v0.2 | The most common leak path; test artifacts are covered too, since they must be committed to leak |
| D16 | 2026-11-30 | v0.1 has 4 commands: `sa install`, `sa import`, `sa ui`, `sa hook`. False positives can be marked **only** in the web UI | The agent has no CLI command it could use to bypass checks |

## Considered and rejected

| Option | Why rejected |
|---|---|
| A single `.md` reminder file | Only advice: the AI can forget it or be talked out of it by prompt injection; it also costs tokens every turn |
| Blocking agents from reading `.env` / files containing keys | Breaks automated testing; bypassable with a script |
| `vault://` + `sa run` with a password prompt | Agents can't run tests on their own |
| Approving each key use in the web UI | Can't be automated |
| Proxy that swaps a fake key for the real one | Strong security but complex, unnecessary once D5 is accepted |
| Storing encrypted key values already in v0.1 | Adds a master password, crypto and a lock screen without improving leak blocking; moved to v0.3 (D14) |
| Mixing in Rust/Python/Node/TypeScript | No token savings, no speedup where it matters; more tools and complexity (D13) |
