# Stories: user-auth (registration, login, current user)

Project: smallapp1. Feature slug: `user-auth`. Stories version: 1.2 (records user decisions Q1 to Q10, moves BE4, BE5, BE15, BE16 into E2, adds the recommended build order). Date: 2026-12-10. Author role: planner.
Inputs: `docs/specs/user-auth.md` v1.4, `docs/design/user-auth.md` v1.2, `docs/security/user-auth.md` v2.0 (sections 8, 19 and 20), `docs/requirements/user-auth.md` v3, `CLAUDE.md`, `.sdlc-agents/WORKFLOW.md`, `docs/reference/*.md`, skill `spec-driven-development`.
Not applicable and ignored: Kafka, retail order management, OIDC (D16).
Status: planned, not published. Nothing was sent to GitHub. Publishing happens only when the user asks, after a dry run (workflow 5b). `docs/stories/user-auth-issues.md` does not exist. If published later, each epic below becomes one epic issue (label `epic`) and its stories become sub-issues.
Next reader: engineer (one story at a time, in the order of section 4.1), then reviewer and qa-engineer.
Open questions: none (section 10). The decisions that closed the earlier questions are in section 9.

## 0. Reference check and TBD items

All four files in `docs/reference/` are PLACEHOLDER and `CLAUDE.md` is a starter with TODOs. No org standard exists to cite. I did not guess any value. The user has since decided the items marked "decided" below (section 9); the reference files themselves are not edited (D16).

| TBD item | Where it bites | Handling in the stories |
|---|---|---|
| `architecture-context.md` s.2 platform and hosting, s.3 observability, s.6 secrets, s.7 availability | Real proxy, secret store, log platform, heap and container sizing | Generic proxy and container assumed (design UD1). nginx is the sample reference proxy (decision Q1, F6). Deployment work is listed as release steps RS1 to RS9 (section 7), not as stories. |
| `integrations.md` INT-3 source control host | Pull requests, branch protection | Decided: GitHub (decision Q2). |
| `integrations.md` INT-4 CI/CD | Pinned actions, image scan, SBOM (gate G5) | Decided: GitHub Actions, added later as release step RS4. Gate G5 stays open until then. Scans exist as local tasks first (F5). |
| `integrations.md` INT-5 issue tracker | Publishing stories | GitHub issues is the likely target; not published. A repository and project number must still be named by the user when publishing is asked for. |
| Log platform (`architecture-context.md` s.3 observability) | Gate G6, 90-day retention | Decided: stays release gate G6, chosen at deployment (decision Q3). |
| `sources.md` SRC-1..4 all TBD, never read | No org engineering standards page | Baseline stays OWASP ASVS L2 (4.0.3 chapter names), NIST SP 800-63B, OWASP Top 10. |
| `CLAUDE.md` commands, environments, approver, framework repo URL: TODO | Engineers need commands | F2 fills what is known (design section 9). The framework repo URL stays TODO (not needed for this feature). Release approver is "not applicable" (D12). Risk owner is the user (UD13). |
| Skill `org-engineering-standards` | PLACEHOLDER | Not used. |
| Skills `spring-boot-backend` and `react-frontend` | Conflict with the spec in places | I did not re-read them. I relied on design section 1.2 and 12.1, where the spec wins. |

Versions: the design names only major lines it is confident of. Every other version is "verify at build time". Each story that introduces a tool or library has a task "verify version and record it in `docs/build/user-auth.md`" (section 7, table B).

## 1. Conventions

Tracks. The request asked for two tracks, Backend (BE) and Frontend (WEB), plus a short cross-cutting set. The planner rules allow exactly one track per story from FE, BE, QA, DevOps. So: BE stories are track BE, WEB stories are track FE, foundation stories F1, F2, F3, F5, F6 are track DevOps, F4 and QA1 to QA3 are track QA. The user decided to keep these labels (decision Q7). Story IDs avoid the prefix `FE` because the spec already uses `FE-n` for frontend spec items.

Epics. Every story carries one epic ID (E1 to E5, section 2). Epics group by goal, not by track, so an epic can hold BE, FE, DevOps and QA stories.

Size. S is one sitting block (about 2 to 3 hours). M is two blocks (about half a day to a day). No story is larger than M. Where an M story may overrun, a "split point" is named. Each task in a checklist is one sitting or less.

Risk. H, M or L with a one-line reason. High-risk stories are scheduled first within their wave (section 4).

Definition of done for every story (not repeated below):
1. Tests exist for each acceptance criterion, named with the AC id; security tests are also named with the ST id (design section 8).
2. `./gradlew build` (backend) or `npm run lint && npm run typecheck && npm test` (frontend) was run and the real result is quoted in the PR and in `docs/build/user-auth.md`.
3. No secret, password, hash or token in code, fixtures, logs or test output. After BE15 exists, the canary log scan (ST-60) is re-run for any story that adds a scenario.
4. Any version used and not already verified is recorded with the date and source.
5. Stories marked risk H get a security-engineer "security review of a change" before the next story that depends on them.
6. Spec wording is copied from the spec, not paraphrased (messages, codes, headers).

Test-first note for the QA story IDs: the engineer writes the AC tests inside each story. QA1 to QA3 add what cannot be done inside one story (real stack, browsers, manual passes, coverage check).

## 2. Epics

| Epic | Title | Stories | Risk |
|---|---|---|---|
| E1 | Foundation | F1, F2, F3, F4, F5, BE1, BE2, WEB1 | M |
| E2 | Identity backend | BE3, BE4, BE5, BE7, BE8, BE9, BE10, BE11, BE15, BE16, BE17, BE18, BE19, BE20, BE22 | H |
| E3 | Abuse protection | BE6, BE12, BE13, BE14, BE21 | H |
| E4 | Frontend | WEB2, WEB3, WEB4, WEB5, WEB6, WEB7, WEB8, WEB10, QA1, QA2 | H |
| E5 | Release gates and verification | F6, WEB9, QA3, release steps RS1 to RS9 | M |

Totals: 41 stories (E1 8, E2 15, E3 5, E4 10, E5 3) plus nine release steps owned by the deploy stage.

### E1: Foundation
- Goal: Give both tracks a safe, buildable starting point: repository hygiene, project facts, local database, shared test data, local security scans, and the empty backend and frontend projects with the database schema.
- Outcome: An engineer can clone the repository, run `docker compose up -d db`, build `/backend` and `/frontend`, and run `./scripts/security-check.sh`, with no secret committable and the commands written in `CLAUDE.md`.
- Stories: F1, F2, F3, F4, F5, BE1, BE2, WEB1.
- Exit criteria: `.gitignore` and the secret scan in place before any other commit (gate G2); `./gradlew build` and `npm run lint && npm run typecheck && npm test` pass on the scaffolds; migrations V1 and V2 apply to an empty database and the runtime role cannot run DDL; the security scan command fails on a seeded bad dependency; `/contract/validation-vectors.json` reviewed against spec section 10; versions verified and recorded.
- Risk: M. The Java 25, Spring Boot 4.1.x, Gradle 9.x, React 19 and related versions are recalled, not verified, and the missing `.gitignore` (F-19) is a leak risk until F1 lands. Supply-chain scanning (F5) is H on its own (F-20).

### E2: Identity backend
- Goal: Implement the three capabilities (register, log in, return the current user) with the exact API contract, and the cross-cutting controls that every endpoint depends on: error model, deny-by-default access, fail-closed configuration and startup guards, HTTPS refusal, input hardening, validation, password blocklist, Argon2id hashing, JWT access tokens, and logging without secrets with operational signals.
- Outcome: `POST /api/auth/register`, `POST /api/auth/login` and `GET /api/auth/me` behave as spec sections 3 and 4 say, against a real PostgreSQL, with passwords stored only as salted Argon2id hashes, tokens valid for exactly 1800 seconds, an unknown or missing profile behaving as prod, plain-HTTP credentials refused, and no secret or full email in any log or error.
- Stories: BE3, BE4, BE5, BE7, BE8, BE9, BE10, BE11, BE15, BE16, BE17, BE18, BE19, BE20, BE22.
- Exit criteria: all acceptance criteria of spec sections "Registration validation", "Email normalisation", "Password handling", "Registration outcome", "Screens and login" (API half), "Protected page" (API half) and "Backend capabilities" pass; AC-59, AC-61, AC-62, AC-63, AC-71, AC-85, AC-94, AC-95, AC-108, AC-109 and AC-111 pass; ST-14, ST-15, ST-22, ST-23, ST-60 to ST-62, ST-74 and ST-75 pass; the JWT negative matrix (ST-01) passes at HTTP level; the duplicate-registration race test passes 50 of 50; the Argon2 method is ready for sign-off (RS7).
- Risk: H. Authentication bypass through token validation (BE17, BE18), check order and the duplicate race (BE19), identical 401s and the dummy verification (BE20), hand-written parsing of untrusted input (BE8), and a fail-open default that would accept credentials over plain HTTP in production (BE5).

### E3: Abuse protection
- Goal: Make guessing and flooding expensive and bounded: five rate-limit scopes with exact boundaries, a bounded hashing capacity that returns 503 instead of exhausting the server, and a client-address derivation that cannot be spoofed.
- Outcome: Login and registration limits (5 and 20 failures, 60 verifications, 100 failures per account, 10 registrations) hold sequentially and within the stated overshoot of 4 under concurrency, `/me` stays responsive while hashing is saturated, and a client cannot choose its own rate-limit key.
- Stories: BE6, BE12, BE13, BE14, BE21.
- Exit criteria: AC-51 to AC-58, AC-89 to AC-92, AC-97, AC-99, AC-100, AC-104 to AC-107 and AC-114 pass; ST-13, ST-50 to ST-53, ST-70 to ST-72 and ST-76 pass; the benchmark-dependent defaults (4 permits, ceiling 60) are confirmed or changed at RS1 and BE21 is re-run if they change.
- Risk: H. Counter and concurrency bugs silently disable R17, and the 503 and 429 behaviour under load depends on thread and pool behaviour that only tests with a held hasher can show. Benchmark hardware is chosen at deployment (decision Q9), so the defaults stay unconfirmed until RS1.

### E4: Frontend
- Goal: Deliver the register screen, login screen, protected page, sign out and route guard, accessible and working in four browsers, built against the spec contract with a mock so it does not wait for the backend.
- Outcome: A visitor can register, sign in, see their email on `/account`, and sign out; reload keeps the session for 30 minutes; Back after sign out shows nothing protected; every message is the spec wording; the token is touched only by `tokenStore`.
- Stories: WEB2, WEB3, WEB4, WEB5, WEB6, WEB7, WEB8, WEB10, QA1, QA2.
- Exit criteria: AC-14 to AC-16, AC-24, AC-26, AC-30, AC-31, AC-36 to AC-44, AC-58a, AC-67 to AC-70, AC-80 to AC-83, AC-96, AC-101 and AC-112 pass; ST-30 to ST-34 pass; zero automated WCAG 2.2 AA violations in every state (AC-68); manual keyboard and screen-reader pass recorded (AC-69); latest two versions of Chrome, Edge, Firefox and Safari run and dated (AC-70).
- Risk: H. The token lives in `sessionStorage` (DD1), so any XSS or guard error exposes it for up to 30 minutes; guard errors (flash of protected content, bfcache, redirect loops) are easy to introduce (WEB7).

### E5: Release gates and verification
- Goal: Prove the transport and header controls on a realistic stack, prove every acceptance criterion has a test or a named review item, and own the deployment gates G1 to G7 that must close before the first prod release.
- Outcome: The header set and plain-HTTP refusal are shown on the production build behind nginx, the coverage script shows no uncovered AC or ST, and every release step RS1 to RS9 has an owner and is closed or recorded as open with a reason.
- Stories: F6, WEB9, QA3; release steps RS1 to RS9 (section 7).
- Exit criteria: AC-102 passes; ST-26 (local part), ST-36 to ST-38 pass; `scripts/ac-coverage.sh` shows no uncovered AC or ST; gates G1 to G7 are closed or recorded as open with an owner in the test report. G5 (CI hygiene) stays open until the GitHub Actions workflow is added as RS4 (decision Q2); G6 (log platform, retention) is decided at deployment (decision Q3); G1 uses hardware chosen at deployment (decision Q9).
- Risk: M. The stories are small; the risk is in the gates. G3, G5 and G6 depend on deployment choices that are made later, so some gates cannot close inside this feature's build.

## 3. Story list

| ID | Epic | Title | Track | Size | Risk | Depends on | Parallel |
|---|---|---|---|---|---|---|---|
| F1 | E1 | Repository hygiene: .gitignore, .env.example, secret scan | DevOps | S | M | none | first story, blocks every code commit |
| F2 | E1 | Project facts and commands in CLAUDE.md | DevOps | S | L | F1 | with F3, F4, BE1, WEB1 |
| F3 | E1 | Local docker compose: PostgreSQL, roles, grants | DevOps | M | M | F1 | with F2, F4, BE1, WEB1 |
| F4 | E1 | Shared validation vectors `/contract` | QA | S | M | F1 | with F2, F3, BE1, WEB1 |
| F5 | E1 | Local security scan tasks | DevOps | M | H | F1, BE1, WEB1 | with BE2 to BE6, WEB2 to WEB4 |
| F6 | E5 | Reference nginx proxy for transport and header checks | DevOps | M | M | F1, F3 | with BE and WEB stories |
| BE1 | E1 | Backend scaffold, profiles, Modulith, test infrastructure | BE | M | M | F1 | with F2, F3, F4, WEB1 |
| BE2 | E1 | Flyway migrations and user entity | BE | M | L | BE1, F3 | with BE3, BE6, BE9, BE11 |
| BE3 | E2 | API error model, response headers, error boundary | BE | M | M | BE1 | with BE2, BE6, BE9, BE11 |
| BE4 | E2 | Deny-by-default security chain, unknown paths, diagnostics off | BE | M | M | BE3 | with BE5, BE7, BE9 |
| BE5 | E2 | Configuration, startup guards, fail-closed profiles, HTTPS refusal | BE | M | H | BE3, BE6 | with BE4, BE7 |
| BE6 | E3 | Client address resolver and trusted-proxy matcher | BE | M | H | BE1 | with BE2, BE3, BE9, BE11 |
| BE7 | E2 | Body size and content-type filter, Tomcat timeouts | BE | S | M | BE3 | with BE4, BE5, BE9 |
| BE8 | E2 | Streaming JSON reader: character check and parser limits | BE | M | H | BE7 | with BE10, BE12, BE13 |
| BE9 | E2 | Validation domain: email and password rules | BE | M | M | BE1, F4 | with BE2, BE3, BE6, BE11 |
| BE10 | E2 | Password blocklist and email-derived rule | BE | M | M | BE9, BE5 | with BE8, BE12, BE13 |
| BE11 | E2 | Argon2id password hasher, dummy hash, benchmark harness | BE | M | H | BE1, BE5 | with BE8, BE10, BE13 |
| BE12 | E3 | Hashing bulkhead and 503 | BE | M | H | BE11, BE3 | with BE8, BE13, BE17 |
| BE13 | E3 | Rate-limit store, key hashing, key-check row, purge | BE | M | H | BE2, BE5 | with BE8, BE11, BE17 |
| BE14 | E3 | Rate-limit gate: five scopes, Retry-After, reset, re-check | BE | M | H | BE13, BE6, BE3 | with BE15, BE17 |
| BE15 | E2 | Auth event logging, masking, safe error logging, canary scan | BE | M | M | BE2, BE3 | with BE12, BE13, BE17 |
| BE16 | E2 | Operational signals | BE | S | L | BE15 | with BE18 |
| BE17 | E2 | Token service: HS256 JWT, validators, secret guard | BE | M | H | BE1, BE5 | with BE12 to BE15 |
| BE18 | E2 | Current-user endpoint and bearer authentication | BE | M | H | BE17, BE4, BE2 | with BE16, BE19, BE20 |
| BE19 | E2 | Register endpoint | BE | M | H | BE2, BE5, BE8, BE9, BE10, BE12, BE14, BE15 | with BE18, BE20 |
| BE20 | E2 | Login endpoint | BE | M | H | BE2, BE5, BE8, BE9, BE11, BE12, BE14, BE15, BE17 | with BE18, BE19 |
| BE21 | E3 | Login throttling acceptance suite and burst bound | BE | M | H | BE19, BE20, BE16, BE6 | with WEB8, WEB9, QA1 |
| BE22 | E2 | OpenAPI export, local only | BE | S | L | BE18, BE19, BE20 | with BE21, QA1 |
| WEB1 | E1 | Frontend scaffold, lint rules, app shell | FE | M | M | F1 | with F2 to F4, BE1 |
| WEB2 | E4 | Messages, shared form components, accessibility helpers | FE | M | M | WEB1 | with WEB3, WEB4 |
| WEB3 | E4 | HTTP client, token store, auth context, contract mock | FE | M | H | WEB1 | with WEB2, WEB4 |
| WEB4 | E4 | Client validation schemas and Retry-After formatter | FE | M | M | WEB1, F4 | with WEB2, WEB3 |
| WEB5 | E4 | Register screen | FE | M | L | WEB2, WEB3, WEB4 | with WEB6 |
| WEB6 | E4 | Login screen | FE | M | M | WEB2, WEB3, WEB4 | with WEB5 |
| WEB7 | E4 | Protected page, route guards, sign out | FE | M | H | WEB5, WEB6 | with BE stories |
| WEB8 | E4 | Accessibility automated sweep | FE | S | M | WEB7 | with BE21, WEB9 |
| WEB9 | E5 | Production build, CSP and header verification | FE | M | M | WEB7, F6 | with WEB8, BE21 |
| WEB10 | E4 | Generated API types (optional) | FE | S | L | BE22, WEB3 | with QA1 |
| QA1 | E4 | End-to-end and cross-browser run | QA | M | M | BE18, BE19, BE20, WEB7, F3 | with BE21, WEB8 |
| QA2 | E4 | Manual keyboard and screen-reader pass | QA | S | M | WEB8, QA1 | with QA3 |
| QA3 | E5 | AC coverage check and test report | QA | S | L | BE21, WEB9, QA1, QA2 | last |

