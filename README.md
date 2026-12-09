<div align="center">

# 🤖 hhauto

**End-to-end hh.ru job-search automation in a single Go binary**

Configure accounts, cookies, proxies, and a profile — `hhauto run` drives the funnel through applications, chats, and tests to an interview invitation. A human steps in at exactly three points: interview scheduling, a flagged question (the fact is not in the resume — the AI does not invent it), and a technical pause (captcha exhausted, session logged out).

[![Go](https://img.shields.io/badge/Go-1.26%2B-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/dl/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-blue?style=for-the-badge)](#-installation)
[![CI](https://img.shields.io/github/actions/workflow/status/4q4r/hhauto/ci.yml?style=for-the-badge&logo=github)](https://github.com/4q4r/hhauto/actions/workflows/ci.yml)
[![Last commit](https://img.shields.io/github/last-commit/4q4r/hhauto?style=for-the-badge&logo=github&logoColor=white)](https://github.com/4q4r/hhauto/commits/main)

[Quick Start](#-quick-start) · [Architecture](#-architecture) · [Commands](#-commands) · [Configuration](#-configuration) · [Security](#-security) · [Testing](#-testing)

</div>

---

## 📑 Table of Contents

- [Disclaimer](#-disclaimer)
- [What it is](#-what-it-is)
- [Features](#-features)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [Commands](#-commands)
- [AI Providers](#-ai-providers)
- [Security](#-security)
- [Anti-ban Posture](#-anti-ban-posture)
- [Testing](#-testing)
- [Limitations](#-limitations)
- [Documentation](#-documentation)
- [License](#-license)

## 🚨 Disclaimer

- **This project is not affiliated with hh.ru.** It is an unofficial third-party tool.
- **Automation violates the hh.ru terms of service.** Parsing is explicitly prohibited
  (clause 4.2.13 of the rules), and "mass applications" are grounds for blocking
  (clause 1.20 of the offer). **The account-blocking risk is entirely the user's.**
- Use it at your own risk. A separate test account and semi-automatic mode are
  recommended: enable features gradually, start with `--dry-run`, keep quotas below
  the ceiling, and read webhooks and the review queue.
- Account cookies are full access to that account. Treat the config and `data_dir`
  as a password.

## 🎯 What it is

hh.ru's public API has been closed to applicants since 15 December 2025, so hhauto
works through the **site's web API using cookies**: the same browser-facing surface
that opens in the web interface. Every day the system:

1. lifts resumes and scans vacancy sources;
2. runs candidates through a filter cascade and AI scoring;
3. applies with AI cover letters within the daily quota;
4. reads incoming chats, solves tests, and replies from the user's facts;
5. collects contacts, sends email duplicates, and reports to webhooks.

All state lives in local SQLite. Every outgoing action goes through idempotent
intents and the AI decision ledger — you can reproduce why an application was made.

## ⚡ Features

- **Resume auto-lift** — 6×/day (hh's regular 4-hour timer + jitter), confirmed by
  reading `updated_at`, captcha solved through a service.
- **Multi-apply up to 200/day per account** (hh's official ceiling) with a cascade:
  native filters (full coverage: roles, metro, work formats, labels, sorting — plus
  the hh query language in the search text) → exclude words (title + description) →
  company black/white lists → employer rating → dedup → AI scoring with a threshold →
  daily quota → feasibility pre-filter → apply with an AI cover letter.
- **Chatops** — chat polling, AI classification (rejection/invitation/test/question/
  offer/spam), auto-replies **only from facts** in the resume and `profile.md`; an
  interview or an offer stops the chat and notifies you.
- **Tests** — hh internal tests are solved by AI in batches; external forms are
  draft-only by default (`draft_only`), with headless submit as an opt-in.
- **External forms** — link detection by host table, anti-phishing (allowlist, abort
  on a password field), isolated context without hh cookies.
- **Employer contacts** — from the vacancy card, messages, and email; normalization,
  dedup, CSV/JSON export.
- **Auto-leave\*** — leave rejected chats (off by default).
- **Auto-warmup\*** — 24/48/96 h ping ladder during silence (off by default).
- **Email duplicates of applications** — an email with the resume PDF via SMTP
  (STARTTLS required).
- **Webhooks** — raw JSON with HMAC, retry, and proxy to an endpoint or
  Telegram/Discord presets; event filter.
- **Multi-account + proxy** — unlimited accounts, isolated cookie jar and User-Agent,
  proxy optional and shareable between accounts.
- **Captcha services** — paid APIs only: 2captcha- and Anti-Captcha-compatible
  protocols (including CapMonster Cloud), failover chains, providers shared across
  accounts.
- **Review queue** — every flag (missing fact, injection suspicion, ambiguity) in one
  human-in-the-loop queue with an SLA; `status`/`funnel` — the funnel and counters;
  `backup` — 7 rotating database copies.

`*` — features are off by default and are enabled in the config.

## 🏗 Architecture

A modular monolith, one binary. Dependencies point downward:
`cli → engine → features → {hhapi, ai, store}`; all network access lives in `hhapi`,
`ai`, `proxy`, and `webhook`; time and randomness are injected; state lives only in
the store.

```mermaid
flowchart LR
    U["Operator"] --> CLI["cli<br/>cobra · --dry-run · --json"]
    CLI --> ENG["engine<br/>account supervisors:<br/>accounts in parallel,<br/>within an account sequential"]
    ENG --> FEAT["features<br/>autolift · multiapply · chatops · testsolve<br/>interview · contacts · warmup · emaildup · setka"]
    FEAT --> API["hhapi<br/>hh.ru web API over cookies<br/>XSRF · retry/backoff · limiters<br/>fail-closed proxy"]
    FEAT --> AI["ai<br/>Runner: prompts · guard · cache · budget"]
    FEAT --> STORE[("store<br/>SQLite WAL · expand migrations")]
    FEAT --> WH["webhook<br/>raw HMAC · telegram · discord"]
    API --> CAP["captcha<br/>2captcha / anticaptcha<br/>failover chains"]
    API --> STORE
    AI --> STORE
```

## 📁 Project Structure

```text
hhauto/
├── cmd/hhauto/main.go          entry point: build metadata and exit codes
├── internal/
│   ├── cli/                    cobra command tree, wiring, onboarding, daemon loop
│   ├── engine/                 per-account supervisors, pacing, kill switch, redelivery
│   ├── features/               automation domains: autolift · multiapply · chatops ·
│   │                           testsolve · interview · contacts · warmup · emaildup ·
│   │                           setka · rejections · jobsearch
│   ├── hhapi/                  cookie-based hh.ru web API: XSRF, retries, limiters,
│   │                           endpoint overrides, captured live fixtures
│   ├── ai/                     runner: providers, prompts, guards, cache, budget,
│   │                           decision ledger
│   ├── aiprompts/              embedded per-task prompts with TOML front-matter
│   ├── config/                 strict TOML decode and fail-fast validation
│   ├── store/                  SQLite (WAL), expand migrations, intents, metrics
│   ├── captcha/                2captcha- / Anti-Captcha-compatible providers
│   ├── browser/                the single Chrome entry point: headless forms and the
│   │                           resume editor runner
│   ├── cookies/                keyring or encrypted-file session storage
│   ├── proxy/                  per-reference dialers (SOCKS5 / HTTP / HTTPS)
│   ├── tlsfp/                  1:1 ClientHello capture and replay
│   ├── webhook/                raw HMAC, Telegram, and Discord delivery
│   ├── review/                 human-in-the-loop queue with SLA tracking
│   ├── scheduler/              timezone-aware run times with persisted jitter
│   ├── queue/                  typed in-process task queue (per-account FIFO)
│   ├── console/                the daemon's human-readable console surface
│   ├── audit/                  metric-key contract and the daily funnel summary
│   ├── profile/                deterministic resume digest from the stored snapshot
│   ├── setka/                  Setka client surface for the post-apply DM feature
│   ├── tasklock/               multi-instance flock exclusion
│   ├── logging/                structured logs with mandatory redaction
│   └── smoke/, e2e/, testutil/, devtools/   test and debug harnesses
├── docs/                       CONFIGURATION.md · PLAN.md · provenance.md · examples
├── NOTICE/THIRD-PARTY.md       dependency and donor licenses
├── .github/workflows/          CI (gofmt, vet, govulncheck, race tests, 6-target build)
│                               and goreleaser on v* tags
├── Makefile                    build · test · test-fast · lint · snapshot · release
├── .goreleaser.yaml            six release targets, CGO disabled
├── go.mod                      Go 1.26 module
└── LICENSE                     MIT
```

## 📦 Installation

**Requirements:** Go **1.26+** (build only), an hh.ru account, and session cookies.

### Prebuilt binaries

Releases are built with [goreleaser](https://goreleaser.com) for six targets:
`linux/darwin/windows × amd64/arm64`, with CGO disabled. Once a release is published,
download the archive from the repository's Releases page and put the binary on `PATH`.

### go install

```bash
git clone https://github.com/4q4r/hhauto.git hhauto && cd hhauto
go install ./cmd/hhauto
```

### Build from source

```bash
git clone https://github.com/4q4r/hhauto.git hhauto && cd hhauto
CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main.version=$(git describe --tags --always)" -o hhauto ./cmd/hhauto
```

## 🚀 Quick Start

```bash
# 1. Interactive wizard: hhauto.toml skeleton, account, cookie paste,
#    proxy test, profile.md from questions, session check, resume list
hhauto onboarding

# 2. Config check (fail-fast, with the path to the offending value)
hhauto config validate

# 3. Environment diagnostics: network, proxy (egress IP), sessions, DB,
#    Chrome, captcha-service balance, AI
hhauto doctor

# 4. Rehearsal: the full cycle is logged, nothing is sent
hhauto run --dry-run

# 5. Live mode
hhauto run
```

To stop: `Ctrl+C` (SIGINT/SIGTERM) or touch the `STOP` file in `data_dir` — the
engine finishes current tasks, drains the queue, and saves cookies.

Full config example: `hhauto config template` · [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

## ⚙ Configuration

TOML, by default `~/.config/hhauto/hhauto.toml` (override with `--config`).
Placeholders: `{data_dir}`, `${ENV_VAR}` (an unset variable aborts the load), and
`~` in string values. Secrets normally come from environment variables (`*_env`);
AI provider keys may also be set inline in the config (`api_key`, which takes
precedence over `api_key_env`). Validation is fail-fast at startup.

| Section | Purpose |
| :-- | :-- |
| `[general]` | `data_dir`, IANA timezone, global `dry_run` |
| `[storage]` | SQLite path, `busy_timeout_ms`, `cookie_store` = `vault`\|`plain` (T48) |
| `[log]` | level/format/file; `redact_secrets` — `false` is rejected by the validator |
| `[api]` + `[api.endpoints.override]` | `web` mode; override any endpoint (insurance against unofficial API drift) |
| `[captcha.<id>]` | provider: `protocol`, `base_url`, `key_env`, timeouts |
| `[proxy.<id>]` | `socks5/http/https`, `pass_env`; accounts can share a proxy |
| `[accounts.<id>]` | cookies, UA, `proxy_ref`, rps, `daily_apply_cap` (200), `captcha_chain` |
| `[ai]` | budgets, `[ai.providers]` (3 dialects), `[ai.models]`, `[ai.tasks]`, `[ai.pricing]` |
| `[features.*]` | feature toggles: `auto_lift`, `multiapply`, `chatops`, `testsolve`, `interview`, `contacts`, `emaildup`, `relevance`, `setka` (T61: auto-DM in Setka after applying; the transport awaits live reconnaissance), `resume_visibility` |
| `[pacing]` | activity window, `adaptive/uniform/burst` mode, night pauses |
| `[webhook.<id>]` | `preset=raw/telegram/discord`, HMAC secret, events, retry |
| `[runs.<id>]` | multi-apply profiles: hh query-language request (AND/OR/NOT/quotes/parentheses, fields `NAME:`/`COMPANY_NAME:`/`DESCRIPTION:`/`!ID:`/`!COMPANY_ID:`), windows, full native filter coverage (roles, metro, work formats, labels, sorting), black/white lists, rating, letters |
| `[review]` | manual-review queue SLA |
| `[forms]` | external forms: domains, `draft_only/headless`, anti-phishing |
| `[email]` | SMTP (`pass_env`), templates, limits |
| `[warmup]` | auto-warmup: silence, ping ladder, weekends |
| `[schedule]` | schedule jitter, missed-run policy |

The full commented example is in [docs/CONFIGURATION.md](docs/CONFIGURATION.md)
or in the output of `hhauto config template`.

## 🧭 Commands

Global flags: `--config <path>`, `--dry-run`, `--log-level debug|info|warn|error`,
`--json`, `--no-color`.

| Command | Purpose |
| :-- | :-- |
| `hhauto onboarding` | interactive first-run wizard |
| `hhauto account add\|list\|check\|remove` | accounts: `add --id --proxy --cookies-file`, `check` — live session check, `remove --yes` |
| `hhauto run [--once] [--daemon] [--task-type T] [--profile ID] [--feature X] [--account ID] [--dry-run]` | engine until interrupted; `--once` — process the current tasks once; `--daemon` — "applications → sleep 24 h" loop until stopped (exit 2 = session lost); `--task-type all\|multiapply\|resume_improve` — parallel instances with different task types (`all` is exclusive, as before) |
| `hhauto stop` | emergency stop: writes `<data_dir>/STOP`; a running engine stops gracefully |
| `hhauto status [--account ID]` | account states, daily counters, reviews, upcoming schedules |
| `hhauto funnel [--days N]` | funnel: viewed → passed filters → applications → skips |
| `hhauto vacancies search --profile ID [--limit N]` | cascade preview without applying (never applies) |
| `hhauto resume list \| lift [--account ID]` | resume snapshots; manual lift |
| `hhauto resume improve --resume HASH [--account ID] [--fields title,about] [--dry-run] [--confirm]` | AI improvement of resume fields (T29 pipeline) for any resume; a base (non-clone) resume requires `--confirm`; without the browser editor the plan is applied through the API update with degradation to review |
| `hhauto resume create --title T [--account ID] [--no-improve]` | create a new resume shell and run the improve pipeline over it (the AI fills the shell from `profile.md`); `--no-improve` keeps the bare shell |
| `hhauto resume sync-lineage [--account ID]` | register resume clone lineage from the live shard (idempotent) |
| `hhauto chats list\|show\|reply\|leave` | chats: `reply --text` (links are prohibited), `leave --yes`, `list --state` |
| `hhauto contacts export [--format csv\|json]` | export collected contacts |
| `hhauto tests list\|show\|open\|solve ID` | tests: answer artifacts, external-form URL, forced draft solving |
| `hhauto review list\|show\|resolve\|ignore` | manual-review queue; `resolve ID --decision apply[\|--value "text"]\|discard` — a human decision on an improve `needs_human` verdict (apply goes through the normal apply path; `--value` supplies your own text instead of the AI proposal; dry-run/JSON supported) |
| `hhauto rejections analyze [--account ID] [--days N]` | rejection loop (MVP): collect discard-filtered negotiations, analyze fresh ones with the `reject_analysis` AI task, print a category report and fix plan (report-only, nothing is applied) |
| `hhauto profile edit` | edit `profile.md` in `$EDITOR` |
| `hhauto ai status\|eval [--task]` | token/USD spend for the day; golden prompt regression |
| `hhauto ai compare <expA> <expB> [--days N]` | compare two experiments (`prompt_ver`/`model`) over `ai_decisions`: needs-human, confidence, latency, cost |
| `hhauto config validate\|template` | config check; full commented template |
| `hhauto doctor` | diagnostics: config, disk, cookies, proxy, sessions, captcha, Chrome, AI |
| `hhauto tls-probe [--force] [--host H]` | manually re-capture the real ClientHello from cloakbrowser and cache the 1:1 TLS spec (`data_dir/browser/tls_spec.json`); the engine captures the spec automatically on first run, so this command is optional |
| `hhauto backup` | SQLite backup (`VACUUM INTO`), keeps 7 copies |
| `hhauto version` | build version and commit |

## 🧠 AI Providers

Three dialects, chosen per provider: `openai-chat`, `openai-responses`,
`anthropic-messages`. The dialect is not the vendor: any OpenAI-compatible service
(OpenRouter, Ollama, vLLM, GLM, DeepSeek, xAI, Gemini-compat) connects through
`openai-chat`. Keys come from `api_key_env` or an inline `api_key` (inline wins).
Spend: `hhauto ai status`.

```toml
[ai]
daily_budget_tokens = 0            # 0 = unlimited
on_budget_exceed = "needs_human_only"

# GLM (Z.AI, OpenAI-compatible)
[ai.providers.glm]
dialect = "openai-chat"
base_url = "https://api.z.ai/api/paas/v4"
api_key_env = "HHAUTO_GLM_KEY"
# api_key = "..."                      # T48: key directly in the config (wins over api_key_env)

# OpenRouter (hundreds of models with one key)
[ai.providers.openrouter]
dialect = "openai-chat"
base_url = "https://openrouter.ai/api/v1"
api_key_env = "HHAUTO_OPENROUTER_KEY"

# Ollama locally (a key is required but ignored)
[ai.providers.local]
dialect = "openai-chat"
base_url = "http://localhost:11434/v1"
api_key_env = "HHAUTO_OLLAMA_KEY"

# Anthropic (native Messages API)
[ai.providers.anthropic]
dialect = "anthropic-messages"
base_url = "https://api.anthropic.com"
api_key_env = "HHAUTO_ANTHROPIC_KEY"

[ai.models.scorer]
provider = "glm"
model = "glm-5.3"
reasoning_effort = "low"           # none|minimal|low|medium|high|xhigh|max
max_output_tokens = 1024
temperature = 0.2
fallback = ""                      # alternative model profile

[ai.tasks.vacancy_scoring]
model_profile = "scorer"
cache_ttl_hours = 24
```

Tasks with strict JSON schemas: `vacancy_scoring`, `cover_letter`, `chat_reply`,
`test_answer`, `warmup_ping`, `message_classification`, `contact_extraction`,
`link_detection`, `setka_classify`, `setka_personalize`. Anti-hallucination is part
of the contract: `used_facts`/`missing_data`/`needs_human` — if the fact is not in
the resume or `profile.md`, the result is a human flag, not an invention. Untrusted
texts (vacancies, chats, tests) go only into the user block with random delimiters;
an injection attempt yields `injection_suspected` and a review flag.

## 🔒 Security

- **Cookies are full-access credentials.** OS keyring (via `99designs/keyring`),
  fallback — an encrypted file (Argon2id + XChaCha20-Poly1305). Passwords are entered
  via a prompt, never as CLI arguments.
- **Log redaction cannot be disabled** — `redact_secrets = false` is rejected by the
  validator; tokens/XSRF/cookies never reach the logs.
- **Two-channel kill switch** — signals (SIGINT/SIGTERM) and the `STOP` file in
  `data_dir`; checked before every action.
- **Dry-run only by explicit flag** — by default everything is sent; in dry-run every
  mutation is logged and nothing leaves the machine.
- **Fail-closed proxy** — an account client has no transport without a proxy; SOCKS5
  with remote DNS; disabling TLS verification from TOML is impossible.
- **The AI does not act on its own** — it produces a structured recommendation only;
  Go code executes it. Outgoing PII comes only from allowlisted profile fields.
- **Form anti-phishing** — a password field means an immediate abort; only domains
  from `allowed_domains` are allowed.
- **Logout detected → account suspended** (`needs_relogin`); authorization is not
  retried automatically.

## 🛡 Anti-ban Posture

hhauto does not masquerade as a human — it behaves like a very disciplined browser
and stays within official limits:

- **Quota of 200 applications/day** — hh's official ceiling; auto-lift is 6/day,
  strictly on the server's 4-hour timer with jitter.
- **Pacing** — activity window (`08:00-22:00`), adaptive/uniform/burst distribution
  modes, night pauses, per-account `rps`, and global limiters.
- **Backoff and circuit breaker** on 429/403/captcha, with limiter degradation on 429.
- **No links in outgoing messages** — applications, cover letters, and messages pass
  a validator: links trigger a shadow ban.
- **Dedup with hh's native auto-responder** — never apply to the same vacancy twice.
- **TLS fingerprint 1:1 (T37 v3, T50)** — the transport does not pick the "closest"
  preset: the ClientHello is captured byte-for-byte from the real cloakbrowser
  through a local CONNECT tap — automatically on the engine's first run
  (`hhauto tls-probe` re-triggers it manually) — and every hh connection replays
  exactly that one (GREASE, key shares, and session id are regenerated per
  connection, as in a real browser; extension order is permuted per connection —
  Chrome ≥110 does the same). The User-Agent also comes from the capture; preset
  profiles and approximation no longer exist — a failed capture stops the command
  with a clear error.
- Cookie-jar and UA isolation per account; schedule timing isolation. Device/TLS
  correlation of accounts on hh's side is still possible — a per-account proxy
  reduces the risk but does not guarantee it.

## 🧪 Testing

```bash
make test        # go test -race -p 2 ./...
make test-fast   # go test -p 2 ./...
make lint        # go vet ./..., gofmt check, golangci-lint when installed
make build       # CGO_ENABLED=0 static binary with version metadata
```

CI (`.github/workflows/ci.yml`) runs `gofmt`, `go vet`, `govulncheck`, the race
suite, and a six-target cross-build (`linux/darwin/windows × amd64/arm64`).
`.github/workflows/release.yml` runs goreleaser on `v*` tags.

## 🚧 Limitations

- **Unofficial API.** The web-API contracts were obtained by reverse engineering and
  may change; `[api.endpoints.override]` is the insurance, but breakage is possible
  after hh updates.
- **Headless forms** require a local Chrome in `PATH`; by default external tests are
  solved only up to a draft (`draft_only`). Anti-bot protection on form sites is the
  main unknown: some forms will not be solved.
- **Auto-applying AI improvements to a clone** (`[features.autoclone.improve.editor]`)
  also requires a local Chrome: the `/profile/**` POST family is closed by hh's edge
  gate for non-browser TLS clients, so the plan is applied through the real editor
  pages (chromedp: disposable profile, account cookies injected only into the hh.ru
  domain, verification by reading `get_by_hash`). Without Chrome the plan is parked
  in review for manual application.
- **Browser account import** (`account add --browser chrome`) is deferred (R13):
  the session is imported from `--cookies-file` (Netscape `cookies.txt` or a JSON
  export); v1 does not dump cookies directly from a Chrome profile.
- **WebSocket push** is reserved in the config (`websocket_push`); v1 uses polling.
  It is on the roadmap.
- **The mobile API** of hh (Android emulation) is not implemented in v1 — it is
  documented as an emergency fallback.
- **hh limits** — 200 applications/day per account and 6 lifts/day are hard caps:
  the tool will not exceed them, and running at the limit raises anti-fraud
  attention.
- **ToS.** See the disclaimer: automation is prohibited by the hh.ru rules.

## 📚 Documentation

- [docs/CONFIGURATION.md](docs/CONFIGURATION.md) — full TOML example with explanations
- [docs/PLAN.md](docs/PLAN.md) — technical plan (architecture, workflows, risks)
- [docs/provenance.md](docs/provenance.md) — where the ideas and borrowings came from
- [NOTICE/THIRD-PARTY.md](NOTICE/THIRD-PARTY.md) — dependency and donor licenses

The deep-dive documents are currently written in Russian.

## 📄 License

[MIT](LICENSE). This project is not connected with hh.ru and is not endorsed by it.
