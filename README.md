# VEILBENCH

**Privacy-preserving salary benchmarking using Secure Multiparty Computation**

CS-3002 Information Security | Section CY-5A

[Live application](https://veilbench.vercel.app) · [Backend readiness](https://veilbench-poc-go1d.onrender.com/health/ready) · [Backend source](https://github.com/ijin-003/VEILBENCH/tree/zero-budget-deploy)

## Overview

Conventional salary benchmarking requires participants to disclose their individual salaries to a central service. VEILBENCH demonstrates how three founders can jointly calculate a total and an average using Shamir's Secret Sharing and the MPyC library, without sending their individual salaries through the coordinator's API.

Each founder submits a synthetic salary directly to an assigned logical MPC party. Three real MPyC worker processes perform the secure summation. The coordinator manages sessions, checks submission receipts and persists the final aggregate.

> **Academic demonstration:** The free cloud deployment hosts all three logical parties in one Render container. It does not establish independent trust domains or confidentiality against the hosting operator. Use synthetic salaries only.

## Features

- Administrator dashboard with session creation, countdowns, account and session directories, invitation issuance and recovery controls.
- Three founder slots per benchmark, distinct login identities, duplicate-safe display names and one-time invitation activation.
- Direct, capability-authorized salary submission to the assigned party.
- Genuine three-party MPyC secure summation with threshold one.
- Aggregate total and average, without individual salaries in the coordinator's database.
- Responsive Next.js interface with password guidance and visual computation status.
- Expiring login sessions, role-based access, replay protection and validated inputs.

## How the cryptography works

VEILBENCH uses the existing MPyC implementation of Shamir-based secure arithmetic rather than a custom cryptographic primitive.

For three parties and threshold one, a secret salary \(s_i\) can be represented conceptually by a random degree-one polynomial over a finite field:

$$f_i(x)=s_i+a_i x \pmod p$$

The random coefficient is independently chosen for each secret. The three parties receive evaluations at distinct nonzero points. One share alone does not determine the secret under the passive, independent-party model.

Each party adds the shares it holds locally. MPyC reconstructs the permitted aggregate, not the individual inputs:

$$S=s_0+s_1+s_2,\qquad \bar{s}=S/3$$

| Synthetic input | Value |
| --- | ---: |
| Founder 01 | 50,000 |
| Founder 02 | 70,000 |
| Founder 03 | 60,000 |
| Aggregate total | **180,000** |
| Average | **60,000** |

The example illustrates the expected result; it is not a new hosted measurement. The runtime enforces exactly three parties and threshold one. See [protocol.py](https://github.com/ijin-003/VEILBENCH/blob/zero-budget-deploy/backend/mpc/protocol.py).

## System architecture

```mermaid
flowchart TD
    UI["Vercel · Next.js interface"]
    A["Administrator browser"]
    F0["Founder 01 browser"]
    F1["Founder 02 browser"]
    F2["Founder 03 browser"]
    DB[("Neon PostgreSQL")]
    A -. loads .-> UI
    F0 -. loads .-> UI
    F1 -. loads .-> UI
    F2 -. loads .-> UI
    subgraph R["Render · one shared container and operator"]
        C["FastAPI coordinator"]
        P0["Party 0"]
        P1["Party 1"]
        P2["Party 2"]
        W["Three MPyC subprocesses"]
        C -->|"Scoped control / receipts"| P0
        C -->|"Scoped control / receipts"| P1
        C -->|"Scoped control / receipts"| P2
        P0 --> W
        P1 --> W
        P2 --> W
    end
    A -->|"HTTPS · admin session"| C
    F0 -->|"HTTPS · assigned capability"| P0
    F1 -->|"HTTPS · assigned capability"| P1
    F2 -->|"HTTPS · assigned capability"| P2
    C <-->|"Accounts, metadata, aggregate"| DB
```

The browser downloads the UI from Vercel and communicates with the API and assigned party directly. The diagram represents logical data flows, not three separately operated servers. In the free deployment, MPyC peer communication uses loopback TCP with peer TLS disabled. The alternative certificate-based Compose topology is described separately below.

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Frontend | Next.js, React, TypeScript | Administrator and founder interactions |
| API | FastAPI, Python | Authentication, orchestration, validation |
| Cryptography | MPyC | Shamir-based private-input arithmetic |
| Persistence | PostgreSQL, SQLAlchemy, Alembic | Accounts, session metadata and final results |
| Replay state | Per-party SQLite | Non-sensitive replay guards |
| Hosting | Vercel, Render, Neon | Free-tier academic deployment |
| Testing | pytest, Playwright, GitHub Actions | Regression, integration and browser checks |

## Demonstration walkthrough

1. Open the [live application](https://veilbench.vercel.app) and sign in with the privately configured administrator account.
2. Create a new benchmark session and open Session Tools.
3. Issue one invitation for each of the three founder slots. Deliver the generated login ID and invitation privately.
4. In separate browser profiles, activate each invited account with a strong password, then sign in.
5. Submit one whole-number synthetic salary from each founder account. The assigned party receives the input directly.
6. Wait until the administrator dashboard confirms all three submissions.
7. Select Compute and verify the completed total and average against the example above.

Never disclose activation tokens, passwords, capabilities or database credentials on a shared screen. If the free host restarts mid-session, use a fresh synthetic session rather than assuming volatile inputs survived.

## Security and threat model

| Control | Purpose |
| --- | --- |
| Salted scrypt password hashing | Avoid storing plaintext passwords |
| Revocable, expiring bearer login sessions | Limit account-session lifetime |
| One-use invitations and scoped capabilities | Restrict enrollment and submissions |
| Role and party/session validation | Prevent cross-role and cross-party actions |
| Replay guards and input validation | Reject duplicate or out-of-domain submissions |
| Exact-origin CORS and hidden public party-control routes | Narrow the browser-facing attack surface |
| PostgreSQL advisory transaction locks | Serialize competing computation ownership |
| Aggregate-only result persistence | Avoid persisting private inputs in coordinator records |

The formal Shamir confidentiality argument assumes at most one passive adversarial party and independent trust boundaries. VEILBENCH does not provide general malicious-party security. The current deployment trusts one shared host operator, and a small cohort's aggregate can itself reveal information when combined with outside knowledge. No differential privacy mechanism is claimed.

Passwords, invitation tokens, login tokens and party secrets have distinct purposes and lifecycles. Keep backend secrets in the hosting platform's private configuration. Public frontend build variables must contain only service URLs. See the [deployment guide](https://github.com/ijin-003/VEILBENCH/blob/zero-budget-deploy/docs/ZERO_BUDGET_DEPLOYMENT.md) for secret provisioning and expiry/recovery considerations.

## API overview

The coordinator is mounted under `/api/v1`. The following are selected routes; protected operations require the appropriate role or scoped bearer credential.

| Route | Purpose |
| --- | --- |
| `GET /health/ready` | Coordinator and database readiness |
| `POST /api/v1/accounts/login` | Sign in |
| `POST /api/v1/accounts/activate` | Activate an invitation |
| `POST /api/v1/accounts/logout` | Revoke a login session |
| `POST /api/v1/accounts/invitations` | Administrator invitation issuance |
| `POST /api/v1/accounts/invitations/reissue` | Rotate an unused invitation |
| `GET /api/v1/accounts/assignment` | Retrieve assigned founder capability |
| `GET /api/v1/accounts` | Administrator account directory |
| `POST /api/v1/sessions` | Create a benchmark |
| `GET /api/v1/sessions` | List benchmark sessions |
| `GET /api/v1/sessions/{session_id}` | Read benchmark status |
| `POST /api/v1/sessions/{session_id}/compute` | Start computation |
| `POST /api/v1/sessions/{session_id}/recover` | Recover a stuck computation |
| `GET /party/{party_id}/health` | Check logical party health |
| `POST /party/{party_id}/sessions/{session_id}/input` | Direct private-input submission |

There is deliberately no coordinator salary-input endpoint. On the free host, unauthenticated party status, compute, result and shutdown routes return 404; authorized coordinator control remains available.

## Deployment and local setup

### Hosted application

| Service | Source / configuration |
| --- | --- |
| Vercel frontend | `main` branch; root directory `frontend` |
| Render backend | `zero-budget-deploy` branch; `render.yaml` |
| Neon database | PostgreSQL direct connection; private `DATABASE_URL` |

The Vercel project uses public build variables `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_PARTY_0_URL`, `NEXT_PUBLIC_PARTY_1_URL`, `NEXT_PUBLIC_PARTY_2_URL`. The party URLs end in `/party/0`, `/party/1`, and `/party/2`. Configure the exact frontend origin in Render. The backend applies Alembic migrations during startup. Follow the [full free-host deployment instructions](https://github.com/ijin-003/VEILBENCH/blob/zero-budget-deploy/docs/ZERO_BUDGET_DEPLOYMENT.md) before provisioning a new instance.

### Local frontend

Requires Node.js 22.13+ (22.x) or 24.x and npm.

```bash
git clone https://github.com/ijin-003/VEILBENCH.git
cd VEILBENCH/frontend
npm ci
npm run dev
```

Configure the four public API/party URLs in the frontend environment before running. For local development, point them to a separately configured local backend rather than creating test records on the hosted service.

```bash
npm run lint
npm run typecheck
npm run build
npx playwright install chromium
npm run test:e2e
npm audit
```

### Local backend

Use a separate clone or worktree of the backend branch. Python 3.11 is the hosted runtime; Python 3.13 was used for the Windows audit.

```bash
git clone --branch zero-budget-deploy https://github.com/ijin-003/VEILBENCH.git veilbench-backend
cd veilbench-backend
python -m venv .venv
```

Activate the environment (`.venv\Scripts\Activate.ps1` in PowerShell, or `source .venv/bin/activate` on Unix), then:

```bash
python -m pip install -r backend/requirements.txt
python -m pytest backend/tests
python -m compileall -q backend
```

For a full local service environment, create an untracked `.env` from the example, configure PostgreSQL and secrets, and generate certificates as documented in the [implementation delivery guide](docs/PHASE_0_TO_4_DELIVERY.md). The optional Docker Compose profiles use certificate-based MPyC peer TLS; they are not the active free-host topology. See the [deployment hardening guide](docs/PHASE_5_DEPLOYMENT_HARDENING.md) and [Docker/E2E guide](docs/PHASE_6_DOCKER_AND_E2E.md). Do not commit configuration secrets or use production credentials in local tests.

## Verification and evidence

Recorded audit evidence as of 28 November 2026:

| Check | Recorded result |
| --- | --- |
| PostgreSQL 16 disposable integration | Passed migrations 0001–0004, advisory locks, concurrent compute ownership and genuine synthetic MPC |
| Full final backend regression | Exit code 0; seven explicit environment/opt-in skips; exact pass count not recorded in final handoff |
| Focused control-boundary/deployment tests | 24 passed |
| Ruff and Python compilation | Passed |
| Python dependency scan | No known vulnerabilities reported by pip-audit at test time |
| Frontend lint, typecheck and npm audit | Passed; zero reported npm vulnerabilities at test time |
| Responsive Chromium Playwright suite | 9 passed locally; mocked authenticated and direct-submission flows, not live hosted acceptance |
| Frontend builds | Ubuntu CI, Vercel checks and local Webpack passed; Windows local Turbopack encountered a build failure |
| Render public smoke checks | Passed readiness, all three parties, exact-origin CORS, rejected unauthenticated input and hidden control routes |
| Latest hosted authenticated three-founder computation | Pending fresh verification |
| Vercel production alias after PR #22 | Pending explicit post-merge verification |

A previous five-run local MPC benchmark recorded a median of 1,340.37 ms. This measures local execution only, not hosted HTTP latency or a service-level objective. A fresh hosted computation and timing measurement are still needed. Free hosting can sleep, restart and lose volatile submissions. Backend requirements are not fully pinned, limiting reproducibility.

Relevant review and evidence links: [native PostgreSQL integration #18](https://github.com/ijin-003/VEILBENCH/pull/18), [browser coverage #19](https://github.com/ijin-003/VEILBENCH/pull/19), [backend audit integration #20](https://github.com/ijin-003/VEILBENCH/pull/20), [hosted control-boundary fix #21](https://github.com/ijin-003/VEILBENCH/pull/21), [frontend integration #22](https://github.com/ijin-003/VEILBENCH/pull/22). Earlier [isolated attack-lab PR #10](https://github.com/ijin-003/VEILBENCH/pull/10) and [performance evaluation PR #12](https://github.com/ijin-003/VEILBENCH/pull/12) provide additional development-branch evidence, not proof that all their changes shipped.

Run negative-path tests only in disposable environments. Do not run brute-force, flooding or disruption experiments against the public deployment.

## Repository and documentation

The default branch contains the frontend release; the deployed backend is maintained on the separate `zero-budget-deploy` branch. For the current backend implementation, follow the links to that branch rather than assuming both trees are identical.

| Path | Contents |
| --- | --- |
| [frontend/src/app](frontend/src/app/) | Browser interface |
| [backend/api](https://github.com/ijin-003/VEILBENCH/tree/zero-budget-deploy/backend/api) | Coordinator and account routes |
| [backend/mpc](https://github.com/ijin-003/VEILBENCH/tree/zero-budget-deploy/backend/mpc) | Party service, secure computation and replay state |
| [backend/security](https://github.com/ijin-003/VEILBENCH/tree/zero-budget-deploy/backend/security) | Authentication and capability protection |
| [backend/migrations](https://github.com/ijin-003/VEILBENCH/tree/zero-budget-deploy/backend/migrations) | Database schema migrations |
| [backend/tests](https://github.com/ijin-003/VEILBENCH/tree/zero-budget-deploy/backend/tests) | Backend regression and integration tests |
| [docs/quality-audit](https://github.com/ijin-003/VEILBENCH/tree/zero-budget-deploy/docs/quality-audit) | Earlier audit documentation; some pending statuses predate the latest evidence above |
| [docs/](docs/) | Implementation, setup and deployment guides |

Additional reading: [free-host deployment](https://github.com/ijin-003/VEILBENCH/blob/zero-budget-deploy/docs/ZERO_BUDGET_DEPLOYMENT.md), [founder workflow](docs/PHASE_2_FOUNDER_WORKFLOW.md), [production preparation](docs/PHASE_3_PRODUCTION_PREPARATION.md), [deployment runbook](docs/PHASE_4_DEPLOYMENT.md), [frontend dependency upgrade](frontend/DEPENDENCY_UPGRADE_NEXT16.md).

The final academic report PDF and presentation are prepared separately and are pending repository upload. The earlier [academic documentation draft #15](https://github.com/ijin-003/VEILBENCH/pull/15) is not the final submission.

## References

- [MPyC: Multiparty Computation in Python](https://github.com/lschoe/mpyc)
- Adi Shamir, *How to Share a Secret*, Communications of the ACM, 1979. [DOI: 10.1145/359168.359176](https://doi.org/10.1145/359168.359176)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Next.js documentation](https://nextjs.org/docs)