Totals: 41 stories (6 foundation, 22 BE, 10 FE, 3 QA).

## 4. Sequencing

Order is by dependency, then risk descending. Waves can overlap; within a wave all stories are parallel unless a dependency is listed. The frontend does not wait for the backend: WEB3 ships an MSW mock of the spec contract (section 3 of the spec), and WEB1 to WEB9 and the Playwright component-level checks run against it. Only WEB10 and QA1 need the real backend.

| Wave | Stories (high risk first) | Notes |
|---|---|---|
| 0 | F1 | Must land before any code is committed (F-19, gate G2). |
| 1 | BE1, WEB1, F3, F4, F2 | All depend only on F1. Two engineers can split backend and frontend from here. |
| 2 | BE6, BE11, BE3, BE2, BE9, WEB3, WEB2, WEB4, F5, F6 | BE6 and BE11 first: security-critical, long tests. BE11 also needs BE5 (see order below). |
| 3 | BE5, BE13, BE17, BE12, BE4, BE7, BE15, BE10, WEB6, WEB5 | BE5 needs BE6. BE12 needs BE11. |
| 4 | BE14, BE8, BE18, BE16, WEB7 | BE14 needs BE13 and BE6. |
| 5 | BE20, BE19, WEB8, WEB9 | Integration stories. BE20 and BE19 can run in parallel. |
| 6 | BE21, QA1, BE22, WEB10 | BE21 is the high-risk acceptance suite. |
| 7 | QA2, QA3, then release steps RS1 to RS9 | Before the first prod release only. |

Because BE11 and BE17 both need BE5, which needs BE3 and BE6, the strict order below is the one to follow; the waves are only a guide for parallel work.

Critical path: F1, BE1, BE6, BE5, BE13, BE14, BE20, BE21, QA1, QA3.

Epic order: E1 first; E2, E3 and E4 run in parallel after it (E4 against the mock); E5 closes last.

Parallel-capable summary:
- Frontend track (WEB1 to WEB9) can run entirely beside the backend track against the mock.
- BE2, BE3, BE6, BE9 can start as soon as BE1 lands (BE2 also needs F3; BE9 also needs F4).
- BE12, BE13, BE15, BE17 are independent of each other once their inputs exist.
- F5 and F6 are independent of feature code.

### 4.1 Recommended build order (one story at a time)

A flat sequence for a single engineer. Every story appears after all of its dependencies. High-risk stories come as early as their dependencies allow. With two engineers, give one the backend items and the other the frontend items (29 to 35), which can start as soon as item 3 is done.

| # | Story | Epic | Title | Risk |
|---|---|---|---|---|
| 1 | F1 | E1 | Repository hygiene: .gitignore, .env.example, secret scan | M |
| 2 | BE1 | E1 | Backend scaffold, profiles, Modulith, test infrastructure | M |
| 3 | WEB1 | E1 | Frontend scaffold, lint rules, app shell | M |
| 4 | F5 | E1 | Local security scan tasks | H |
| 5 | F3 | E1 | Local docker compose: PostgreSQL, roles, grants | M |
| 6 | F4 | E1 | Shared validation vectors `/contract` | M |
| 7 | F2 | E1 | Project facts and commands in CLAUDE.md | L |
| 8 | BE6 | E3 | Client address resolver and trusted-proxy matcher | H |
| 9 | BE3 | E2 | API error model, response headers, error boundary | M |
| 10 | BE5 | E2 | Configuration, startup guards, fail-closed profiles, HTTPS refusal | H |
| 11 | BE2 | E1 | Flyway migrations and user entity | L |
| 12 | BE11 | E2 | Argon2id password hasher, dummy hash, benchmark harness | H |
| 13 | BE17 | E2 | Token service: HS256 JWT, validators, secret guard | H |
| 14 | BE13 | E3 | Rate-limit store, key hashing, key-check row, purge | H |
| 15 | BE12 | E3 | Hashing bulkhead and 503 | H |
| 16 | BE14 | E3 | Rate-limit gate: five scopes, Retry-After, reset, re-check | H |
| 17 | BE4 | E2 | Deny-by-default security chain, unknown paths, diagnostics off | M |
| 18 | BE15 | E2 | Auth event logging, masking, safe error logging, canary scan | M |
| 19 | BE7 | E2 | Body size and content-type filter, Tomcat timeouts | M |
| 20 | BE8 | E2 | Streaming JSON reader: character check and parser limits | H |
| 21 | BE9 | E2 | Validation domain: email and password rules | M |
| 22 | BE10 | E2 | Password blocklist and email-derived rule | M |
| 23 | BE16 | E2 | Operational signals | L |
| 24 | BE18 | E2 | Current-user endpoint and bearer authentication | H |
| 25 | BE20 | E2 | Login endpoint | H |
| 26 | BE19 | E2 | Register endpoint | H |
| 27 | BE21 | E3 | Login throttling acceptance suite and burst bound | H |
| 28 | BE22 | E2 | OpenAPI export, local only | L |
| 29 | WEB3 | E4 | HTTP client, token store, auth context, contract mock | H |
| 30 | WEB2 | E4 | Messages, shared form components, accessibility helpers | M |
| 31 | WEB4 | E4 | Client validation schemas and Retry-After formatter | M |
| 32 | WEB6 | E4 | Login screen | M |
| 33 | WEB5 | E4 | Register screen | L |
| 34 | WEB7 | E4 | Protected page, route guards, sign out | H |
| 35 | WEB8 | E4 | Accessibility automated sweep | M |
| 36 | F6 | E5 | Reference nginx proxy for transport and header checks | M |
| 37 | WEB9 | E5 | Production build, CSP and header verification | M |
| 38 | QA1 | E4 | End-to-end and cross-browser run | M |
| 39 | WEB10 | E4 | Generated API types (optional, dropped if tooling lacks Boot 4 support) | L |
| 40 | QA2 | E4 | Manual keyboard and screen-reader pass | M |
| 41 | QA3 | E5 | AC coverage check and test report | L |

After item 41, the release steps RS1 to RS9 (section 7) are worked before the first prod release. Review rule: take one story, run its tests, have it reviewed (security review for risk H), then take the next.

---

## 5. Stories

### F1: Repository hygiene before the first code commit
- Epic: E1. Track: DevOps. Size: S. Risk: M, `.gitignore` is missing today (F-19) and a committed secret cannot be un-leaked.
- Covers: R20, R28; F-19, ST-21, gate G2; design 7.1, 9.5. Parallel: none, it is first.
- Description: A `.git` directory exists but there is no `.gitignore`. Create it, the `.env.example`, and the secret scan before any other file is added.
- Acceptance criteria:
  - `/.gitignore` covers at least `.env`, `.env.*` except `.env.example`, `*.pem`, `*.key`, `*.p12`, `*.hprof`, `build/`, `.gradle/`, `node_modules/`, `dist/`, `coverage/`, `playwright-report/`, `test-results/`, IDE folders, `*.log` (ST-21). Shown with `git check-ignore -v` on sample files.
  - `/.env.example` holds placeholders only. The JWT and rate-limit key placeholders are instruction text (`<run: openssl rand -base64 32>`) so they fail the startup guard (verified later in BE17 and BE13).
  - `scripts/secret-scan.sh` scans the working tree and the full history with the chosen tool (gitleaks by default; the decision and version are recorded) and exits non-zero on a planted canary (planted, shown, then removed).
  - A pre-commit hook install script exists and is documented.
- Tasks:
  - [ ] Write `.gitignore` with the entries above.
  - [ ] Write `.env.example` with all variable names from design section 9 (`DB_URL`, `DB_USER`, `DB_PASSWORD`, `DB_MIGRATION_USER`, `DB_MIGRATION_PASSWORD`, `IDENTITY_JWT_SECRET`, `IDENTITY_RATE_LIMIT_KEY`, issuer and audience).
  - [ ] Choose and verify the scanner version; write `scripts/secret-scan.sh`.
  - [ ] Plant a canary, show the scan fails, remove it, show the scan passes.
  - [ ] Add the pre-commit hook script and a short note in `docs/build/user-auth.md`.
- Depends on: none.

### F2: Project facts and commands in CLAUDE.md
- Epic: E1. Track: DevOps (docs). Size: S. Risk: L, wrong commands would mislead later agents.
- Covers: design section 9 text; reference check. Parallel: with F3, F4, BE1, WEB1.
- Description: Replace the starter placeholders (including the Kafka and OIDC lines) with the project facts. Each scaffold story later fills in its own command line.
- Acceptance criteria:
  - Project, Stack (Java 25, Spring Boot, Gradle Kotlin DSL, PostgreSQL, Flyway, Spring Modulith; React, TypeScript, Vite; own email and password with Argon2id and HS256 JWT; no Kafka, no OIDC), Environments (local, dev, prod; TLS ends at the proxy; unknown profile behaves as prod), source control host GitHub and CI GitHub Actions to be added later (decision Q2), required environment variable names, risk owner (the user), release approver "not applicable (D12)".
  - Every command listed is either verified by running it or marked "(available after <story ID>)".
  - No secret, no real credential.
- Tasks:
  - [ ] Merge design section 9 text into `CLAUDE.md`, removing the Kafka and OIDC lines.
  - [ ] Mark each command with the story that makes it work.
  - [ ] Leave "framework repository URL" as TODO and say so.
- Depends on: F1.

### F3: Local docker compose with PostgreSQL, roles and grants
- Epic: E1. Track: DevOps. Size: M. Risk: M, the migration and runtime role split is what the DB hardening checks rely on.
- Covers: R27 (local), NFR-13 (local analogue), ST-23 (DB part), AC-110 (local analogue); design 5.4, 7.1. Parallel: with F2, F4, BE1, WEB1.
- Description: `docker compose up -d db` gives a PostgreSQL that matches the production shape except TLS.
- Acceptance criteria:
  - Service `db` uses a PostgreSQL image whose tag is verified (design suggests 18), port bound to `127.0.0.1:5432` only, named volume, `pg_isready` healthcheck.
  - Server started with `log_statement=none` and `log_error_verbosity=terse`; shown with `SHOW`.
  - An init script creates the database, the migration role (owns tables, can run DDL) and the runtime role.
  - `docker/postgres/grants.sql` gives the runtime role `identity_user` SELECT and INSERT and `identity_rate_limit` SELECT, INSERT, UPDATE, DELETE, and nothing else. A `psql` run as the runtime role fails on `CREATE TABLE` and `ALTER TABLE`.
  - Credentials come from the git-ignored `.env`. The compose file holds no secret.
  - Note recorded: local DB uses plain TCP; `sslmode=verify-full` is a dev and prod guard (BE5).
- Tasks:
  - [ ] Verify the image tag and record it.
  - [ ] Write `docker-compose.yml` (loopback port, volume, healthcheck, `-c` settings).
  - [ ] Write the init script for the two roles and the database.
  - [ ] Write `grants.sql` and prove with `psql` that the runtime role cannot run DDL.
  - [ ] Update `CLAUDE.md` local services line.
- Depends on: F1.

### F4: Shared validation vectors
- Epic: E1. Track: QA. Size: S. Risk: M, a wrong vector makes both backend and frontend pass for the wrong reason.
- Covers: R16, R15; spec section 10; AC-1 to AC-13, AC-50, AC-103 (basis); design 9.4. Parallel: with F2, F3, BE1, WEB1.
- Description: One data file `/contract/validation-vectors.json` holds the spec section 10 tables so BE9 and WEB4 read the same cases.
- Acceptance criteria:
  - File covers email, password, confirmPassword, login email, login password rows of spec section 10, each with field, input (or a recipe descriptor) and the expected code or outcome.
  - Long inputs (253, 254, 255 character emails, 128 and 129 character passwords, 10,000 character password) are recipe descriptors, not literal bloat. The recipe for the 254-character email follows the spec text.
  - Includes the `CONTAINS_EMAIL` cases of AC-103 and the NFKC cases of AC-86 and AC-87.
  - Control-character and lone-surrogate vectors expect `MALFORMED_REQUEST` for the server and the field message for the screen.
  - A README in `/contract` describes the schema and names the two consumers.
  - Reviewed row by row against spec section 10; the reviewer ticks each row.
- Tasks:
  - [ ] Define the JSON schema and write the README.
  - [ ] Encode email and confirmPassword rows.
  - [ ] Encode password rows including NFKC and `CONTAINS_EMAIL`.
  - [ ] Encode login rows and the malformed-input rows.
  - [ ] Row-by-row review against spec section 10.
- Depends on: F1.

### F5: Local security scan tasks
- Epic: E1. Track: DevOps. Size: M. Risk: H, supply chain is the main route to XSS and token theft (F-20, High until controls exist).
- Covers: ST-40, ST-41, ST-43, gate G2; F-20; design 9.5; R28. Parallel: with BE2 to BE6, WEB2 to WEB4. CI-free for now (UD18); GitHub Actions is added later as RS4 (decision Q2).
- Description: Make dependency, static-analysis and secret checks runnable locally with one command. The GitHub Actions job later runs the same commands (RS4).
- Acceptance criteria:
  - `./scripts/security-check.sh` runs backend `dependencyCheckAnalyze`, `npm audit --audit-level=high` and `scripts/secret-scan.sh`, and exits non-zero if any fails.
  - Backend: OWASP Dependency-Check plugin fails on High and Critical with a dated, reviewed allow-list file; Gradle dependency verification metadata is committed and `./gradlew build` passes with verification on; versions pinned in the catalog; SpotBugs with find-sec-bugs available as a Gradle task (ST-43).
  - Frontend: `npm ci` only, lockfile committed, `.npmrc` has `ignore-scripts=true`, Node pinned, no `latest` ranges (ST-41); ESLint security plugin active.
  - The NVD API key is read from the environment and never committed; the missing-key behaviour is documented.
  - A seeded bad dependency or an unreviewed allow-list entry makes the check fail (shown, then reverted).
- Tasks:
  - [ ] Verify plugin and tool versions; record them.
  - [ ] Wire Dependency-Check and the allow-list file into BE1's build.
  - [ ] Enable Gradle dependency verification and commit the metadata.
  - [ ] Wire SpotBugs and find-sec-bugs; wire the ESLint security plugin in WEB1's config.
  - [ ] Write `scripts/security-check.sh`; run it and quote the output.
  - [ ] Update `CLAUDE.md` scan commands.
- Depends on: F1, BE1, WEB1.

