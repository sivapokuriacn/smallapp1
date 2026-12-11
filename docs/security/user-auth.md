# Threat model: user-auth (registration, login, current user)

Project: smallapp1. Feature slug: `user-auth`. Threat model version: 2.0 (re-review of design v1.2 and spec v1.3; v1.0 text kept where still valid). Date: 2026-12-10. Author role: security-engineer.
Inputs: `docs/design/user-auth.md` v1.2, `docs/specs/user-auth.md` v1.3 (v1.0 of this file reviewed design v1.1 and spec v1.2), `docs/requirements/user-auth.md` v3, `CLAUDE.md`, `docs/reference/*.md`, skills `spring-boot-backend` and `react-frontend`.
Baseline: OWASP ASVS L2, NIST SP 800-63B, OWASP Top 10. Greenfield: there is no code, so every statement below is about the design and spec, not an implementation. A code-level review (procedure "security review of a change") must follow each story.
Next readers: planner (turns the required changes and the controls in section 8 into stories), architect and spec author (apply the required changes in section 10), engineer and reviewer (verify section 8 per story).
Not applicable and ignored: Kafka, retail order management, OIDC (D16). Where the two skills still describe them, I did not use them.

## v2 summary (read this first)

Version history: 1.0 first threat model (findings F-01..F-24, required changes RC-1..RC-14, questions Q1..Q10). 2.0 re-review: design v1.2 and spec v1.3 applied RC-1..RC-14 and the user closed Q1..Q10 as UD13..UD22 (section 15).

Result in five points:
1. All 24 findings are resolved, mitigated, or accepted with conditions by the user as risk owner; none is still open as a design or spec defect. F-19, F-20 and F-22 remain open as story or deployment gates (section 16.2).
2. All 14 required changes are applied in the design and spec (section 16.3). RC-14 is applied in the design only; the spec lacks the parser limits (SI-1).
3. The DoS conclusion changes from "not acceptable as designed" to "acceptable with conditions" (section 16.4): the verification ceiling, the 4+8 bounded queue with a 1 s wait and the thread reservation close F-01 and F-02. Sustained 503 now needs roughly 100 to 600 distinct address keys (estimate from the design numbers).
4. The new controls add ten new threats, none High (section 17). The main one is targeted throttling of a known account (N-1, Medium, accepted by UD15 with conditions).
5. Remaining required changes: two Low spec alignments already reported by the spec author (SI-1 parser limits, SI-2 overshoot bound outside RL-3), section 19. Open questions: none. Recommended hardening and build/deploy gates are listed in section 19 and do not block implementation.

Sections 6.5, 6.8, 10, 11, 12 and 13 below are the v1.0 text; each carries a pointer to the v2 section that supersedes it. Section 8 (per-story tests) is kept and extended by section 20.

---

## 0. Reference check and TBD items I could not use

All four files in `docs/reference/` are PLACEHOLDER. `CLAUDE.md` is still a starter. No org standard exists to cite. The skill `org-engineering-standards` is also a PLACEHOLDER (not populated). Where I depend on one of these I say so; I did not guess.

| File | TBD item | Effect on this threat model |
|---|---|---|
| `architecture-context.md` s.2 Platform and hosting | cloud, runtime, environments and promotion | Cannot assess the real proxy, network zones, secret store or container hardening. I model a generic reverse proxy plus container (design UD1) and mark deployment controls as requirements on devops, not as verified facts. |
| `architecture-context.md` s.3 "Not allowed" and Observability | banned technologies, logging stack | Cannot check for banned libraries. Log pipeline, who can read logs and alerting are unknown (affects section 7, F-11, F-22). |
| `architecture-context.md` s.5 Data and compliance | data classification handling, retention, audit-log requirements | I use spec D13 (confidential personal data) and D14 (90-day logs). No org rule on backups, erasure or log access exists. |
| `architecture-context.md` s.6 Security baseline | authn pattern, secrets management, network and encryption | No org secret store or TLS rule. Secret handling is a requirement here (section 8.4), not a verified control. |
| `architecture-context.md` s.7 and s.8 | availability targets, ADRs | None used. No existing ADR constrains this design. |
| `integrations.md` INT-3 source control host, INT-4 CI/CD | TBD | Cannot specify scanner integration, branch protection or pipeline secret handling concretely. Section 8.5 states required outcomes, tool choice is open (Q5). Note: a `.git` directory exists but there is no `.gitignore` yet (see F-19). |
| `integrations.md` INT-1, INT-2 | not connected | No source page can override anything. |
| `integrations.md` INT-6, INT-7 | OIDC, Kafka | Not applicable (D16). |
| `sources.md` SRC-1..SRC-4 | all TBD, last read "never" | No engineering-standards page. |
| `mcp-setup.md` | placeholder | Not used. |
| `CLAUDE.md` | commands, environments, "who approves releases" all TODO | The owner who may accept the residual risks in section 6 is unknown (Q1). |

---

## 1. Scope and assets

In scope: the three endpoints (`POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`), the `identity` module, the React screens (`/register`, `/login`, `/account`), the PostgreSQL tables `identity_user` and `identity_rate_limit`, auth event logging, the reverse proxy assumptions (design 5.6, 7.2), configuration and secrets, and the build and dependency chain.
Out of scope (requirements section 4): password reset and recovery, email verification, MFA, roles, refresh tokens, server-side revocation, account deletion, CORS, analytics. They appear below only where their absence creates a threat.

| ID | Asset | Classification | Where it lives |
|---|---|---|---|
| A1 | Plain-text password | secret | Browser memory and form; TLS from browser to proxy; plain HTTP from proxy to app (assumed); JVM heap during hashing and normalisation |
| A2 | Password hash (Argon2id) | secret | `identity_user.password_hash`; DB backups |
| A3 | Access token (JWT, 30 min) | secret while valid | Browser memory and `sessionStorage`; request headers |
| A4 | JWT signing secret (HS256) | secret, critical | Environment variable `IDENTITY_JWT_SECRET`; JVM heap |
| A5 | Email address | confidential personal data (D13) | `identity_user.email`; request bodies; masked in logs; browser |
| A6 | User id (UUID) | internal, pseudonymous | `identity_user.id`; token `sub` |
| A7 | Auth event logs (masked email, full source IP) | confidential personal data, 90-day retention | stdout, then platform (TBD) |
| A8 | Rate-limit state | internal | `identity_rate_limit` (SHA-256 key hashes) |
| A9 | DB credentials and connection | secret | env vars `DB_URL`, `DB_USER`, `DB_PASSWORD` |
| A10 | Availability of login, register and `/me` | business | Tomcat threads, hash bulkhead (4 x 64 MiB), DB |
| A11 | Integrity of the frontend bundle and the backend artifact | critical | build pipeline, registries, proxy static hosting |
| A12 | Common-password list and configuration (limits, trusted proxies, Argon2 floor) | integrity-critical | classpath resource, environment |

Attacker profiles considered: anonymous internet client (scripted, possibly distributed over many addresses, including IPv6 prefixes); a registered user acting maliciously; a user on a shared network address; a third-party script or browser extension reaching the page (XSS or malicious dependency); an insider or a compromised CI with read access to logs or environment; an attacker who obtained a database dump or backup; an attacker who can reach the backend port directly inside the network.

---

## 2. Trust boundaries and data flows

Trust boundaries:

| ID | Boundary | Crossing data |
|---|---|---|
| TB1 | Internet to reverse proxy/ingress (TLS ends here, D12) | A1, A3, A5 in requests; static frontend files out |
| TB2 | Page origin to everything else in the browser (extensions, other tabs, injected script) | A3 in `sessionStorage` and memory |
| TB3 | Proxy to backend (plain HTTP, `X-Forwarded-*` headers believed only from the trusted-proxy list) | A1, A3, A5 in clear inside the network; client address and scheme claims |
| TB4 | Backend to PostgreSQL | A2, A5, A6, A8; DB credentials A9 |
| TB5 | Backend to log pipeline (stdout, then platform) | A7; error text from libraries |
| TB6 | Process to its environment/secret source | A4, A9 |
| TB7 | Developer and CI to artifact and registries (supply chain) | source, dependencies, A11 |

Data flows (all browser flows are same-origin through the proxy, NFR-9):

