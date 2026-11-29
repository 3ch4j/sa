# Tech stack

Principle: **as few dependencies as possible.** Use only the Go standard library, unless writing it ourselves would be unsafe (crypto) or pointless (a TOML parser).
Adding any external library requires a line in [decisions.md](decisions.md).

## 0. Languages used in the project

| Language | Used for | Estimated share |
|---|---|---|
| **Go** | The whole `sa` binary: scanning, exits, hooks, vault, web server, CLI | ~85% |
| **POSIX `sh`** | Claude Code hook wrapper (fail-closed), git hook scripts | ~2% |
| **HTML + CSS + JavaScript** | The `sa ui` interface (plain, no build) | ~13% |

Data formats (not programming languages): TOML (rules, config), JSON/JSONL (vault, log, hook protocol), YAML (CI), Makefile, Markdown.

**No other languages** (Rust, Python, Node, TypeScript): token cost doesn't depend on language; Go already starts in ~3 ms; commit/push time is spent in `git`, not in the scanner. Reconsider only if **real measurements** show a bottleneck (e.g. scanning gigabytes of git history).

### Performance targets (measured in CI)

| Case | p95 target |
|---|---|
| Claude Code hook, non-outbound command | < 10 ms |
| Claude Code hook, outbound command (`git push`…) | < 300 ms |
| pre-commit with a typical change (< 1 MB) | < 200 ms |
| Tokens when nothing is blocked | 0 |

Optimise through design: exit early, scan only what changed, filter by keyword before running regexes, compile regexes lazily, cache by git blob hash, stay silent when there's nothing to report.

## 1. Language and build

| Item | Choice | Notes |
|---|---|---|
| Language | **Go 1.27** | The machine has go1.27.4 (via mise). `go.mod` says `go 1.27` |
| Module path | `github.com/3ch4j/sa` | |
| Build | `CGO_ENABLED=0`, `-trimpath` | One static binary, no C library dependencies |
| Operating systems | **Linux** (primary) · macOS (must compile) · Windows (after v0.1) | |
| Dev tooling | **Makefile**: `make build`, `make test`, `make lint`, `make install` | `make install` copies the binary to `~/.local/bin/sa` |
| Go version pinning | `.mise.toml` in the repo | Anyone cloning gets the right version |

## 2. External libraries

| Library | Since | Used for | Why not write it ourselves |
|---|---|---|---|
| `github.com/BurntSushi/toml` | v0.1 | Reading `rules.toml`, `.sa.toml` | Hand-written TOML parsers are error-prone; this library is stable and pulls in nothing else |
| `golang.org/x/crypto` | v0.3 | Argon2id, XChaCha20-Poly1305 once the vault stores key values | Never write your own crypto. Maintained by the Go team |

v0.1 has **one external library**: the vault stores only fingerprints, so the standard library's SHA-256 is enough (D14).

## 3. What each component uses

| Component | Technology | Details |
|---|---|---|
| **CLI** | `flag` (standard library) | v0.1 has 4 commands (`install`, `import`, `ui`, `hook`); no need for cobra |
| **Scanner** | `regexp` (RE2) | RE2 runs in linear time, so a badly written rule can't hang the hook |
| Fast pre-filter before regexes | `strings.Contains` on each rule's keywords | Fast enough for v0.1; no Aho-Corasick yet |
| Detection rules | `rules.toml`, embedded in the binary with `go:embed` | Same format as gitleaks; v0.1 takes ~25 common rules from gitleaks (MIT licence, credited) |
| Matching keys in the vault | `crypto/sha256` + `map[string]struct{}` | Split out strings of 16+ characters, hash, look up |
| **Vault (v0.1)** | `crypto/sha256` | Stores only fingerprints + metadata, never values (D14) |
| Vault (v0.3) | Argon2id (t=3, m=64 MiB, p=4) + XChaCha20-Poly1305 | When key values need storing; each key encrypted separately with a random nonce |
| Storage format | JSON (`encoding/json`) | `vault.json` (metadata + fingerprints), `allow.json` (false positives) |
| Hashing keys in the web UI | Web Crypto (`crypto.subtle.digest`) | The browser hashes; the key value is never sent to the server |
| Safe file writes | write a temp file then `os.Rename`, permissions `0600`, directories `0700` | Never a half-written file |
| **Log** | JSON Lines, append-only | `audit.jsonl`; read back by the web UI |
| **Git** | call `git` via `os/exec` | `git diff --cached`, `git rev-list`, `git diff <range>`. Git hooks are a few lines of `sh` calling `sa hook git …` |
| **Docker** (v0.2) | call `docker` via `os/exec` | `docker image inspect`, `docker history --no-trunc`. No Docker SDK (very heavy) |
| **npm** (v0.2) | call `npm pack --dry-run --json` | Gets the list of files that would be published |
| **Claude Code hook** | `encoding/json` reads stdin, answers using the hook protocol | Block: exit code 2, reason on stderr (Claude sees exactly one line). Allow: exit 0, print nothing |
| Hook wrapper | **POSIX `sh`** script (`plugin/hooks/sa-hook`) | Binary missing or failing → exit 2 (fail-closed) |
| **Web server** | `net/http` (Go 1.22+ router) | Listens only on `127.0.0.1`; JSON API |
| Embedding the UI | `embed` | HTML/CSS/JS live inside the binary |
| **Interface** | **Plain HTML + CSS + JavaScript** (ES modules) | No framework, no build step, no CDN, no `npm install`. Light/dark following the system |
| Opening the browser | `os/exec`: `xdg-open` (Linux), `open` (macOS) | |
| Debug logging | `log/slog`, only when `SA_DEBUG=1` | Silent by default |

## 4. Data paths

| Kind | Linux | macOS |
|---|---|---|
| Vault, log | `$XDG_DATA_HOME/sa` (default `~/.local/share/sa`) | `~/Library/Application Support/sa` |
| Global config | `$XDG_CONFIG_HOME/sa/config.toml` (default `~/.config/sa`) | `~/Library/Application Support/sa/config.toml` |
| Global git hooks | `~/.local/share/sa/githooks/` | same as above |
| Per-repo config | `.sa.toml` at the repo root (optional) | |

## 5. Testing and quality

| Item | Tool |
|---|---|
| Unit tests | `go test`, table-driven |
| Fuzzing | `go test -fuzz` for the scanner and `.env` parser (from v0.2) |
| Test data | `testdata/`: fake keys in real formats, false-positive bait, sample cassettes/snapshots, sample Claude Code hook JSON |
| Formatting, static checks | `gofmt`, `go vet`, `staticcheck` |
| Vulnerable dependencies | `govulncheck` |
| UI | Manual testing in v0.1 (no Playwright yet) |
| CI | v0.1: GitHub Actions build + test + vet on Linux. Later: staticcheck, govulncheck, macOS |

## 6. Distribution (v0.1, personal use)

- Install with `make install` or `go install`.
- The Claude Code plugin installs from the repo's `plugin/` directory (local marketplace).
- Not yet: GoReleaser, signed releases, Homebrew/AUR → for the public phase.

## 7. Not used (and why)

| Not used | Reason |
|---|---|
| SQLite | Small data; JSON + JSONL is enough and needs no library |
| cobra, viper | Too heavy for 4 commands |
| React, Vue, Svelte, TypeScript, esbuild | Small UI; a build step and `node_modules` aren't worth it |
| Docker SDK, go-git | Pull in dozens of packages; calling `docker`/`git` is simpler and faster |
| MCP server | Its schema costs tokens every turn |
| Aho-Corasick library | Not needed at v0.1 scale |