### F6: Reference nginx proxy for transport and header checks
- Epic: E5. Track: DevOps. Size: M. Risk: M, nginx is the sample reference proxy (decision Q1), so this proves behaviour, not the configuration of any real deployment host.
- Covers: R21, R28; NFR-4, NFR-10; AC-62 (proxy half), AC-102 (harness); ST-26, ST-38; gate G3 (local part). Parallel: with BE and WEB stories.
- Description: A compose profile `proxy` runs nginx in front of the backend and the built frontend with TLS and the header set, so WEB9, QA1 and the transport checks run against something realistic.
- Acceptance criteria:
  - nginx (image tag verified) terminates TLS with a locally generated certificate (git-ignored, generation script provided). HSTS `max-age=31536000` on HTTPS responses.
  - Routes only `/api/**` (to port 8080) and the static frontend. The management port 8081, `/actuator`, `/v3/api-docs` and dotfiles are not routed (ST-26c).
  - Plain HTTP to `/api/auth/*` is refused without redirect and without forwarding the body (ST-26a). Shown with `curl`.
  - The proxy overwrites `X-Forwarded-Proto` and appends to `X-Forwarded-For`; a client-supplied `X-Forwarded-Proto: https` on the plain port is not passed through (ST-26b). Shown with `curl`.
  - Every frontend document and asset carries the exact NFR-10 header set as HTTP headers: CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Permissions-Policy`, `X-Frame-Options: DENY`, HSTS; `index.html` has `Cache-Control: no-cache` (ST-38). nginx `add_header` is used with `always` so headers also appear on error responses.
  - Request body cap not below 16 KiB plus headers, header and body timeouts set, generic error pages, `server_tokens off`, access log without query strings on `/api` (ST-26e to ST-26g).
  - The trusted-proxy value for the local compose network is documented for BE5.
  - The nginx configuration is committed under `docker/nginx/` and is reusable as the starting point for RS2.
- Tasks:
  - [ ] Verify the nginx image tag and record it.
  - [ ] Certificate generation script and TLS listener.
  - [ ] Routing, plain-HTTP refusal, forwarded-header handling.
  - [ ] Header set and caching rule for `index.html`.
  - [ ] Timeouts, body cap, error pages, log format.
  - [ ] `curl` evidence for ST-26 a, b, c; note what is not covered locally.
- Depends on: F1, F3.

### BE1: Backend scaffold, profiles, Modulith, test infrastructure
- Epic: E1. Track: BE. Size: M. Risk: M, Java 25 with Spring Boot 4.1.x and Gradle 9.x are the skill's values and are not independently verified.
- Covers: R28 (baseline), NFR-9, NFR-11 (skeleton); design 5.1, 5.7, 5.11 (base config). Parallel: with F2, F3, F4, WEB1.
- Description: A buildable `/backend` Gradle Kotlin DSL project with the `identity` and `shared` module layout and a prod-safe base configuration.
- Acceptance criteria:
  - `cd backend && ./gradlew build` passes on a Java 25 toolchain. Quote the output.
  - Layout per design 5.1 (`com.smallapp1`, `shared`, `identity/api`, `identity/internal/...`). A Spring Modulith `ApplicationModules.verify()` test passes.
  - `gradle/libs.versions.toml` pins every version; `gradle/verification-metadata.xml` is generated and committed.
  - Base `application.yml` is prod-safe: `spring.web.resources.add-mappings=false`, `server.error.whitelabel.enabled=false`, no stack trace or message in errors, `server.server-header` empty, `server.forward-headers-strategy=none`, Tomcat threads 200, `management.server.port=8081` with only `health` exposed and details never shown, OpenAPI off, `spring.jpa.show-sql=false`, `open-in-view=false`, `ddl-auto=validate`, Hikari pool 10.
  - `application-local.yml` is the explicit opt-out: loopback bind, OpenAPI on.
  - A `Clock` bean (UTC) exists. A Testcontainers PostgreSQL smoke test passes.
  - The application starts with `bootRun` in the `local` profile.
- Tasks:
  - [ ] Verify and record versions: Spring Boot, Gradle, Spring Modulith, Flyway and its PostgreSQL artifact, Testcontainers, JUnit, Mockito.
  - [ ] Create the Gradle project, version catalog and dependency verification metadata.
  - [ ] Create package layout and the Modulith verification test.
  - [ ] Write base and local configuration files.
  - [ ] Add `ClockConfig` and the Testcontainers smoke test.
  - [ ] Update `CLAUDE.md` backend commands.
- Depends on: F1.

### BE2: Flyway migrations and user entity
- Epic: E1. Track: BE. Size: M. Risk: L, small, fully specified SQL.
- Covers: R27, R4 (DB guard), NFR-6, DD7; AC-71 (stored fields); API-4 (DB guard); ST-17 (table intact), ST-18 (DB part), ST-23 (runtime user). Parallel: with BE3, BE6, BE9, BE11.
- Description: Create the two tables from design 5.4, the JPA entity and repository, and prove the database enforces the invariants.
- Acceptance criteria:
  - `V1__identity_create_user.sql` and `V2__identity_create_rate_limit.sql` apply to an empty PostgreSQL (Testcontainers) exactly as in design 5.4. Hibernate runs with `ddl-auto=validate`.
  - Inserting an upper-case email fails the CHECK; inserting a duplicate fails `identity_user_email_uq`; an email over 254 or under 3 characters fails.
  - `identity_user` has only `id` (uuid), `email`, `password_hash`, `created_at` (AC-71, NFR-6). `identity_rate_limit` has the columns in design 5.4, a `hits > 0` check and the expiry index.
  - Using the F3 roles: the runtime role can SELECT and INSERT on `identity_user` and cannot run DDL; the migration role owns the tables (ST-23).
  - The migration files name no role, so they apply to any empty database.
- Tasks:
  - [ ] Write V1 and V2 exactly per design 5.4.
  - [ ] Write the `User` entity and `UserRepository` (`existsByEmail`, find by email, find by id).
  - [ ] Migration test on an empty container including the CHECK and UNIQUE failures.
  - [ ] Role test: apply F3 `grants.sql` and assert the runtime role cannot run DDL.
- Depends on: BE1, F3.

### BE3: API error model, response headers, error boundary
- Epic: E2. Track: BE. Size: M. Risk: M, a single missed path writes a non-standard body or leaks detail (R18).
- Covers: R18, R15; API-C1, API-C4, API-C5, API-14, API-15, NFR-3; AC-59, AC-85 (statuses producible now), AC-95 (405 part); design 5.2 rows 1 and 2, 5.8. Parallel: with BE2, BE6, BE9, BE11.
- Description: One error body type, two writers (MVC and filter), the always-on headers, and the filter that turns any uncaught failure into the generic 500.
- Acceptance criteria:
  - `ApiError` record gives `{error:{code,message,fields?,retryAfterSeconds?}}`; null parts omitted; `Content-Type: application/json`. Messages come only from `ErrorMessages` with the spec wording (section 3.2 and 3.6).
  - `ApiHeadersFilter` sets `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` on every `/api/**` response, including 404, 405 and 500 (AC-85). It also generates a server-side `request_id` and ignores any client-supplied request id header.
  - `ErrorBoundaryFilter` returns exactly the generic `INTERNAL_ERROR` body (no `fields`) for any uncaught exception, handles `StackOverflowError`, and rethrows other `Error` types (design 5.2).
  - A forced fault returns the generic body with no stack trace, SQL, class or library name, path, `Server` or `X-Powered-By` header (AC-59).
  - Wrong method on a defined path returns 405 `METHOD_NOT_ALLOWED` with `Allow` (AC-95 second half). MVC exceptions map as design 5.8 lists.
  - `GlobalExceptionHandler` and `ApiErrorWriter` build from one factory; a test compares their output for the same code.
  - `spring.mvc.problemdetails.enabled=false`.
- Tasks:
  - [ ] `ApiError`, `ApiException`, `ErrorMessages` in `shared.web`.
  - [ ] `ApiErrorWriter` and `GlobalExceptionHandler` from one factory, with the exception mapping table.
  - [ ] `ApiHeadersFilter` with request id.
  - [ ] `ErrorBoundaryFilter` with the `StackOverflowError` case.
  - [ ] Tests with a test-only controller: 405, forced fault, headers on every status.
- Depends on: BE1.

### BE4: Deny-by-default security chain, unknown paths, diagnostics off
- Epic: E2. Track: BE. Size: M. Risk: M, a permissive rule makes a future endpoint public by mistake.
- Covers: R18, R15; API-C12, NFR-3, NFR-9; AC-94, AC-95, AC-23 (no Set-Cookie); ST-14, ST-15; design 5.5, 5.7, DD13. Parallel: with BE5, BE7, BE9.
- Description: Build the Spring Security chain with no authentication yet: stateless, deny by default, uniform 404 for unknown paths, health only on the management port.
- Acceptance criteria:
  - Stateless; no session, no `JSESSIONID`, no `Set-Cookie`; CSRF, form login, basic, logout, request cache and CORS disabled. No response carries `Access-Control-*`; an `OPTIONS` preflight with `Origin` is not approved (AC-94).
  - Rules in the order of design 5.5: register and login `permitAll` for POST, `/me` authenticated, other methods on the three paths `permitAll` so MVC answers 405, other `/api/**` authenticated, `anyRequest().denyAll()`.
  - Any undefined path under `/api`, any method, with or without a token, returns 404 `NOT_FOUND` with the standard body; a defined path without a valid token returns 401 `UNAUTHENTICATED` with `WWW-Authenticate: Bearer` exactly (AC-95, API-C12). `DefinedApiPaths` is built from the registered mappings. Tests use a test-only stub for the defined path until BE18.
  - Paths outside `/api` return 404, never a static file, error page or Actuator output (ST-15). `/error`, `/v3/api-docs`, `/swagger-ui`, `/h2-console` and every `/actuator/*` except health return 404 on the public port; the management port answers only health, no details.
  - Path-variant matrix of ST-14 (`/api/auth/me/`, `;x=1`, `ME`, `//`, `%6d`, `%2f`, `..`, method-override headers, `OPTIONS`, `TRACE`, `HEAD`) always gives JSON 401, 404 or 405. A `RequestRejectedHandler` writes JSON 404 with the two headers.
  - No `UserDetailsService` bean and no generated default password in the logs.
- Tasks:
  - [ ] `SecurityConfig` with stateless chain and the disabled features.
  - [ ] Authorisation rules and `DefinedApiPaths`.
  - [ ] Entry point dispatch for 404 versus 401 and the `RequestRejectedHandler`.
  - [ ] Management port and diagnostics tests (ST-15).
  - [ ] Path-variant matrix test (ST-14).
- Depends on: BE3.

### BE5: Configuration, startup guards, fail-closed profiles, HTTPS refusal
- Epic: E2. Track: BE. Size: M. Risk: H, a fail-open default would accept credentials over plain HTTP in production (F-05, N-7). Split point: guards versus `SecureTransportFilter`.
- Covers: R21, R28; NFR-4, NFR-11, API-C9; AC-62, AC-109, AC-85 (403); ST-22, ST-23, ST-75; design 5.2 row 3, 5.6, 5.11, 5.12; hardening H-1, H-4, H-6. Parallel: with BE4, BE7.
- Description: One validated `IdentityProperties` record, a `StartupGuards` framework that later stories extend, the fail-closed profile behaviour, and the transport filter.
- Acceptance criteria:
  - `app.identity` properties from design 5.11 are bound and validated; no secret has a default.
  - In every profile except `local` and `test` (so `dev`, `prod`, no profile and unknown profiles) startup fails with a message that contains no secret when: `require-https` is false; `trusted-proxies` is empty while HTTPS is required (AC-109); a trusted entry is `0.0.0.0/0` or `::/0` or shorter than the minimum prefix (default /24 IPv4 and /64 IPv6, H-4); the database URL lacks `sslmode=verify-full`; the runtime DB user is a superuser or owns the identity tables; `management.endpoints.web.exposure.include` is not exactly `health`; OpenAPI is enabled (ST-23).
  - A `StartupGuard` extension point exists; BE10, BE11, BE13 and BE17 each register their own guard.
  - Start with no profile and with an unknown profile behaves as prod: plain HTTP to `/api/auth/login` gives 403 `HTTPS_REQUIRED`, `/v3/api-docs` gives 404, only health on the management port (AC-109, ST-22).
  - `local` binds to loopback only; `local` also refuses a non-loopback `server.address` or database host (H-1, ST-75).
  - `SecureTransportFilter` applies only to the three defined endpoints, any method, as the first check: 403 `HTTPS_REQUIRED` with the standard body and `Cache-Control: no-store`, never a redirect, body never read, no account, no credential check, no auth event. An undefined `/api` path over plain HTTP gives 404 (AC-62). `/api/auth/me;x=1` is matched like `/api/auth/me`.
  - `X-Forwarded-Proto` is believed only when the socket address is in the trusted list. HTTPS responses carry `Strict-Transport-Security: max-age=31536000` exactly.
  - Hikari `connection-timeout` is about 2 seconds (H-6).
  - Local plain HTTP is processed normally (AC-62 last sentence). Tests use stub endpoints until BE18 to BE20; each of those stories re-runs the 403 case.
- Tasks:
  - [ ] `IdentityProperties` record with validation.
  - [ ] `StartupGuard` interface and the guards listed above.
  - [ ] Profile behaviour: no-profile and unknown-profile tests (ST-22).
  - [ ] Local-profile refusal of non-loopback bind and database host (ST-75).
  - [ ] `SecureTransportFilter` using the `TrustedProxies` matcher from BE6, plus HSTS.
  - [ ] Transport tests: AC-62 variants, HSTS, trusted `X-Forwarded-Proto`.
- Depends on: BE3, BE6.

### BE6: Client address resolver and trusted-proxy matcher
- Epic: E3. Track: BE. Size: M. Risk: H, hand-written security-critical parsing; a mistake lets one client choose its own rate-limit key (F-23, DD5).
- Covers: R17; RL-11, RL-12; AC-92, AC-99, AC-100; ST-13; design DD5. Parallel: with BE2, BE3, BE9, BE11.
- Description: Pure Java component, no Spring web needed, that returns the full canonical address (for logs) and the limit key (for counters). Also provides the `TrustedProxies` IP and CIDR matcher that BE5 reuses.
- Acceptance criteria:
  - Empty trusted list: `X-Forwarded-For` ignored, socket address used, even when the header changes on every request (AC-92 first half).
  - Trusted socket: right-most entry not in the trusted list; all-trusted chain gives the left-most entry; `203.0.113.7, 10.0.0.5` with `10.0.0.5` trusted gives `203.0.113.7` (AC-92); a spoofed left-most entry is not believed.
  - Strict literal parser, no DNS: ports, zone ids, leading zeros, octal, hex, mixed IPv4-in-IPv6, host names (`localhost`, `evil.example`) all fall back to the socket address; no resolver call is made (asserted). More than 32 entries fall back to the socket address. Several header lines and an 8 KB header are handled.
  - `Forwarded`, `X-Real-IP`, `True-Client-IP`, `X-Originating-IP` are never read.
  - IPv4 used in full; IPv6 reduced to /64; `::ffff:a.b.c.d` treated as IPv4 (AC-99, AC-100). The resolver returns `address` (canonical full) and `limitKey` separately.
  - Table-driven test covers every row of ST-13 including the security review's additions (section 20).
- Tasks:
  - [ ] Strict IPv4 and IPv6 literal parser with the rejection list.
  - [ ] `TrustedProxies` IP and CIDR matcher with prefix-length minimum helper.
  - [ ] Resolver algorithm (design DD5 steps 1 to 7).
  - [ ] /64 grouping and IPv4-mapped canonicalisation.
  - [ ] ST-13 table test and AC-99, AC-100 cases.
- Depends on: BE1.

### BE7: Body size and content-type filter, Tomcat timeouts
- Epic: E2. Track: BE. Size: S. Risk: M, the 16 KiB boundary and the order of checks are easy to get wrong.
- Covers: R15; API-C2, API-C7, API-C8 (order); AC-48, AC-49; design 5.2 row 4 and timeouts. Parallel: with BE4, BE5, BE9.
- Description: A filter that applies to POST on register and login only.
- Acceptance criteria:
  - `Content-Length` over 16,384 returns 413 `PAYLOAD_TOO_LARGE` without reading the body; a chunked body reads at most 16,385 bytes and returns 413 when the 16,385th exists; exactly 16,384 bytes is processed (AC-49).
  - Content type other than `application/json` (charset absent or UTF-8), including none, returns 415 `UNSUPPORTED_MEDIA_TYPE` (AC-48). 413 is checked before 415.
  - Wrong methods pass through so MVC answers 405 first. The body bytes are cached for BE8.
  - Tomcat settings pinned: connection timeout 10 s, header size default 8 KB, threads 200, accept count 100 (RC-14).
  - 413 and 415 responses carry the standard body and headers and, once BE14 exists, are not counted by any rate limit (asserted in BE19 and BE20).
- Tasks:
  - [ ] `BodyLimitFilter` with the two limits and content-type check.
  - [ ] Pin Tomcat settings in base config.
  - [ ] Boundary tests at 16,383 / 16,384 / 16,385 bytes, chunked and with `Content-Length`.
- Depends on: BE3.

### BE8: Streaming JSON reader: character check and parser limits
- Epic: E2. Track: BE. Size: M. Risk: H, hand-written parser rules on untrusted input; limits depend on the Jackson version in Boot 4 (verify). Split point: parser limits versus character check.
- Covers: R15, R16; API-C3, API-C6, API-C11, API-C13; AC-47, AC-84, AC-98, AC-113; ST-10, ST-11, ST-77; design 5.2 `JsonBodyReader`. Parallel: with BE10, BE12, BE13.
- Description: Reads the cached bytes into a tree and rejects anything outside the spec, before rate limiting and validation.
- Acceptance criteria:
  - `[]`, `"text"`, `123`, `null`, truncated JSON, empty body, duplicate keys, trailing tokens, a BOM and UTF-16 return 400 `MALFORMED_REQUEST` with no `fields` (AC-47, ST-10).
  - Every JSON string, property values and names including unknown properties, containing a lone surrogate or a control character U+0000 to U+001F or U+007F (raw or escaped) returns 400 `MALFORMED_REQUEST`; valid surrogate pairs and U+0080 to U+009F are accepted (AC-98, ST-11). The value is never logged.
  - Limits of API-C13 (AC-113 a to f): depth 10 accepted and 11 rejected (top-level object is depth 1); number length 20 accepted and 21 rejected; property name 256 accepted and 257 rejected; string limit 16,384; a 10,000-character password is accepted by the reader; 4,000 nested levels and a 5,000-digit number give 400 and never 5xx, never a stuck thread (ST-10).
  - An unknown property with a plain string value is ignored (AC-84). Boundary rows of ST-77 pass.
  - The reader runs before the rate-limit gate: a spy on the gate shows no call and no count for any of these inputs (asserted fully in BE19 and BE20).
  - A hook records the `request_rejected_malformed` signal (wired in BE16).
- Tasks:
  - [ ] Verify Jackson streaming constraints in the Boot 4 version; record it. If they cannot enforce a limit, count depth and lengths in the scanner.
  - [ ] Tree builder with duplicate-key and trailing-token rejection.
  - [ ] Character check on names and values.
  - [ ] Parser limits and the AC-113 boundary table.
  - [ ] Abuse tests of ST-10 with a deadline per test.
- Depends on: BE7.

### BE9: Validation domain: email and password rules
- Epic: E2. Track: BE. Size: M. Risk: M, hand-written validators with a fixed rule order (DD6) carry bug risk; the shared vectors mitigate it.
- Covers: R2, R4, R4a, R15, R16; VAL-E1..E8, VAL-P1..P4, VAL-P6, VAL-P7, VAL-C1..C3, VAL-G1..G6, API-7a; AC-1 to AC-13, AC-17 to AC-20 and AC-35, AC-88 (domain level; HTTP level in BE19 and BE20). Parallel: with BE2, BE3, BE6, BE11.
- Description: Pure domain code, no HTTP: email normalisation and validation, password rules on the NFKC form, confirm-password rule, and the reduced login validation.
- Acceptance criteria:
  - Email: trim of non-control Unicode whitespace, ASCII-only lower-casing (not locale based), VAL-E1..E8 including plus-addressing, punycode and the length rules; 253, 254 accepted, 255 rejected (AC-4, AC-5, AC-11, AC-13, AC-17 to AC-20).
  - Password: NFKC then code-point length; 12 and 128 accepted, 11 and 129 and 10,000 rejected; never trimmed or truncated; no composition rules; spaces allowed (AC-6, AC-7, AC-22 at domain level, AC-86 and AC-87 normalisation).
  - Confirm password: equals after NFKC with no trim; mismatch still reported when `password` has its own error (AC-9, AC-10).
  - Field order P1, P2, P4, P3, then the P5 and P8 hooks (filled by BE10); first failing rule per field; all failing fields once each (AC-12). Codes: `REQUIRED`, `INVALID_TYPE`, `TOO_LONG`, `TOO_SHORT`, `INVALID_FORMAT`, `MISMATCH`.
  - Login validation per API-7a only: presence, type, email non-empty after trim and at most 254, password non-empty and at most 128 after NFKC. A malformed email such as `bad` and an 11-character password pass (AC-35, AC-88).
  - All vectors from F4 pass.
- Tasks:
  - [ ] `Email` normalise and VAL-E8 grammar.
  - [ ] `PasswordPolicy` with NFKC and code-point counting.
  - [ ] Confirm-password rule and `FieldError` ordering.
  - [ ] Login validator (API-7a).
  - [ ] Vector-driven tests reading `/contract/validation-vectors.json`.
- Depends on: BE1, F4.

### BE10: Password blocklist and email-derived rule
- Epic: E2. Track: BE. Size: M. Risk: M, list provenance and heap cost of a large set (N-4); effectiveness is unproven until the count is measured.
- Covers: R2; VAL-P5, VAL-P8; AC-8, AC-103 (domain level); ST-35, ST-56, ST-73; gate G4 (measurement part); design 5.10, DD9. Parallel: with BE8, BE12, BE13.
- Description: Build the bundled list at build time, load it at startup, and add the `CONTAINS_EMAIL` rule. The user accepted the SecLists password list under the MIT licence (decision Q4), so this story is unblocked.
- Acceptance criteria:
  - `scripts/build-password-list.sh` downloads a pinned version of the chosen SecLists file, verifies the upstream SHA-256 and refuses a mismatch, applies NFKC, keeps entries of 12 or more code points, lower-cases with `Locale.ROOT`, de-duplicates, and writes `identity/common-passwords-12plus.txt` and `SOURCE.md` (upstream URL, version or commit, licence name MIT, upstream SHA-256, filter command, entry count, date). The raw download is not committed.
  - Provenance task (decision Q4): the engineer reads the licence text that ships with the pinned SecLists version, confirms it is MIT for the chosen file, and copies the licence text into the repository next to the list (for example `identity/LICENSE-seclists.txt`). If the pinned file turns out to carry a different licence, the story stops and the user is asked.
  - Startup guard: fails when the file is missing or has fewer entries than the minimum stated in `SOURCE.md`; a checksum test pins the committed file; at least 1,000 entries (ST-35).
  - Measured and recorded in the PR and `docs/build/user-auth.md`: effective entry count, load time and heap used (feeds gate G4 and N-4).
  - VAL-P5: case-insensitive exact match on the NFKC form with no trimming; an entry upper-cased is rejected; the entry plus one extra character that is not on the list is accepted (AC-8).
  - VAL-P8 exactly as the spec: equals or contains the normalised email, or contains the local part when it has 4 or more code points; full-width form rejected; 3-character local part and partial local part pass; runs even when the email has a format error; check order puts P5 before P8 (AC-103).
  - A set of obviously weak 12-character passwords is rejected (ST-56).
- Tasks:
  - [ ] Pick the exact SecLists file and pin its version; read and copy its licence (provenance task).
  - [ ] Write the build script with hash verification; run it and commit the filtered file, `SOURCE.md` and the licence text.
  - [ ] Loader, `StartupGuard` and checksum test.
  - [ ] VAL-P5 and VAL-P8 implementation and tests (AC-8, AC-103).
  - [ ] Measure count, load time, heap; write them down.
- Depends on: BE9, BE5.

### BE11: Argon2id password hasher, dummy hash, benchmark harness
- Epic: E2. Track: BE. Size: M. Risk: H, a wrong parameter or comparison breaks R19 and R9; the Bouncy Castle provider and constructor argument order are unverified.
- Covers: R19, R9, R4a; NFR-1, NFR-5, API-8a; AC-60 (review), AC-86, AC-87, AC-93 (hash level); ST-02, ST-12, ST-55; gate G1 (harness); design DD2. Parallel: with BE8, BE10, BE13.
- Description: `PasswordHasher` using Argon2id, a dummy hash for unknown emails, the floor guard, and a benchmark harness the engineer runs on real hardware.
- Acceptance criteria:
  - Argon2id through Spring Security's `Argon2PasswordEncoder` with Bouncy Castle; defaults memory 65536 KiB, iterations 3, parallelism 1, salt 16 bytes, hash 32 bytes, all configurable; stored value is the standard encoded string with parameters.
  - Input is the NFKC-normalised password in UTF-8. A 128-character password that differs from another only after byte 72 does not verify against it (no truncation, AC-22, AC-86, AC-87 hash level).
  - Two accounts with the same password have different stored hashes and no stored value equals or reveals the password (AC-60 first half). The method sign-off is a review item (RS7).
  - Startup guard fails when memory is below 19,456 KiB, iterations below 2 or parallelism below 1 (ST-12).
  - Dummy hash is built at startup from the live configuration; `matches(password, dummyHash)` is available for the unknown-email path and its result is ignored. A test double records that the unknown path performs one verification like the wrong-password path (AC-93, ST-55).
  - No comparison of a hash, secret or token with `equals`, `==` or `Arrays.equals` (ArchUnit or Semgrep rule); the library and class used for constant-time comparison are named in the PR (ST-02).
  - Benchmark harness prints median and 95th percentile of one verification and the heap per hash. The 100 to 500 ms acceptance is measured on production-sized hardware chosen at deployment, as release step RS1 (gate G1, decision Q9); a local run is recorded as indicative only.
- Tasks:
  - [ ] Verify the Bouncy Castle artifact and version and the `Argon2PasswordEncoder` constructor argument order; record them.
  - [ ] `PasswordHasher` with NFKC input and configuration binding.
  - [ ] Parameter-floor `StartupGuard` (ST-12).
  - [ ] Dummy hash and unknown-path verification test with a recording double (ST-55).
  - [ ] Constant-time comparison rule (ST-02).
  - [ ] Benchmark harness and a note on how to run it for RS1.
- Depends on: BE1, BE5.

### BE12: Hashing bulkhead and 503
- Epic: E3. Track: BE. Size: M. Risk: H, this is the control that keeps a login flood from taking the app down (F-02); thread and pool behaviour is subtle.
- Covers: R15, R18; API-C10, NFR-8; AC-97, AC-85 (503), AC-96 (server side); ST-51, ST-72; design DD2 hashing capacity, 5.8. Parallel: with BE8, BE13, BE17.
- Description: A bounded permit system shared by register, login and the dummy verification, mapped to 503 `SERVICE_UNAVAILABLE`.
- Acceptance criteria:
  - Defaults: 4 permits, at most 8 waiting, wait at most 1 second, `Retry-After` 2 seconds, all configuration read at startup.
  - With 4 holders and 8 waiting, the 13th request gets 503 at once; a waiting request that gets no permit within 1 second gets 503 (AC-97).
  - Every 503 has `Retry-After: 2`, body `SERVICE_UNAVAILABLE` with `retryAfterSeconds: 2`, and the always-on headers (AC-85). No account is created, no token is issued, no 401 is returned, no failure counter is touched, no auth event is written. An ops-signal hook exists (wired in BE16).
  - When capacity is free again the same requests are processed normally.
  - No permit wait or hash happens inside a database transaction (asserted by test).
  - While 4 are held and 8 wait, a stub `GET` endpoint standing in for `/me` returns 200 within 1 second using more concurrent callers than a reduced Tomcat pool and the real Hikari pool (ST-51, ST-72). BE18 re-runs this on the real `/me`.
- Tasks:
  - [ ] `HashBulkhead` with permits, bounded queue and timeout, plus the exception mapped to 503.
  - [ ] Configuration properties for the four values.
  - [ ] Saturation tests (13th request, 1 s timeout, recovery) with a hasher that tests can hold and release.
  - [ ] `/me` stand-in under saturation test with a reduced thread pool.
- Depends on: BE11, BE3.

### BE13: Rate-limit store, key hashing, key-check row, purge
- Epic: E3. Track: BE. Size: M. Risk: H, counter correctness is the abuse control (R17) and the secret handling is new (N-2).
- Covers: R17, R27; DD4, NFR-6; ST-53, ST-71; hardening H-2 (adopted, decision Q5); design DD4, 5.4, 5.12. Parallel: with BE8, BE11, BE17.
- Description: The persistence layer for the five limit scopes, plus a key-check row so instances with different keys are detected. Policy comes in BE14.
- Acceptance criteria:
  - `RateLimitStore` (JdbcClient) performs the atomic upsert of design DD4 and the read check, using the injected `Clock` as a parameter (SQL never calls `now()`). The window never extends on later hits. At `expires_at == now` a new window starts.
  - `KeyHasher` is HMAC-SHA-256 under `IDENTITY_RATE_LIMIT_KEY`. Input forms `scope|normalised email|address key` and `scope|address key`. `key_hash` values cannot be reproduced by plain SHA-256 of the inputs, and the table holds no raw email or address (ST-53, ST-71, AC-71).
  - `StartupGuard`: missing, not base64, under 32 bytes, identical bytes, repeating pattern or `.env.example` placeholder fails startup outside `test`; the value must differ from the JWT secret (completed once BE17 exists) (ST-71).
  - Key-check row (H-2, adopted): at first start the application stores a reserved row in `identity_rate_limit` (scope `key_check`, key hash of a constant under the key, `hits` 1, far-future `expires_at`; no new migration is needed). At every later start the value is recomputed and compared; a mismatch stops startup with a message that names no secret. The row is excluded from the purge job and from every counter read. Test: two application contexts with different keys against one database, the second fails to start (ST-71).
  - Purge job every 5 minutes deletes rows with `expires_at` older than now minus 1 minute (except the `key_check` row); after 100,000 requests with distinct emails and addresses the table size stays bounded (ST-53).
  - If the database is unavailable the call throws and the request ends as the generic 500 (fail closed).
- Tasks:
  - [ ] `RateLimitStore` upsert and read with window-boundary tests on a fake clock.
  - [ ] `KeyHasher` with the keyed hash and a reproducibility test.
  - [ ] Key `StartupGuard` and tests for each bad value.
  - [ ] Key-check row: write at first start, verify at later starts, exclude from purge and counters; two-context test.
  - [ ] Purge job and size-bound test.
- Depends on: BE2, BE5.

### BE14: Rate-limit gate: five scopes, Retry-After, reset, re-check
- Epic: E3. Track: BE. Size: M. Risk: H, five interacting counters with spec-exact boundaries.
- Covers: R17; RL-1 to RL-10, RL-13, RL-14, API-14 (429); AC-52, AC-56, AC-58 (component level); ST-50, ST-70 (component level); design DD4, 5.3. Parallel: with BE15, BE17.
- Description: `RateLimitGate` and `RateLimitPolicy` expose the operations the register and login services call. HTTP-level acceptance is in BE19, BE20 and BE21.
- Acceptance criteria:
  - Five scopes with defaults: `login_email_ip` 5 per 15 min, `login_ip` 20 per 15 min, `login_verify_ip` 60 per 15 min, `login_email` 100 per 24 h, `register_ip` 10 per 1 h. Limits and the three windows are configuration read at startup (RL-8, SD-Q13).
  - Gate read before validation blocks when any of the four login counters has reached its limit; reason is the blocking scope (`limit_login_email_ip`, `limit_login_ip`, `limit_login_verify_ip`, `limit_login_email`, `limit_register_ip`). The email keys are read only when `email` is a string.
  - Recording: failures (401 only, known and unknown email alike) update `login_email_ip`, `login_ip`, `login_email`; every login request that reaches verification updates `login_verify_ip` before the permit wait; register upserts and `hits > 10` means 429. 400, 429 and 503 results never update the failure scopes (RL-1).
  - Success resets `login_email_ip` and `login_email` only (RL-10).
  - Re-check operation reads the three failure scopes after the permit and before verification (RC-3).
  - `Retry-After` is `ceil(expires_at - now)`, at least 1, capped at the window of the blocking scope (900, 3,600, 86,400), the largest value when several block; header and `retryAfterSeconds` are equal (RL-5, AC-52). The 429 body is identical in form for every scope.
  - Sequential table passes with a fake clock: 5/6, 20/21, 60/61, 100/101, 10/11; one second before expiry still 429, at expiry processed (AC-56 component); a different email at the same address key is limited only by the per-address scopes (RL-9).
  - 429 returned for correct credentials (RL-6) is a gate property: the gate blocks before credentials are looked at.
- Tasks:
  - [ ] `RateLimitPolicy` with the five scopes and configuration binding.
  - [ ] `RateLimitGate` read, record, reset and re-check operations.
  - [ ] `Retry-After` computation and the 429 `ApiException`.
  - [ ] Sequential boundary table test on a fake clock.
  - [ ] Test for 400, 429, 503 not counting and success reset scope.
- Depends on: BE13, BE6, BE3.

### BE15: Auth event logging, masking, safe error logging, canary scan
- Epic: E2. Track: BE. Size: M. Risk: M, a single leak breaks R20; framework loggers print row detail by default (F-06).
- Covers: R20, R22, R27; LOG-1 to LOG-7, NFR-2; AC-61, AC-63, AC-71, AC-111; ST-19, ST-60, ST-61, ST-62, ST-74; design 5.9, 5.2 row 1. Parallel: with BE12, BE13, BE17.
- Description: Structured JSON to stdout for auth events, the email masker, the only error logging path, and a reusable canary-scan test harness.
- Acceptance criteria:
  - `AuthEventLogger` on logger `auth.events` writes one structured JSON line per event of five types (`registered`, `duplicate_email`, `login_succeeded`, `login_failed`, `throttled`) with `event`, UTC `timestamp`, `outcome`, `reason`, `email_masked`, full `source_ip`, `request_id`, and `user_id` only where LOG-2 says (present for registration, duplicate, success, wrong-password failure; absent for unknown-email failure and throttle) (AC-63, AC-111, ST-62). `request_id` differs per request and ignores a client header.
  - Masking per LOG-3 (`j***@example.com`; first character not letter or digit becomes `?`; domain not matching `[A-Za-z0-9.-]{1,253}` becomes `invalid`; no `@` becomes `***`). Hostile values (`"`, `\`, `}`, U+0085, 254 characters, `%s`, `${jndi:ldap://x}`) keep each event as one valid JSON line and trigger no lookup (ST-19).
  - 400 validation, 403, 404, 413, 415, 429-as-non-throttle, 503 and malformed requests create no auth event; logout is not logged (AC-63, LOG-4).
  - `SafeErrorLogger` is the only error output: exception class, SQLState and frames, never the message. `SqlExceptionHelper` and `org.postgresql` are OFF, Hikari at ERROR, a logback filter drops events whose throwable chain holds a `SQLException` unless from `SafeErrorLogger`; `show-sql` false, request detail logging false, no DEBUG in prod, Tomcat access log off (ST-61).
  - Canary harness: runs scenarios with canary passwords, emails and tokens and scans all stdout and stderr at default level and DEBUG for `com.smallapp1`, Spring Security, Spring Web and Hibernate, plus the database container log, for any canary password, hash, token, full email or `Failing row contains` text (ST-60, AC-61). A forced duplicate race and a forced constraint failure are included (ST-61). BE19 and BE20 add their scenarios to it.
  - Retention: the 90-day value and where it is configured are written in `docs/build/user-auth.md`; no file appender is added (platform concern, decided at deployment, RS5). Logs are not exposed through any endpoint (LOG-7).
  - Stored fields and logged fields are reviewed against R27 (AC-71 part).
- Tasks:
  - [ ] `EmailMasker` with rules and tests.
  - [ ] `AuthEventLogger` and the event field set; JSON structured stdout configuration.
  - [ ] `SafeErrorLogger`, logger silencing and the catch-all logback filter.
  - [ ] Canary-scan harness and the ST-60 and ST-61 tests.
  - [ ] Log-injection tests (ST-19) and request-id tests (ST-74).
- Depends on: BE2, BE3.

### BE16: Operational signals
- Epic: E2. Track: BE. Size: S. Risk: L, small and isolated; alerting thresholds are a release step (RS5).
- Covers: R22; LOG-8; AC-108, AC-107 (signal half); ST-54, ST-74; design 5.9. Parallel: with BE18.
- Description: In-memory counters emitted as at most one JSON line per signal every 10 seconds on logger `auth.ops`.
- Acceptance criteria:
  - Signals: `hash_capacity_saturated`, `me_unauthenticated`, `rate_limited` (with the LOG-2 reason), `duplicate_registrations`, `request_rejected_malformed`. Each line has the signal name, `count` since the previous line, and `interval_seconds`. No signal writes more than one line per 10 seconds.
  - Lines contain no email, source address, token, password or `user_id`.
  - With a controlled clock, the AC-108 scenario gives totals exactly 3, 2, 4 and 1, 2, 3 for the signals as listed in AC-108.
  - Hooks from BE8 (malformed), BE12 (503), BE14 (429), BE18 (`/me` 401) and BE19 (duplicate) call `OpsSignals.record(...)`; each of those stories asserts its own hook. Parser-limit violations also increment `request_rejected_malformed` (AC-113).
  - 503 stays "not an auth event" (ST-54).
- Tasks:
  - [ ] `OpsSignals` counters and the 10-second emitter.
  - [ ] Wire the hooks that already exist (BE8, BE12, BE14).
  - [ ] AC-108 test with a controlled clock.
- Depends on: BE15.

### BE17: Token service: HS256 JWT, validators, secret guard
- Epic: E2. Track: BE. Size: M. Risk: H, token validation mistakes mean authentication bypass; Spring Boot 4 artifact names and default skew behaviour are unverified.
- Covers: R23, R11, R14; API-9, API-11; AC-65 (token level), AC-39 (decoder level); ST-01 (decoder level), ST-02, ST-03, ST-04, ST-05, ST-06; design DD3. Parallel: with BE12 to BE15.
- Description: `TokenService` behind an interface, a decoder with its own validators, and the strict secret guard. The HTTP endpoint is BE18.
- Acceptance criteria:
  - Tokens are HS256 JWT through Spring's Nimbus support (artifact names verified for Boot 4). Claims are exactly `iss`, `aud`, `sub` (user UUID), `iat`, `exp` = `iat` + 1800, `jti`; no email and no other data (ST-04). `expiresIn` constant 1800.
  - Decoder is built for HS256 only. Custom validators: `iat <= now` with no skew, `now < exp` using the injected `Clock`, issuer, audience, `sub` present and a UUID. At 0, 1 and 1799 seconds valid; at 1800 and 1801 invalid; `iat` one second ahead rejected (AC-65 token level, ST-03).
  - Negative matrix of ST-01 at decoder level, each invalid: `alg: none` with and without signature, HS384 and HS512 with the real secret, RS256 header with an HMAC signature, missing or lower-case `alg`, empty third segment, extra or missing segments, altered payload, altered signature, another key, wrong or missing `iss` or `aud`, missing `exp`, `exp` equal to now, `sub` not a UUID, a 16 KiB token. `kid`, `jku`, `x5u` and `crit` headers cause no outbound request (network-denying double) (AC-39, ST-01).
  - `iss` and `aud` have no default outside `local` and `test`; dev and prod use different values and secrets (UD22).
  - `StartupGuard` (ST-05): secret missing, not base64, under 32 bytes, identical bytes, repeating pattern or the `.env.example` placeholder stops startup outside `test`. The properties `toString` and the startup logs never contain the secret (canary).
  - The `test` profile key exists only under `src/test` and is absent from the built jar (ST-06, inspect the jar).
  - `TokenService` is the only class that builds or checks a token; constant-time comparison is the library's (ST-02, note in the PR). Rotation note (replace secret, restart, all sessions end) is written for the runbook (RS6).
- Tasks:
  - [ ] Verify the Spring Security JOSE artifacts for Boot 4 and the default timestamp validator behaviour; record them.
  - [ ] `TokenService` and `JwtProperties` with claims.
  - [ ] `TokenValidators` (expiry without skew, iss, aud, sub).
  - [ ] Decoder-level negative matrix (ST-01).
  - [ ] Secret `StartupGuard` and canary test for the secret.
  - [ ] Jar inspection test for ST-06.
- Depends on: BE1, BE5.

### BE18: Current-user endpoint and bearer authentication
- Epic: E2. Track: BE. Size: M. Risk: H, this is the gate to the protected page; a wrong 401 shape or a token accepted from a URL would be a bypass.
- Covers: R10, R11, R14, R23; API-9 to API-12; AC-39, AC-41, AC-45 (me), AC-65, AC-66, AC-85; ST-01, ST-07, ST-72; design 5.5, DD3. Parallel: with BE16, BE19, BE20.
- Description: `GET /api/auth/me`, the resource-server wiring, and the custom entry point.
- Acceptance criteria:
  - 200 with body exactly `{ "email": "<normalised email>" }` for a valid token (AC-45, API-10); no hash, no token, no other property.
  - 401 `UNAUTHENTICATED` with `WWW-Authenticate: Bearer` exactly (no error description) and no user data for: no header, `Basic`, empty bearer, two `Authorization` headers, token only in a query parameter, expired, tampered, `alg none`, other-key token, and a token whose user no longer exists or whose `sub` is unparsable (AC-39, AC-41, API-11, ST-01 at HTTP level). The body never says which reason applied.
  - At T+1799 s 200, at T+1800 s and T+1801 s 401, using a mutable test `Clock` (AC-65). Repeated calls do not change the expiry; there is no refresh endpoint, remember-me or idle extension (AC-66).
  - Headers on 200 and 401: `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, no `Set-Cookie`, no `Access-Control-*`, no `Server`, no `X-Powered-By` (ST-07, AC-85). 403 `HTTPS_REQUIRED` and 405 are re-asserted (BE5, BE3).
  - `CurrentUserProvider` returns empty when unauthenticated and never throws; `identity.api` exposes only `AuthenticatedUser` and `CurrentUserProvider`.
  - `/me` does no hashing and no rate limiting. With the bulkhead saturated and 200 login requests in flight it returns 200 within 1 second on the real Hikari pool (ST-72, AC-97).
  - The `me_unauthenticated` signal hook is called on 401 (asserted).
  - The test-only stub of BE4 is replaced by the real endpoint and the BE4 matrix still passes.
- Tasks:
  - [ ] `JwtAuthenticationConverter` with no authorities and header-only bearer resolution.
  - [ ] `BearerEntryPoint` with the exact header and generic body.
  - [ ] `AuthController` GET `/me` and `CurrentUserService`.
  - [ ] HTTP-level matrix (ST-01, AC-39, AC-41) and boundary test (AC-65, AC-66).
  - [ ] Header assertions (ST-07) and the saturation test (ST-72).
- Depends on: BE17, BE4, BE2.

### BE19: Register endpoint
- Epic: E2. Track: BE. Size: M. Risk: H, check order (API-C8), the duplicate race (API-4) and the exact register limit all meet here. Split point: validation and 201 path versus 409 and race.
- Covers: R2, R4, R4a, R5, R6, R14, R15, R16, R17 (register), R20, R22; API-1 to API-5, VAL-*, RL-4; AC-1 to AC-7, AC-9 to AC-13, AC-17 to AC-20, AC-21 and AC-22 (register half), AC-23, AC-25, AC-45, AC-46, AC-50, AC-54, AC-56 (register), AC-103 (HTTP), AC-114b (register half); ST-16, ST-17, ST-18, ST-20 (review). Parallel: with BE18, BE20.
- Description: `POST /api/auth/register` through the full pipeline in the order of API-C8.
- Acceptance criteria:
  - Order: transport (BE5), path and method, body size, content type, JSON parse and character check, register limit (429), field validation (400), normalise, duplicate check (409, before hashing), permit then hash then insert in a short transaction, 201.
  - 201 body exactly `{ "email": "<normalised>" }`; no token, no `Set-Cookie`, no credential (AC-23, AC-45). `Test@Example.com` then `test@example.com` gives 201 then 409 and one account; spaces trimmed; `a+b@example.com` is separate from `a@example.com`; `jose@exämple.com`, `josé@example.com`, `a@例え.jp` give `INVALID_FORMAT` and `a@xn--r8jz45g.jp` gives 201 (AC-17 to AC-20).
  - Every case of AC-1 to AC-7, AC-9 to AC-13 and AC-103 returns the specified 400 with the right `fields`, all failing fields once each, and no account (AC-12). AC-8 is covered through BE10's list.
  - 409 `EMAIL_ALREADY_REGISTERED` with the `ALREADY_REGISTERED` field entry; account unchanged; an invalid duplicate returns 400 (API-5, AC-25). A constraint violation on `identity_user_email_uq` caught outside the transaction maps to the same 409; any other integrity violation is 500.
  - Two threads registering one email, 50 repetitions: exactly one 201 and one 409, no 500, no duplicate row (ST-18).
  - AC-46 matrix (missing, null, number, boolean, array, object, empty, 10,000 characters per property) gives only 4xx with the standard body. AC-50: the same input sent directly gives the same status, code and fields as the vectors in F4.
  - Limit: the first 10 requests from one address key within an hour are processed, the 11th is 429 with `Retry-After` 1 to 3,600; 400 `VALIDATION_FAILED`, 409 and 503 count; 400 `MALFORMED_REQUEST`, 413, 415, 403, 404, 405 do not (AC-54, RL-4). With 30 concurrent requests, exactly 10 are processed (AC-114b register half). After the window passes processing resumes with no manual step (AC-56).
  - Auth events: `registered` and `duplicate_email` written with the right `user_id` rule; none for 400, 503, 403 (AC-63). The `duplicate_registrations` signal hook is called. Canary scenarios added to the BE15 harness: no password, hash or full email in any log (AC-61).
  - SQL-injection canaries in a valid-format register email leave the table intact and return no error text (ST-17). Forced database fault returns the generic 500 (AC-59, ST-16). The 403 case is re-asserted (AC-62).
  - Review notes for ST-20: the password is never a log argument, exception message or `toString`; hashing happens after the length check.
- Tasks:
  - [ ] `AuthController` register route and `RegistrationService` in API-C8 order.
  - [ ] Register-limit gate call and ordering tests (429 before validation, malformed not counted).
  - [ ] Duplicate path: pre-check, constraint mapping, race test (ST-18).
  - [ ] AC-1 to AC-13, AC-17 to AC-20, AC-103 HTTP tests reading the F4 vectors.
  - [ ] AC-46 matrix, AC-50 direct-call test, AC-23 and AC-45 shape tests.
  - [ ] Event logging, signal hook, canary scenarios, SQL canaries (ST-17), concurrency test AC-114b.
- Depends on: BE2, BE5, BE8, BE9, BE10, BE12, BE14, BE15. Soft: BE16 (signal assertion).

### BE20: Login endpoint
- Epic: E2. Track: BE. Size: M. Risk: H, identical 401s, dummy verification, counting rules and token issue in one flow. Split point: happy and 401 path versus 503 and ceiling interplay.
- Covers: R4a, R8, R9, R14, R15, R17 (login), R19, R20, R22; API-6, API-7, API-7a, API-8, API-8a, RL-1, RL-3, RL-6, RL-10, RL-13; AC-21, AC-22, AC-32, AC-33, AC-34, AC-35, AC-45, AC-46, AC-86, AC-87, AC-88, AC-93, AC-97 (login), AC-111; ST-16, ST-17, ST-19, ST-20 (review), ST-54; hardening H-3. Parallel: with BE18, BE19.
- Description: `POST /api/auth/login` implementing the ten steps of design 5.3.
- Acceptance criteria:
  - Flow: parse and character check, gate read (429), API-7a validation (400), `login_verify_ip` upsert (429 above 60), normalise, look up without holding a transaction, permit (503 if none), re-check of the three failure scopes (429 without verifying), verify (real hash, or the dummy hash for an unknown email), then 401 or 200.
  - 200 body exactly `accessToken`, `tokenType: "Bearer"`, `expiresIn: 1800` and nothing else; decoded token claims as BE17 (AC-32, AC-45). `X@Example.com ` with the right password logs in (AC-32).
  - Wrong password and unknown email return identical status, body, headers (except `Date`) and message `Email or password is incorrect.`, with no `fields`, from one shared response builder (AC-33, AC-34, R9). `email: "bad"` returns 401 and an 11-character password or a common-list entry returns 401, not 400 (AC-35, AC-88). Missing or over-length fields return 400 with `fields` and no session (AC-35).
  - Hash verification runs once for an unknown email as for a wrong password, shown with an instrumented verifier; no timing threshold is asserted (AC-93).
  - Password: spaces significant (`  twelve chars  ` versus `twelve chars`), NFKC equivalence (`ｐａｓｓｗｏｒｄ１２３４５` equals `password12345`), U+3000 treated per NFKC, 12 and 128 characters log in with the exact value (AC-21, AC-22, AC-86, AC-87).
  - Counting: only 401 results update the failure scopes; 400, 429 and 503 do not; every request reaching verification updates `login_verify_ip`, including 200 and 503; success resets `login_email_ip` and `login_email` only (RL-1, RL-10, RL-13). Failure and account counters are recorded before the permit is released (H-3, ST-76 in BE21).
  - 503 under saturation for known and unknown email alike, same body; no 401, no auth event, no failure counted (AC-97 login half).
  - Events: `login_succeeded`, `login_failed` (with internal reason `wrong_credentials` or `unknown_email`), `throttled`; `user_id` rules per AC-111; no event for 400 or 503. Canary scenarios added; no token, password or hash in any log (AC-61).
  - AC-46 matrix passes for login; SQL-injection canaries in the login email give a normal 401 with the table intact (ST-17); hostile emails keep one valid JSON log line (ST-19). 403 and 413 and 415 cases re-asserted.
- Tasks:
  - [ ] `LoginService` steps 1 to 10 with one 401 response builder.
  - [ ] Gate and ceiling wiring; permit and re-check wiring.
  - [ ] Dummy-path verification test with a recording hasher (AC-93).
  - [ ] Identity of 401 tests (AC-33, AC-34), validation tests (AC-35, AC-88).
  - [ ] Password-handling tests (AC-21, AC-22, AC-86, AC-87).
  - [ ] Event and signal assertions, canary scenarios, injection canaries.
- Depends on: BE2, BE5, BE8, BE9, BE11, BE12, BE14, BE15, BE17. Soft: BE16.

### BE21: Login throttling acceptance suite and burst bound
- Epic: E3. Track: BE. Size: M. Risk: H, concurrency tests with a held hasher are fragile; defects found here are fixed in the owning code. Split point: sequential suite versus concurrent suite.
- Covers: R17; RL-1 to RL-14; AC-51 to AC-58, AC-89 to AC-92, AC-99, AC-100, AC-104 to AC-107, AC-114; ST-50, ST-52, ST-70, ST-76; SD-Q47. Parallel: with WEB8, WEB9, QA1.
- Description: The HTTP-level proof of every rate-limit acceptance criterion, plus the concurrent-burst bound.
- Acceptance criteria:
  - Sequential and exact: 5 wrong passwords return 401 and the 6th returns 429 (AC-51); `Retry-After` is an integer 1 to 900 and equals `retryAfterSeconds` (AC-52); 20 failures from 20 unknown emails then 21st returns 429 including for correct credentials (AC-53); correct credentials while throttled give 429 and no token (AC-55); lifted after the window with no manual step, one second before still 429 (AC-56); other keys unaffected (AC-57).
  - Configuration: with the five limits changed and the application restarted the new limits are enforced; without restart they are not (AC-58).
  - Counting: 4 failures then a success then 5 failures then 429 (AC-89); 15 failures then 10 successes then 5 failures then 429 (AC-90); 30 requests with a missing password return 400 and never 429 (AC-91).
  - Address: empty trusted list ignores a changing `X-Forwarded-For`; trusted socket uses `203.0.113.7` (AC-92); IPv6 /64 grouping and IPv4 non-grouping and IPv4-mapped handling (AC-99, AC-100).
  - Account limit: 100 failures from 20 addresses then correct login from a 21st returns 429 with `Retry-After` 1 to 86,400; same for an unknown email; 99 failures then next request processed; throttled account does not block a different email; success at 99 resets (AC-104, AC-106); throttle event reason `limit_login_email` and the `rate_limited` signal records it (AC-107).
  - Ceiling: 15 failures plus 45 successes then the 61st returns 429; 30 missing-password requests do not count; 60 requests that each returned 503 then the 61st returns 429 not 503; a different address is processed (AC-105).
  - Concurrency (AC-114, hashing capacity 4, 8 waiting, hasher held and released by the test): 12 concurrent wrong-password requests on a limit-5 key give at most 9 responses of 401, the rest 429 or 503, then sequential 429; the same plus-4 bound for the address counter (20) and the account counter (100, at most 103 recorded after 99); the verification ceiling never exceeds 60; 30 concurrent registrations give exactly 10 processed (ST-52, ST-76: failure recorded before the next permit holder re-checks).
  - If the benchmark (RS1) later changes the ceiling default of 60, this suite is re-run with the new value.
- Tasks:
  - [ ] Sequential suite for AC-51 to AC-58 with a mutable clock.
  - [ ] Counting and address suites (AC-89 to AC-92, AC-99, AC-100).
  - [ ] Account-limit suite (AC-104, AC-106, AC-107).
  - [ ] Ceiling suite (AC-105).
  - [ ] Concurrent-burst suite with a holdable hasher (AC-114, ST-52, ST-76).
  - [ ] Fix any defect in the owning story's code and note it.
- Depends on: BE19, BE20, BE16, BE6.

### BE22: OpenAPI export, local only
- Epic: E2. Track: BE. Size: S. Risk: L, tooling compatibility with Boot 4 is unverified (DD8 has a fallback).
- Covers: NFR-3, DD8; AC-109 (doc endpoints off by default); ST-45 (build-time only). Parallel: with BE21, QA1.
- Description: Describe the three endpoints for type generation without exposing documentation in dev or prod.
- Acceptance criteria:
  - Springdoc (version verified) is on for `local` only; `/v3/api-docs` returns 404 on the public port in the base, dev and prod configuration (AC-109).
  - The three endpoints carry explicit schema annotations including every error code and status of the spec. `./gradlew` task exports the OpenAPI JSON to a build directory.
  - The production artifact does not contain springdoc or swagger classes (jar inspection, ST-45).
  - If the tool cannot support Boot 4, record that and keep the hand-written types of WEB3; WEB10 is then dropped (decision Q8).
- Tasks:
  - [ ] Verify springdoc version for Boot 4; record it.
  - [ ] Schema annotations for register, login, me and the error body.
  - [ ] Export task and a jar-inspection test.
- Depends on: BE18, BE19, BE20.

### WEB1: Frontend scaffold, lint rules, app shell
- Epic: E1. Track: FE. Size: M. Risk: M, major versions (React 19, React Router 7, TanStack Query 5, React Hook Form 7, Zod 4, Vite, Vitest, Playwright) are recalled, not verified.
- Covers: R26 (toolchain), NFR-9; ST-30 (lint), ST-41, ST-36 (subset); design 6.1, 7.2, 9.5. Parallel: with F2 to F4, BE1.
- Description: A buildable `/frontend` with strict TypeScript, the lint rules that protect the token, and a shell of three routes.
- Acceptance criteria:
  - `npm ci`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`, `npm run test:e2e` exist and run; quote the output. `.nvmrc` and `engines` pin Node; lockfile committed; `.npmrc` has `ignore-scripts=true`; no `latest` ranges (ST-41).
  - ESLint: `react/no-danger` is an error; a rule forbids `localStorage`, `document.cookie`, `eval`, `new Function` and `innerHTML` in `src/`; a seeded violation fails the lint (shown, then removed) (ST-30). A security plugin is active (F5).
  - `vite.config.ts` proxies `/api` to `http://localhost:8080`, enables no CORS (NFR-9). `build.sourcemap=false`; the production build has no `*.map` and no inline script in `index.html` (ST-36 subset).
  - App shell: router with `/register`, `/login`, `/account` and `*` redirecting to `/login`, using placeholder pages, so WEB5 to WEB7 do not collide on the router.
  - Vitest, React Testing Library, MSW and Playwright are installed and each has one passing smoke test.
- Tasks:
  - [ ] Verify and record versions of Node, Vite, React, Router, Query, Hook Form, Zod, Vitest, Playwright, MSW.
  - [ ] Scaffold, TypeScript strict, `.nvmrc`, `.npmrc`, lockfile.
  - [ ] ESLint config with the forbidden-API rule; seeded-violation check.
  - [ ] Vite proxy and build settings; build check for no maps.
  - [ ] App shell with placeholder routes and smoke tests.
  - [ ] Update `CLAUDE.md` frontend commands.
- Depends on: F1.

### WEB2: Messages, shared form components, accessibility helpers
- Epic: E4. Track: FE. Size: M. Risk: M, a11y and "never render server text" are cross-cutting.
- Covers: R3, R25; FE-2, FE-3, FE-5, FE-18, SD-Q17; AC-15 (wording), AC-68 (harness); ST-31 (component half), ST-33; design 6.1, 6.5. Parallel: with WEB3, WEB4.
- Description: One `messages.ts` with all user-visible wording and the small shared components every screen uses.
- Acceptance criteria:
  - `messages.ts` holds every string in the spec verbatim (FE-5 list, FE-3, FE-6, FE-9, FE-12, FE-14, FE-17, FE-21, section 6.3 messages, loading and busy text). A test fails if a component contains a literal user-visible string outside `messages.ts`.
  - Components: `TextField`, `PasswordField`, `FormMessage`, `LiveRegion`, `BusyButton`, `Spinner`, `focusFirstInvalid`, `RouteFocus`. Every input has a visible label, errors via `aria-describedby` and `aria-invalid`, form-level messages use `role="alert"` or `role="status"`, a colour is never the only error indicator.
  - `PasswordField` allows paste and takes the `autocomplete` value as a prop (FE-2, ST-33). The busy button blocks a second submit with a ref guard before re-render and announces the busy state.
  - No `dangerouslySetInnerHTML`, no inline `style` attribute (CSP `style-src 'self'`).
  - A helper selects text by error code and field code; it never accepts a server `message` string. A test passes `<img src=x onerror=...>` as a message and shows only local wording (ST-31 half).
  - Axe test helper runs with the WCAG 2.2 AA rule set (tag support verified) and each component has a passing scan (AC-68 harness).
- Tasks:
  - [ ] Verify the axe package and WCAG 2.2 tag support; record it.
  - [ ] `messages.ts` from the spec text and the literal-string test.
  - [ ] Field, password, message, live region, busy button components.
  - [ ] `focusFirstInvalid` and `RouteFocus`.
  - [ ] Component axe scans and the HTML-message test.
- Depends on: WEB1.

### WEB3: HTTP client, token store, auth context, contract mock
- Epic: E4. Track: FE. Size: M. Risk: H, token handling is the main XSS exposure (DD1); every rule of DD1 conditions 2 and 3 lives here.
- Covers: R12, R24, R11; FE-8 (store), FE-12, FE-13, FE-14 (store half), FE-20, DD1; AC-67 (unit), AC-81 (client half); ST-30, ST-32; design 6.3, 6.4. Parallel: with WEB2, WEB4. This story also delivers the contract mock that lets the frontend run without the backend.
- Description: The only place that touches the token, plus an MSW mock of the three endpoints taken from spec section 3.
- Acceptance criteria:
  - `httpClient` uses relative URLs under `/api` only and adds `Authorization: Bearer` only when a token exists and the target starts with `/api/`; a spy on `fetch` proves it (ST-32). Timeout 10 s with `AbortSignal.timeout` (SD-Q21).
  - Errors parse into a typed `ApiError` (`code`, `fields`, `retryAfterSeconds`); the server `message` is not exposed to callers. Timeout, network failure, 5xx other than 503 and unexpected statuses (including 403, 404, 413) map to one generic error (AC-81 client half). 503 and 429 carry `retryAfterSeconds`; 400 `MALFORMED_REQUEST` is its own kind.
  - A 401 on a request that carried a token calls the registered `onUnauthorized` handler; a 401 `INVALID_CREDENTIALS` from login does not.
  - `tokenStore` offers `get`, `set({accessToken, expiresAt})`, `clear`, mirrors to `sessionStorage` under one key, discards a malformed value or a past `expiresAt` at start. Only `tokenStore` touches the token key (lint rule added) (ST-30). After sign out neither `sessionStorage` nor `localStorage` holds a token or an email; the token never appears in a URL, console call or the query cache (ST-32).
  - `AuthContext` exposes `status`, `signIn`, `signOut(reason)`; `signOut` clears store and query cache, sets the flash and navigates with `replace` (the navigation test lands in WEB7). `FlashProvider` holds one message kind in memory only, cleared on unmount or next submit, not in history state or storage.
  - A `pageshow` listener with `persisted` true re-reads the store and re-evaluates (the guard is WEB7).
  - Types are hand-written from spec section 3. The MSW handlers reproduce every status and body of register, login and `/me` (201, 400 with fields, 400 malformed, 401, 409, 429 with `Retry-After`, 503 with `Retry-After: 2`, 413, network error) and can be switched on for `npm run dev` and for component tests; the mock is absent from the production bundle (checked in WEB9).
  - A reload within the lifetime restores the token and after expiry discards it (AC-67 unit).
- Tasks:
  - [ ] `tokenStore` with `sessionStorage` mirror and the lint rule that confines the key.
  - [ ] `httpClient` with timeout, bearer rule and error parsing.
  - [ ] Status mapping and the `onUnauthorized` handler.
  - [ ] `AuthContext`, `FlashProvider`, `pageshow` listener.
  - [ ] Types and MSW handlers for the three endpoints and their errors.
  - [ ] ST-32 tests (fetch spy, storage after sign out, no token in query cache).
- Depends on: WEB1.

### WEB4: Client validation schemas and Retry-After formatter
- Epic: E4. Track: FE. Size: M. Risk: M, must mirror backend rules exactly; the shared vectors mitigate it.
- Covers: R2, R3, R17 (message), R15; FE-4, FE-17, FE-21; AC-4 to AC-13 (client side), AC-58a, AC-101 (client half); design 6.5, 9.4. Parallel: with WEB2, WEB3.
- Description: Pure functions and schemas, no UI.
- Acceptance criteria:
  - `isValidEmail` implements VAL-E8 by hand (not a permissive library regex). Register schema mirrors VAL-E1..E8, VAL-P1..P4, VAL-P6 (NFKC then code-point length), VAL-P7, VAL-C1..C3. The common-password and email-derived checks are not run on the client (server only, VAL-G6).
  - Login schema checks presence and maximum length only (API-7a).
  - A control character U+0000 to U+001F or U+007F in email, password or confirm password gives "Remove characters that are not allowed." for that field (AC-101 client half).
  - All F4 vectors that apply to the client pass; the cases that expect `COMMON_PASSWORD` and `CONTAINS_EMAIL` are skipped with the reason stated.
  - `formatRetryAfter` gives exactly the AC-58a messages for 45, 59, 60, 540, 541, 3,599, 3,600, 3,601, 80,000 and 86,400 seconds, and the FE-21 wording for 503 with the same rounding.
- Tasks:
  - [ ] `isValidEmail` and the email schema.
  - [ ] Password, confirm-password and control-character checks.
  - [ ] Login schema.
  - [ ] `formatRetryAfter` with the AC-58a table test.
  - [ ] Vector-driven tests from `/contract/validation-vectors.json`.
- Depends on: WEB1, F4.

### WEB5: Register screen
- Epic: E4. Track: FE. Size: M. Risk: L, standard form against a defined contract. Parallel: with WEB6; runs against the WEB3 mock.
- Covers: R1, R2, R3, R5, R6, R25; FE-1 to FE-6, FE-18; AC-14, AC-15, AC-16, AC-26, AC-30, AC-80 (register), AC-81 (register), AC-96 (register), AC-101, AC-112, AC-24 (navigation half); ST-31, ST-33.
- Description: `/register` with Email, Password, Confirm password and "Create account".
- Acceptance criteria:
  - Screen shows the three labelled fields, the submit button and a link to `/login` (AC-30). Password fields hide input; `autocomplete` is `email` and `new-password`; paste is allowed (FE-2, ST-33).
  - Each case of AC-1 to AC-11 shows the spec wording next to the offending field, with no HTTP status, code, JSON or stack trace (AC-14, AC-15); a failing client check sends no request; the typed email is kept (AC-16); focus goes to the first invalid field.
  - Server `fields` errors are shown against the same fields. `COMMON_PASSWORD` and `CONTAINS_EMAIL` show "That password is too common. Choose a different one." and "Password must not contain your email address." (AC-112). Server text is never rendered: a mock returning `<img onerror>` shows only local wording (ST-31).
  - 409 shows "This email is already registered. Sign in instead." at the email field with a link to `/login`, email kept (AC-26).
  - 201 sets the `registered` flash and navigates to `/login`; no token is stored (AC-24 navigation half; the visible and announced message is asserted in WEB6 and QA1).
  - Busy state disables the button and blocks a second request (AC-80). Timeout, network failure, 500, 403, 404, 413 show "Something went wrong. Please try again.", email kept, button enabled (AC-81). 503 shows "The service is busy. Try again in 2 seconds." and no credential message (AC-96). Server 400 `MALFORMED_REQUEST` shows "Remove characters that are not allowed and try again." above the form, email kept (AC-101).
  - 429 on register reuses the login wording of FE-17 and `formatRetryAfter` (decision Q6; the spec author is asked to add this to the spec, see section 8).
- Tasks:
  - [ ] Form with React Hook Form, Zod resolver, `noValidate`.
  - [ ] Field error, server error and 409 mapping.
  - [ ] Busy state, generic error, 503 and malformed handling.
  - [ ] Flash and navigation on 201.
  - [ ] Tests for each AC above with MSW; axe scan of each state.
- Depends on: WEB2, WEB3, WEB4.

### WEB6: Login screen
- Epic: E4. Track: FE. Size: M. Risk: M, must never reveal which of email and password was wrong and must show the right wait text. Parallel: with WEB5; runs against the WEB3 mock.
- Covers: R3, R7, R8, R9, R17 (message), R25; FE-3, FE-7 to FE-9, FE-12, FE-14, FE-17, FE-21; AC-24 (message half), AC-31, AC-32 (screen), AC-35 (screen), AC-58a (screen), AC-80, AC-81 (login), AC-96, AC-101; ST-31, ST-33.
- Description: `/login` with Email, Password, "Sign in", a link to `/register`, and the one-time flash messages.
- Acceptance criteria:
  - Shows labelled Email and Password, "Sign in" and a link to `/register` (AC-31); `autocomplete` is `email` and `current-password`.
  - 200 stores the token through `signIn` and navigates to `/account` (AC-32 screen half).
  - 401 shows one form-level message "Email or password is incorrect." for wrong password and unknown email alike, keeps the email, clears the password, does not navigate (AC-35). 400 shows field errors. Control character gives the field message without a request (AC-101).
  - 429 shows "Too many attempts. Try again in ..." with the AC-58a wording for each `Retry-After` value, the same text for every limit, never a credential message, email kept (AC-58a).
  - 503 shows "The service is busy. Try again in N seconds.", values kept, button enabled, no credential message (AC-96).
  - Flash banners on `/login`: "Account created. Please sign in.", "You have been signed out.", "Your session has ended. Please sign in again." Each is announced, shown once, not after a reload (AC-24 message half, FE-3, FE-12, FE-14).
  - Double click sends one request, button busy (AC-80). Generic error state as in AC-81.
  - Server `message` text is never rendered (ST-31).
- Tasks:
  - [ ] Login form and schema wiring.
  - [ ] 401, 400, 429, 503 and generic error handling.
  - [ ] Flash banner rendering and announcement.
  - [ ] Busy state and ref guard test (AC-80).
  - [ ] Tests for each AC above with MSW; axe scan of each state.
- Depends on: WEB2, WEB3, WEB4.

### WEB7: Protected page, route guards, sign out
- Epic: E4. Track: FE. Size: M. Risk: H, a guard error would flash protected content or leave it reachable after sign out (bfcache, Back button, redirect loops).
- Covers: R10, R11, R12, R13, R24; FE-10 to FE-16, FE-20; AC-36, AC-37, AC-38, AC-40, AC-42, AC-43, AC-44, AC-67, AC-82, AC-83; ST-31 (email as text), ST-34; design 6.2, 6.6. Parallel: with backend stories; runs against the mock.
- Description: `/account`, `RequireAuth`, `RedirectIfSignedIn`, sign out.
- Acceptance criteria:
  - No token: `/account` goes to `/login` with `replace` and no protected content renders at any time (AC-37). Token present: loading indicator announced and no email or other protected content until the `me` response arrives (AC-83).
  - 200 shows the email as text and a "Sign out" button and nothing else personal; an email with characters allowed by VAL-E8 such as quotes and ampersands is rendered as text (AC-36, ST-31).
  - 401 from `me` or any call from the page discards the token, clears the cache, goes to `/login` with the "session ended" flash (AC-82, AC-38, AC-40 for expired and tampered tokens held by the browser). A token the client believes expired is discarded without a request.
  - Network error, timeout or 5xx on `me` shows "We could not load your account. Try again." with a retry control and the Sign out button only.
  - Sign out clears the token (memory and `sessionStorage`), user data and query cache, navigates with `replace` to `/login` and shows "You have been signed out." once (AC-42). Back and Forward land on a route re-evaluated by the guard and show no protected content; a `pageshow` event with `persisted` true re-evaluates (AC-43, ST-34). `/account` opened directly after sign out ends at `/login`.
  - `RedirectIfSignedIn` on `/register` and `/login`: a token the server accepts goes to `/account`; an expired or invalid one shows the screen with no "session ended" message; a guard test proves no redirect loop (AC-44).
  - A reload within the lifetime stays on `/account` with the email; after expiry a reload goes to `/login` (AC-67 frontend half). No `returnTo` parameter exists.
  - A comment and a test name record the scope condition of FE-10: nothing beyond "show my email" is added on this token without revisiting DD1 and D5.
- Tasks:
  - [ ] `RequireAuth` with the five states.
  - [ ] `RedirectIfSignedIn` and the loop test.
  - [ ] `AccountPage` and the sign-out flow with `replace`.
  - [ ] Back, Forward and `pageshow` tests.
  - [ ] Expired, tampered and 401 paths with MSW (AC-38, AC-40, AC-82).
  - [ ] Replace the placeholder routes of WEB1.
- Depends on: WEB5, WEB6.

### WEB8: Accessibility automated sweep
- Epic: E4. Track: FE. Size: S. Risk: M, late findings can force markup changes.
- Covers: R25; FE-18; AC-68. Parallel: with BE21, WEB9.
- Description: Run the WCAG 2.2 AA scan on every screen in every state of spec section 6.3 and fix what it finds.
- Acceptance criteria:
  - Zero AA violations for: register and login in idle, loading, field error, form error, success flash, network error, 503 and 429; `/account` in loading, loaded and error states.
  - Contrast at least 4.5:1 for text; focus is visible; focus moves to the first invalid field or an error summary after a failed submit; busy and success messages are announced (checked in tests, finished by QA2).
  - A checklist file for the manual pass (QA2) is written in `docs/test-reports/user-auth.md`.
- Tasks:
  - [ ] Scan matrix over screens and states.
  - [ ] Fix findings.
  - [ ] Write the manual-pass checklist.
- Depends on: WEB7.

### WEB9: Production build, CSP and header verification
- Epic: E5. Track: FE. Size: M. Risk: M, CSP must hold against the real build, not the dev server (hot reload injects inline scripts).
- Covers: R28; NFR-10, SD-Q40; AC-102; ST-36, ST-37, ST-38; design 5.6, 6.7. Parallel: with WEB8, BE21.
- Description: Playwright against the built bundle behind the F6 nginx proxy.
- Acceptance criteria:
  - Every frontend document and asset carries the exact NFR-10 header set as HTTP headers, not `<meta>` tags; `index.html` has `Cache-Control: no-cache` (AC-102, ST-38).
  - The served directory has no `*.map`, `index.html` has no inline script, no asset URL names a third-party origin, and the bundle contains no secret canary and no MSW mock code (ST-36).
  - Playwright runs register, login, `/account`, sign out against the mock or the real backend and collects zero `securitypolicyviolation` events and zero console errors (AC-102, ST-37). A script element injected through the DOM is blocked by the CSP.
  - No inline `style` attribute is produced by the app (CSP `style-src 'self'`).
- Tasks:
  - [ ] Build checks script (maps, inline script, origins, canary, mock).
  - [ ] Playwright header assertions on document and assets.
  - [ ] CSP violation and injected-script tests.
  - [ ] Record results and the proxy used (F6) in `docs/build/user-auth.md`.
- Depends on: WEB7, F6.

### WEB10: Generated API types (optional)
- Epic: E4. Track: FE. Size: S. Risk: L, tooling compatibility; a documented fallback exists (DD8). Kept optional and dropped if the tooling lacks Boot 4 support (decision Q8).
- Covers: DD8; design 6.1 `api/generated`. Parallel: with QA1.
- Description: Replace the hand-written types of WEB3 with types generated from the BE22 OpenAPI export.
- Acceptance criteria:
  - `npm run gen:api` produces `src/api/generated` from the exported JSON; the folder is never hand-edited.
  - `typecheck` passes against the generated types and the MSW handlers still type-check, so contract drift fails the build.
  - If `openapi-typescript` (version verified) or springdoc (BE22) cannot handle Boot 4 or the spec, record the reason and keep the hand-written types; the story closes as "dropped by decision".
- Tasks:
  - [ ] Verify the generator version; record it.
  - [ ] Generate and wire types; fix type errors.
  - [ ] Update `CLAUDE.md` `gen:api` command.
- Depends on: BE22, WEB3.

### QA1: End-to-end and cross-browser run
- Epic: E4. Track: QA. Size: M. Risk: M, needs the whole stack and four browsers; "latest two versions" must be evidenced by date.
- Covers: R11, R12, R24, R26; AC-24, AC-32, AC-37, AC-38, AC-39, AC-40, AC-43, AC-44, AC-67, AC-70, AC-82. Parallel: with BE21, WEB8.
- Description: Playwright against the real backend, PostgreSQL and the built frontend.
- Acceptance criteria:
  - Flows pass: register then redirect to `/login` with the announced message and `/api/auth/me` returning 401 (AC-24); login to `/account` (AC-32); sign out then Back then direct open ends at `/login` (AC-43); reload within 30 minutes keeps the session (AC-67); signed-in user opening `/login` or `/register` ends at `/account` (AC-44).
  - Forged, tampered and expired tokens injected into `sessionStorage` by an init script end at `/login` with no protected content and the token discarded (AC-37, AC-38, AC-39 via API, AC-40, AC-82). Expired and tampered tokens are minted by a test helper that reads the local secret from the git-ignored `.env`; no test key is added to the main code.
  - Runs on Chromium, Firefox, WebKit and Edge (`msedge` channel). The latest version of each runs now; the previous version is run on a schedule or by hand, and the exact browser versions and the test date are recorded in `docs/test-reports/user-auth.md` (AC-70).
- Tasks:
  - [ ] Stack start-up script (db, backend `local`, frontend build or dev).
  - [ ] Happy-path and guard specs.
  - [ ] Token injection helper and the forged, tampered, expired specs.
  - [ ] Browser projects and the version and date record.
  - [ ] Run and quote the real output.
- Depends on: BE18, BE19, BE20, WEB7, F3.

### QA2: Manual keyboard and screen-reader pass
- Epic: E4. Track: QA. Size: S. Risk: M, needs a human and a screen reader.
- Covers: R25; FE-18; AC-69. Parallel: with QA3.
- Description: The part of R25 that automation cannot prove.
- Acceptance criteria:
  - Keyboard-only run of register, login and protected page: every control reachable and operable in a logical order, focus visible.
  - Screen-reader run (reader and browser named): labels read, each field error and form message announced when it appears, focus on the first invalid field or error summary after a failed submit, busy and success messages announced.
  - Results and defects are recorded in `docs/test-reports/user-auth.md`; any AA failure is a defect against WEB2 to WEB7.
- Tasks:
  - [ ] Run the WEB8 checklist with keyboard only.
  - [ ] Run it with a screen reader.
  - [ ] Record results and raise defects.
- Depends on: WEB8, QA1.

### QA3: AC coverage check and test report
- Epic: E5. Track: QA. Size: S. Risk: L, bookkeeping with a script.
- Covers: all ACs and STs; spec-driven-development "checks before handoff". Parallel: last.
- Description: Prove every acceptance criterion has a test or a named review item, and write the test report.
- Acceptance criteria:
  - `scripts/ac-coverage.sh` lists each AC id of spec section 9 and each ST id of section 6.3 of this file and shows a test whose name contains it, or marks it as a review item (AC-60, AC-64, AC-69 run in QA2, AC-72, AC-110, ST-02, ST-20, ST-25, ST-44, ST-63, ST-64). Any uncovered id fails the script.
  - All suites are run (backend build, frontend lint, typecheck, unit, Playwright) and the real output is quoted.
  - `docs/test-reports/user-auth.md` holds results per AC, the browser versions and date (from QA1), the manual pass (QA2), open defects, and the list of release steps still open (section 7), including G5 (open until the GitHub Actions workflow exists) and G6.
- Tasks:
  - [ ] Write the coverage script and run it.
  - [ ] Close gaps by adding tests in the owning story.
  - [ ] Run all suites and quote the results.
  - [ ] Write the test report.
- Depends on: BE21, WEB9, QA1, QA2.

---

## 6. Traceability

Epic IDs: E1 Foundation, E2 Identity backend, E3 Abuse protection, E4 Frontend, E5 Release gates and verification (section 2).

### 6.1 Requirements to epics to stories

Every R-number of `docs/requirements/user-auth.md` (R1 to R28 including R4a) appears below. Each cell reads `epic: stories`.

| Req | Epic: stories |
|---|---|
| R1 | E4: WEB5 |
| R2 | E2: BE9, BE10, BE19; E4: WEB4, WEB5 |
| R3 | E4: WEB2, WEB5, WEB6 |
| R4 | E2: BE9, BE19 |
| R4a | E2: BE9, BE11, BE19, BE20 |
| R5 | E2: BE19; E4: WEB5, WEB6 |
| R6 | E2: BE19; E4: WEB5 |
| R7 | E4: WEB6 |
| R8 | E2: BE20; E4: WEB6 |
| R9 | E2: BE11, BE20; E4: WEB6 |
| R10 | E2: BE18; E4: WEB7 |
| R11 | E2: BE17, BE18; E4: WEB7, QA1 |
| R12 | E4: WEB3, WEB7, QA1 |
| R13 | E4: WEB7 |
| R14 | E2: BE18, BE19, BE20 |
| R15 | E2: BE3, BE7, BE8, BE9, BE19, BE20; E3: BE12 |
| R16 | E1: F4; E2: BE9, BE19 |
| R17 | E3: BE6, BE13, BE14, BE21; E2: BE19, BE20; E4: WEB4, WEB6 |
| R18 | E2: BE3, BE4; E3: BE12 |
| R19 | E2: BE11; E5: RS7 (method sign-off) |
| R20 | E1: F1; E2: BE15 (canary scenarios added by BE19, BE20) |
| R21 | E2: BE5; E5: F6, RS2 |
| R22 | E2: BE15, BE16; E5: RS5 |
| R23 | E2: BE17, BE18 |
| R24 | E4: WEB3, WEB7, QA1 |
| R25 | E4: WEB2, WEB8, QA2 |
| R26 | E1: WEB1; E4: QA1 |
| R27 | E1: BE2; E3: BE13; E2: BE15, BE10 (list data only) |
| R28 | E1: F1, F5; E2: BE5; E5: F6, WEB9, RS7 (ASVS record, AC-72) |

### 6.2 Spec acceptance criteria to epics to stories

"Primary" is the story whose tests prove the criterion; "Epic" is the epic of the primary story. "Also" stories contribute a part or re-run it. Every AC of spec section 9 is listed (AC-1 to AC-26, AC-30 to AC-72 including AC-58a, AC-80 to AC-114).

| AC | Epic | Primary | Also |
|---|---|---|---|
| AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7, AC-9, AC-10, AC-11, AC-12, AC-13 | E2 | BE19 | BE9, F4 |
| AC-8 | E2 | BE10 | BE19 |
| AC-14 | E4 | WEB5 | WEB4 |
| AC-15, AC-16 | E4 | WEB5 | WEB2 |
| AC-17, AC-18, AC-19, AC-20 | E2 | BE19 | BE9 |
| AC-21, AC-22 | E2 | BE20 | BE19, BE11 |
| AC-23 | E2 | BE19 | |
| AC-24 | E4 | WEB6 | WEB5, QA1 |
| AC-25 | E2 | BE19 | |
| AC-26 | E4 | WEB5 | |
| AC-30 | E4 | WEB5 | |
| AC-31 | E4 | WEB6 | |
| AC-32 | E2 | BE20 | WEB6, QA1 |
| AC-33, AC-34 | E2 | BE20 | |
| AC-35 | E2 | BE20 | WEB6, BE9 |
| AC-36 | E4 | WEB7 | |
| AC-37 | E4 | WEB7 | QA1 |
| AC-38 | E4 | WEB7 | BE17, BE18, QA1 |
| AC-39 | E2 | BE18 | BE17, QA1 |
| AC-40 | E4 | WEB7 | QA1 |
| AC-41 | E2 | BE18 | |
| AC-42, AC-43 | E4 | WEB7 | QA1 |
| AC-44 | E4 | WEB7 | QA1 |
| AC-45 | E2 | BE18 | BE19, BE20 |
| AC-46 | E2 | BE19, BE20 | BE8 |
| AC-47 | E2 | BE8 | BE19, BE20 |
| AC-48, AC-49 | E2 | BE7 | BE19, BE20 |
| AC-50 | E2 | BE19 | BE9, F4 |
| AC-51, AC-52, AC-53, AC-55, AC-57 | E3 | BE21 | BE14 |
| AC-54 | E2 | BE19 | BE14 |
| AC-56 | E3 | BE21 | BE14, BE19 |
| AC-58 | E3 | BE21 | BE14 |
| AC-58a | E4 | WEB4 | WEB6 |
| AC-59 | E2 | BE3 | BE19, BE20 |
| AC-60 | E2 | BE11 | RS7 (sign-off, review item, E5) |
| AC-61 | E2 | BE15 | BE19, BE20 |
| AC-62 | E2 | BE5 | F6, BE18, BE19, BE20 |
| AC-63 | E2 | BE15 | BE19, BE20 |
| AC-64 | E5 | RS5 (gate G6, review item) | BE15 |
| AC-65 | E2 | BE17 | BE18 |
| AC-66 | E2 | BE18 | |
| AC-67 | E4 | WEB7 | WEB3, QA1 |
| AC-68 | E4 | WEB8 | WEB2 |
| AC-69 | E4 | QA2 | WEB8 |
| AC-70 | E4 | QA1 | |
| AC-71 | E2 | BE15 | BE2, BE13 |
| AC-72 | E5 | RS7 (ASVS record, review item) | QA3 |
| AC-80 | E4 | WEB6 | WEB5 |
| AC-81 | E4 | WEB5, WEB6 | WEB3 |
| AC-82 | E4 | WEB7 | QA1 |
| AC-83 | E4 | WEB7 | |
| AC-84 | E2 | BE8 | BE19 |
| AC-85 | E2 | BE3 | BE5, BE12, BE14, BE18, BE19, BE20 |
| AC-86, AC-87 | E2 | BE20 | BE11, BE9 |
| AC-88 | E2 | BE20 | BE9 |
| AC-89, AC-90, AC-91 | E3 | BE21 | BE14 |
| AC-92 | E3 | BE6 | BE21 |
| AC-93 | E2 | BE20 | BE11 |
| AC-94 | E2 | BE4 | |
| AC-95 | E2 | BE4 | BE3 |
| AC-96 | E4 | WEB6 | WEB5, BE12 |
| AC-97 | E3 | BE12 | BE20 |
| AC-98 | E2 | BE8 | |
| AC-99, AC-100 | E3 | BE6 | BE21 |
| AC-101 | E4 | WEB4 | WEB5, WEB6, BE8 |
| AC-102 | E5 | WEB9 | F6 |
| AC-103 | E2 | BE10 | BE19 |
| AC-104, AC-105, AC-106 | E3 | BE21 | BE14 |
| AC-107 | E3 | BE21 | BE14, BE16 |
| AC-108 | E2 | BE16 | |
| AC-109 | E2 | BE5 | BE4, BE22 |
| AC-110 | E5 | RS9 (review item) | F3 |
| AC-111 | E2 | BE15 | BE19, BE20 |
| AC-112 | E4 | WEB5 | |
| AC-113 | E2 | BE8 | |
| AC-114 | E3 | BE21 | BE19 (register half) |

Review items with no machine test (G4 of the spec gap analysis): AC-60, AC-64, AC-69 (manual, QA2), AC-72, AC-110. They are owned by QA2 or the release steps in section 7.

### 6.3 Security tests (ST) to stories

ST ids are from `docs/security/user-auth.md` sections 8 and 20. "R" means a human review item.

| ST | Story | ST | Story |
|---|---|---|---|
| ST-01 | BE17 (decoder), BE18 (HTTP) | ST-45 | BE22, RS8 (R) |
| ST-02 (R) | BE11, BE17 | ST-50 | BE14, BE21 |
| ST-03 | BE17 | ST-51 | BE12 |
| ST-04 | BE17 | ST-52 | BE21 |
| ST-05 | BE17 (also BE5) | ST-53 | BE13 |
| ST-06 | BE17 | ST-54 | BE12, BE16, BE20 |
| ST-07 | BE18 | ST-55 | BE11 |
| ST-10 | BE8 | ST-56 | BE10 |
| ST-11 | BE8 | ST-60 | BE15 (scenarios added by BE19, BE20) |
| ST-12 | BE11 | ST-61 | BE15 |
| ST-13 | BE6 | ST-62 | BE15 |
| ST-14 | BE4 | ST-63 (R) | RS5 |
| ST-15 | BE4, BE5 | ST-64 (R) | RS5 |
| ST-16 | BE3, BE19 | ST-70 | BE21 (component: BE14) |
| ST-17 | BE19, BE20 | ST-71 | BE13 (includes the H-2 two-context test) |
| ST-18 | BE19 | ST-72 | BE12, BE18 |
| ST-19 | BE15, BE20 | ST-73 (R for licence) | BE10 |
| ST-20 (R) | BE11, BE19, BE20 (reviewer notes in PR) | ST-74 | BE15, BE16 |
| ST-21 | F1 | ST-75 | BE5 |
| ST-22 | BE5 | ST-76 | BE21 |
| ST-23 | BE2, BE5 | ST-77 | BE8 |
| ST-24 | RS8 | ST-30 | WEB1, WEB3 |
| ST-25 (R) | RS6 | ST-31 | WEB2, WEB5, WEB6, WEB7 |
| ST-26 (R) | F6 (local nginx), RS2 (deployment host) | ST-32 | WEB3 |
| ST-35 | BE10 | ST-33 | WEB2, WEB5, WEB6 |
| ST-36 | WEB1, WEB9 | ST-34 | WEB7 |
| ST-37 | WEB9 | ST-38 | F6, WEB9 |
| ST-40 | F5 | ST-41 | WEB1, F5 |
| ST-42 | RS8 | ST-43 | F5 |
| ST-44 (R) | RS4 | | |

## 7. Deployment gates, build-time tasks and release steps

Release steps (RS) belong to epic E5 and to the deploy stage (`devops-engineer`, `docs/deploy/user-auth.md`) or to a named sign-off. They are not stories because the deployment platform is chosen later. Each must be closed before the first prod release (gates from `docs/security/user-auth.md` section 19.3), or recorded as open with an owner.

### Table A: deployment gates

| Gate | Item | Owner story or release step | Inputs from stories | Status and what blocks it |
|---|---|---|---|---|
| G1 | Argon2id benchmark: single verification 100 to 500 ms on production-sized hardware; confirm 4 permits and the 60 ceiling; record in the deploy note | RS1 (engineer runs, devops provides hardware, security-engineer signs off) | BE11 harness, BE12 values, BE21 re-run if the ceiling changes | Open until deployment. Hardware is chosen at deployment (decision Q9). |
| G2 | `.gitignore` with the ST-21 entries; local secret and dependency scans | F1, F5 | | Closes with F1 and F5. |
| G3 | Proxy and network: plain-HTTP refusal, forwarded-header handling, only `/api/**` and static routed, ports 8080 and 8081 reachable only from the proxy, per-address caps, timeouts, exact trusted-proxy addresses | RS2 (devops) | F6 nginx configuration as the starting point, BE5 guards | nginx is the sample reference (decision Q1); the deployment host values are set at deployment. |
| G4 | Heap and container memory sized for 4 x 64 MiB hashing, the password list and normal use; measured list count and load time recorded | RS3 (devops, engineer) | BE10 measurements, BE11 benchmark, BE12 | Open until deployment sizing. |
| G5 | CI hygiene: pinned actions, minimal token permissions, protected main branch, image scan, SBOM | RS4 (devops) | F5 commands become GitHub Actions steps | Stays open until the GitHub Actions workflow is added (decision Q2). |
| G6 | Log platform, 90-day retention for auth events, access list, alert thresholds for the LOG-8 signals, encrypted backups | RS5 (devops) | BE15 log format and retention note, BE16 signals | Decided at deployment (decision Q3). R22 retention is not met until then (F-22). |
| G7 | Runbook: rotate `IDENTITY_JWT_SECRET` and `IDENTITY_RATE_LIMIT_KEY`, clear an account block (wait, or rotate the rate-limit key, a blunt tool), parameter-change rehash plan, minimum heap | RS6 (devops, engineer) | BE17 rotation note, BE13, BE11 | None. |

Mapping of gates to release steps: G1 to RS1, G3 to RS2, G4 to RS3, G5 to RS4, G6 to RS5, G7 to RS6.

### Table B: build-time tasks

| Task | Owner story |
|---|---|
| Verify Spring Boot 4.1.x, Gradle 9.x, Java 25 toolchain, Spring Modulith, Flyway and its PostgreSQL artifact, Testcontainers | BE1 |
| Verify the PostgreSQL image tag | F3 |
| Verify Bouncy Castle artifact and `Argon2PasswordEncoder` argument order; run the Argon2 benchmark locally (indicative) | BE11 (real run: RS1) |
| Verify Spring Security JOSE artifacts and the default timestamp-validator skew | BE17 |
| Verify Jackson streaming constraints in the Boot 4 version | BE8 |
| Pin the SecLists file, record version, SHA-256 and MIT licence text; measure entries, load time and heap | BE10 |
| Verify springdoc for Boot 4 | BE22 |
| Verify Node, Vite, React, React Router, TanStack Query, React Hook Form, Zod, Vitest, MSW, Playwright | WEB1 |
| Verify the axe package and WCAG 2.2 AA tag support | WEB2 |
| Verify `openapi-typescript` | WEB10 |
| Verify Dependency-Check plugin, SpotBugs and find-sec-bugs, ESLint security plugin, gitleaks | F5, F1 (gitleaks) |
| Verify the nginx image tag | F6 |
| Record every verified version with date and source in `docs/build/user-auth.md` | each story above |

### Table C: other release steps (epic E5)

| Step | Item | Owner |
|---|---|---|
| RS7 | Security sign-offs that are review items: AC-60 hash method (including the scoped-out pepper and NIST listing), AC-72 ASVS 4.0.3 record with D3, D5 and the scoped-out deviations as accepted risks, ST-02, ST-20, plus the code-level review after each H story | security-engineer, user as risk owner |
| RS8 | Container and image checks: non-root user, no `.env` or secret in layers or build arguments, no dev tooling or springdoc in the artifact, no heap dump flags, `ExitOnOutOfMemoryError`, explicit `prod` profile, base image pinned and scanned, SBOM (ST-24, ST-42, ST-45) | devops-engineer |
| RS9 | Dev and prod database hardening and configuration review: TLS with `verify-full`, separate migration and runtime users with no DDL for the runtime user, log settings, encrypted restricted backups, ports reachable only from the proxy, plain-HTTP proxy hop recorded as accepted (AC-110, NFR-13); per-environment secrets, issuer and audience; NTP on all instances; same rate-limit key on every instance (also enforced by the BE13 key-check row) | devops-engineer |

### Findings and hardening: where they landed

| Item | Disposition |
|---|---|
| F-19 no `.gitignore` | F1 (E1) |
| F-20 supply chain | F5 (E1, local), RS4 (E5, GitHub Actions later) |
| F-22 log retention and access | RS5 (E5, decided at deployment) |
| H-1 `local` refuses non-loopback bind and database | BE5 (E2, ST-75) |
| H-2 rate-limit key-check row | BE13 (E3), adopted (decision Q5) |
| H-3 record failure before releasing the permit | BE20 (E2), proven in BE21 (E3, ST-76) |
| H-4 trusted-proxy minimum prefix /24 | BE5 default (E2), BE6 matcher (E3) |
| H-5 runbook for clearing a block | RS6 (E5) |
| H-6 Hikari connection timeout about 2 s | BE5 (E2; ST-72 in BE12 and BE18) |

## 8. Notes on the inputs

- Spec v1.4 and design v1.2 agree on API-C13 parser limits and on RL-14 and SD-Q47 overshoot; the drift reported in security SI-1 and SI-2 is closed in the spec. Design 5.3 releases the permit before the failure is recorded (security N-9); the stories follow hardening H-3 (record first) and prove it in BE21.
- The requirements file still says R4a "never altered", R2 does not list `CONTAINS_EMAIL`, and R27 does not list the surrogate id. The spec records these (G1, G11) as an informational task for the product-manager. No story is blocked by it.
- Note for the spec author (from decision Q6): spec FE-17 and section 6.3 give no separate wording for a 429 on registration. WEB5 reuses the login wording of FE-17 with the same Retry-After rounding. Please add one sentence to FE-17 (or section 6.3) saying the register screen shows the same message, and an AC if wanted. No story waits for this.
- Only the `local` profile may run with plain HTTP; the F3 database has no TLS. DB TLS is verified in RS9, not locally.
- Epic placement: BE2 (schema) sits in E1 because every backend story needs it. The cross-cutting controls BE4, BE5, BE15 and BE16 sit in E2 with the endpoints they protect (decision Q10), so E5 holds only the proxy, the header check, the coverage check and the release steps.

## 9. Decisions

The user decided these on 2026-12-10. All are recorded as "decided: user-delegated sample default". They replace the open questions Q1 to Q10 of stories v1.0 and v1.1.

| ID | Was | Decision | Status | Folded into |
|---|---|---|---|---|
| Q1 | Which reverse proxy product | nginx is the sample reference proxy. | decided: user-delegated sample default | F6, WEB9, G3 (RS2), ST-26 |
| Q2 | Source control host and CI/CD platform | GitHub is the source control host. CI is GitHub Actions, added later as a release step (RS4). Gate G5 stays open until then. Publishing stories to GitHub still needs an explicit request and a dry run. | decided: user-delegated sample default | F2, F5, G5 (RS4), section 0 |
| Q3 | Log platform and owner | Stays release gate G6, decided at deployment. | decided: user-delegated sample default | BE15, BE16, G6 (RS5) |
| Q4 | Password list source and licence | SecLists password list under the MIT licence is accepted. BE10 is unblocked; it carries a licence and provenance task (pin version, record SHA-256, copy licence text, stop and ask if the licence differs). | decided: user-delegated sample default | BE10, ST-73 |
| Q5 | Adopt hardening H-2 (key-check row) | Adopted in BE13. | decided: user-delegated sample default | BE13, ST-71, RS9 |
| Q6 | 429 wording on the register screen | Register reuses the login 429 wording (FE-17). Noted for the spec author in section 8. | decided: user-delegated sample default | WEB5, section 8 |
| Q7 | Track labels | Keep the labels as they are (BE, FE, DevOps, QA). | decided: user-delegated sample default | section 1 |
| Q8 | Keep WEB10 | WEB10 stays optional and is dropped if the tooling lacks Boot 4 support. | decided: user-delegated sample default | WEB10, BE22 |
| Q9 | Benchmark hardware | Left to deployment (RS1, gate G1). | decided: user-delegated sample default | BE11, BE21, G1 (RS1) |
| Q10 | Epic grouping | BE4, BE5, BE15 and BE16 move into E2; epic tables, exit criteria and traceability updated. | decided: user-delegated sample default | section 2, section 6 |

## 10. Open questions

None. All questions raised in stories v1.0 and v1.1 (Q1 to Q10) are closed as decisions in section 9.

Items that remain as work, not questions: gates G1, G3, G4, G5, G6 and G7 and release steps RS1 to RS9 (section 7), the build-time version checks (section 7, table B), and the note for the spec author in section 8.