- DF1 Register: browser form (React Hook Form, Zod) to `POST /api/auth/register` through TB1 and TB3. Backend pipeline: `ApiHeadersFilter`, `ErrorBoundaryFilter`, `SecureTransportFilter`, `BodyLimitFilter`, Spring Security chain, `JsonBodyReader` and character check, rate-limit upsert (TB4), validation, duplicate check, Argon2id hash inside the bulkhead, insert (TB4), 201 `{email}`. Log event to stdout (TB5).
- DF2 Login: same pipeline to the rate-limit gate (two SELECTs on `identity_rate_limit`), validation, user lookup, hash verify (real or dummy) inside the bulkhead, failure upsert or success delete, token issue (HS256, A4). Response 200 with token, or 401, 429, 503.
- DF3 Current user: `Authorization: Bearer` to the resource-server filter (signature, `iss`, `aud`, custom expiry), user lookup by `sub`, 200 `{email}`.
- DF4 Logout: client only. Token removed from memory and `sessionStorage`, query cache cleared, `replace` navigation. No server call (D5).
- DF5 Static frontend: proxy serves the built bundle and `index.html` (CSP and other document headers are the proxy's job).
- DF6 Logs: `auth.events` JSON lines, plus framework logs, to stdout.
- DF7 Build: sources and dependencies (Gradle, npm, SecLists file, Bouncy Castle, Spring, Nimbus) to CI to container image to deploy.

---

## 3. Severity and rating scales

Likelihood (L) and Impact (I): L = low, M = medium, H = high, for a sample app of up to 1,000 users (NFR-8). Finding severity combines both and takes credit only for controls that exist in the design or spec as written. "GAP" means no design or spec item covers it. Severity: Critical, High, Medium, Low, Info. "Required change" means the design or spec must change before implementation (section 10).

---

## 4. STRIDE per component and flow

Mitigation references: DD = design decision, DDx/5.x = design sections, API/VAL/RL/LOG/NFR/AC = spec items.

### 4.1 Browser (user agent, other tabs, extensions)

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| B1 | S | Phishing page that mimics `/login` captures credentials | M | H | None in scope (no MFA, no password manager binding beyond `autocomplete`). HSTS limits downgrade only. | Accepted: inherent to passwords without MFA (F-08). |
| B2 | T | Malicious extension or injected script alters form values or reads `sessionStorage` | L | H | None possible from app side. CSP (DD1 item 1) does not constrain extensions. | Accepted, out of control. |
| B3 | R | User denies an action | L | L | LOG-1 events record register, login result, throttle with masked email and IP. No user id or request id (F-11). | Low. |
| B4 | I | Shared computer: token or password left behind | M | M | `sessionStorage` is per tab and cleared when the tab closes; sign out clears store and query cache (6.3, FE-14, FE-15); `Cache-Control: no-store` on API (API-C5). Password fields use `autocomplete` attributes (FE-2). Back/forward cache handled by `pageshow` (DD1). Token still valid up to 30 min after sign out (D5). | Low-Medium, see section 6.2. |
| B5 | D | Browser tab spams requests | L | L | Busy-state single submit guard (AC-80). Server limits apply. | None. |
| B6 | E | Cross-site request forged against the API | L | M | No ambient credential, no cookies (5.5), JSON-only content type (API-C2, a cross-site form cannot send `application/json` without a preflight), CORS off with preflight not approved (AC-94). | Low. Must be re-assessed if DD1 ever moves to a cookie. |

### 4.2 Frontend (SPA code, `tokenStore`, `sessionStorage`)

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| FE-S1 | S | XSS or a malicious npm package runs script in our origin, copies the token, replays it from elsewhere for up to 30 min | M | M (today `/me` returns only the email; impact rises with every future protected feature) | DD1 conditions 1 to 5: CSP `script-src 'self'`, no `dangerouslySetInnerHTML` (ESLint error), no third-party script or CDN, token never in URL, logs, query cache, lockfile and audit in CI. Findings F-12 (CSP delivery and extra headers), F-20 (supply chain) add requirements. | Medium. Accepted for this sample, with a re-open trigger (section 6.3). |
| FE-T1 | T | Tampered bundle served (compromised CI, registry, or proxy static hosting) | L | H | GAP for build integrity (F-20): no lockfile-integrity, provenance or artifact-signing requirement. | Medium until section 8.5 is met. |
| FE-T2 | T | Server `message` strings rendered as HTML | L | H | Design 6.5: all wording in `messages.ts`, React text rendering, no `dangerouslySetInnerHTML`. Needs test ST-31: the UI never renders `error.message` or `fields[].message` from the server verbatim. | Low. |
| FE-R1 | R | n/a (client holds no audit data) | n/a | n/a | n/a | n/a |
| FE-I1 | I | Token or email leaks to console, URL, Referer, third parties, source maps, error tracker | M | M | Token not in URL (API-12), not in query cache, not logged (DD1 item 3). No analytics (SD-Q27). GAP: production source maps, `Referrer-Policy` and error-tracking policy not stated (F-12). | Low after F-12. |
| FE-I2 | I | Protected content visible after sign out via Back button or bfcache | M | M | `replace` navigation, query cache cleared, `pageshow` re-check (FE-15, AC-43). | Low. |
| FE-I3 | I | Token copied into a duplicated tab or `window.open` tab (sessionStorage is copied at creation) | L | L | Documented in DD1, bounded by 30-min expiry. | Accepted. |
| FE-D1 | D | Infinite redirect loops between guards | L | L | Guard logic in 6.2 (token cleared on 401). Needs test. | Low. |
| FE-E1 | E | UI hiding mistaken for authorisation | L | L | Backend enforces `/me` authentication. There are no roles. | None. |
| FE-E2 | E | Open redirect through a `returnTo` parameter | L | M | None exists in the design (guards redirect to fixed routes). Keep it that way: any later `returnTo` must be an allow-listed relative path. | None today. |
| FE-E3 | T | Pasting blocked in password fields pushes users to weak memorised passwords | L | L | Not specified. NIST SP 800-63B says verifiers should permit paste. Test ST-33. | Low. |

### 4.3 API (filters, controllers, Spring Security chain)

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| API-S1 | S | Forged or altered JWT accepted (alg none, alg confusion, other key, `jku`/`kid`/`crit` tricks) | M | H | DD3: decoder pinned to HS256 with a secret key (no JWKS fetch), `iss`, `aud`, custom expiry, `sub` required; AC-39, AC-41, AC-65. Needs test matrix ST-01. | Low. |
| API-S2 | S | Token supplied through URL, form body or another scheme | M | M | Header-only resolver (API-12, AC-41). Proxy logs may still record a query-string token the client sent in error. | Low. |
| API-S3 | S | Client address spoofing through `X-Forwarded-For`, `Forwarded`, `X-Real-IP` | M | M | RL-11, DD5: trusted list empty by default, right-to-left walk, strict literal parser, no DNS. See section 6.6 and F-05, F-23. | Low-Medium (depends on deployment config). |
| API-T1 | T | Request smuggling, duplicate JSON keys, trailing tokens, lone surrogates and control characters change what the validator sees versus what the hasher or logger sees | M | M | API-C3 strict parse, API-C11 character check (unknown properties and names too), NFKC then UTF-8, VAL-G6. Design 5.2 and spec API-C11 disagree on unknown properties and on U+0080 to U+009F (F-09). | Low after F-09. |
| API-T2 | T | HTTP method override or path tricks reach a handler with different auth rule (`/api/auth/me/`, `;jsessionid`, `%2e`, double slash, case) | L | H | Security chain rules (5.5) plus Spring's strict firewall. GAP: no explicit deny-all for non-`/api` paths and no path-variant test (F-14). | Low after F-14. |
| API-R1 | R | A caller later denies an action; no request id or user id to correlate | L | L | LOG-1, LOG-2. See F-11. | Low. |
| API-I1 | I | Stack trace, SQL, class names or PostgreSQL row text in a response or log | M | H | API-15, `ErrorBoundaryFilter`, `ApiError` factory, `SafeErrorLogger`, server error properties (5.7 to 5.9), AC-59. Framework loggers still leak (F-06). | Low after F-06. |
| API-I2 | I | Account enumeration through login responses, status, timing or throttle | M | M | Identical 401 path (API-7, AC-34), dummy hash (API-8a), throttle counted uniformly for known and unknown emails. Timing: section 6.7. | Low. |
| API-I3 | I | Cacheable authenticated responses, MIME sniffing | L | M | `Cache-Control: no-store`, `nosniff` on every `/api` response (API-C5, AC-85). | Low. |
| API-D1 | D | Oversized, nested or slow bodies | M | M | 16 KiB cap, content-length and chunked handling (5.2). GAP: JSON nesting depth and number length, slow-body timeouts (F-15). | Low-Medium. |
| API-D2 | D | Hash-bulkhead exhaustion and thread-pool exhaustion | H | H | DD2 bulkhead, API-C10 503. Gaps: successful logins uncounted, 5 s wait ties up threads (F-01, F-02). | High until RC-1, RC-2. |
| API-D3 | D | Plain HTTP or unknown paths used to waste work | L | L | `SecureTransportFilter` before body read, 404 body. | Low. |
| API-E1 | E | Unauthenticated access to non-auth endpoints added later by mistake | M | H | 5.5 rule 4 (`/api/**` authenticated). GAP: non-`/api` paths and management port (F-14). | Low after F-14. |
| API-E2 | E | Fail-open defaults: wrong or missing profile leaves HTTPS check, OpenAPI or relaxed settings active in prod | M | H | `require-https` defaults to false (5.11); secret is mandatory outside `test`. GAP (F-05). | Medium until RC-4. |

### 4.4 Identity module (registration, login, hashing, token service)

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| ID-S1 | S | Credential guessing against one account from many addresses (distributed) | M | H | Per email+address (5 per 15 min) and per address (20) limits (RL-3), 12-character minimum, blocklist (VAL-P5), Argon2id. GAP: no per-account cap independent of address (F-04); blocklist is weak at 12+ characters (F-07). | Medium. |
| ID-S2 | S | Pre-registration of someone else's email (no verification, no recovery) | M | L (sample) | None; email verification is out of scope. Registration returns 409 to the real owner, who cannot recover. | Accepted, F-18. |
| ID-T1 | T | Two concurrent registrations create two accounts | L | M | DB unique constraint is the guard, CHECK lowercase (DD7, API-4). Test AC-17 concurrency. | Low. |
| ID-T2 | T | Unicode confusion: NFKC, case, whitespace make two inputs one credential or one email two accounts | L | M | NFKC for passwords (VAL-P6), ASCII email only, trim then ASCII lowercase (VAL-E5, E6, E8), Turkish-locale pitfall avoided (5.3 step 4). | Low. |
| ID-T3 | T | Parameter downgrade: weak Argon2 params in config | L | H | Startup floor check (DD2). Test ST-12. | Low. |
| ID-R1 | R | Account creation or login not attributable | L | L | LOG-1 events. F-11. | Low. |
| ID-I1 | I | Password or hash reaches logs, heap dump, DB statement log, exception text | M | H | NFR-2, LOG-3, `SafeErrorLogger`, no body logging. Gaps: framework SQL exception logging (F-06), heap dumps and DB statement logging (F-16, F-13). | Medium until fixed. |
| ID-I2 | I | Timing differences between known and unknown email | L | L (registration already enumerates, D3) | Dummy verify (API-8a). Imperfect after parameter changes (F-10). | Low. |
| ID-D1 | D | Argon2 memory and CPU abuse | H | M | Bulkhead of 4 permits (about 256 MiB), 503. See section 6.8, F-01, F-02. | Medium until RC-1, RC-2. |
| ID-D2 | D | Large password inputs: NFKC expansion or hashing before length check | L | M | VAL-G3: length check (post-NFKC) before hashing; 16 KiB body cap bounds normalisation cost. | Low. |
| ID-E1 | E | Token for a deleted or nonexistent user accepted | L | M | `/me` loads user by `sub`; missing row gives 401 (API-11). | Low. |
| ID-E2 | E | Forged token with guessed `sub` (if HS256 secret leaks) | L | H | `sub` is a random UUID not exposed by any response; forging needs a valid UUID (known only from a DB leak or a captured token). Secret handling, section 8.4. | Medium if secret and DB leak together. |

### 4.5 Rate limiter (`identity_rate_limit`, `ClientAddressResolver`)

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| RL-S1 | S | Rotate `X-Forwarded-For` to get a fresh key per request | M | H | Default empty trusted list ignores the header (RL-11, AC-92). Overbroad CIDR in config reopens it (F-05, F-23). | Low if config guarded. |
| RL-S2 | S | Attacker with an IPv6 allocation larger than /64 (for example /56 or /48) rotates prefixes | M | M | /64 grouping (RL-12, AC-99). An attacker with 2^k prefixes gets 2^k times the budget. | Medium, accepted (section 6.5). |
| RL-T1 | T | Counter manipulation through key confusion (`scope|email|addr` string) | L | M | Address has no `|` (canonical literal), so splitting from the right is unambiguous; email is normalised exactly like the account lookup, so the real account cannot be reached under another key. Hash is unsalted SHA-256 of low-entropy input (F-17). | Low. |
| RL-T2 | T | Burst overshoot: check then record is not atomic | H | M | Accepted race in DD4. The 5 s bulkhead queue widens it (F-03). | Medium until RC-3. |
| RL-R1 | R | n/a | n/a | n/a | n/a | n/a |
| RL-I1 | I | Counters reveal which emails exist | L | L | Unknown and known emails are counted identically; keys are hashes. | Low. |
| RL-D1 | D | Table growth from many distinct keys (many /64 prefixes, many emails) | M | L | Rows live one window, purge every 5 min, per-address caps. No hard row cap (F-17). | Low. |
| RL-D2 | D | Lock out innocent users sharing an address (NAT, CGNAT, shared /64, or all users behind a proxy that is not in the trusted list) | M | M | Per email+address key limits cross-user effect; the per-address key (20 failures) does not. Misconfigured trusted list collapses every client into one key (F-05). | Medium, see 6.5. |
| RL-D3 | D | Limiter fails closed on DB outage (500) so login is down with the DB | M | M | Intentional (DD4). Same dependency as login itself. | Accepted. |
| RL-E1 | E | Successful logins and registrations bypass any ceiling | H | H (availability) | GAP (F-01). | High until RC-1. |

### 4.6 PostgreSQL

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| DB-S1 | S | Another process connects with stolen DB credentials | L | H | Credentials from environment (UD3), port bound to 127.0.0.1 locally. GAP: TLS and `verify-full`, network policy, least-privilege runtime user (F-13). | Medium until RC-9. |
| DB-T1 | T | SQL injection | L | H | JPA and `JdbcClient` named parameters (DD12), validated input. Test ST-17 plus a static rule against string-built SQL. | Low. |
| DB-T2 | T | Migration tampering or an app user with DDL rights alters schema (drops CHECK) | L | H | Flyway checksums. GAP: separate migration and runtime users (F-13). | Low-Medium. |
| DB-R1 | R | n/a | n/a | n/a | n/a | n/a |
| DB-I1 | I | Dump or backup leaks hashes and emails | M | H | Argon2id with parameters in the hash (DD2), no pepper. Backups, encryption at rest and access are unspecified (F-13, section 0). | Medium, accepted with Q8. |
| DB-I2 | I | DB server log with `log_statement` or error detail captures the hash or email | M | M | GAP (F-13): require `log_statement=none` or `ddl`, no parameter logging, restricted log access. | Low after F-13. |
| DB-D1 | D | Connection pool exhaustion by login flood (gate reads, lookups) | M | M | Pool sizing is unspecified (F-13). Hashing must not hold a connection (5.3 step 5: no transaction while hashing). | Low-Medium. |
| DB-E1 | E | Another future module reads identity tables | L | M | Modulith verification, no cross-module reads (5.1). | Low. |

### 4.7 Reverse proxy and ingress (assumed generic; real product unknown)

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| PX-S1 | S | Client supplies `X-Forwarded-Proto: https` or `X-Forwarded-For` and the proxy passes it through unchanged | M | H | App trusts forwarded values only when the socket is in the trusted list (5.6). Requires the proxy to overwrite or append correctly: devops requirement (section 8.5). | Low if met. |
| PX-S2 | S | Attacker reaches backend port 8080 or management port 8081 directly | M | M | Management port not routed (5.7). GAP: no network policy requirement; direct access bypasses the proxy's TLS and header cleaning. | Medium until RC-9 and section 8.5. |
| PX-T1 | T | Plain-HTTP downgrade or TLS stripping | M | H | App refuses plain HTTP (API-C9), proxy refuses it first, HSTS (NFR-4). Proxy-to-app hop is plain HTTP: accepted or not is an open decision (F-13, Q4). | Low-Medium. |
| PX-R1 | R | Proxy access logs hold IPs and query strings | M | L | Tomcat access log off (5.9). Proxy log policy is a devops requirement (token in query string must not be logged, retention aligned with D14). | Low. |
| PX-I1 | I | Proxy error pages leak product and version; body-size 413 from the proxy has no API body | M | L | Devops requirement: generic error pages, `server_tokens` off. Align with AC-49 (see ST-26). | Low. |
| PX-D1 | D | Slow-body and connection exhaustion reach Tomcat threads | M | M | GAP: no proxy-side request-body and header timeout, per-address connection or request cap (section 8.5). | Medium until section 8.5. |
| PX-E1 | E | Proxy routes `/actuator`, `/v3/api-docs`, or serves dotfiles from the static directory | L | M | Only `/api` and static files routed (7.2). Test ST-24. | Low. |

### 4.8 Logs (`auth.events`, framework logs, proxy logs)

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| LG-S1 | S | Log injection through email, headers, or IP fields forges events | M | M | Masker never trusts input (5.9), control characters rejected earlier (UD5, API-C11), IP only from a validated literal. JSON structured logging escapes values. Test ST-19. | Low. |
| LG-T1 | T | Logs edited or deleted by someone with platform access | L | M | Platform is TBD. No integrity requirement (F-11, F-22). | Medium, accepted until platform exists. |
| LG-R1 | R | Cannot reconstruct who did what: no request id, no user id on events, no event for forged-token attempts or for 503 | M | M | GAP (F-11). | Medium. |
| LG-I1 | I | Secrets or full emails in logs: framework SQL exception logging, parse-error messages, `Failing row contains` text, debug levels | H | H | 5.9 settings cover SQL show, binder TRACE, request details; `SafeErrorLogger` covers errors our code handles. Hibernate SQL-exception logging is not covered (F-06). | Medium until RC-5. |
| LG-I2 | I | Logs readable by too many people; personal data (full IP) kept longer than 90 days | M | M | LOG-7, 90-day retention (D14). Platform and access control TBD (F-22, Q6). | Medium, accepted until platform exists. |
| LG-D1 | D | Log flooding from throttled or failed requests fills storage | M | L | One line per event; counted per limit. Log volume alerting is TBD (F-11). | Low. |
| LG-E1 | E | n/a | n/a | n/a | n/a | n/a |

### 4.9 Build, dependencies and CI

| ID | STRIDE | Threat | L | I | Mitigation (reference) | Residual |
|---|---|---|---|---|---|---|
| BD-S1 | S | Typosquatted or hijacked package (npm or Maven) | M | H | Lockfile committed, `npm audit` in CI (DD1 item 4). GAP: install-script policy, dependency verification for Gradle, pinned CI actions (F-20). | Medium until section 8.5. |
| BD-T1 | T | Vulnerable library (Spring, Nimbus, Bouncy Castle, Tomcat, Jackson, React tooling) ships | H | H | GAP: no dependency scanning for the backend, no container scan, no update process (F-20). Versions "verify at build time" (design header). | High until section 8.5. |
| BD-T2 | T | Tampered common-password file or SecLists copy | L | M | Committed file with a minimum-entry check (5.10). Add checksum test (ST-35). | Low. |
| BD-R1 | R | No provenance for released artifacts | L | L | GAP, low priority for a sample. SBOM and image digest recorded (section 8.5). | Low. |
| BD-I1 | I | Secrets committed (`.env`), baked into images, printed in CI logs; no `.gitignore` exists yet | M | H | UD3, git-ignored `.env`, `.env.example` placeholders (7.1). No `.gitignore` in the repository root today (F-19). | Medium until ST-21. |
| BD-D1 | D | Build breaks from unpinned or yanked dependency | L | L | Version catalog, lockfile. | Low. |
| BD-E1 | E | Over-privileged CI token or deploy credential | M | H | CI is TBD (INT-4). Requirement in section 8.5. | Open (Q5). |
| BD-E2 | E | Dev-only tooling reaches production (springdoc, Swagger UI, Vite dev server, test profile) | M | M | OpenAPI on only in `local` (5.7), `test` profile only in test classpath: add test ST-24, ST-22. | Low. |

---

## 5. Data-flow level checks (summary)

- No flow carries a credential in a URL. Token only in the `Authorization` header and `sessionStorage`.
- A1 is in clear on the proxy-to-app hop and in JVM memory. A2 is in the DB only. A4 is in the process environment and heap only.
- The only cross-origin capability is none: CORS off, same-origin proxy.
- Every response from `/api` carries `no-store` and `nosniff` before any other code runs (filter order 1).

---

## 6. Analysis of accepted and carried risks

For each: scenario, who can do it, what the design already does, conditions that must hold for the acceptance to be valid, triggers to re-open, and my verdict.

### 6.1 Email enumeration at registration (D3, R6)

- Scenario: an attacker posts valid registration requests with candidate emails and a strong password. 201 means unused (and creates an account), 409 means registered. The duplicate path skips hashing, so 409 is also faster, but the status already reveals it.
- Who: anyone on the internet. Yield is limited to 10 requests per hour per address key, so a single IPv4 address learns about 10 candidates an hour. Scales linearly with addresses and with IPv6 /64 prefixes (RL-S2). Each 201 also creates a junk account that stays forever (account deletion is out of scope).
- Mitigations in the design: rate limit (RL-4) that counts 409 and 400 too; login is uniform (API-7, API-8a), so enumeration is possible only through registration; throttle events logged (LOG-1) so abuse is visible if someone watches (F-11).
- Conditions for acceptance: (1) the register limit stays and keeps counting 409; (2) a `duplicate_email` or `limit_register_ip` log spike is detectable (needs F-11 signal); (3) no feature treats "email is registered" as sensitive (for example no later feature that sends mail or reveals membership of a group); (4) the owner confirms that revealing registration status for personal emails is acceptable (D13 classes email as confidential).
- Re-open triggers: any feature where membership is sensitive; the app gains email sending (then switch to a neutral response plus email verification); registration volume above NFR-8.
- Verdict: acceptable for this sample as stated by the user. Residual risk Medium (privacy), likelihood High, impact Low to Medium. No design change required beyond F-11.

### 6.2 No server-side revocation on logout (D5, R12)

- Scenario: a token is copied (XSS, shared computer, extension, proxy or log capture, malware) before the user signs out. After sign out the token still works until `iat + 1800`. A stolen token cannot be killed by the user or an operator, other than by rotating the signing secret (logs everyone out) or deleting the account.
- Impact today: the token authorises only `GET /api/auth/me` returning the email. Impact grows with every future protected feature, and then 30 minutes of impersonation is real.
- Mitigations: fixed lifetime of 1800 s with no refresh, no leeway at expiry (API-9, AC-65), no token in URL, no logging, `no-store`, sessionStorage per tab, CSP.
- Conditions: (1) tokens are never extended or refreshed; (2) the operator procedure for a suspected mass compromise is "rotate `IDENTITY_JWT_SECRET` and restart" and is written in the runbook (devops); (3) no state-changing or sensitive feature is built on this token before this decision is revisited.
- ASVS note: logout not invalidating the token is a known gap against the session-termination expectation in ASVS L2 (V3). It is recorded as an explicit accepted risk, which is what AC-72 asks for.
- Verdict: acceptable with condition (3) written as a re-open trigger. Residual Medium-Low now, rises with scope.

### 6.3 Token in `sessionStorage`, XSS exposure (DD1)

- Scenario: any script in our origin reads `sessionStorage`. Sources: stored or DOM XSS (none planned: no HTML rendering, the only user string is the email as a React text node), a compromised npm package (the biggest realistic path), a malicious browser extension, a future feature that adds `dangerouslySetInnerHTML` or a third-party widget.
- Comparison made by the design: option C (HttpOnly cookie) does not stop an attacker who already runs script, since the script can call `/me` as the user (design DD1 table). It only prevents exfiltration of the token for use elsewhere. So the real difference is "token usable from outside the page for up to 30 minutes" versus "only while the page is open". For a stateless 30-minute token that is a smaller gain than usual, and C costs a logout endpoint and permanent CSRF obligations. I agree with the design's reasoning.
- What CSP does and does not do: `connect-src 'self'` and `img-src 'self' data:` block the common exfiltration paths (fetch, XHR, image beacons). Top-level navigation, `form-action` is covered, but `window.location` assignment is not blocked by CSP, so exfiltration is still possible for determined script. CSP is defence in depth, not a guarantee (FE-S1).
- Conditions for acceptance (the engineer and reviewer must verify, section 8.2): CSP delivered as an HTTP header by the proxy (not a `<meta>` tag, where `frame-ancestors` is ignored), no inline script or `eval`, no third-party origins, ESLint `react/no-danger` as error, no `localStorage` use for tokens, dependency audit gate, lockfile, production build without source maps in the public bundle, no error tracker that receives URLs or storage.
- Re-open triggers (any one): a protected feature that reads or changes more than the email; a third-party script; moving to cookies for another reason; a successful XSS finding. The fallback (option C or a BFF) is already described in design DD1 and is local.
- Verdict: acceptable for this sample if F-12 and F-20 are done. Residual Medium, likelihood Low-Medium, impact grows over time.

### 6.4 HS256 shared secret (DD3)

- Scenario and impact: whoever holds the secret can mint a token for any user, but needs a valid `sub`. UUIDs are random v4 and not returned anywhere, so an attacker needs a DB leak or a captured token to learn one. A leak that exposes the environment usually also exposes DB credentials, so assume both.
- Where the secret can leak: process environment (`/proc`, container inspect, orchestrator UI), CI logs, `.env` committed or copied, crash and heap dumps, support bundles, a future second service given the same key (the design correctly says that is the trigger to go asymmetric).
- Controls (design): required at startup (at least 32 bytes after base64), never printed (`toString`), no default, `test` profile only generates a key, rotation by restart. My additions: distinct secrets per environment (dev tokens must not validate in prod), reject trivially weak values (all identical bytes, repeated patterns, the placeholder from `.env.example`), prefer a mounted secret file or secret store over a plain environment variable where the platform supports it (Q4), never in image layers or build args, rotate on staff change and on any suspected exposure, and keep `iss` and `aud` per environment so a mis-shared secret still fails (cheap defence).
- Algorithm pinning is a design requirement and the largest practical risk with JWTs; ST-01 covers it.
- Verdict: acceptable for a single-process system. Residual Medium, concentrated in secret handling, which depends on deployment (reference s.6 is TBD).

### 6.5 Fixed-window burst and rate-limit weaknesses (DD4, RL-11, RL-12)

1. Window-boundary burst: a fixed window lets an attacker send the full budget at the end of one window and again at the start of the next, up to twice the limit in a short time (10 failed attempts for one email and address in a few seconds). At 5 per window this is immaterial against 12-character passwords and Argon2id. Accepted (as the user decided, SD-Q15).
2. Parallel overshoot: DD4 says the overshoot is bounded by requests in flight. With the 5 s bulkhead wait the in-flight number is larger than DD4 assumes. With 4 permits and 100 to 500 ms per hash, 20 to 160 hashes complete during one 5 s wait, so a burst of about 200 parallel requests (Tomcat pool size) all pass the gate before any failure is recorded, and several tens of guesses go through per key instead of 5. Not catastrophic but it breaks the stated numbers (AC-51 is sequential). Fix: re-check the counters after acquiring the permit and before verifying (F-03, RC-3). This costs one extra read, no new technology.
3. No per-account ceiling: guessing one account from many addresses is bounded only by the number of addresses (F-04).
4. Collapsed key when the proxy is not in the trusted list: every client has the proxy's address, so one attacker spends the 20 failures per 15 minutes for everyone (login DoS), and 10 registrations per hour site-wide. The design makes the secure default (empty list) the one that is unusable behind a proxy. Guard in RC-4.
5. Shared addresses: legitimate users behind one NAT or one IPv6 /64 share the 20-failure bucket and the 10-per-hour register bucket. An attacker on the same network can throttle all of them (including correct credentials, RL-6). The email+address key is not affected. Accepted; document it and make limits configurable (RL-8).
6. IPv6: /64 is the sensible prefix. An attacker with a /56 or /48 gets 256 or 65,536 times the budget. Not fixed by design; the alternative (/48 grouping) hurts innocent users more. Accepted.
- Verdict (v1.0): acceptable after RC-3 and RC-4, with 1, 5 and 6 as stated residuals. v2: RC-3 and RC-4 are applied (design DD4 step 7, 5.6, 5.12); overshoot is bounded by 4 per burst (RL-3). Item 3 is closed by the account limit (RL-14) at the price of N-1. See sections 16.4 and 17.

### 6.6 Client address spoofing (DD5, RL-11)

- Scenario: client sends `X-Forwarded-For` hoping the app uses it as the limiter key or log address. With an empty trusted list it is ignored (AC-92). With a trusted list, the right-to-left walk takes the first untrusted entry, which is the address the trusted proxy observed.
- Conditions: (1) the proxy overwrites `X-Forwarded-Proto` and appends (not forwards unchanged) to `X-Forwarded-For`, and the backend port is reachable only from the proxy (network policy), otherwise anyone can claim to be a trusted proxy by connecting directly if the trusted CIDR is wide (for example a whole pod or private range); (2) the trusted list contains exact proxy addresses or the narrowest CIDR possible; (3) the resolver never resolves names, caps the number of entries it walks, falls back to the socket address on any parse failure, and ignores `Forwarded`, `X-Real-IP`, `True-Client-IP` and similar headers (ST-13).
- Related: the same trust decision drives `X-Forwarded-Proto` for the HTTPS check. If a proxy forwards a client-supplied `X-Forwarded-Proto: https` on its plain-HTTP listener, the HTTPS check passes for plain HTTP. Devops requirement in section 8.5.
- Verdict: acceptable. Residual Low if the guards in RC-4 and the proxy requirements are met; Medium otherwise.

### 6.7 Timing

- Login unknown email versus wrong password: both do a lookup and one Argon2id verify inside the bulkhead (API-8a, AC-93). Early returns (400, 413, 415, 429) depend only on request shape and counters, which are uniform for known and unknown emails, so they do not reveal existence.
- Imperfection 1: the dummy hash uses the live parameters; real hashes use their stored parameters. After parameters are raised (and rehash-on-login is deferred, UD11), old accounts verify with different cost than the dummy, so timing separates old accounts from unknown emails. The design states that timing "stays comparable after any parameter change"; this is not true until accounts are rehashed (F-10). Fix: either implement rehash on successful login, or choose the dummy to match the most common stored parameter set, or document that parameter changes require a rehash plan.
- Imperfection 2: registration duplicate path (no hash) versus new path (hash) is a timing oracle, but D3 already exposes it by status.
- Imperfection 3: JIT warm-up and cache effects dominate small differences; no numeric tolerance is tested (SD-Q24). Accept. The reviewer checks the code path, not a stopwatch.
- Constant-time comparison: three places compare secrets: Argon2 hash verification (Spring's `Argon2PasswordEncoder` delegates to Bouncy Castle; I believe it uses a constant-time array comparison, verify at build time), JWT HMAC verification (Nimbus `MACVerifier`; I believe it uses a constant-time comparison, verify), and any code of ours that compares tokens or hashes. Our code must not compare secrets with `equals` or `Arrays.equals`; use `MessageDigest.isEqual` where a comparison is unavoidable. Static check ST-02.
- Verdict: acceptable, with F-10 as a required documentation or design correction.

### 6.8 DoS through Argon2 memory and the 503 concurrency limit

- Design: 64 MiB per hash, 4 concurrent hashes (about 256 MiB heap), wait 5 s, then 503 with `Retry-After` (UD9, API-C10).
- Attack 1 (cheap, one address): register one account (allowed, 10 an hour), then loop successful logins. Successes do not count toward any counter (RL-1, RL-10, AC-90 explicitly protect this), so a single client can keep all 4 permits busy at the hash rate (about 8 to 40 hashes a second). Every other user then waits and gets 503. This defeats the purpose of the limits. Severity High (F-01).
- Attack 2 (thread exhaustion): each waiting request holds a Tomcat thread for up to 5 s. At a few hundred requests a second, all 200 threads are blocked in the queue. `/api/auth/me` and static-less API calls then queue behind them, contradicting AC-97 ("`/me` is unaffected"). Severity High (F-02). Fix: short wait (about 1 s or less), a bounded waiting queue (reject immediately with 503 when full), and ideally a separate small executor or a connection limit in the proxy for the two hashing routes so `/me` has its own capacity.
- Attack 3 (distributed failures): each address gets 20 failed attempts and 10 registrations per window; a botnet or IPv6 prefix pool saturates the bulkhead regardless. Bounded only by the proxy-level controls (section 8.5). Residual Medium, accepted.
- Heap sizing: BC Argon2 allocates on the heap; at 4 x 64 MiB plus normal use the JVM needs a documented minimum heap and a container memory limit above it; an out-of-memory crash with a heap dump writes secrets to disk (F-16).
- Availability reality: the 503 limit protects memory, not availability. With RC-1 and RC-2 the residual is "a distributed attacker can make login return 503", which is the intended failure mode.
- Verdict (v1.0): not acceptable as designed; acceptable after RC-1 and RC-2. Residual Medium. v2: RC-1 and RC-2 are applied; the verdict is now "acceptable with conditions", see section 16.4. The numbers in this subsection (5 s wait, no ceiling) describe design v1.1 and are superseded by DD2 and DD4 of design v1.2.

### 6.9 Other residual risks I want recorded

- No MFA and no password change or reset (F-08): ASVS L2 as I read it, and NIST AAL2, expect more than a memorised secret alone. Requirements list MFA and recovery as non-goals, so this is a deliberate gap that needs an explicit owner statement for AC-72 (Q2).
- Email ownership is never proven (F-18): squatting and the inability of the real owner to recover.
- No pepper (design DD2): a DB-only leak gives salted Argon2id hashes. NIST SP 800-63B (revision 3, as I recall) recommends an additional secret-keyed step as a SHOULD; accepted by the design.
- Argon2id is not a NIST-approved password hash in revision 3 of SP 800-63B (PBKDF2 and Balloon are named, as I recall); it is the OWASP first choice and ASVS accepts it. If the organisation asserts strict NIST conformance, this needs a decision (Q2, AC-60 sign-off).
- Plain HTTP between proxy and app (F-13, Q4).
- Log retention and access control depend on a platform that does not exist (F-22).

---

## 7. Required security controls (summary by theme)

The details and tests are in section 8. The controls below are requirements on the stories the planner creates.

1. Fail-closed configuration: `require-https` default true, startup validation in dev and prod (RC-4).
2. Token handling: HS256 pinned, custom expiry, header-only, no logging, per-environment secret and `iss`/`aud`.
3. Password handling: NFKC, length-before-hash, Argon2id with floor, dummy verify, bulkhead with bounded queue (RC-2).
4. Rate limiting: three failure limits plus a separate ceiling on all hashing login attempts (RC-1), re-check after permit (RC-3), key hashing with a secret (F-17).
5. Logging: one auth event per LOG-1, masked email, no secrets, framework SQL exception logging silenced (RC-5), operational signals for abuse (RC-10).
6. Frontend: header-delivered CSP and the other headers (RC-8), no `localStorage`, no `dangerouslySetInnerHTML`, no source maps in production, no server HTML.
7. Transport and infrastructure: TLS at proxy, header rules, network policy, DB TLS and least privilege (RC-9), no management or docs endpoints.
8. Supply chain: lockfiles, scanning gates, pinned CI, secret scanning (section 8.5).

---

## 8. Security tests and acceptance checks per story

There are no stories yet. The planner maps each group below to the story that introduces the component. "Gate" means the story is not done until the check passes. Tests are named with the finding or control id so reviewers can trace them. All tests are deterministic (injected `Clock`, no sleeps). Where a check needs a human reviewer, it is marked R.

### 8.1 Token and JWT (story: token service and `/me`)

- ST-01 (gate) JWT negative matrix against `GET /api/auth/me`, each expecting 401 `UNAUTHENTICATED` with `WWW-Authenticate: Bearer` exactly and no `error=` text: `alg: none` (with and without signature); HS384 and HS512 signed with the real secret; RS256 header with HMAC signature; `alg` header missing or lower-case variants; empty third segment; extra or missing segments; altered payload; altered signature (flip the last character); another environment's key; `iss` or `aud` wrong or missing; `exp` missing; `iat` in the future; `exp` equal to now (invalid) and now minus 1 (invalid); `sub` not a UUID, `sub` of a deleted user; `kid`, `jku`, `x5u` and `crit` headers present (must not trigger any outbound request, assert with a network-denying test double); a 16 KiB token (header size limit applies); token in query string only; `Basic` scheme; `Bearer` with empty value; two `Authorization` headers.
- ST-02 (gate, R) Constant-time: static search (code review plus an ArchUnit or Semgrep rule) that no secret, hash or token is compared with `equals`, `==`, `Arrays.equals` or `String.compareTo`. Reviewer confirms in the library versions used that hash verification and HMAC verification use constant-time comparison (record the library and class in the PR).
- ST-03 (gate) Expiry boundary at T+0, +1, +1799, +1800, +1801 with a whole-second clock (AC-65), plus a skew case: `iat` one second ahead of the verifying clock is rejected (documents F-24).
- ST-04 (gate) The decoded token contains only `iss`, `aud`, `sub`, `iat`, `exp`, `jti` (R27, no email).
- ST-05 (gate) Startup refuses to boot, outside `test`, when `IDENTITY_JWT_SECRET` is missing, not base64, shorter than 32 bytes, all-identical bytes, or equal to the `.env.example` placeholder. The properties `toString` and the startup logs do not contain the secret (canary).
- ST-06 (gate) The `test` profile and its generated key exist only under `src/test`, not in the production artifact (inspect the built jar).
- ST-07 (gate) `/me` response headers: `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, no `Set-Cookie`, no `Access-Control-*`, no `Server`, no `X-Powered-By` (AC-85, AC-94, AC-59).

### 8.2 Frontend (story: frontend auth screens and guard)

- ST-30 (gate) Static checks: ESLint `react/no-danger` as error; a rule or CI grep forbids `localStorage`, `document.cookie`, `eval`, `new Function`, `innerHTML` in `src/`; token key is read and written only inside `tokenStore`.
- ST-31 (gate) The UI never renders a server-provided `error.message` or `fields[].message`; a mock returning `<img src=x onerror=...>` as a message shows only the local `messages.ts` wording. The email on `/account` is rendered as text (test with `a+b'&`@example.com`-style characters allowed by VAL-E8).
- ST-32 (gate) Token handling: after sign out, `sessionStorage` and `localStorage` hold no token and no email; the token never appears in any URL, `console` call, or TanStack Query cache; `Authorization` is sent only to relative `/api/` URLs (spy on `fetch`).
- ST-33 (gate) Password inputs allow paste, and carry the `autocomplete` values in FE-2.
- ST-34 (gate) `pageshow` with `persisted: true` after sign out shows no protected content (AC-43).
- ST-36 (gate) Production build: no `*.map` files in the served directory (or served only behind authentication), no inline `<script>` in `index.html`, no secrets in the bundle (grep for the configured secret canary and for `password`-like env names), no third-party origin in any asset URL.
- ST-37 (gate) Playwright against the built bundle behind the real proxy configuration: collect `securitypolicyviolation` events and `console` errors during register, login, account, sign out; expect zero. Inject a script element through the DOM in a test page and assert it is blocked by CSP.
- ST-38 (gate) Response headers on the document and assets served by the proxy: CSP (full header, section 9 text), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` (or `same-origin`), `Permissions-Policy` that denies unused features (camera, microphone, geolocation, payment), `X-Frame-Options: DENY` as legacy fallback, HSTS, and `Cache-Control: no-cache` for `index.html` (hashed assets may be long-lived). CSP must not be a `<meta>` tag.

### 8.3 Backend API, validation, input handling (stories: register, login, pipeline)

- ST-10 (gate) Parser abuse: deeply nested arrays or objects inside 16 KiB (for example 10,000 levels), a number with a huge exponent or 5,000 digits, a 16 KiB single string, duplicate keys, trailing tokens, BOM, UTF-16 body. Each returns a defined 4xx with the API-14 body, never a 5xx, a dropped connection, or a thread stuck. `ErrorBoundaryFilter` must catch `StackOverflowError` and other `Throwable` that is recoverable here, or the parser must enforce nesting limits (Jackson constraints verified at build time).
- ST-11 (gate) Unknown property names or values with surrogates and control characters (API-C11, AC-98). Resolve the spec and design disagreement first (F-09), then pin it with a test.
- ST-12 (gate) Argon2 floor: startup fails when memory below 19,456 KiB, iterations below 2, or parallelism below 1; the benchmark result (single verify between 100 and 500 ms on production-sized hardware) is attached to the PR (UD10). R.
- ST-14 (gate) Path and method matrix, every variant must reach either the intended handler with the intended auth rule or a JSON 401, 404 or 405 (never an HTML page, never a handler without authentication): `/api/auth/me/`, `/api/auth/me;x=1`, `/api/auth/ME`, `/api/auth//me`, `/api/auth/%6de`, `/api/auth/me%2f`, `/api/../actuator`, `/api/auth/me?token=...`, `X-HTTP-Method-Override` and `_method`, `OPTIONS`, `TRACE`, `HEAD`. Spring's `RequestRejectedException` responses must still carry the API-14 body and the two headers.
- ST-15 (gate) Deny by default: a request outside `/api` on the backend port returns 404 or 401 and never a static resource, the error whitelabel page, an Actuator endpoint, or a directory listing. `/actuator/*` other than health, `/v3/api-docs`, `/swagger-ui`, `/h2-console`, `/error` give 404 on the public port in `dev` and `prod` profiles (NFR-3). The management port responds only to health and shows no details.
- ST-16 (gate) Information leakage: force a DB outage, a constraint violation, a malformed body and a deserialisation failure; responses are exactly the generic bodies; response and log output contain no class name, SQL text, `Failing row`, or email.
- ST-17 (gate) SQL injection canaries (`' OR '1'='1`, `'; DROP TABLE identity_user;--`, a 254-character string of quotes) in the login email and in a valid-format register email (`'` is allowed in a local part): status as for any wrong credential, table intact, no error text. Static rule: no string-concatenated SQL in `identity` (JdbcClient and JPA use bound parameters only).
- ST-18 (gate) Registration race: two threads, same email, 50 repetitions: always one 201 and one 409, no 500, no duplicate row. Uppercase email insert fails the CHECK, duplicate fails the UNIQUE.
- ST-19 (gate) Log injection: login with email values containing `"`, `\`, `}`, ``, ``, U+0085, a 254-character string, `%s`, `${jndi:ldap://x}`; the emitted event remains one valid JSON line with a masked email, and no outbound lookup happens.
- ST-20 (gate, R) Password handling review: password never converted to a log argument, exception message, or `toString`; no `String.format` on request bodies; hashing happens after the length check; normalisation uses NFKC and `Locale.ROOT` only where case folding is used. Reviewer notes in PR.
- ST-35 (gate) Common-password list: the file loads, has at least 1,000 entries, and a checksum test pins the committed content. Report in the PR how many entries have 12 or more characters (see F-07).

### 8.4 Secrets, configuration, deployment inputs (stories: scaffold, config, devops)

- ST-21 (gate) `.gitignore` exists before the first code commit and covers `.env`, `*.pem`, `*.key`, build outputs, IDE files and `*.hprof`; a secret scanner (gitleaks or equivalent approved tool) runs as a pre-commit hook or CI step on the full history and on each PR; `.env.example` contains placeholders only (the JWT value is the instruction text, which must itself fail ST-05).
- ST-22 (gate) Profile safety: starting with no profile, or with an unknown profile, behaves as `prod` for transport and exposure rules (HTTPS required, OpenAPI off, only health exposed). `local` is the explicit opt-out. A test starts the application with no profile and asserts HTTPS_REQUIRED on plain HTTP and 404 on `/v3/api-docs`.
- ST-23 (gate) Startup guards: in `dev` and `prod`, start fails when `require-https=false`, when `trusted-proxies` is empty while `require-https=true`, when a trusted entry is `0.0.0.0/0`, `::/0`, or a prefix shorter than a configured minimum, when the DB URL lacks TLS (`sslmode=verify-full` or equivalent), when the DB user is a superuser or owner (if detectable), or when `management.endpoints.web.exposure.include` contains anything but `health`.
- ST-24 (gate) Container image check: non-root user, no `.env`, no secrets in layers or build args (scan with the approved tool), no `docker-compose.yml` secrets, no dev tooling or springdoc UI in the production artifact, JVM flags do not enable `HeapDumpOnOutOfMemoryError` into a world-readable path (or the path is a restricted volume treated as secret), no remote debug port.
- ST-25 (R) Runbook contains: secret rotation procedure (replace `IDENTITY_JWT_SECRET`, restart, all sessions end), where environment secrets are stored, who can read them, and the minimum heap and container memory for the 4 x 64 MiB bulkhead.
- ST-26 (gate, R) Proxy checks, performed against the real proxy configuration in dev: (a) plain HTTP to `/api/auth/*` is refused, not redirected, no body forwarded; (b) the proxy overwrites `X-Forwarded-Proto` and appends to `X-Forwarded-For`; a client-supplied `X-Forwarded-Proto: https` on the plain-HTTP port does not make the app accept HTTP; (c) only `/api/**` and static files are routed; 8080 and 8081 are not reachable from outside the proxy network; (d) TLS 1.2 or higher only, no weak ciphers, HSTS on all responses; (e) request body, header and time-to-first-byte timeouts and a per-address connection and request cap on `/api/auth/*`; (f) generic error pages, no version banner; a 413 from the proxy for oversized bodies is acceptable only if AC-49 is tested at the app level and the proxy limit is not smaller than 16 KiB plus headers; (g) access logs do not record query strings on `/api`, retention is 90 days or less for logs holding IPs.

### 8.5 Supply chain and CI (stories: scaffold, CI pipeline; owner devops with engineer)

CI platform and approved scanners are TBD (INT-4, SRC-1); the outcomes below are required, the tools are open (Q5).
- ST-40 (gate) Backend dependency scanning on every build and on a schedule, failing on High and Critical advisories with a dated, reviewed allow-list (OWASP Dependency-Check, OSV-Scanner, or equivalent). Gradle dependency verification (checksums or signatures) enabled and committed; versions pinned in the catalog. Direct dependencies to watch: Spring Boot and Security, Tomcat, Jackson, Nimbus JOSE+JWT, Bouncy Castle, PostgreSQL JDBC, Flyway, Hibernate.
- ST-41 (gate) Frontend: `npm ci` only, lockfile committed and reviewed, `npm audit --audit-level=high` (or equivalent) fails the build, install scripts disabled for dependencies unless allow-listed, Node pinned in `.nvmrc` and `engines`, no `latest` ranges.
- ST-42 (gate) Container and base image scan (Trivy, Grype or equivalent), base image pinned by digest, rebuilt on a schedule, SBOM (CycloneDX or SPDX) stored with the artifact.
- ST-43 (gate) Static analysis: SpotBugs with find-sec-bugs or Semgrep or CodeQL for Java; ESLint with a security plugin for TypeScript. New findings at High block the merge.
- ST-44 (gate, R) CI hygiene: third-party actions or plugins pinned by commit hash, minimal token permissions, secrets masked in logs and not exposed to pull requests from forks, protected main branch with required review, no deploy credential in the build job.
- ST-45 (R) A dependency-update process exists (Dependabot, Renovate or manual monthly) with an owner. OpenAPI generation tools (springdoc, `openapi-typescript`) are dev-time only and absent from the runtime classpath or disabled in `dev` and `prod`.

### 8.6 Rate limiting, address resolver, bulkhead (stories: rate limiter, resolver, hashing)

- ST-13 (gate) `ClientAddressResolver` table, including attack inputs: empty trusted list with changing `X-Forwarded-For`; trusted socket with a spoofed leftmost entry (`1.2.3.4, 203.0.113.7`); all-trusted chain; hostnames (`localhost`, `evil.example`) never resolved (assert no DNS call); entry with port, zone id (`fe80::1%eth0`), leading zeros, octal, hex, mixed IPv4-in-IPv6, over 100 entries, multiple header lines, header of 8 KB; `Forwarded`, `X-Real-IP`, `True-Client-IP`, `X-Originating-IP` ignored; IPv6 /64 grouping and IPv4-mapped (AC-99, AC-100). Garbage falls back to the socket address.
- ST-50 (gate) New ceiling (RC-1): N successful logins from one address within the window (above the configured ceiling) return 429, successes do not reduce the failure counters (keeps AC-90 for the failure counter), and the ceiling is configurable and keyed like the others.
- ST-51 (gate) Bounded wait (RC-2): with permits held, requests beyond the bounded queue get 503 immediately, requests in the queue get 503 within the configured short wait; while saturated, `GET /api/auth/me` for a valid token still returns 200 within a fixed deadline (this makes AC-97's "me is unaffected" true under thread pressure). Use a test with more concurrent callers than Tomcat max threads, or a reduced thread pool in the test profile.
- ST-52 (gate) Race (RC-3): fire K parallel wrong-password logins (K greater than the limit, with the hasher blocked, then released); after release the number of requests that reached credential verification is at most the limit plus a documented small bound, and the rest are 429.
- ST-53 (gate) Rate-limit keys: stored `key_hash` values cannot be recomputed without the server secret if HMAC is adopted (F-17); no raw email or address in `identity_rate_limit`; table size stays bounded after 100,000 requests with distinct emails and addresses (purge works, optional hard cap).
- ST-54 (gate) 503, 429, 403, 400 `MALFORMED_REQUEST` do not write auth events and do not change failure counters (as specified); a forged-token 401 on `/me` and bulkhead saturation produce the operational signals from RC-10 without secrets.
- ST-55 (gate) Dummy-hash path (F-10): unit test that the dummy hash and the verify parameters used for an existing user hash come from the same configuration after a parameter change, or that rehash-on-login exists. Reviewer records the decision.
- ST-56 (gate) Password list effectiveness (F-07): a test registers a set of obviously weak 12-character passwords (for example keyboard walks and common-word-plus-digits patterns the owners agree) and expects `COMMON_PASSWORD`; plus password equal to the email local part or the email is rejected (if adopted in the spec).

### 8.7 Logging (story: auth event logging, error handling)

- ST-60 (gate) Canary scan: run every scenario in section 9 of the spec with unique canary passwords, emails and tokens; capture all stdout and stderr of the application (root logger at default level and at DEBUG for `com.smallapp1`, Spring Security, Spring Web and Hibernate) and the DB container log; assert none of these appear: any canary password, any password hash, any issued token, any full email, and no `Failing row contains` text (AC-61, AC-63).
- ST-61 (gate) Forced duplicate race and forced constraint failure: the Hibernate and JDBC driver logs do not print the key detail (RC-5). This test fails today if `org.hibernate.engine.jdbc.spi.SqlExceptionHelper` is left at its default level (verify by running it).
- ST-62 (gate) One event per type, exact field set, masked email, UTC timestamp, full source IP, outcome and reason (AC-63); a registration 400, a 503 and a 403 create no auth event.
- ST-63 (R) Retention: deployment configuration or platform setting shows 90 days for auth events, logs holding IPs in proxy and DB follow a documented policy (AC-64). Until a platform exists the item is recorded as open, not as met (F-22).
- ST-64 (R) Access: list of roles that can read the logs and the DB, reviewed (LOG-7).

---

## 9. Proposed CSP and frontend headers (final text for NFR-10)

Delivered as HTTP response headers by the proxy on every frontend document and asset (not in a `<meta>` tag):

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; manifest-src 'self'
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
X-Frame-Options: DENY
Strict-Transport-Security: max-age=31536000
Cache-Control: no-cache            (for index.html only; hashed assets may be cached long)
```

Notes: the design's proposal is accepted with these edits. `style-src 'self'` forbids inline `style` attributes, which the design already knows (5.6). `img-src data:` can be dropped if no data-URI images are used (smaller exfiltration surface). Optional hardening to consider after v1: `require-trusted-types-for 'script'` once the bundle is verified compatible. Add `upgrade-insecure-requests` is not needed with HSTS. A report endpoint (`report-to`) is not recommended for v1 (new data flow). HSTS: `includeSubDomains` is not added because the host topology is unknown (Q4).

---

## 10. Findings and required changes

### 10.1 Findings list

v2 note: the status of every finding and required change after design v1.2 and spec v1.3 is in sections 16.2 and 16.3. The tables below are the v1.0 wording and are kept for traceability.

| ID | Severity | Finding | Where | Scenario and impact | Fix | Change type |
|---|---|---|---|---|---|---|
| F-01 | High | Successful logins are never counted, so one registered user can hold the hashing bulkhead busy | RL-1, RL-10, AC-90, DD2, DD4 | An attacker registers one account (10 per hour allowed), then loops valid logins from one address. All 4 permits stay busy; everyone else gets 503, including registration. Limits that exist for this case do not trigger. | Add a separate per-address ceiling over all login requests that reach credential verification (any outcome), configurable, higher than the failure limits (for example 60 per 15 minutes; value set by architect after the benchmark). Failure counters keep their current meaning. | Spec and design (RC-1) |
| F-02 | High | 5 s wait for a hash permit holds Tomcat threads, so `/me` and everything else stalls; contradicts AC-97 | DD2, 5.8, API-C10, AC-97 | A flood of 200 login requests blocks all worker threads for several seconds repeatedly. `/me` is not "unaffected". | Short wait (about 1 s or less), bounded waiting queue with immediate 503 when full, separate capacity for hashing routes (limit concurrent requests to these routes at filter level), proxy per-address connection cap. | Design (RC-2) |
| F-03 | Medium | Check-then-record race is wider than DD4 states because requests wait up to 5 s inside the bulkhead after passing the gate | DD4 accepted race | A burst of about 200 parallel guesses against one account passes the gate before any failure is recorded; tens of guesses succeed instead of 5. | Re-read the counters after acquiring the permit and before verifying, abort with 429 if blocked; failure upsert stays atomic. | Design (RC-3) |
| F-04 | Medium | No ceiling on failures per account independent of address | RL-3, RL-9 | A distributed attacker (botnet, IPv6 prefix pool) guesses one account at 5 per address per 15 minutes without limit. NIST SP 800-63B sets an upper bound on consecutive failures per account (100 in the revision I know; verify the value in the current text). | Decision needed (Q3): add a high per-email failure counter (for example 100 per 24 hours) that returns 429 even for correct credentials, accepting that it lets an attacker lock a known email for the window; or record a documented deviation as an accepted risk and add monitoring (RC-10). | Decision, then spec |
| F-05 | Medium | Insecure defaults: `require-https=false` when no profile is set; empty trusted-proxy list collapses all clients into one rate-limit key behind a proxy; no guard against `0.0.0.0/0` | 5.6, 5.11, DD5 | Prod started without the profile accepts plain HTTP credentials; or an operator "fixes" blanket 403s by disabling the check; or one attacker locks login for everyone. | Defaults fail closed (`require-https=true`; `local` opts out); startup validation per ST-23; document that behind a proxy the trusted list must name it. | Design (RC-4) |
| F-06 | Medium | Framework loggers still write email and failing-row detail | 5.9, AC-61, LOG-3 | A duplicate registration race or constraint error makes Hibernate's SQL exception logger print the PostgreSQL message (`Key (email)=(...)`, and for CHECK failures `Failing row contains (...)` including the hash). Full email and possibly the hash reach logs. 5.9 sets those loggers to WARN, which still prints it. | Set `org.hibernate.engine.jdbc.spi.SqlExceptionHelper` (and the PostgreSQL driver, HikariCP loggers) to OFF or an error-without-message appender; keep `SafeErrorLogger` as the only error output; add ST-60 and ST-61. Verify real logger names in the chosen versions. | Design (RC-5) |
| F-07 | Medium | The 10,000-entry common-password list is close to useless at a 12-character minimum | VAL-P5, SD-Q3, G7 | The spec itself notes entries under 12 characters are unreachable. Most weak but 12-plus-character passwords (word plus digits, keyboard walks) are not on a top-10k list, so VAL-P5 blocks very little (I could not count the 12-plus entries here; the engineer must measure, ST-35). Guessing is then limited only by the rate limit. | Use a list that covers 12-plus passwords (a larger public list filtered to 12 or more characters, bundled; no online API, which stays a non-goal) and add cheap context checks (password equals email, local part, or contains it). Record the number of effective entries. | Spec and design (RC-6) |
| F-08 | Medium | No MFA, no password change or reset: ASVS L2 and NIST AAL2 expect more than a single memorised secret | R28, requirements non-goals | A phished or guessed password gives full access and the user cannot rotate it. Without recovery, a forgotten password is a dead account. | Requires an explicit owner decision (Q2). Record in AC-72 as accepted gaps if accepted. | Decision |
| F-09 | Medium | Design v1.1 and spec v1.2 disagree | Design 5.2, 5.6, 5.8 versus API-C9, API-C11, API-C12, AC-62, AC-95 | (a) Design scans only known properties and treats U+0080 to U+009F as control characters; spec scans unknown names and values and excludes U+0080 to U+009F. (b) Design lets security rule 4 return 401 for anonymous unknown `/api` paths; spec says 404 for any undefined path (AC-95). (c) Design's transport filter covers `/api/**`; spec: only the three endpoints, unknown path returns 404 even over plain HTTP (AC-62). Disagreeing implementations produce either a bypass or failing tests. | Architect updates the design to spec v1.2 (spec wins, newer and user-approved); security review of (b): a uniform 401 for anonymous unknown paths leaks less, so I would accept proposing that to the spec author, but it is their call. | Design (RC-7) |
| F-10 | Low | Dummy-hash timing parity breaks after a parameter change because rehash-on-login is not in v1 | DD2, UD11 | After raising Argon2 parameters, old accounts and the dummy differ in cost; login timing separates existing from unknown emails. Registration already enumerates (D3), so impact is Low. | Correct the design statement; add rehash-on-login (preferred, small), or pick dummy parameters to match existing hashes, or require a documented rehash plan with any parameter change. | Design (RC-12) |
| F-11 | Medium | No operational signals and weak attribution | LOG-1, LOG-2, 5.9, 5.7 | No event for forged or invalid tokens on `/me`, for 503 saturation, or for sustained 429; no request id; success events have only a masked email (ambiguous for investigation). Attacks in section 6 would go unnoticed. | Add an operational logger (separate from `auth.events`, no secrets, rate-limited) or counters for: bulkhead saturation, `/me` 401 rate, 429 rate, duplicate registrations per address; add a request id to all events; consider the pseudonymous `user_id` on `registered` and `login_succeeded` (Q6; LOG-6 and R27 need the owner's view). Alerting thresholds are a devops task. AC-63 stays true (503 is not an auth event). | Spec and design (RC-10) |
| F-12 | Medium | Frontend document security is only a SHOULD and partly unspecified | NFR-10, SD-Q18, 5.6 | CSP not delivered as a header loses `frame-ancestors`; no `Referrer-Policy`, `Permissions-Policy`, HSTS on documents, source-map policy, or caching rule for `index.html`. Weakens the DD1 acceptance conditions. | Adopt section 9 text, upgrade NFR-10 to MUST for the header set, add ST-36 to ST-38. | Spec and design (RC-8) |
| F-13 | Medium | Transport and storage hardening for the database and internal hop unspecified | 5.6, 7.1, 5.11 | Plain HTTP from proxy to app carries passwords inside the network; DB connection may be unencrypted; one DB user for migrations and runtime; no statement-log rule; no backup encryption statement; pool size unspecified. | Require DB TLS with verification in dev and prod; separate migration and runtime users (runtime without DDL); `log_statement` none or ddl and no parameter logging; encrypted backups with restricted access; documented decision on proxy-to-app TLS (Q4); network policy so only the proxy reaches 8080 and 8081; pool size set below DB max connections. | Design (RC-9) and devops |
| F-14 | Low | Authorisation rules cover only `/api/**`; no explicit deny for the rest | 5.5 | A later static resource, error page or auto-configured endpoint outside `/api` becomes reachable without an explicit decision. | Add `anyRequest().denyAll()` for non-`/api` paths on the backend; path-variant tests (ST-14, ST-15). | Design (RC-13) |
| F-15 | Low | Parser hardening and slow requests not specified | 5.2 | Deep nesting, huge numbers, or slow bodies tie up threads or raise an Error that the boundary filter may not catch. | Set JSON read constraints (nesting depth, number length, string length), catch `Throwable` in the boundary filter where recovery is safe, Tomcat connection and read timeouts, proxy timeouts. ST-10. | Design (RC-14) |
| F-16 | Low | Heap and crash dumps would contain plain passwords and the JWT secret | DD2 (Bouncy Castle heap allocation, OOM risk) | An out-of-memory event with automatic heap dumps writes secrets to disk or an artifact store. | Disable automatic dumps, or write to a restricted volume with short retention and treat dumps as secret; document. ST-24. | Deployment |
| F-17 | Low | Rate-limit key hash is unsalted SHA-256 and the table has no hard cap | DD4 | Someone with DB read access can test candidate email and address pairs against `key_hash` for the window (15 min to 1 h of data); many distinct /64 prefixes grow the table. | Use HMAC-SHA-256 with a server-side key (derive from a separate secret, not the JWT secret); optional hard cap with oldest-first purge. | Design (minor) |
| F-18 | Low | Email ownership is never proven | R6, non-goals | Someone registers a victim's email first; the real owner gets 409 and cannot recover. Any future feature that trusts the email is unsafe. | Record as accepted; add a condition: no feature may treat the email as verified until verification exists. | Accepted risk |
| F-19 | Low | No `.gitignore`; secret handling relies on convention | UD3, 7.1 | `.env`, keys or dump files get committed on the first `git add .`. | Add `.gitignore` before code, secret scanning in CI and pre-commit, `.env.example` placeholders only (ST-21). Bind the local backend to `127.0.0.1` (`server.address`) so a developer laptop does not expose a plain-HTTP API on the LAN. | Engineer story |
| F-20 | High (until controls exist) | Supply chain and scanning gaps | DD1 item 4, design header "verify at build time" | A vulnerable or hijacked dependency (Spring, Nimbus, Bouncy Castle, npm package) is shipped; a malicious npm package becomes XSS and token theft (FE-S1). Only `npm audit` is mentioned. | Section 8.5 (ST-40 to ST-45). CI platform and scanner choice are open (Q5). | Stories, devops |
| F-21 | Info | Hash policy notes | DD2 | No pepper (NIST recommends an additional keyed step as SHOULD, as I recall); Argon2id is not on the NIST-approved list in SP 800-63B rev 3 (as I recall). Both are accepted by OWASP and ASVS practice. | Record in the AC-60 sign-off. | Accepted |
| F-22 | Medium | 90-day retention and log access rely on a platform that does not exist | UD2, LOG-5, AC-64 | Until it exists, R22 is not met in practice; logs holding full IPs and masked emails may be kept indefinitely or be readable widely. | Deployment gate before prod: platform, retention config, access list (ST-63, ST-64). Owner TBD. | Deployment |
| F-23 | Low | Resolver resource limits and trusted CIDR width | DD5 | Very long `X-Forwarded-For` or an overbroad trusted CIDR lets other workloads in the network spoof addresses. | Cap entries walked, require narrow CIDRs, ST-13 and ST-23. | Design (minor) |
| F-24 | Low | `iat <= now` with no skew can reject fresh tokens across instances | DD3 | If several instances have clocks that differ by a second, some tokens fail on another instance: intermittent 401. Availability only. | Accept for one instance; require NTP in deployment and test ST-03; do not add skew (SD-Q10). | Accepted |

### 10.2 Required changes (design or spec must change before implementation)

| ID | Applies to | Change | Closes |
|---|---|---|---|
| RC-1 | Spec section 5 (new row and a new rule next to RL-1), design DD4, AC-90, new AC | Add a per-address ceiling on all login requests that reach credential verification (any outcome, including success). Keep the failure counters and AC-90 semantics for failures. Make it configurable like RL-8. | F-01 |
| RC-2 | Design DD2 and 5.8, spec DD6 and API-C10, AC-97 | Replace "wait up to 5 s" with a short wait (about 1 s or less) and a bounded waiting queue with immediate 503; protect `/me` capacity explicitly and test it (ST-51). | F-02 |
| RC-3 | Design DD4 and 5.3 | Re-check the rate-limit counters after obtaining the permit and before credential verification; update the "accepted race" paragraph with the new bound. | F-03 |
| RC-4 | Design 5.6, 5.11; ST-22, ST-23 | `require-https` default true; `local` opts out; no-profile behaves as `prod`; startup guards for trusted proxies, DB TLS, management exposure. | F-05, F-23 |
| RC-5 | Design 5.9 | Silence Hibernate SQL exception and driver loggers; the only error logging path is `SafeErrorLogger`; add the log scan tests ST-60, ST-61. | F-06 |
| RC-6 | Spec VAL-P5, SD-Q3, G7; design 5.10 | Choose a password blocklist that is useful for passwords of 12 or more characters, and add the email-derived check; record the effective entry count. | F-07 |
| RC-7 | Design 5.2, 5.6, 5.8 (to match spec 1.2) | Align character check scope (unknown names and values, U+0080 to U+009F handling), unknown-path status (401 versus 404), and transport filter scope with API-C9, API-C11, API-C12. Spec author decides the unknown-path status. | F-09 |
| RC-8 | Spec NFR-10, SD-Q18; design 5.6 | Adopt the header set in section 9; NFR-10 becomes MUST; add source-map and caching rules. | F-12 |
| RC-9 | Design 5.6, 7.1, new deployment notes | DB TLS with verification, separate migration and runtime users, DB log settings, encrypted backups, network policy for 8080 and 8081, decision on proxy-to-app TLS. | F-13 |
| RC-10 | Spec LOG section (new item), design 5.9, 5.7 | Add operational signals (bulkhead saturation, `/me` 401 rate, 429 rate, duplicates) outside `auth.events`; add a request id to events; decide on `user_id` (Q6). Update AC-63 only to confirm 503 stays "not an auth event". | F-11, F-04 (monitoring) |
| RC-11 | Spec RL section | Decision on a per-account failure ceiling (Q3). If accepted, add a rule and AC; if rejected, record the deviation in AC-72. | F-04 |
| RC-12 | Design DD2 | Correct the "timing stays comparable after any parameter change" statement; adopt rehash-on-login, or specify the dummy parameter choice, or a documented rehash plan. Revisit UD11. | F-10 |
| RC-13 | Design 5.5 | Add explicit deny-by-default for non-`/api` paths and the path-variant tests. | F-14 |
| RC-14 | Design 5.2 | Add JSON read constraints, `Throwable` handling in the boundary filter, Tomcat and proxy timeouts. | F-15 |

Items that are not design or spec changes but deployment or story work: F-16, F-17 (minor design note), F-19, F-20, F-22, F-24.

---

## 11. ASVS L2 coverage (v1.0 statuses; v2 changes are in section 21)

Chapter names follow ASVS 4.0.x numbering (V2 Authentication, V3 Session Management, V4 Access Control, V5 Validation, Sanitization and Encoding, V7 Error Handling and Logging, V8 Data Protection, V9 Communications, V14 Configuration). ASVS 5.0 renumbers and regroups chapters; SD-Q20 asks for clause numbers from the published version, and I am not certain of exact clause numbers, so I give none. The reviewer maps each row to clauses of the version the owner confirms (Q2) before AC-72 is closed. Status: Met-by-design (the design or spec requires it; code not yet verified), Needs-test (design is silent or partial, a named test must prove it), Gap (control missing; see finding), Accepted (explicit accepted risk or out of scope by requirement).

### V2 Authentication

| Topic | Status | Evidence or finding |
|---|---|---|
| Password length minimum and maximum, long passphrases allowed (12 to 128) | Met-by-design | VAL-P3, VAL-P4, VAL-P6 |
| No composition rules, spaces allowed, no truncation, Unicode normalised | Met-by-design | VAL-P6, VAL-P7, AC-86, AC-87 |
| Paste and password managers allowed | Needs-test | ST-33 |
| Check against common or breached passwords | Gap | F-07 (list ineffective at 12 or more characters) |
| Password change and recovery | Accepted | Out of scope (requirements non-goals); F-08 |
| Multi-factor authentication | Accepted (needs owner statement) | F-08, Q2 |
| Password storage with approved slow salted hash, parameters adjustable | Met-by-design, Needs-test | DD2, ST-12; F-21 notes |
| Constant-time comparison of secrets | Needs-test | ST-02 |
| Anti-automation and brute-force throttling (per account and per address) | Gap (partial) | RL-1..RL-12 met; F-01, F-03, F-04 |
| Generic failure messages, no user enumeration at login | Met-by-design | API-7, API-8a, AC-34; timing nuance F-10 |
| Enumeration at registration | Accepted | D3, section 6.1 |
| Credentials only over TLS | Needs-test | NFR-4, API-C9, ST-26, F-05 |
| Default or test accounts, hard-coded credentials | Met-by-design | none exist; ST-21, ST-05 |
| Authentication events logged without secrets | Met-by-design, Needs-test | LOG-1..LOG-3, ST-60, ST-62 |
| Email verification and out-of-band checks | Accepted | out of scope; F-18 |

### V3 Session Management

| Topic | Status | Evidence or finding |
|---|---|---|
| Token is unguessable, signed, algorithm pinned | Met-by-design, Needs-test | DD3, ST-01 |
| Absolute lifetime enforced | Met-by-design | API-9, AC-65 |
| Idle timeout | Accepted | R23 (no idle timeout) |
| Logout invalidates the session server-side | Accepted | D5, section 6.2 |
| Token not exposed in URL | Met-by-design, Needs-test | API-12, ST-32 |
| Token storage protected from script access | Accepted (with conditions) | DD1, section 6.3, F-12 |
| Cookie attributes | Not applicable | no cookies (AC-23) |
| User can view and terminate other sessions | Accepted | out of scope (no refresh, no revocation) |
| Re-authentication for sensitive actions | Not applicable | none exist |
| New token on login, not reused | Met-by-design | new JWT with fresh `jti` per login |

### V4 Access Control

| Topic | Status | Evidence or finding |
|---|---|---|
| Deny by default, enforced server-side | Needs-test | 5.5, F-14, ST-14, ST-15 |
| Only the owner can read the email (no identifiers in requests) | Met-by-design | `/me` has no id parameter; `sub` from verified token (AC-71) |
| CSRF defences on state-changing requests | Met-by-design | no ambient credentials, JSON-only, no CORS (section 4.1 B6); re-assess if cookies |
| Directory listing, backup files, unexpected endpoints blocked | Needs-test | ST-15, ST-24 |
| Admin or management interfaces separated | Met-by-design, Needs-test | 5.7; ST-23, ST-26 |
| Role-based access | Not applicable | no roles |

### V5 Validation, Sanitization and Encoding

| Topic | Status | Evidence or finding |
|---|---|---|
| Server-side validation of every input, allow-list formats | Met-by-design | VAL-*, API-C*, VAL-G6 |
| Strict parsing, no duplicate keys, size limits | Met-by-design, Needs-test | API-C3, API-C7, ST-10; F-15 |
| Unicode handling: normalisation, surrogates, control characters | Met-by-design, Needs-test | VAL-P6, API-C11, ST-11; F-09 |
| Injection (SQL) prevention | Met-by-design, Needs-test | DD12; ST-17 |
| Output encoding in the UI | Met-by-design, Needs-test | React text rendering, ST-30, ST-31 |
| Log injection | Needs-test | 5.9 masker, ST-19 |
| Content type enforcement | Met-by-design | API-C2 |
| SSRF, deserialisation of untrusted data | Met-by-design (no outbound calls, no polymorphic typing) | ST-01 (`jku` no fetch); verify no default typing in Jackson |

### V7 Error Handling and Logging

| Topic | Status | Evidence or finding |
|---|---|---|
| Generic errors, no stack traces or internals | Met-by-design, Needs-test | API-15, 5.8, ST-16 |
| No secrets or full personal data in logs | Gap (partial) | LOG-3 met; F-06; ST-60 |
| Security events logged (auth success and failure, throttle) | Met-by-design | LOG-1, LOG-2 |
| Access-control and token failures, abuse signals logged | Gap | F-11 |
| Log integrity, time sync, central collection | Gap (platform TBD) | F-22 |
| Retention and access control on logs | Gap (platform TBD) | F-22, ST-63, ST-64 |
| Fail closed on errors | Met-by-design | DD4, 5.3 (500 on DB failure; no fail-open limiter) |

### V8 Data Protection

| Topic | Status | Evidence or finding |
|---|---|---|
| Sensitive data classified and minimised | Met-by-design | NFR-6, R27, D13 |
| Responses not cached | Met-by-design | API-C5, AC-85 |
| No sensitive data in URLs or query strings | Met-by-design | API-12 |
| Sensitive data in browser storage limited and cleared | Accepted (with conditions) | DD1, FE-14, section 6.3 |
| Sensitive data in logs and dumps | Gap (partial) | F-06, F-16 |
| Backups, encryption at rest, erasure | Gap (deployment, TBD) | F-13; no erasure feature (out of scope) |
| Client-side leakage (autocomplete, referrer, third parties) | Needs-test | FE-2, ST-32, ST-38 |

### V9 Communications

| Topic | Status | Evidence or finding |
|---|---|---|
| TLS for all client connections, HTTP refused for credentials | Met-by-design, Needs-test | NFR-4, API-C9, ST-26 |
| Strong TLS versions and ciphers | Needs-test | proxy (deployment), ST-26 |
| HSTS | Met-by-design, Needs-test | NFR-4; frontend documents F-12 |
| TLS between proxy and app | Gap (decision) | F-13, Q4 |
| TLS to the database with verification | Gap | F-13, RC-9 |
| Trust of forwarded headers | Met-by-design, Needs-test | DD5, ST-13, ST-26 |

### V14 Configuration

| Topic | Status | Evidence or finding |
|---|---|---|
| Secure defaults, environment separation, no fail-open on missing profile | Gap | F-05 |
| Secrets not in source or images, rotated | Needs-test | UD3, ST-05, ST-21, ST-24; F-19 |
| Dependencies scanned, pinned, updated | Gap | F-20, ST-40 to ST-45 |
| Build integrity and CI hygiene | Gap | F-20, ST-44 |
| Security headers on API responses | Met-by-design, Needs-test | API-C5, 5.6, ST-07 |
| Security headers on frontend documents | Gap | F-12, section 9 |
| No debug or diagnostic endpoints, banner removal | Met-by-design, Needs-test | 5.7, NFR-3, AC-59, ST-15 |
| HTTP method restrictions | Met-by-design, Needs-test | API-C4, ST-14 |
| Unintended exposure (source maps, dotfiles, docs UI) | Needs-test | ST-15, ST-36 |

---

## 12. Residual risk summary (after required changes are applied)

| Area | Residual | Rating |
|---|---|---|
| Phishing and credential reuse, no MFA | accepted gap pending owner (Q2) | Medium |
| Distributed guessing and registration spam from many addresses or IPv6 prefixes | bounded per key only; proxy caps and monitoring | Medium |
| Token theft by XSS or malicious package for up to 30 minutes | accepted with conditions, re-open triggers in 6.2 and 6.3 | Medium (grows with scope) |
| Email enumeration at registration | accepted (D3) | Medium (privacy), Low impact |
| HS256 secret exposure through the deployment platform | depends on deployment secret handling | Medium |
| DoS: attacker with many addresses causes 503 on login | intended failure mode after RC-1, RC-2 | Medium |
| Shared-address lockouts | documented trade-off | Low-Medium |
| Plain-HTTP inside the network, backups, log platform | open until Q4, Q6, Q8 | Medium until decided |
| Everything else | closed by the controls in section 8 once verified | Low |

---

## 13. Open questions (v1.0, all closed in v2)

v2: Q1 to Q10 are closed by the user as UD13 to UD22 (section 15). Open questions at v2: none. The list below is kept as history.

The user cannot be asked interactively; the parent agent should relay these.

1. Q1 Who owns and may sign off the accepted risks in section 6 (D3, D5, DD1, DD3, DD4, DD5, no MFA)? `CLAUDE.md` "who approves releases" is TODO and no owner is recorded.
2. Q2 Is a single memorised secret without MFA, password change and recovery acceptable against "ASVS L2" (R28), and which ASVS version (4.0.3 or 5.0) is the reference for clause numbers in AC-72? If strict NIST conformance is meant, is Argon2id without a pepper acceptable (F-21)?
3. Q3 Per-account failure ceiling (F-04, RC-11): add one (accepting that an attacker can lock a known email for the window), or accept the deviation with monitoring only? Suggested threshold if added: about 100 failures per 24 hours.
4. Q4 Hosting and proxy: which reverse proxy or ingress, is the proxy-to-app hop plain HTTP in a trusted network or must it be TLS, can the platform inject secrets from a secret store rather than plain environment variables, and what are the proxy and app addresses for the trusted list? (`architecture-context.md` s.2 and s.6 are TBD.)
5. Q5 CI/CD platform and approved scanners (INT-4, SRC-1 TBD): which dependency, container, secret and static-analysis tools are allowed or banned (s.3 "Not allowed" is TBD)?
6. Q6 Log platform, who may read auth logs and proxy logs, how retention is enforced, and may `user_id` (UUID) and a request id be added to events (LOG-6 and R27 limit personal data)?
7. Q7 Password blocklist source: may a larger public or breached-password list be bundled (licence, size), and should it be filtered to 12 or more characters (F-07, RC-6)?
8. Q8 Database operations: backup encryption and retention, who may access production data, and is there any erasure expectation despite account deletion being out of scope (D13 says "GDPR-style")?
9. Q9 Confirm that no protected feature beyond "show my email" will be added on this token without revisiting DD1 and D5 (the acceptance of sections 6.2 and 6.3 depends on it).
10. Q10 Confirm dev and prod use different `IDENTITY_JWT_SECRET` values and different `iss` and `aud` values (section 6.4).

---

## 14. Hand-off

- Planner: create stories for RC-1 to RC-14 only after the architect and spec author apply them, and attach the ST ids in section 8 as acceptance checks on the story that builds each component. Suggested story themes: repository scaffold with `.gitignore`, secret scanning and CI scanners; configuration and fail-closed profile; request pipeline and parsing; registration; login with bulkhead and limiter; token service and `/me`; frontend auth and guard; frontend serving headers and proxy; logging and operational signals; deployment (proxy, DB TLS, secrets, retention).
- Engineer and reviewer: act on the "gate" checks per story; items marked R are reviewer sign-offs recorded in the PR. Blockers for implementation start: RC-1 to RC-5, RC-7 (they change designed behaviour).
- After build: run the "security review of a change" procedure on the diff and append findings below this line.

---

# Version 2.0 additions

Sections 15 to 22 were added in v2. They supersede the v1.0 verdicts where they differ.
Reference docs are unchanged since v1.0 (still PLACEHOLDER; the TBD list in section 0 still applies). The CI/CD platform (INT-4) and the log platform remain TBD, which the user handled by decision (UD18, UD19) and by deployment gates, not by filling the reference files.

## 15. User decisions UD13 to UD22 (risk owner: the user)

The user is the risk owner (UD13). `CLAUDE.md` still says "who approves releases: TODO" and the design records it as "not applicable" (D12), so there is no second approver. Every decision below is "decided: user-delegated sample default". That is an acceptance for a sample project, not an organisational sign-off. If the project becomes a real service, items 15.2 and 15.3 must be re-accepted by an organisational owner.

### 15.1 Decisions recorded

| UD | Closes (v1.0) | Decision of the risk owner | Threat model effect |
|---|---|---|---|
| UD13 | Q1 | The user is the risk owner and accepts the risks in design 11.1 and the deviations in 11.2. | Accepted risks in section 16.4 are owned. No separate approver exists. |
| UD14 | Q2 | MFA, password change and recovery, email verification, server-side revocation, idle timeout, pepper and NIST Argon2id listing are scoped-out deviations; ASVS 4.0.3 chapter names are the reference. | F-08, F-21 accepted. ASVS table (section 21) records them as Accepted. AC-72 text is in spec NFR-7. |
| UD15 | Q3 | Add a per-account ceiling: 100 failures per normalised email per 24 hours, 429 with `Retry-After`, targeted-throttling trade-off accepted. | RC-11 applied; new threat N-1. |
| UD16 | Q4 | Generic proxy; proxy-to-app hop is plain HTTP on a private network; secrets from environment variables; trusted proxies configurable. | F-13 hop accepted with conditions (network policy). |
| UD17 | Q9 (part) | Re-open triggers are those of UD22. | Section 16.4 re-open triggers. |
| UD18 | Q5 | CI platform TBD; local build tasks for dependency scanning and secret scan (design 9.5). | F-20 mitigated locally; CI hygiene remains a gate. |
| UD19 | Q6 | Stdout logs; `user_id` and `request_id` added to events; platform and retention are a deployment task. | RC-10 applied; new threat N-5; F-22 stays a gate. |
| UD20 | Q7 | Larger breached-password list filtered to 12 or more characters, plus the email-derived check. | RC-6 applied; new threat N-4. |
| UD21 | Q8 | Encrypted backups; no erasure feature. | F-13 backup part accepted; erasure listed as scoped-out. |
| UD22 | Q9, Q10 | The protected page stays "show my email" only until DD1 and D5 are revisited; distinct secret, `iss` and `aud` per environment. | Conditions of 6.2 and 6.3 become spec rules (FE-10, NFR-7); section 6.4 conditions applied (DD3). |

### 15.2 Conditions the acceptance depends on

1. UD22: no feature beyond "show my email" on this token without revisiting DD1 and D5.
2. Single-user ownership of risk is valid only while the app is a sample (up to 1,000 users, no sensitive data). A growth beyond NFR-8 or any real personal data reopens D3, D5, DD1, UD16 and UD19.
3. The deployment gates in section 19.3 are met before the first prod release (log platform and retention, proxy, network policy, DB hardening, secrets, CI hygiene).

## 16. Re-review of findings, required changes and accepted risks

### 16.1 Status vocabulary

- Resolved: design v1.2 or spec v1.3 now contains a control that answers the finding. Verification by the named tests is still required when the code exists.
- Mitigated: a control exists but part of the risk or part of the work remains (named in the table).
- Accepted with conditions: the user accepted the residual risk (UD13); the conditions must hold.
- Still open: no sufficient control; a story or deployment gate is needed.

### 16.2 Findings F-01 to F-24

| ID | v1.0 severity | v2 status | Resolving item | v2 note |
|---|---|---|---|---|
| F-01 successful logins uncounted | High | Resolved | Spec RL-13, SD-Q34, AC-105; design DD4 scope `login_verify_ip` (60 per 15 min, any outcome incl. 503), login step 4 | AC-90 still true for failure counters. Default 60 is reviewed after the Argon2 benchmark (UD10). New residuals N-3. |
| F-02 5 s wait exhausts threads | High | Resolved | Spec API-C10, SD-Q37, AC-97; design DD2 hashing capacity (4 permits, 8 waiting, 1 s, `Retry-After` 2, at most 12 hashing threads of 200), 5.11 | `/me` shares the DB pool with login (N-3); test ST-72. |
| F-03 check/record race | Medium | Resolved (bounded) | Design DD4 "re-check after the permit", login step 7; spec RL-3 (overshoot at most 4) | Bound is 4 per burst, not zero. Design releases the permit (step 8) before recording the failure (step 9), so the bound can be exceeded by a few in a tiny window (N-9, H-3). |
| F-04 no per-account cap | Medium | Resolved, trade-off accepted | Spec RL-14, SD-Q35, AC-104, AC-106, AC-107; design DD4 scope `login_email`, UD15 | Creates N-1. |
| F-05 insecure defaults | Medium | Resolved | Spec NFR-4, NFR-11, SD-Q41, AC-109; design 5.6, 5.11, 5.12 | Profile-name exemption for `local` and `test` (N-7, H-1). |
| F-06 framework logs leak | Medium | Resolved (design); verify by test | Design 5.9 (SqlExceptionHelper OFF, `org.postgresql` OFF, Hikari at ERROR, logback catch-all filter), ST-60, ST-61 | The catch-all only drops events with an SQLException in the throwable chain; a message string built from `getMessage()` is not caught, hence the canary tests. |
| F-07 blocklist ineffective at 12 | Medium | Mitigated | Spec VAL-P5, VAL-P8, SD-Q38, SD-Q39, AC-8, AC-103, AC-112; design 5.10, DD9 | Effectiveness unproven until the entry count of 12-plus entries is measured at build (ST-35, ST-56). New residual N-4. |
| F-08 no MFA, change, reset | Medium | Accepted with conditions | UD14, design 11.2, spec NFR-7, AC-72 | Re-open triggers in design 11.2. |
| F-09 design/spec drift | Medium | Resolved | Design 5.2 (names and unknown values scanned; U+0080 to U+009F not covered), 5.5 (404 for any undefined `/api` path, rule 5 denyAll), 5.2 SecureTransportFilter scope (three paths only), 5.8 | A new drift exists on parser limits (SI-1). |
| F-10 dummy-hash timing | Low | Accepted with conditions | Design DD2 dummy-verification bullet (claim corrected), 11.1 item 13; spec NFR-5, SD-Q43, AC-93 | Condition: a parameter change needs a rehash or forced-reset plan in the deploy note. |
| F-11 no operational signals | Medium | Mitigated | Spec LOG-2 (`request_id`, `user_id`), LOG-8, AC-108, AC-111; design 5.9 `auth.ops` | Detection depends on alert thresholds, which are a deployment task (gate G6). New residual N-5, N-6. |
| F-12 frontend headers | Medium | Resolved (design/spec); verify at deploy | Spec NFR-10 (MUST), SD-Q40, AC-102; design 5.6 header block, source maps off | Delivered by the proxy; ST-26, ST-37, ST-38. |
| F-13 DB, internal hop, backups | Medium | Resolved except the hop and the backups, which are accepted | Spec NFR-13, SD-Q42, AC-110; design 5.4, 5.12 (`verify-full`, non-superuser runtime user, two users), 5.6; UD16, UD21 | Plain HTTP hop accepted (UD16) on a private network that only the proxy can reach. Encrypted backups required by NFR-13 and AC-110 (deployment review). |
| F-14 deny by default | Low | Resolved | Design 5.5 rules 4 and 5, `spring.web.resources.add-mappings=false`, request-rejected handler, ST-14, ST-15 | |
| F-15 parser and slow requests | Low | Mitigated | Design 5.2 parser limits, `StackOverflowError` catch, Tomcat timeouts, ST-10 | Limits are not in the spec (SI-1). |
| F-16 heap dumps | Low | Resolved (design); verify at deploy | Design 5.9 (no automatic dump, `ExitOnOutOfMemoryError`), 12.3, ST-24 | |
| F-17 rate-limit key hash | Low | Resolved | Design DD4 key hashing (HMAC-SHA-256 under `IDENTITY_RATE_LIMIT_KEY`), 5.4, 5.11, 5.12 | New residual N-2. |
| F-18 email squatting | Low | Accepted with conditions | Design 11.1 item 14, 11.2; condition: no feature trusts the email until verification exists | |
| F-19 no `.gitignore` | Low | Still open (story) | Design 7.1, 9.5, 12.3 "Engineer: `.gitignore` before the first commit"; ST-21 | Checked at re-review: `/Users/s.pokuri/smallapp1` still has no `.gitignore`. Closes when the file exists with the entries of ST-21. Local backend bind to loopback is in design 5.6. |
| F-20 supply chain | High until controls | Mitigated; CI part still open (gate) | UD18, design 9.5 (local Dependency-Check, `npm audit`, secret scan), ST-40 to ST-45 | CI hygiene (pinned actions, minimal permissions, protected branch) waits for the CI platform (INT-4 TBD): gate G5. Severity falls to Medium. |
| F-21 hash policy notes | Info | Accepted | UD14, design DD2, 11.2 | |
| F-22 log retention and access | Medium | Accepted with conditions (gate before prod) | UD2, UD19, spec LOG-5, SD-Q44, AC-64; design 5.9, 12.3 | R22 retention is not met until a platform exists; gate G6. |
| F-23 resolver limits, wide CIDR | Low | Resolved (minimum prefix is loose) | Design DD5 (32-entry cap, strict parser, ignored headers), 5.11 minimum prefix, 5.12 | Default minimum prefix /16 (IPv4) is wide; H-4. |
| F-24 clock skew | Low | Accepted | Design DD3 (NTP requirement), 12.3 | |

### 16.3 Required changes RC-1 to RC-14

| RC | v2 status | Applied in (design v1.2 / spec v1.3) | Check |
|---|---|---|---|
| RC-1 | Applied | DD4 `login_verify_ip`, 5.3 login step 4, 12.2 S1 to S3 / RL-13, RL-3, SD-Q34, AC-105 | Matches the intent. |
| RC-2 | Applied | DD2 hashing capacity, 5.3, 5.8 (503), 5.11 / API-C10, SD-Q37, AC-97 | Matches. 4 + 8 = 12 threads of 200. |
| RC-3 | Applied | DD4 re-check, login step 7 / RL-3 note | Bound 4; see H-3 for the permit-release order. |
| RC-4 | Applied | 5.6, 5.11, 5.12 / NFR-4, NFR-11, SD-Q41, AC-109 | See N-7 (profile-name exemption). |
| RC-5 | Applied | 5.9 framework and error logging / AC-61, AC-63 | Verified by ST-60, ST-61 once code exists. |
| RC-6 | Applied | DD9, 5.10 / VAL-P5, VAL-P8, SD-Q38, SD-Q39 | Effective entry count to be measured (build gate). |
| RC-7 | Applied | 5.2, 5.5, 5.6, 5.8, DD13 / API-C9, API-C11, API-C12 | Aligned with spec; verified by reading both. |
| RC-8 | Applied | 5.6 header block, 6.7 / NFR-10, SD-Q40, AC-102 | Header values identical to section 9 of this file. |
| RC-9 | Applied | 5.4, 5.12, 7.1, 12.3 / NFR-13, SD-Q42, AC-110 | Deployment review. |
| RC-10 | Applied | 5.9, 12.2 S10 to S12 / LOG-2, LOG-6, LOG-8, SD-Q36, AC-108, AC-111 | Alert thresholds deferred (G6). |
| RC-11 | Applied | DD4 `login_email`, UD15 / RL-14, SD-Q35, AC-104, AC-106, AC-107 | Creates N-1. |
| RC-12 | Applied | DD2 dummy verification, 11.1 item 13 / NFR-5, SD-Q43, AC-93 | |
| RC-13 | Applied | 5.5 rule 5, 5.7 / AC-95 | |
| RC-14 | Applied in design only | 5.2 parser limits (nesting 10, number length 20, string 16,384, name 256), timeouts, `StackOverflowError` | Spec does not state the limits (SI-1). |

### 16.4 Re-evaluation of the accepted risks and the DoS conclusion

| Risk | v1.0 verdict | v2 verdict | What changed or must still hold |
|---|---|---|---|
| D3 email enumeration (6.1) | Acceptable | Accepted with conditions (UD13) | Condition 2 (a signal exists) is met by LOG-8 `duplicate_registrations` and `rate_limited` with `limit_register_ip`; alert thresholds still deployment (G6). Condition 3 now a spec rule (FE-10, NFR-7). Residual Medium (privacy), unchanged. |
| D5 no revocation (6.2) | Acceptable with condition | Accepted with conditions | Conditions (1) and (3) are in spec NFR-7 and FE-10; operator rotation procedure is a runbook item (ST-25). Residual Medium-Low now. |
| DD1 sessionStorage (6.3) | Acceptable if F-12, F-20 done | Accepted with conditions | F-12 resolved (NFR-10 MUST). F-20 only mitigated: a malicious or compromised npm package is the main route to XSS, and CI hygiene is still pending (G5). Residual Medium. |
| DD3 HS256 secret (6.4) | Acceptable | Accepted with conditions | My additions applied (design DD3: per-environment `iss`, `aud`, secret; weak-value guard; `_FILE` option; rotation runbook). New second secret `IDENTITY_RATE_LIMIT_KEY` has the same handling (N-2). Residual Medium. |
| DD4 fixed-window burst (6.5) | Acceptable after RC-3, RC-4 | Accepted with conditions | Burst: unchanged. Overshoot: now at most 4 per burst (H-3 makes the bound exact). Per-account guess budget: now 100 per 24 h from all addresses. Shared-address lockout (items 5 and 6) unchanged; ceiling of 60 adds a second shared bucket per NAT. |
| DD5 address spoofing (6.6) | Acceptable | Accepted with conditions | Guards added (non-empty trusted list when HTTPS required, no `0.0.0.0/0`, minimum prefix, 32-entry cap). Remaining condition: exact proxy addresses and network policy (G3). Residual Low. |
| Timing (6.7) | Acceptable | Accepted with conditions | Claim corrected; parameter change needs a rehash plan (NFR-5). |
| DoS via Argon2 memory and 503 (6.8) | Not acceptable as designed | Acceptable with conditions | See below. |

DoS re-evaluation. Closed: the single-address, single-account loop (F-01) is stopped at 60 verifications per address key per 15 minutes; thread exhaustion (F-02) is stopped because at most 12 request threads can be in the hashing path and a full queue answers 503 at once, which frees the thread. Sustained saturation now needs total verifications of roughly (hash throughput) x 900 s across all address keys. With 4 permits and 100 to 500 ms per hash, throughput is about 8 to 40 hashes per second, which is 7,200 to 36,000 hashes per 15 minutes, so about 120 to 600 distinct address keys at the ceiling of 60 (estimate from the design numbers; the real figure comes from the benchmark). That is a distributed attack, bounded by the number of IPv4 addresses or IPv6 /64 prefixes the attacker controls, and its visible effect is the intended one (503 on login and register; `/me` and the rest of the API keep working).
Conditions: (1) the benchmark (UD10) confirms the ceiling default of 60 and the 4-permit capacity, and both are recorded in the deploy note; (2) the proxy caps connections and requests per address on `/api/auth/*` (G3); (3) JVM heap covers 4 x 64 MiB hashing, the password list (N-4) and normal use, with `ExitOnOutOfMemoryError` and automatic restart; (4) the `hash_capacity_saturated` signal is wired to an alert (G6); (5) `/me` stays independent of the hashing path and its DB access cannot be starved by login traffic (ST-72).
Residual risk: Medium-Low. Verdict: acceptable with conditions.

## 17. New threats introduced by design v1.2 and spec v1.3

Rating: L = likelihood, I = impact. All are Medium or lower.

| ID | STRIDE | Component | Threat | L | I | Mitigation in v1.2/v1.3 | Residual and verdict |
|---|---|---|---|---|---|---|---|
| N-1 | D | Rate limiter, identity | Targeted throttling of a known account (RL-14). Anyone who knows an email can make 100 failed logins and block that account for the rest of a fixed 24 h window, even for the correct password, from every address. A single address can do it in about 5 hours (5 per email and address per 15 minutes), and repeat every 24 h with about 100 requests a day; a distributed attacker does it in minutes. There is no recovery path or manual unlock (RL-7). The victim's own successful login before the 100th failure resets the counter. | M | M (one account at a time; no data loss) | Temporary, fixed length, costs 100 attempts, unknown emails counted alike (no enumeration), configurable limit, signal `rate_limited` with reason `limit_login_email` (LOG-8), throttle event with masked email (LOG-2), UI states the wait in hours (FE-17). | Medium. Accepted with conditions (UD15). Conditions: monitoring of `limit_login_email`; runbook entry on how to clear a block (wait, or rotate `IDENTITY_RATE_LIMIT_KEY`, which resets every counter and is therefore a blunt tool; add to ST-25); the limit stays configurable; revisit when a feature makes account availability important. Not an enumeration oracle (verified: unknown and known emails are counted and answered identically, ST-70). |
| N-2 | I, T | Rate-limit key and table | `IDENTITY_RATE_LIMIT_KEY` (second secret). (a) A DB reader who also has the key can test candidate email and address pairs against `key_hash` for up to 24 h of rows. (b) Instances configured with different keys silently compute different hashes: each instance enforces its own counters (N times the budget) and success resets miss the other instance's rows. (c) Rotation or loss resets all counters and account blocks (an insider with deploy rights can clear limits). (d) A missing or weak key. | L | L to M | Distinct from the JWT secret and checked at startup (identical bytes, repeating pattern, placeholder, length 32 bytes, differs from the JWT secret: design 5.12); same handling rules as DD3; fail to start if missing outside `test`. | Low. Accepted with conditions: same key on every instance (deploy note); H-2 (key-check row) is a cheap addition. |
| N-3 | D | Bulkhead queue, DB pool | (a) The 8-slot queue and 1 s wait mean a distributed flood turns legitimate logins and registrations into 503 with no fairness between callers. (b) `login_verify_ip` counts 503 results, so a legitimate user who presses "Sign in" repeatedly during an attack spends the 60-per-15-minutes budget and then sees 429 "Too many attempts" for up to 15 minutes. (c) `/me` has no thread or permit competition, but it shares the HikariCP pool (10) with every login request, each of which does about four reads, up to four upserts and three re-check reads; a flood of 200 threads before the queue could delay `/me` DB access. | M | M | 503 returns immediately when the queue is full and frees the thread; frontend shows the wait (FE-21) and does not retry automatically; spec AC-97 requires `/me` 200 within 1 s under saturation. | Low-Medium. Accepted with conditions: ST-72 runs `/me` under saturation with the real pool; set `connection-timeout` on Hikari well below 30 s (for example 2 s) so a starved request fails fast; the 503 and 429 messages stay different (FE-21 vs FE-17). |
| N-4 | T, D, I | Larger blocklist (VAL-P5, VAL-P8, build script) | (a) Provenance and licence of the bundled list, a build step that downloads data (tampering, availability). (b) Heap and startup cost: a million-entry `Set<String>` can take on the order of 100 MB (my estimate; the design says a few to tens of MB, to be measured) next to 4 x 64 MiB of hashing; an out-of-memory event crashes the process (`ExitOnOutOfMemoryError`). (c) Effectiveness is unproven until the 12-plus count is measured. (d) VAL-P8 reveals only that the submitted password contains the submitted email; it uses no other user's data, so it is not an oracle. (e) Usability: rejection of passwords that contain a 4-plus-character local part. | M | L to M | Pinned upstream version and SHA-256, filtered file committed with `SOURCE.md`, minimum-entry guard at startup, checksum test, count recorded in the PR (design 5.10, ST-35, ST-56); CI should not download. | Low. Mitigated; build gate: measured count, measured heap and startup time recorded; heap sizing includes the list (G4). |
| N-5 | I | Logs (`request_id`, `user_id`, `auth.ops`) | `user_id` is a stable pseudonymous identifier. Together with full source IP and masked email in the same log line it allows behaviour tracking across 90 days and, with a DB join, full identification. No erasure feature exists (UD21). A client-supplied request id could forge or correlate events if accepted. | L | L to M | Server-generated `request_id` only (client header ignored, AC-111); `user_id` absent for unknown-email failures and throttles without account (design 5.9, so logs do not reveal to a log reader which unknown emails exist beyond what masked email shows); signals carry no personal data (LOG-8); LOG-7 no endpoint exposes logs. | Low. Accepted with conditions (UD19): log platform access list reviewed (G6); `user_id` never returned to clients; never placed in URLs. |
| N-6 | R, D | Operational signals (`auth.ops`) | Detection depends on alert thresholds that do not exist yet; the signals are per instance and aggregated per reason, so they show that an account block happened but not which account; an attacker can create background noise to cause alert fatigue; at most one line per signal per 10 s limits log flooding (good). | M | L | LOG-8, AC-108. | Low. Gate G6: thresholds and an on-call or review routine documented before prod. |
| N-7 | E, T | Startup guards and profiles | Guards apply "in every profile except `local` and `test`" by name. `application-local.yml` ships in the production artifact; starting prod with profile `local` disables HTTPS enforcement, the proxy and secret guards and enables the OpenAPI endpoints (the loopback bind makes this visible unless the proxy shares the host or pod). `test` does not exist in the artifact (ST-06). | L | H | Base configuration is prod-safe; no profile means prod (AC-109); ST-22. | Low-Medium. Accepted with conditions; H-1 recommends making `local` refuse a non-loopback database URL and a non-loopback bind, and the production image set the profile explicitly. |
| N-8 | S | Trusted-proxy minimum prefix | Default minimum prefix is /16 for IPv4 and /64 for IPv6 (5.11). A trusted /16 lets any host in it set `X-Forwarded-For` and `X-Forwarded-Proto` and so choose its rate-limit key and satisfy the HTTPS check. | L | M | Guard rejects `0.0.0.0/0`, `::/0` and shorter prefixes than the minimum; network policy (NFR-13). | Low. H-4: set the default minimum to /24 (IPv4) or exact addresses, and require exact proxy addresses in the deploy note. |
| N-9 | T | Permit release order | In login steps 8 and 9 the permit is released before the failure is recorded, so another request can acquire a permit and re-check before the previous failure is counted. The "at most 4" bound can be exceeded by the requests in that short window. | M | L | Re-check after permit (step 7), atomic upserts. | Low. H-3: record the failure (and the account counter) before releasing the permit; ST-52 pins the bound. |
| N-10 | T | Parser limits vs spec | The design returns 400 `MALFORMED_REQUEST` for nesting deeper than 10, numbers longer than 20 characters and property names longer than 256 characters. The spec does not say so: for example a deeply nested array in `email` is `INVALID_TYPE` by VAL-G2, and a long unknown property name is "ignored" by API-C6. Testers or other clients implementing the spec will see different codes. Security effect is none (the design is stricter), the risk is a test and contract mismatch. | M | L | Reported by the spec author. | Low. SI-1 (section 18). |

No new threat is introduced by the per-account ceiling beyond N-1: the account counter does not create an enumeration oracle (both known and unknown emails are counted and answered the same), and it improves F-04.

## 18. Spec and design inconsistencies

| ID | Inconsistency | Security effect | Resolution needed |
|---|---|---|---|
| SI-1 | Parser limits (nesting 10, number length 20, string length 16,384, property name length 256 giving 400 `MALFORMED_REQUEST`) are in design 5.2 and ST-10 but not in spec v1.3 (API-C3, API-C11, VAL-G2, VAL-G1, section 10). Some inputs would be `INVALID_TYPE` or ignored per the spec but `MALFORMED_REQUEST` per the design. | Low (design is stricter). Test and contract divergence, and F-15 is only partly closed at spec level. | Spec author adds the four limits as a rule (for example API-C13) with an AC and boundary rows; until then ST-10 expectations follow the design and the tester is told. Remaining required change RC-15 (spec). |
| SI-2 | The concurrent overshoot bound (at most 4 per burst, RC-3) is stated in spec RL-3 only. RL-13 (ceiling 60) and RL-14 (account limit 100) and their ACs are written as exact; the design applies the same re-check to the three failure scopes only and the ceiling is incremented before the permit, so the ceiling is exact but the account limit can be exceeded by up to 4 in a burst. | Low. A concurrency test written against RL-14 would fail. | Spec author extends the note to RL-14 (and says RL-13 is exact); sequential tests stay exact. Remaining required change RC-16 (spec). |

## 19. Remaining required changes, recommended hardening, gates

### 19.1 Remaining required changes

Required changes that still need a design or spec edit (both Low, spec only, both already reported by the spec author; neither blocks implementation start):

- RC-15 (SI-1): add the parser limits to the spec as a rule with an acceptance criterion and boundary rows.
- RC-16 (SI-2): extend the overshoot note of RL-3 to RL-14 and state that RL-13 is exact.

No design change is required. No change to any High or Medium finding is required.

### 19.2 Recommended hardening (not required; engineer or architect may adopt in the stories)

- H-1 (N-7): `local` profile refuses a non-loopback database host and a non-loopback `server.address`; the production image sets the profile to `prod` explicitly; test ST-75.
- H-2 (N-2): store a key-check value (HMAC of a constant) in the database at first start and fail startup when another instance's key does not match; or document that all instances share one key (ST-71).
- H-3 (N-9, F-03): record the failure and the account counter before releasing the hash permit (ST-52, ST-76).
- H-4 (N-8): minimum trusted prefix /24 for IPv4, exact addresses preferred.
- H-5 (N-1): add to the runbook how to clear a block and how to see which account is being targeted (masked email in `auth.events` throttle events).
- H-6 (N-3): Hikari `connection-timeout` of about 2 s and `/me` DB access covered by ST-72.

### 19.3 Deployment and build gates before the first prod release (not questions)

| Gate | Item | Owner |
|---|---|---|
| G1 | Argon2id benchmark: single verify between 100 and 500 ms on production-sized hardware; confirm 4 permits and the ceiling of 60 (UD10) | engineer, devops, security |
| G2 | `.gitignore` exists with the ST-21 entries; secret scan and dependency scans run locally (UD18); F-19 closes | engineer |
| G3 | Proxy and network: plain-HTTP refusal, `X-Forwarded-*` overwrite and append, only `/api/**` and static routed, ports 8080 and 8081 reachable only from the proxy, per-address connection and request caps, body and header timeouts, exact trusted-proxy addresses (ST-26, AC-110) | devops |
| G4 | Heap and container memory sized for 4 x 64 MiB, the password list and normal use; measured password-list count and load time recorded (N-4) | devops, engineer |
| G5 | CI hygiene once a CI platform exists: pinned actions, minimal permissions, protected main branch, image scan, SBOM (ST-42, ST-44) | devops |
| G6 | Log platform, 90-day retention, access list, alert thresholds for the LOG-8 signals; encrypted backups (AC-64, AC-110, F-22) | devops |
| G7 | Runbook: secret rotation (JWT secret and rate-limit key), clearing an account block, parameter-change rehash plan (ST-25) | devops, engineer |

## 20. Security tests: additions and changes (section 8 is kept)

Changes to existing tests:

- ST-10: expectations follow design 5.2 (nesting 10, number length 20, string 16,384, name 256) until SI-1 is resolved.
- ST-13: also assert that `Forwarded`, `X-Real-IP`, `True-Client-IP` and `X-Originating-IP` are ignored and that more than 32 `X-Forwarded-For` entries fall back to the socket address.
- ST-35: the list is the filtered large list; report the entry count, load time and heap used; startup fails below the minimum count in `SOURCE.md`.
- ST-50: now AC-105: 60 verifications (15 failures, 45 successes) pass, the 61st is 429; failure counters unchanged by successes (AC-90).
- ST-51: values are 4 permits, 8 waiting, 1 s, `Retry-After: 2` (AC-97): the 13th concurrent hashing request gets 503 at once; `/me` returns 200 within 1 s under saturation.
- ST-52: bound at most 4 per burst for the three failure scopes and the account counter (RL-3, H-3).
- ST-56: weak 12-character passwords and the CONTAINS_EMAIL cases of AC-103 (equal, contains, contains local part of 4 or more code points, full-width form).

New tests (all gates unless marked R):

- ST-70 Account limit: 100 failures from 20 addresses then a correct login from a new address returns 429 (AC-104); response, headers and timing path identical for a known and an unknown email at the same count; success before 100 resets the counter (AC-106); the block ends by itself with `Retry-After` up to 86,400 and the UI shows hours (AC-58a); throttle event reason `limit_login_email` (AC-107).
- ST-71 Rate-limit key: startup fails without `IDENTITY_RATE_LIMIT_KEY`, with the JWT secret reused, with weak or placeholder values; `key_hash` values are not reproducible by plain SHA-256 of the key inputs; no raw email or address in the table; two application contexts with different keys are detected if H-2 is adopted.
- ST-72 Capacity: with 4 permits held and the queue full, `/me` with a valid token returns 200 within 1 s using the real DB pool while 200 login requests are in flight; a starved pool fails fast within the configured Hikari timeout; 503 counts toward `login_verify_ip` (RL-13) and the UI message differs from 429.
- ST-73 Password-list provenance: `SOURCE.md` has upstream URL, version, licence, upstream SHA-256 and the filter command; the build script verifies the pinned hash and refuses a mismatch; CI does not download the list. (R for licence.)
- ST-74 Logs: `request_id` is generated by the server and ignores a client header; `user_id` is a UUID equal to the account id for registration success, duplicate registration, login success and wrong-password failure and absent for unknown-email failures and throttles; `auth.ops` lines carry no email, address, token or user id and are emitted at most once per 10 s per signal (AC-108, AC-111).
- ST-75 Profiles (H-1): starting with `local` and a non-loopback database URL or bind address fails; the production image runs with the profile set explicitly; a start with an unknown profile behaves as prod (AC-109).
- ST-76 Permit order (H-3): with the verifier blocked and released in a controlled order, the failure is recorded before the next permit holder re-checks.
- ST-77 Parser limits (after SI-1): boundary rows for nesting 10 and 11, number length 20 and 21, name length 256 and 257, string 16,384 and 16,385 return the code the spec defines.

## 21. ASVS L2 coverage: changes from v1.0 (chapter names per ASVS 4.0.3; no clause numbers)

Rows not listed keep their section 11 status. Statuses: Met-by-design, Needs-test, Gap, Accepted.

| Chapter and topic | v1.0 | v2 | Reason |
|---|---|---|---|
| V2 Common-password check | Gap | Needs-test | VAL-P5 larger list, VAL-P8; effectiveness measured at build (ST-35, ST-56) |
| V2 Anti-automation, per-address throttling | Gap (partial) | Met-by-design, Needs-test | RL-13, RL-3 re-check, ceiling |
| V2 Anti-automation, per-account | Gap | Met-by-design with accepted trade-off | RL-14 (N-1) |
| V2 MFA, password change and recovery | Accepted (needs owner) | Accepted (owner: user) | UD14, AC-72 |
| V3 Logout invalidation, idle timeout | Accepted | Accepted (owner: user) | UD13, UD22 re-open triggers |
| V4 Deny by default | Needs-test | Met-by-design, Needs-test | 5.5 rule 5, `add-mappings=false` |
| V5 Parser hardening, unknown paths | Needs-test | Needs-test (spec gap SI-1) | Design 5.2 limits |
| V7 No secrets or full email in logs | Gap (partial) | Met-by-design, Needs-test | 5.9 RC-5 |
| V7 Abuse and token-failure signals | Gap | Met-by-design, Needs-test | LOG-8, AC-108; thresholds are gate G6 |
| V7 Log retention, integrity, access | Gap (platform TBD) | Gap (accepted, gate G6) | F-22 |
| V8 Backups, encryption at rest | Gap | Needs-test (deployment review) | NFR-13, AC-110 |
| V9 TLS proxy to app | Gap (decision) | Accepted (owner: user) | UD16, NFR-13 |
| V9 TLS to database with verification | Gap | Met-by-design, Needs-test | 5.12 `verify-full`, AC-110 |
| V14 Secure defaults, fail closed | Gap | Met-by-design, Needs-test | NFR-4, SD-Q41, AC-109 (N-7 caveat) |
| V14 Dependency scanning | Gap | Mitigated, Needs-test (CI gate G5) | UD18, 9.5 |
| V14 Build integrity and CI hygiene | Gap | Gap until a CI platform exists (gate G5) | INT-4 TBD |
| V14 Frontend security headers | Gap | Met-by-design, Needs-test | NFR-10 MUST, AC-102 |

## 22. Residual risk summary (v2, supersedes section 12)

| Area | Residual | Rating |
|---|---|---|
| Phishing, credential reuse, no MFA, no password change or recovery | accepted by the owner (UD14) | Medium |
| Distributed guessing and registration spam from many addresses | per-key limits plus 100 per account per 24 h; proxy caps | Low-Medium |
| Targeted throttling of a known account (N-1) | accepted by the owner (UD15) | Medium |
| Token theft by XSS or malicious package, 30 minutes | accepted with conditions; CI hygiene pending (G5) | Medium (grows with scope) |
| Email enumeration at registration (D3) | accepted | Medium (privacy), low impact |
| HS256 secret and rate-limit key exposure through the platform | depends on deployment secret handling | Medium |
| DoS: distributed attacker causes 503 on login and register | acceptable with conditions (section 16.4) | Medium-Low |
| Shared-address lockouts (two shared buckets per NAT: 20 failures, 60 verifications) | documented trade-off | Low-Medium |
| Plain HTTP proxy to app, backups, log platform | accepted by the owner (UD16, UD21) or a gate (G6) | Medium until gates G3, G6 pass |
| Everything else | closed by controls verified through section 8 and 20 tests | Low |

Open questions: none. All of Q1 to Q10 are closed by UD13 to UD22. What remains is work, not questions: RC-15 and RC-16 (spec), hardening H-1 to H-6 (optional), gates G1 to G7, and the per-story tests of sections 8 and 20.

## 23. Hand-off (v2)

- Spec author: apply RC-15 and RC-16 (section 19.1).
- Planner: stories can start; attach the tests of sections 8 and 20 and the gates G1 to G7. Implementation-start blockers from v1.0 (RC-1 to RC-5, RC-7) are applied in the design and spec.
- Engineer and reviewer: gate checks per story as in sections 8 and 20; adopt H-1 to H-6 where cheap; after code exists, append code review findings below this line using the "security review of a change" procedure.
