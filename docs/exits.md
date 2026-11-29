# Exits and how each is checked

> **v0.1 covers only section 1 (Git / GitHub) and section 2 (test artifacts, checked at commit time).** Sections 3–6 belong to v0.2 (D15).

Every check uses the same scanner (`scan`): provider detection rules + fingerprint matching against the keys in the vault.
A detection is **blocked** (D7). Keys labelled **public** in the vault (for example Stripe `pk_`, Firebase web keys, Supabase anon keys) are not blocked.

## 1. Git / GitHub

| When | Check |
|---|---|
| pre-commit | Content of staged changes; sensitive file names (`.env`, `*.pem`, `id_rsa`, `*.tfstate`, `credentials*`) |
| pre-commit | `.env*` (except `.env.example`) must be listed in `.gitignore` |
| pre-push | Every commit about to be pushed (catches keys committed earlier but not yet pushed) |
| `gh` commands (Claude Code hook) | The `--body`, `--title` and attached files of `gh pr create`, `gh issue create/comment`, `gh gist create`, `gh release upload` |
| files in `.github/workflows/` | Hardcoded keys instead of `${{ secrets.X }}` |

**Global hook:** `git config --global core.hooksPath` points at `sa`'s hooks, so every repo on the machine is protected without per-repo setup.

**Known issue:** husky, lefthook and pre-commit set a repo-level `core.hooksPath`, which makes git skip the global hook.
Mitigation: `sa`'s hook calls the repo's own hooks afterwards (chaining); the Claude Code hook still blocks the agent's `git push` whether or not git hooks run; from v0.2, `sa doctor` lists repos that override it.

**Agents may not use `--no-verify`:** the Claude Code hook blocks any git command with `--no-verify` / `-n` (for commit) or `-c core.hooksPath=…`.

## 2. Test artifacts

Agents run tests with real keys, so they easily produce files containing keys. These are scanned like any other file at commit time, plus dedicated rules:

| File type | Example paths | What is caught |
|---|---|---|
| HTTP cassettes | `cassettes/`, `fixtures/vcr/`, `__recordings__/`, `*.har` | `Authorization`, `x-api-key` headers, `api_key=` in URLs |
| Snapshots | `__snapshots__/`, `*.snap` | Keys inside captured objects |
| Logs, coverage | `*.log`, `coverage/`, `test-results/` | Printed keys |

## 3. Web frontend

| Check | Details |
|---|---|
| Public variable holding a secret key | In `.env*`: a variable prefixed `VITE_`, `NEXT_PUBLIC_`, `REACT_APP_`, `NUXT_PUBLIC_`, `PUBLIC_`, `EXPO_PUBLIC_` whose value is a secret key → block |
| Suspicious variable names in source | `import.meta.env.VITE_*SECRET*`, `process.env.NEXT_PUBLIC_*KEY*`… → warn (the value may be set in a dashboard `sa` can't see) |
| Build output | `dist/`, `build/`, `.next/static/`, `out/`, `.output/public/` and `*.map` files → scanned before deploy |

## 4. Docker

| Check | Details |
|---|---|
| Dockerfile | `ENV`/`ARG` containing keys; `COPY .env`, `COPY . .` when `.dockerignore` doesn't exclude `.env` |
| `.dockerignore` | Must exclude `.env*`, `*.pem` |
| Compose | `environment:` with hardcoded keys instead of `env_file` / variables |
| Before `docker push` | `docker image inspect` (env) and `docker history --no-trunc` (build commands) of the image being pushed |

## 5. Deploy and infrastructure (every platform — D8)

No per-platform integration; these are scanned generically before a deploy command runs.

| Type | Files |
|---|---|
| Kubernetes / Helm | `*.yaml` with `kind: Secret` holding real data, `values*.yaml` |
| Terraform | `*.tfstate*` (always blocked from commits), `*.tfvars` |
| Platform config | `vercel.json`, `netlify.toml`, `wrangler.toml`, `fly.toml`, `railway.json`, `render.yaml`, `firebase.json`, `app.yaml`, `Procfile`, `serverless.yml` |
| CI | `.github/workflows/*`, `.gitlab-ci.yml`, `Jenkinsfile` |

## 6. Package publishing

| Command | Check |
|---|---|
| `npm/pnpm/yarn publish` | The packed file list (`npm pack --dry-run`) contains no `.env*` or `*.pem`; contents contain no keys |
| `cargo publish`, `twine upload`, `gem push` | After v0.1 |

## Commands watched by the Claude Code hook

The hook receives every Bash command but **only acts on** the commands below; everything else passes straight through, silently.

v0.1:

```
git commit · git push · gh (pr|issue|gist|release) · any git command with --no-verify or -c core.hooksPath=
```

Added in v0.2:

```
docker push · docker buildx … --push · kubectl apply · helm install|upgrade · terraform apply ·
vercel · netlify deploy · wrangler deploy|publish · fly deploy · railway up · firebase deploy ·
gcloud … deploy · aws s3 sync|cp · surge · gh-pages ·
npm|pnpm|yarn publish
```

This list lives in a config file, so adding commands needs no code change.
