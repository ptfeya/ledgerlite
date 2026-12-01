# Lore

LedgerLite's available history spans **2026-11-16–2026-12-01: 29 commits**, not a multi-year evolution. A working ledger, API, browser UI and tests arrived together, followed by focused authorization, failure-handling, recipient privacy, automation and local QA tooling changes. A late-November round then added a pinned vulnerable dependency, an unowned statement export and a hardcoded gateway credential default, each later fixed, alongside a visual restyle of the web UI. This page was refreshed on **2026-12-01**, the author date of the measured HEAD.

Dates below use commit author dates in their recorded timezone, UTC−05:00. The narrative follows the immutable HEAD [`a7d8667e3f483fc6ffa958992a741a9923b23ba0`](https://github.com/ptfeya/ledgerlite/commit/a7d8667e3f483fc6ffa958992a741a9923b23ba0); it does not infer unpublished plans. See [By the numbers](by-the-numbers.md) for reproducible measurements and [Architecture](overview/architecture.md) for the current design.

## Five short eras

### 1. 2026-11-16, 13:16–16:40: from placeholder to working service

- **2026-11-16, 13:16:** [The initial commit](https://github.com/ptfeya/ledgerlite/commit/2e8245c285acc37e5a0c0b818b1c01c282a8c325) contained a one-line `README.md`.
- **2026-11-16, 16:40:** [The application landed together](https://github.com/ptfeya/ledgerlite/commit/e5e4b82549b691b1945c97e15befffec1de2ec92): FastAPI and Postgres, integer-cent double-entry transfers, idempotency, deterministic account locks, overdraft rejection, ownerless funding, bearer-authenticated JSON routes and cookie/CSRF-protected HTML pages. The same commit added schema constraints/triggers, tests, Compose and CI.

This was an initial implementation, not evidence of a rewrite from an earlier payment engine.

### 2. 2026-11-16, 16:54–2026-11-17, 07:05: explicit guardrails and friendlier transfers

- **2026-11-16, 16:54:** [Repository instructions](https://github.com/ptfeya/ledgerlite/commit/922cb057527e4c58a5bc08be19648cd0a4eb9ff2) made money, CSRF, authentication and testing rules explicit in `AGENTS.md`.
- **2026-11-16, 17:24:** [CI/dependency maintenance changed](https://github.com/ptfeya/ledgerlite/commit/b3e9a7275bd4cd1d5e07cd18c1d336c449cf6b06): updated Actions, a pinned Ubuntu runner label and weekly Dependabot configuration.
- **2026-11-16, 18:06:** [Login error handling](https://github.com/ptfeya/ledgerlite/commit/181b3e481841cb64c2e9dd705ce8954729f22657) added generic database/pool-outage responses and inline HTML validation errors, with regression tests.
- **2026-11-16, 23:15:** [Reconciliation became admin-only](https://github.com/ptfeya/ledgerlite/commit/e4734027990123ed2bb5dfdc85fc0aab31eb3e6f). The schema gained a default-false `is_admin` flag and an idempotent upgrade; seeding gained explicit admin selection.
- **2026-11-17, 00:15:** [Factory tag/review workflows arrived](https://github.com/ptfeya/ledgerlite/commit/823700a8a18965a37f13d2728a8f88d21a353208).
- **2026-11-17, 00:51:** [The browser transfer form switched to recipient email](https://github.com/ptfeya/ledgerlite/commit/cc56774ac1190350e54a6eed13ceba744f59b1d2), resolving exactly one non-system Checking account. The account-ID JSON API and central transfer executor stayed in place.
- **2026-11-17, 07:05:** [UI transfer outages gained generic 503 handling](https://github.com/ptfeya/ledgerlite/commit/15d2fa24c0018374304a964752b2f1a8d1abfb36), with retry/idempotency regression coverage for ordinary and htmx submissions.

### 3. 2026-11-17, 09:08–21:25: automated QA, privacy and isolated lifecycle tooling

- **2026-11-17, 09:08:** [Factory QA skills and workflow](https://github.com/ptfeya/ledgerlite/commit/d4c953cfac147f39b6d3ac1dc41f6e692e7c445f) introduced API/web flows and isolated app-server setup.
- **2026-11-17, 09:17:** [Automatic review was extended to new pushes on open PRs](https://github.com/ptfeya/ledgerlite/commit/13ecc3fa83788034db5e7f5d173d0fbdba7cba66).
- **2026-11-17, 09:33:** [QA isolation and verification were hardened](https://github.com/ptfeya/ledgerlite/commit/631884ce9000cfeb0ab0102f33af2f90f30528d0): shell-based verification, a limited QA database role, tighter file access and replacement of PR-provided instruction paths with base-branch copies. The skill explicitly distinguishes server freshness from trust.
- **2026-11-17, 10:18:** [A read-only security-reviewer droid was added and public API documentation routes were disabled](https://github.com/ptfeya/ledgerlite/commit/708e25fc132d696f7f09c985a14bf6d7c89be510).
- **2026-11-17, 10:27:** [The Droid Wiki refresh workflow arrived](https://github.com/ptfeya/ledgerlite/commit/5cf0fa6e5df944dca6aadd15a13c2bcf72a28500). This added generation/rolling-PR automation, not a previously checked-in wiki.
- **2026-11-17:** [The first generated wiki was checked in](https://github.com/ptfeya/ledgerlite/commit/cb79322c6253b508147df53950f3ee07094c9fd9): 25 files, with no non-wiki changes.
- **2026-11-17, 11:37:** [UI transfers gained neutral business-error responses and a persistent submission limiter](https://github.com/ptfeya/ledgerlite/commit/156391778083f5362b17917ec6fec121d478f9a5). Full-page and htmx failures use the same neutral 422; CSRF-valid submissions share a per-user Postgres limit of 20 per 60 seconds, including across sessions. See [Web interface](features/web-interface.md).
- **2026-11-17, 13:06:** [Wiki refresh Actions were pinned to commit SHAs and moved to Node 24 versions](https://github.com/ptfeya/ledgerlite/commit/6194cd224ca6600d23c8383fdf2d5cac116118a5).
- **2026-11-17, 19:41:** [An isolated local QA fixture/outage/restart harness landed](https://github.com/ptfeya/ledgerlite/commit/0c1e05fff5efbae2974eeb32a0f5db0a1ae1210d), with 619 lines of Python tooling and a 337-line regression module. Its `_harness` database, restricted role and loopback app are separate from the shell-QA `_qa` database. `app/ledger.py` gained a connection-based balance helper reused by `tests/helpers.py`; the transfer executor was not replaced. See [QA harness](features/qa-harness.md), [Testing](how-to-contribute/testing.md) and [Tooling](how-to-contribute/tooling.md).
- **2026-11-17, 21:25:** [Browser QA tooling was pinned and a BLOCKED-reporting preflight was added](https://github.com/ptfeya/ledgerlite/commit/13731d47ad1f8ef07f13e0e53f709dc347585211). The commit added `.factory/skills/qa/scripts/qa-tools.sh`, a pinned `.factory/skills/qa/tools/package.json` and lockfile, a pinned plugin marketplace in `.factory/settings.json`, workflow changes in `.github/workflows/qa.yml` and a 199-line `tests/test_qa_tools.py`. Missing tooling is reported as BLOCKED, while app rendering failures are reported as FAIL.

### 4. 2026-11-24, 23:03–2026-11-25, 15:07: seeded issues and the first fixes

Two commit titles carry a "demo seed" label, which suggests the issues they introduced were planted deliberately to exercise review and QA. The commits themselves do not state that intent.

- **2026-11-24, 23:03:** [python-multipart was pinned to 0.0.17](https://github.com/ptfeya/ledgerlite/commit/75c88d6eb4c0179824ac2cdc06733999c37f8e2e) ("demo seed"), replacing the `>=0.0.9` floor in `pyproject.toml` and updating `uv.lock`. Version 0.0.17 is in the affected range of the public advisory GHSA-59g5-xgcq-4qw3 (CVE-2024-53981).
- **2026-11-25, 10:13:** [Linux-only QA tests were skipped on macOS](https://github.com/ptfeya/ledgerlite/commit/166ec84183bf1ac62d0ab9713bb0a84dcec36314) in `tests/test_qa_harness.py` and `tests/test_qa_tools.py`.
- **2026-11-25, 10:29:** [A statement export endpoint and payments gateway setting arrived](https://github.com/ptfeya/ledgerlite/commit/bc9da6fa9f89d166a711f9d1c1115d7426bc7dce) ("demo-seed"). `GET /accounts/{account_id}/statement` in `app/routes/api.py` required a bearer token but queried `ledger_entries` directly by account ID, so any authenticated user could read any account's latest 500 entries, and the read bypassed `app/ledger.py`. `app/config.py` gained `payments_gateway_api_key` with a hardcoded, credential-like default that had a `ptfb_live_` prefix and a "move to secrets manager" TODO.
- **2026-11-25, 14:55:** [The payments gateway credential became required at startup](https://github.com/ptfeya/ledgerlite/commit/e8d13cf56454d987fd6f0f8000a60f4883c4f78f). The setting is now a `SecretStr` with no default and a non-blank validator, settings errors hide input values, and `.env.example`, `README.md`, `AGENTS.md`, the QA launcher, the QA workflow, `tools/qa_harness.py` and `tests/conftest.py` supply or document the value. The commit added the 105-line `tests/test_gateway_config.py`.
- **2026-11-25, 15:07:** [python-multipart was upgraded to `>=0.0.34`](https://github.com/ptfeya/ledgerlite/commit/1a4cf0da720853ea9f483e99274dec1dac18dd58), with `uv.lock` resolving 0.0.34 and new multipart login tests for valid, missing and invalid CSRF tokens in `tests/test_pages_and_csrf.py`.

### 5. 2026-11-27, 12:33–2026-12-01, 15:33: Peachtree restyle and the statement ownership fix

- **2026-11-27, 12:33:** [The web UI was restyled as Peachtree Federal Bank](https://github.com/ptfeya/ledgerlite/commit/06b11005cba3c4cd0d69936230f7ffe0e6477087): a navy and peach theme with a brand header, footer, account cards, form cards and a coloured history table, plus a cache-busted `app/static/style.css`. The commit message describes it as templates and CSS only, with no logic changes.
- **2026-11-27, 17:48:** [The restyle was polished](https://github.com/ptfeya/ledgerlite/commit/6077bfba99236627f77a1f343ae92ba6b1d0a096) with account cards, a detail view, header and footer changes.
- **2026-11-27, 18:06:** [The restyle was refined](https://github.com/ptfeya/ledgerlite/commit/f911a8585ecc8e1c9c2c582d20a38b84337654ee) with tabs, a bank accounts panel and a security card. All three restyle commits touched only `app/static/style.css` and files in `app/templates/`.
- **2026-11-30, 22:43:** [A one-line practice note was added to `README.md`](https://github.com/ptfeya/ledgerlite/commit/0d9313bc629589bb2b0408ed168fae372a9c93a7), titled "practice PR A".
- **2026-12-01, 15:33:** [Statement exports began enforcing account ownership](https://github.com/ptfeya/ledgerlite/commit/a7d8667e3f483fc6ffa958992a741a9923b23ba0). `statement` in `app/routes/api.py` now calls `ledger.list_entries(pool, user.id, account_id, limit=500)` and returns 404 "Account not found" for missing, foreign and system accounts. The `{account_id, entries}` shape is kept, with entry fields `id`, `transfer_id`, `amount_cents` and `created_at`. `tests/test_access_control.py` gained five tests (owner read, 500-entry limit, empty statement, inaccessible accounts and session-cookie rejection) and a statement row in the parametrized unauthenticated-route test. The gap had been present since 2026-11-25, 10:29.

Implementation details and current trust boundaries are in [Tooling](how-to-contribute/tooling.md) and [Security](security.md).

## Longest-surviving features

All features below were introduced on **2026-11-16** in [the application commit](https://github.com/ptfeya/ledgerlite/commit/e5e4b82549b691b1945c97e15befffec1de2ec92) and remain present at HEAD `a7d8667`, authored **2026-12-01**.

“Subsequent changes” counts later commits touching the named implementation path, excluding its creation. It is a reproducible path-history proxy, **not** a claim that each commit changed every feature in that file.

| Surviving capability | Representative implementation | Subsequent changes through 2026-12-01 |
|---|---|---:|
| Double-entry transfer executor, account locks and replay behavior | `app/ledger.py` | 2 |
| Zero-sum and append-only database safeguards | `db/schema.sql` | 2 |
| JWT/password/CSRF primitives | `app/security.py` | 0 |
| JSON login, accounts, transfers, entries and reconciliation routes | `app/routes/api.py` | 4 |
| Server-rendered login, accounts, transfer and history pages | `app/routes/pages.py` | 4 |
| Seeded users and balanced opening funding | `app/seed.py` | 1 |

For example, the **2026-11-17** changes to `app/ledger.py` added recipient resolution and a connection-based balance query; neither replaced the transfer executor. The **2026-11-16** schema change added administrator state, and the **2026-11-17** privacy change added limiter storage, rather than replacing the ledger tables. The **2026-11-25** and **2026-12-01** changes to `app/routes/api.py` added the statement export route and then scoped it to the account owner; the original routes were not replaced. The **2026-11-27** restyle changed templates and CSS but not `app/routes/pages.py`. The original `tests/test_idempotency.py` also survives with **zero subsequent path changes** through HEAD `a7d8667`. Survival across about two weeks of author dates is continuity evidence, not a long-term stability claim.

## What was replaced or restricted

These are concrete behavior changes, not invented retired subsystems:

| Date | Previous behavior | Replacement/current behavior | Evidence |
|---|---|---|---|
| 2026-11-16 | Any authenticated API user could call `/reconcile` | Bearer-authenticated admin dependency; ordinary users receive 403 | [e473402](https://github.com/ptfeya/ledgerlite/commit/e4734027990123ed2bb5dfdc85fc0aab31eb3e6f), `app/auth.py`, `app/routes/api.py` |
| 2026-11-17 | Browser transfer form accepted destination `to_account_id` | Form accepts `to_email`, resolves a Checking account and rejects sending to self; JSON API remains ID-based | [cc56774](https://github.com/ptfeya/ledgerlite/commit/cc56774ac1190350e54a6eed13ceba744f59b1d2), `app/routes/pages.py`, `app/templates/transfer.html`, `app/ledger.py` |
| 2026-11-17 | FastAPI's default documentation/OpenAPI routes were enabled and README directed users to `/docs` | `/docs`, `/redoc` and `/openapi.json` disabled; README documents the API | [708e25f](https://github.com/ptfeya/ledgerlite/commit/708e25fc132d696f7f09c985a14bf6d7c89be510), `app/main.py`, `README.md` |
| 2026-11-17 | UI transfer business failures had distinct responses; submissions lacked the current persistent per-user limiter | Neutral 422 for business failures; Postgres-backed 20-per-60-second limit on CSRF-valid UI submissions | [1563917](https://github.com/ptfeya/ledgerlite/commit/156391778083f5362b17917ec6fec121d478f9a5), `app/routes/pages.py`, `app/rate_limits.py`, `db/schema.sql` |
| 2026-11-25 | `payments_gateway_api_key` had a hardcoded, credential-like default with a `ptfb_live_` prefix | Required `SecretStr` with no default and a non-blank validator; startup fails without it and settings errors hide input values | [e8d13cf](https://github.com/ptfeya/ledgerlite/commit/e8d13cf56454d987fd6f0f8000a60f4883c4f78f), `app/config.py`, `.env.example`, `tests/test_gateway_config.py` |
| 2026-11-25 | python-multipart pinned to `==0.0.17`, in the affected range of GHSA-59g5-xgcq-4qw3 | Floor raised to `>=0.0.34`; lockfile resolves 0.0.34 | [1a4cf0d](https://github.com/ptfeya/ledgerlite/commit/1a4cf0da720853ea9f483e99274dec1dac18dd58), `pyproject.toml`, `uv.lock`, `tests/test_pages_and_csrf.py` |
| 2026-11-27 | Plain web UI styling | Peachtree Federal Bank theme; templates and CSS only, page routes unchanged | [06b1100](https://github.com/ptfeya/ledgerlite/commit/06b11005cba3c4cd0d69936230f7ffe0e6477087), [6077bfb](https://github.com/ptfeya/ledgerlite/commit/6077bfba99236627f77a1f343ae92ba6b1d0a096), [f911a85](https://github.com/ptfeya/ledgerlite/commit/f911a8585ecc8e1c9c2c582d20a38b84337654ee), `app/static/style.css`, `app/templates/` |
| 2026-12-01 | Any bearer-authenticated user could export any account's statement through a direct `ledger_entries` query | Owner-scoped `ledger.list_entries` read; 404 "Account not found" for missing, foreign and system accounts | [a7d8667](https://github.com/ptfeya/ledgerlite/commit/a7d8667e3f483fc6ffa958992a741a9923b23ba0), `app/routes/api.py`, `tests/test_access_control.py` |

On **2026-11-16**, login failure handling was improved; on **2026-11-17**, UI transfer failure handling was improved. Those commits refine error responses and tests, rather than deprecating a separate authentication or payments subsystem.

## Rewrites and growth trajectory

**No major application rewrite is evidenced in the available history through HEAD `a7d8667` (2026-12-01).** The initial working design remains a FastAPI service with Postgres, central ledger functions and Jinja/htmx pages. The **2026-11-17** QA-hardening commit substantially edited shell automation (`.factory/skills/qa/scripts/qa-server.sh`: 92 additions, 72 deletions), but that is not a rewrite of the ledger engine. The local harness is an additional development subsystem, not a removal of the earlier shell-QA workflow. The **2026-11-27** Peachtree restyle was the largest presentation change (311 insertions and 86 deletions across three commits), but it touched only CSS and templates.

The following checkpoints count all tracked files and physical lines, including comments/blanks, lockfile and vendor assets; generated wiki content is excluded:

| Dated checkpoint | Revision | Tracked files | Physical lines | `app/` + `db/` + `tests/` files / lines |
|---|---|---:|---:|---:|
| 2026-11-16, placeholder | `2e8245c` | 1 | 1 | 0 / 0 |
| 2026-11-16, working application | `e5e4b82` | 37 | 3,376 | 29 / 1,892 |
| 2026-11-16, admin reconciliation | `e473402` | 41 | 3,790 | 31 / 2,226 |
| 2026-11-17, UI outage handling | `15d2fa2` | 45 | 4,266 | 33 / 2,626 |
| 2026-11-17, wiki workflow | `5cf0fa6` | 57 | 5,074 | 34 / 2,638 |
| 2026-11-17, recipient privacy and limiter | `1563917` | 59 | 5,474 | 36 / 3,029 |
| 2026-11-17, pinned wiki Actions | `6194cd2` | 59 | 5,474 | 36 / 3,029 |
| 2026-11-17, local QA harness | `0c1e05f` | 63 | 6,459 | 37 / 3,373 |
| 2026-11-17, pinned browser QA tooling | `13731d4` | 67 | 7,066 | 38 / 3,572 |
| 2026-11-25, statement export and gateway setting | `bc9da6f` | 67 | 7,094 | 38 / 3,600 |
| 2026-11-25, required gateway credential | `e8d13cf` | 68 | 7,232 | 39 / 3,717 |
| 2026-11-25, python-multipart upgrade | `1a4cf0d` | 68 | 7,266 | 39 / 3,751 |
| 2026-11-27, Peachtree restyle refined | `f911a85` | 68 | 7,491 | 39 / 3,976 |
| 2026-12-01, statement ownership fix | `a7d8667` | 68 | 7,571 | 39 / 4,055 |

From the working application on **2026-11-16** to HEAD authored **2026-12-01**, the repository grew by **31 files / 4,195 lines**; application/schema/test content grew by **ten files / 2,163 lines**. After the **2026-11-17, 07:05** checkpoint, **1,429** of the **3,305** additional net lines were in application/schema/tests; the other **1,876** include tools, automation, instructions and configuration/documentation. The restyle from `1a4cf0d` to `f911a85` added **225** net lines, all under `app/`. `tools/` adds **three files / 637 lines** at the final checkpoint, of which **two Python files / 620 lines** are code. Including tools alongside application/schema/tests gives **42 files / 4,692 lines**. These physical-line counts describe observed growth, not test coverage or a forecast.

## Source pointers

Historical evidence is the linked commits in [the LedgerLite repository](https://github.com/ptfeya/ledgerlite) and `git log a7d8667e3f483fc6ffa958992a741a9923b23ba0`; path-change counts use that same revision with `git log <revision> -- <path>`, excluding creation. Growth checkpoints use immutable Git blobs and Python `bytes.splitlines()`, excluding generated `droid-wiki/` consistently. Current anchors: `app/ledger.py`, `app/security.py`, `app/seed.py`, `app/config.py`, `app/routes/api.py`, `app/routes/pages.py`, `app/main.py`, `app/templates/`, `app/static/`, `db/schema.sql`, `pyproject.toml`, `tests/`, `tools/`, `.factory/skills/qa/`, `.github/workflows/`, `README.md` and `AGENTS.md`. For present-day behavior, follow [Transfers](features/transfers.md), [Web interface](features/web-interface.md), [JSON API](api.md) and [QA harness](features/qa-harness.md).
