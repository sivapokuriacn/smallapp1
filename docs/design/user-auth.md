# Design: user-auth (registration, login, current user)

Project: smallapp1. Feature slug: `user-auth`. Design version: 1.2. Date: 2026-12-10. Status: proposed (ADR-first). User decisions UD1 to UD22 are in section 13. Required changes RC-1 to RC-14 from `docs/security/user-auth.md` v1.0 are applied (section 14 maps each one).
Inputs: `docs/specs/user-auth.md` v1.2, `docs/requirements/user-auth.md` v3, `docs/security/user-auth.md` v1.0, `CLAUDE.md`, `.sdlc-agents/WORKFLOW.md`, `.claude/skills/spring-boot-backend`, `.claude/skills/react-frontend`.
Next readers: spec author (section 12.2 lists the exact spec changes), planner (stories), security-engineer (re-check), engineer.
Baseline: OWASP ASVS L2, NIST SP 800-63B, OWASP Top 10. Chapter names follow ASVS 4.0.3 (UD14). Clause numbers are the security-engineer's job (SD-Q20); this document gives none.

Version history of this design:
- 1.0: first design.
- 1.1: user decisions UD1 to UD12 (hosting, logging, secrets, error codes, characters, IPv6 /64, package, 503, benchmark, rehash, versions).
- 1.2: security required changes RC-1 to RC-14; user decisions UD13 to UD22. Main behavioural changes: a per-address ceiling on all login verifications (RC-1), a per-account failure ceiling (UD15), bounded hashing queue with a 1 s wait and reserved capacity for `/me` (RC-2), counter re-check after the hash permit (RC-3), fail-closed configuration (RC-4), silenced framework SQL logging (RC-5), a larger password blocklist plus an email-derived check (RC-6), alignment with spec v1.2 (RC-7), frontend header set (RC-8), database and network hardening (RC-9), operational signals and request id (RC-10), corrected timing claim (RC-12), deny-by-default (RC-13), parser limits (RC-14).

Versions: only major lines I am confident exist are named. Every other version is "verify at build time". Spring Boot 4.1.x and Gradle 9.x are the skill's values, not independently checked.

---

## 0. Reference check

| File | State | Effect on this design |
|---|---|---|
| `docs/reference/architecture-context.md` | PLACEHOLDER, "Read on: never", all owners TBD | See table below. No org standard is cited. |
| `docs/reference/sources.md` | PLACEHOLDER, all rows TBD, SRC-1..4 "never" read | Nothing to read. INT-1 Confluence and INT-2 SharePoint are "not connected", so no source page can override anything. |
| `docs/reference/integrations.md` | PLACEHOLDER | INT-6 (OIDC) and INT-7 (Kafka) are not applicable (D16). INT-3 source control host and INT-4 CI/CD are TBD (UD18). |
| `docs/reference/mcp-setup.md` | PLACEHOLDER | Not used. |

`architecture-context.md` sections, which are TBD, and what I did instead:

| Section | Status | Handling here |
|---|---|---|
| 1 Landscape | TBD | Not needed. Greenfield, no integrations. |
| 2 Platform and hosting | TBD | Generic reverse proxy plus container deployment (UD1). The proxy-to-app hop is plain HTTP on a private network, reachable only from the proxy (UD16). No cloud provider or orchestrator is assumed. |
| 3 Approved technologies | Partly filled: "Java, Spring Boot, React (this project)", PostgreSQL. "Not allowed" and Observability are TBD. | Stack as fixed by the user. Kafka and OIDC rows are overridden (D16). Logging: structured stdout (UD2, UD19). Scanner tools: local tasks only until the CI platform is known (UD18). |
| 4 Integration rules | TBD | Not applicable. |
| 5 Data and compliance | TBD | Spec D13 and D14 are used (confidential personal data, 90-day auth log retention). Retention is a deployment task (UD2, UD19). Backups encrypted, no erasure feature (UD21). |
| 6 Security baseline | TBD | Secrets from environment variables, never from the repository (UD3, UD16). |
| 7 Non-functional baselines | TBD | Spec NFR-8 only (1,000 users, about 10 req/s). |
| 8 Existing ADRs | none (`ADR-TBD`) | None apply. |

---

## 1. Context

### 1.1 Survey of existing code

Greenfield. The repository holds only `CLAUDE.md` (a starter with TODOs), `docs/`, `.claude/` and `.sdlc-agents/`. There is no `/backend`, no `/frontend`, no build file, no migration, no docker compose file, and no `.gitignore` (an engineer story, section 7.1). Nothing to reuse or to stay compatible with. The conventions that exist are the two skills, and they conflict with the spec in places (section 1.2).

### 1.2 Conflicts between the skills and the spec, and how they are resolved

The spec is newer and user-approved, so it wins. Each deviation is listed in section 12.1 for the reviewer.

| Topic | Skill says | Spec says | Resolution |
|---|---|---|---|
| Who issues tokens | App is a resource server, "never issues tokens or stores passwords", OIDC JWKS | App issues its own JWTs and stores password hashes | Spec. The `identity` module is the issuer and the verifier. The OIDC text in the skills is not applicable (D16). |
| API prefix | `/api/v1/...` | `/api/...` (API-C1, SD-Q16) | Spec. Path `/api/auth/*`. |
| Error format | RFC 9457 `ProblemDetail` | Custom body (API-14) | Spec. `spring.mvc.problemdetails.enabled=false`. |
| Validation | Bean Validation `@Valid` | Per-field codes, `INVALID_TYPE` vs `REQUIRED`, fixed check order, NFKC length (section 4) | Hand-written validators (DD6). |
| Security config location | `shared/` | n/a | In `identity/internal/security`, because `identity` owns authentication (section 5.1). |
| Token storage in browser | "memory, not localStorage" and refresh via IdP | R24: survive reload, no refresh | DD1. Memory plus `sessionStorage`. This is a partial deviation and is flagged. |
| Idempotency-Key, outbox, audit row, `@Version`, Kafka | Order-management rules | n/a | Not applicable. Registration uniqueness is by DB constraint (API-4). |

### 1.3 Constraints

- Stack fixed by the user: Java 25, Spring Boot, Gradle, PostgreSQL, modular monolith with an `identity` module under `/backend`; React and TypeScript under `/frontend`; email and password; JWT access tokens.
- Spec contract fixed unless this document proposes a change: Bearer token in the login body (API-8, API-12), fixed 1800 s lifetime, no refresh, no server revocation, same-origin, no CORS. Spec changes this design needs are listed in section 12.2.
- Scale: 1,000 users, about 10 req/s peak (NFR-8). No latency or availability target (SD-Q25).

---

## 2. Decision drivers (ranked)

| Rank | Driver | Source |
|---|---|---|
| 1 | Credential and token confidentiality (no secret in logs, storage, responses) | R19, R20, NFR-1, NFR-2 |
| 2 | Abuse resistance (rate limits that cannot be bypassed or spoofed, hashing cannot be used for denial of service) | R17, RL-1 to RL-12 |
| 3 | Fit to the spec contract (observable behaviour, check order, error body) | API-*, section 3 to 5 |
| 4 | Account and enumeration hygiene (identical 401, comparable timing) | R9, API-7, API-8a |
| 5 | Simplicity and no new technology without a requirement | architect constraint, scale NFR-8 |
| 6 | Operability (config at restart, log retention, health, signals) | RL-8, LOG-5, NFR-3 |
| 7 | Cost and latency | NFR-8 (no target set) |

---

## 3. Decisions

Scoring key for the option tables: ++ strong, + adequate, - weak, -- fails or needs a spec change.

### DD1. Browser token storage (R24, D7, FE-13, FE-20, SD-Q1, SD-Q28)

Context: the login body returns the token. The page must survive a reload inside 30 minutes. The frontend and API are same-origin.

| Option | How | XSS | CSRF | Spec fit | Notes |
|---|---|---|---|---|---|
| A. Memory plus `sessionStorage` | Token and client-side expiry time held in a module-level store, mirrored to `sessionStorage` so a reload restores it. Sent as `Authorization: Bearer`. | Script running in the page can read it | None (no ambient credential) | ++ contract unchanged | per-tab |
| B. `localStorage` | As A but `localStorage` | Same as A, plus persists after the browser closes | None | ++ | Shared across tabs. Skill anti-pattern "Tokens in `localStorage`". |
| C. `HttpOnly; Secure; SameSite=Strict` cookie plus CSRF defence | Server sets the cookie on login, reads it on `/me` | Script cannot read the token, but can still call the API as the user while the page is compromised | Needs defence: `SameSite=Strict`, a custom request header check or double-submit token, and an `Origin` check | -- needs spec changes | Needs a server logout call to clear the cookie |
| D. Memory only | No persistence | Smallest exposure | None | -- fails R24 (reload logs the user out) | Rejected |

Principal cost accepted per option:

- A: a successful XSS in our origin lets the attacker copy the token and use it from elsewhere for up to 30 minutes (no revocation, D5). Also per-tab sessions: a new tab or window starts signed out.
- B: same XSS exposure, plus the token survives browser restart (until its 30 minutes end), and it breaks the skill rule outright.
- C: the spec contract changes (listed below), a new logout endpoint is needed (the cookie is `HttpOnly`, so JavaScript cannot delete it, which contradicts D5 and FE-14 "no server call is required"), and CSRF defence becomes a permanent obligation on every state-changing endpoint added later.

Scoring against drivers 1, 3, 5:

| Option | Token confidentiality under XSS | Spec fit | Simplicity |
|---|---|---|---|
| A | - | ++ | ++ |
| B | -- | ++ | ++ |
| C | + | -- | - |
| D | + | -- | ++ |

Recommendation: A (approved by the user, UD12). The spec contract (API-8, API-12) stands. This is a partial deviation from the react-frontend skill ("keep tokens in memory"): the skill assumed a refresh flow through an identity provider, which R23 removes. A is the smallest storage that meets R24. The security review accepts A with conditions (its section 6.3), which are the list below.

Conditions that must hold for A to stay acceptable (security review 6.3, tests ST-30 to ST-38):

1. CSP delivered as an HTTP header by the proxy, not a `<meta>` tag (full header set in section 5.6). No inline script, no `eval`, no third-party origin, no CDN.
2. No `dangerouslySetInnerHTML` (ESLint `react/no-danger` set to error). No `localStorage`, `document.cookie`, `eval`, `new Function` or `innerHTML` in `src/` (lint rule or CI grep). The only user data on screen is the email, rendered by React as text. The UI never renders a server `message` verbatim.
3. Token never appears in a URL, a log, `console`, an error message or the query cache. It is read and written only inside `tokenStore`.
4. Lockfile committed, `npm audit` gate, install scripts disabled (section 9.5).
5. Production build has no source maps in the served directory and no secrets in the bundle.
6. 30-minute lifetime, fixed, no refresh (R23).

Re-open triggers (any one reopens DD1 and D5; UD22): a protected feature that reads or changes more than the email; a third-party script; a move to cookies for another reason; a successful XSS finding.

If the security-engineer later rejects A, the fallback is C, with these spec revisions: API-8 (login returns 200 with a `Set-Cookie` and no `accessToken`), API-12 (cookie, not header), AC-32, AC-39 to AC-41, AC-45, AC-65, FE-8, FE-12 to FE-14, plus a new `POST /api/auth/logout` endpoint and its CSRF rule. The design is built so the swap is local: the frontend isolates storage behind `tokenStore` and the backend isolates the credential source behind a bearer-token resolver (section 5.5).

Recorded behaviours (FE-13, FE-15, FE-20):

- Reload within the lifetime: the store reads `sessionStorage` at start. If the client clock says expired, the token is discarded without a request. The server is the authority. A token the client believes valid but the server rejects gives a 401, then FE-12.
- Sign out: the token is removed from memory and from `sessionStorage`, the TanStack Query cache is cleared, and navigation to `/login` uses `replace`, so the `/account` history entry is gone. Back and Forward land on a route that the guard re-evaluates. A `pageshow` listener with `event.persisted === true` re-runs the guard, which covers restoration from the back/forward cache (FE-15).
- Other tabs (FE-20, SD-Q28): `sessionStorage` is per tab, so a sign out in tab A does not touch tab B. Tab B stays signed in on its own token until the token expires or it is reloaded after expiry. This is not synchronised and is allowed by SD-Q28. A tab created by "duplicate tab" or `window.open` copies the `sessionStorage` at creation, so it holds its own copy of the token.

### DD2. Password hashing and hashing capacity (R19, NFR-1, VAL-P6, API-C10)

Input to the hash: the NFKC-normalised password, UTF-8 encoded, up to 128 code points after normalisation (up to about 512 bytes).

| Option | Parameters (OWASP Password Storage Cheat Sheet, as I know it; re-check at build time) | Fit | Principal cost |
|---|---|---|---|
| A. Argon2id | Floor: m=19 MiB (19456 KiB), t=2, p=1. Equivalent floors: m=46 MiB t=1, m=12 MiB t=3, m=9 MiB t=4, m=7 MiB t=5, all p=1 | ++ OWASP first choice. No input length limit that clashes with 128 code points. | Memory per concurrent hash. Needs the Bouncy Castle provider on the classpath when using Spring Security's `Argon2PasswordEncoder` (pure Java, slower than a native library). |
| B. bcrypt | Work factor 10 or more | - | Silently truncates input at 72 bytes. A 128-character password is up to about 512 bytes in UTF-8, so characters beyond byte 72 would be ignored. This contradicts VAL-P6 "never truncated". A pre-hash adds a custom construction that must be reviewed. Not memory-hard. |
| C. scrypt | N=2^17, r=8, p=1 (128 MiB) floor, or N=2^16 p=2, N=2^15 p=3, N=2^14 p=5, N=2^13 p=10 | + | Memory use of the floor profile is high (128 MiB per hash). Less common in the Spring ecosystem, so more own code. |
| D. PBKDF2-HMAC-SHA256 | 600,000 iterations (OWASP figure) | + | Not memory-hard, so weaker against GPU attack. Only attractive for FIPS needs, which are not stated. |

Recommendation: A, Argon2id, through Spring Security's `Argon2PasswordEncoder`. Concrete parameters (all configurable, section 5.11):

- memory 65536 KiB (64 MiB), iterations 3, parallelism 1, salt 16 bytes (random per hash), hash length 32 bytes.
- This exceeds the OWASP floor on both memory and iterations. The floor stays a hard minimum: a startup check rejects memory below 19456 KiB, iterations below 2, or parallelism below 1 (test ST-12).
- Acceptance: a benchmark on production-sized hardware must show a single verification between 100 ms and 500 ms. If it does not, adjust iterations first and memory second, never below the floor. This is a build-time task before prod (UD10), because I cannot measure it here.
- Stored format: the standard encoded string (`$argon2id$v=19$m=...,t=...,p=...$salt$hash`), so parameters travel with each hash.
- Rehash-on-login is not in v1 (UD11, kept by RC-12). Future work. Consequence for timing is in the dummy-verification bullet below.
- No pepper (UD14, F-21). Cost accepted: a database leak alone gives the attacker salted Argon2id hashes with no second secret to defeat. Also noted for the AC-60 sign-off: NIST SP 800-63B (revision 3, as I recall) lists PBKDF2 and Balloon and recommends a keyed step as SHOULD; Argon2id is the OWASP first choice and accepted by ASVS practice. The owner accepts this as a scoped-out deviation (section 11.2).
- Input: `Normalizer.normalize(raw, NFKC)`, then UTF-8. Lengths use `codePointCount`. Unpaired surrogates and control characters never reach this step (API-C11, section 5.2).
- Constant-time comparison: hash and HMAC verification use the libraries' own comparison (Bouncy Castle and Nimbus; believed constant-time, verify at build time and record the class in the PR, ST-02). Our own code never compares a secret, hash or token with `equals`, `==` or `Arrays.equals`; where a comparison is unavoidable it uses `MessageDigest.isEqual`.
- Dummy verification (API-8a, NFR-5): at startup, hash a random string with the live parameters and keep the result. For an unknown email, run `matches(password, dummyHash)` and discard the result. Corrected claim (RC-12): timing of the unknown-email path equals the wrong-password path only while all stored hashes use the same parameters as the dummy. Hashes created before a parameter change keep their old cost, so after a change those accounts verify with a different duration than the dummy. Registration already reveals existence through 409 (D3), so the impact is Low. Rule for v1: raise the parameters only with a rehash or forced-reset plan, documented in the deploy note; until rehash-on-login exists, a parameter change is a conscious decision that accepts the difference. Test ST-55 checks that the dummy is built from the live configuration.
- Hashing capacity (RC-2, F-02). Concrete defaults, all configuration (section 5.11):
  - `max-concurrent-hashes` = 4 permits (about 256 MiB of heap at 64 MiB each; the JVM heap must be sized for it, a deployment item).
  - `max-waiting` = 8: at most 8 requests wait for a permit. A request that finds 8 already waiting gets 503 immediately.
  - `hash-wait` = 1 second: a waiting request that gets no permit within 1 s gets 503.
  - `retry-after` = 2 seconds on the 503 (header and `retryAfterSeconds`).
  - Reserved capacity for `/me` and everything else: the hashing path can therefore hold at most 4 + 8 = 12 request threads. Tomcat is pinned at `server.tomcat.threads.max=200`, so at least 188 threads are never occupied by hashing. Requests that do not get a permit return 503 at once and free their thread. `GET /api/auth/me` does no hashing and is not queued behind it. Test ST-51 runs `/me` under saturation with a reduced thread pool.
  - Both register and login, and the dummy verification for an unknown email, use the same bulkhead (API-C10). A 503 is not a failed credential attempt and logs no auth event (it feeds an operational signal, section 5.9).
  - The proxy should also cap connections and requests per address on `/api/auth/*` (devops, section 12.3).
- Worst-case argument: without the bound, 200 threads each holding 64 MiB could exhaust the heap. With the bound, memory for hashing is at most 4 x 64 MiB.
- Library fallback: `argon2-jvm` (JNA, native) is faster but adds a native dependency. Rejected for now (no stated latency requirement, NFR-8, SD-Q25).
- Verify at build time: the Bouncy Castle artifact and version (`bcprov-jdk18on` line), the exact `Argon2PasswordEncoder` constructor argument order (salt length, hash length, parallelism, memory in KiB, iterations).

### DD3. Token format, signing, claims, keys, library (R23, API-8 to API-12)

| Option | Signing | Fit | Principal cost |
|---|---|---|---|
| A. JWT, HS256 | One shared secret, 256 bits or more | ++ | Whoever can verify can also forge. The signer and verifier are the same process today, so this is not a new exposure, but any future separate verifier would need the secret, which is the trigger to move to asymmetric. Rotation: swapping the key logs everyone out (acceptable, 30-minute tokens). |
| B. JWT, EdDSA (Ed25519) or ES256 | Private key signs, public key verifies | + | Key pair provisioning and PEM handling. Spring's `NimbusJwtDecoder.withPublicKey` covers RSA only as far as I know, so EC or EdDSA verification needs a custom `JWKSource` or processor (verify at build time). More code for a single-process system. |
| C. JWT, RS256 (RSA 2048 or more) | Private key signs, public key verifies | + | Same key handling as B, larger tokens, slower signing. Well supported by Spring. No requirement needs asymmetric verification. |
| D. Opaque random token with a table | Server-side lookup | + | New table read on every `/me`, and it gives revocation that D5 says is out of scope. More moving parts than the spec asks for. |

Recommendation: A, HS256 JWT (UD12, security review 6.4 accepts it for a single process). The cost is the forgeability of a leaked secret, mitigated by the rules below. The signer is behind a `TokenService` interface, so moving to B or C changes only that class and its configuration.

Details:

- Library: Spring Security's JOSE support (`NimbusJwtEncoder`, `NimbusJwtDecoder`, which wrap Nimbus JOSE+JWT). Starter and artifact names in Spring Boot 4 changed from 3.x; confirm at build time.
- Header: `alg=HS256`, `typ=JWT`. The decoder is built with `withSecretKey(...).macAlgorithm(MacAlgorithm.HS256)`, so `alg: none`, algorithm confusion and any other algorithm are rejected. No JWKS fetch exists; `jku`, `x5u`, `kid` and `crit` headers never cause an outbound request (ST-01).
- Claims:

| Claim | Value | Why |
|---|---|---|
| `iss` | per environment, no default outside local and test (UD22) | validated |
| `aud` | per environment, no default outside local and test (UD22) | validated |
| `sub` | user id (UUID string) | stable subject, not the email (NFR-6) |
| `iat` | issue time, whole seconds | API-9 |
| `exp` | `iat` + 1800 | API-9 |
| `jti` | random UUID | traceability only, never logged with the token |

No email, no roles, no other personal data in the token (R27). `expiresIn` in the login body is the constant 1800. A test asserts the decoded token has exactly these six claims (ST-04).

- Expiry validation (must be custom): the default Spring `JwtTimestampValidator` allows 60 seconds of clock skew and, as far as I know, treats `now == exp` as still valid. SD-Q10 requires no leeway and invalid at exactly 1800 s (AC-65). So the decoder gets its own validator: reject unless `iat <= now` (no skew) and `now < exp`, using the injected `Clock`. Verify the default behaviour at build time, but write the custom validator regardless. `iat` and `exp` are whole seconds, so a token issued at 10.9 s has `iat=10` and expires at 1810.0 s, an age of 1799.1 s. This sub-second truncation is accepted; tests use whole-second clocks. With more than one instance, clocks must be synchronised (NTP, a deployment requirement, F-24); no skew is added.
- Validators: issuer, audience, own expiry validator, `sub` present and a UUID.
- Environment separation (UD22): dev and prod use different `IDENTITY_JWT_SECRET` values and different `iss` and `aud`. Convention: `iss` = `smallapp1-dev` or `smallapp1-prod`, `aud` = `smallapp1-api-dev` or `smallapp1-api-prod`. A token minted in one environment then fails in the other even if a secret is shared by mistake.
- Key handling (UD3, UD16): the secret comes from the environment (`IDENTITY_JWT_SECRET`, base64, at least 32 random bytes), never from the repository, an image layer or a build argument. Startup fails outside `test` when the value is missing, not base64, shorter than 32 bytes, made of identical bytes or a repeating pattern, or equal to the `.env.example` placeholder text (ST-05). The properties class must not print the secret in `toString`; a canary test checks the startup logs. The generated key of the `test` profile exists only under `src/test` and is absent from the built artifact (ST-06). Generation: `openssl rand -base64 32`. Where the platform supports a mounted secret file or secret store, prefer it over a plain environment variable; the binding can read `IDENTITY_JWT_SECRET_FILE` as an alternative (a small addition, noted for the devops-engineer; the environment variable remains the baseline, UD3).
- Rotation: replace the secret and restart. All sessions end. This is also the operator procedure for a suspected mass compromise (runbook item, ST-25). Dual-key overlap is out of scope (YAGNI). Rotate on staff change and on any suspected exposure.
- Source of the token: `Authorization` header only (API-12). Spring's `DefaultBearerTokenResolver` ignores the query parameter and form body parameter by default; a test pins this (AC-41, ST-01 covers two `Authorization` headers, `Basic`, empty bearer).
- 401 body: a custom `AuthenticationEntryPoint` returns exactly `WWW-Authenticate: Bearer` and the generic `UNAUTHENTICATED` body (section 5.5 for the 404 case). Spring's default entry point adds `error="invalid_token"` and a description that would reveal why.
- Deleted account: `/me` loads the user by `sub`. Missing row or unparsable `sub` gives the same 401 (API-11).

### DD4. Rate-limit storage and algorithm (R17, RL-1 to RL-12, RC-1, RC-3, UD15)

Algorithm is fixed by the spec: fixed window per key, starting at the first counted event (RL-2), `Retry-After` is the time left (RL-5). The open question was where the counters live.

| Option | Fit | Principal cost |
|---|---|---|
| A. In-memory `ConcurrentHashMap` in the JVM | ++ simplest, fastest | Counters vanish on restart or deploy, so an attacker (or a routine deploy) resets every limit. With N instances the effective limits are N times larger. Needs its own eviction and a size cap. Deployment topology is unknown. |
| B. PostgreSQL table | + | One or two extra statements per login or register request, and attacker-driven writes to the database. Needs a purge job. Time comes from the application, so multi-instance clock skew can shift a window by the skew. |
| C. Redis | + | A new component (server, client library, config, container, ops) that no stated requirement needs. At 10 req/s it buys nothing PostgreSQL cannot do. Rejected under "no technology for its own sake". |

Recommendation: B, PostgreSQL (UD12). The store is behind a `RateLimitStore` interface so A or C can replace it.

Scopes (all keys use the client address key of DD5, IPv6 grouped by /64):

| Scope | Counts | Key | Default limit | Window | Origin |
|---|---|---|---|---|---|
| `login_email_ip` | failed credential attempts (401) | normalised email + address key | 5 | 15 min | spec RL-3 |
| `login_ip` | failed credential attempts (401) | address key | 20 | 15 min | spec RL-3 |
| `login_verify_ip` | every login request that reaches credential verification (after validation), any outcome including success and 503 | address key | 60 | 15 min | RC-1 (new) |
| `login_email` | failed credential attempts (401), known or unknown email counted alike | normalised email only | 100 | 24 h | UD15 (new) |
| `register_ip` | every register request that reaches the limiter | address key | 10 | 1 h | spec RL-4 |

Why `login_verify_ip` (RC-1, F-01): successes are deliberately not counted by the failure limits (AC-90). Without another limit, one registered user can loop valid logins and keep all hashing permits busy. 60 per 15 minutes per address key is far above normal human use and far below what keeps four permits busy; the value is a configuration default to be reviewed after the benchmark (UD10). Failure counters keep their meaning (AC-90 stays true for them). The ceiling is configurable like the others (RL-8).

Why `login_email` (UD15, F-04): a distributed attacker (many addresses, many IPv6 prefixes) guessing one account is bounded by the number of addresses only. The per-account ceiling is NIST SP 800-63B's recommendation to cap consecutive failures per account (100 in the revision I know; verify the figure in the current text). The failure count is per normalised email regardless of address, in a fixed 24-hour window. When it reaches 100, login for that email returns 429 with `Retry-After` equal to the time left (up to 86,400 s), even with correct credentials (as RL-6 for the other limits). The block expires by itself (RL-7 style); there is no permanent lockout. Unknown emails are counted the same as known ones, so the 429 does not reveal whether an account exists. A successful login resets this counter (consecutive failures, as RL-10 does for its key).

Principal cost accepted for `login_email` (targeted throttling): an attacker who knows a victim's email can lock the victim out of login for up to 24 hours by causing 100 failures (for example 5 failures from each of 20 addresses). That is a denial of service against a chosen account, which the per-address limits alone do not allow. It is acceptable because: the block is temporary and fixed-length, it needs 100 attempts that the attacker pays for, and it is detectable (operational signal `limit_login_email`, section 5.9). The ceiling is configurable (including a very high value) so the owner can tune it. The user decided to accept this trade-off (UD15). It also breaks RL-9 for this one key by intent: other addresses are affected by this email's block.

Key hashing (F-17): keys are hashed with HMAC-SHA-256 under a server-side secret (`IDENTITY_RATE_LIMIT_KEY`, base64, at least 32 random bytes, distinct from the JWT secret, same handling rules as DD3), not plain SHA-256. A reader of the table cannot test candidate email and address pairs without the key. Rotating it resets all counters (acceptable). Input to the HMAC: `scope|normalised email|address key` or `scope|address key` (the address key contains no `|`; the email is normalised exactly as for account lookup).

Mechanics:

- Table `identity_rate_limit` (section 5.4): `scope`, `key_hash`, `window_start`, `expires_at`, `hits`. Primary key `(scope, key_hash)`.
- Time: the application's injected `Clock` is passed as a parameter. SQL does not use `now()`, so tests control time (AC-56).
- Read check, per applicable key: `SELECT hits, expires_at WHERE scope=? AND key_hash=? AND expires_at > :now`. Blocked when `hits >= limit`. `Retry-After` is `ceil(expires_at - now)` seconds, at least 1, capped at that scope's window; with several blocking keys, the largest value (RL-5).
- Record (failure, ceiling, register): one atomic upsert:

```sql
INSERT INTO identity_rate_limit (scope, key_hash, window_start, expires_at, hits)
VALUES (:scope, :key, :now, :now + :window, 1)
ON CONFLICT (scope, key_hash) DO UPDATE SET
  window_start = CASE WHEN identity_rate_limit.expires_at <= :now THEN :now ELSE identity_rate_limit.window_start END,
  expires_at   = CASE WHEN identity_rate_limit.expires_at <= :now THEN :now + :window ELSE identity_rate_limit.expires_at END,
  hits         = CASE WHEN identity_rate_limit.expires_at <= :now THEN 1 ELSE identity_rate_limit.hits + 1 END
RETURNING hits, expires_at;
```

  The window never extends on later hits (RL-2). At `expires_at == now` the old window is over and a new one starts (AC-56).
- Register: the upsert is the check; `hits > 10` means 429. The 429 request itself is counted (RL-4).
- Login ceiling `login_verify_ip`: upsert right after validation; `hits > 60` means 429 (reason `limit_login_verify_ip`). The gate also reads it before validation so a throttled address is rejected cheaply.
- Success: delete the `login_email_ip` and `login_email` rows for that key. `login_ip` and `login_verify_ip` are untouched.
- 400, 429, 503 and success do not count toward the failure scopes (RL-1, AC-91).
- Re-check after the permit (RC-3, F-03): the first read happens at the gate, before the request may wait for a permit. After the permit is obtained and before verification, the three failure scopes are read again and the request ends with 429 (no verification, permit released) if any is now blocked. The failure upserts remain atomic. New bound: only requests that are verifying at that moment can overshoot, and at most `max-concurrent-hashes` (4) verifications run at once, so a key can be exceeded by at most 4 attempts per burst, instead of by the number of requests in flight. Spec tests are sequential and unaffected. Test ST-52 pins the bound.
- Purge: a scheduled job (`@Scheduled`, every 5 minutes) deletes rows with `expires_at < now - 1 minute`. Reads already ignore expired rows, so purge only bounds table size. Unknown-email rows for `login_email` live up to 24 hours; the table is bounded in practice by the per-address limits. A hard row cap is not added (YAGNI); ST-53 checks size after 100,000 distinct requests.
- Failure behaviour: if the database is unavailable, the request fails with the generic 500 (fail closed). A limiter that fails open would disable R17 exactly when the system is stressed.
- Configuration: section 5.11. Read once at startup (SD-Q13).

### DD5. Client address derivation (RL-11, RL-12, SD-Q6, SD-Q33, AC-92, AC-99, AC-100)

| Option | Fit | Principal cost |
|---|---|---|
| A. Own `ClientAddressResolver` in `identity` | ++ implements RL-11 and RL-12 exactly | Own code to test, in a security-sensitive spot. |
| B. Tomcat `RemoteIpValve` through `server.tomcat.remoteip.*` | + same walk right to left | Trusted list is a regex, not a list of CIDR ranges. Its built-in `internal-proxies` default matches private ranges, so "empty by default" needs an explicit non-matching regex. It rewrites the remote address globally for every consumer. |
| C. Spring `ForwardedHeaderFilter` or `server.forward-headers-strategy=framework` | -- | Trusts forwarded headers from any client, so an attacker rotates `X-Forwarded-For` to dodge every limit (violates AC-92). |

Recommendation: A (UD12). Cost accepted: about 60 lines of security-critical code and a thorough unit test table (ST-13).

Algorithm:

1. `remote = request.getRemoteAddr()`. Forwarded-header processing in Tomcat and Spring stays off (`server.forward-headers-strategy=none`, pinned).
2. If `remote` is not in `app.identity.trusted-proxies` (IPs or CIDRs), the answer is `remote`. `X-Forwarded-For` is ignored. `Forwarded`, `X-Real-IP`, `True-Client-IP`, `X-Originating-IP` are never read.
3. Otherwise gather all `X-Forwarded-For` header lines, split on commas, trim. Walk from the right, at most 32 entries (F-23). The first entry not in the trusted list is the client. If every entry is trusted, the answer is the left-most entry. If there is no header, the answer is `remote`. If more than 32 entries must be examined, fall back to `remote`.
4. Parse before match. Each entry must be an IPv4 dotted quad or an IPv6 literal, checked by a strict hand-written parser with no DNS (no ports, zone ids, leading zeros, octal, hex). `IpAddressMatcher` or `InetAddress.getByName` is only called on already-validated literals, so no host name is ever resolved. If an entry reached during the walk is not a valid literal, fall back to `remote` (safe: throttles the proxy as a whole rather than trusting garbage).
5. Canonical form: IPv4-mapped IPv6 becomes IPv4, IPv6 is lowercase and compressed.
6. Address key (UD6, RL-12): IPv4 is used in full. IPv6 is reduced to its /64 prefix (first 64 bits). The resolver returns two values: `address` (canonical full address, for logs, LOG-3) and `limitKey` (for counters). Cost accepted: users who share one /64 (some mobile carriers, shared networks) share counters, and an attacker with a /56 or /48 gets 256 or 65,536 times the budget (security review 6.5).
7. Narrow trust (F-23, RC-4): the trusted list must name the proxy addresses or the narrowest CIDR possible. Startup refuses `0.0.0.0/0`, `::/0`, an IPv4 prefix shorter than 16 or an IPv6 prefix shorter than 64 (both minimums configurable) outside `local` and `test`.

The same trusted list decides whether `X-Forwarded-Proto` is believed for the HTTPS check (section 5.6): one trust decision. Behind a proxy the trusted list must name it. If it does not, every client collapses into the proxy's address key and one attacker can use up the shared 20 failures and 10 registrations (security review 6.5). For that reason `require-https=true` with an empty trusted list stops the application at startup (RC-4).

### Further decisions (smaller, each with alternatives)

| ID | Decision | Alternatives | Principal cost accepted |
|---|---|---|---|
| DD6 | Hand-written validators returning `FieldError` lists; request body read as a JSON tree through a streaming scanner, not bound to a typed DTO | Bean Validation on DTOs; typed DTO with Jackson binding | Bean Validation cannot give `INVALID_TYPE` vs `REQUIRED` vs the spec's fixed rule order, and typed binding turns wrong-type input into a generic parse error. Cost: more code, covered by shared test vectors (section 9.4). |
| DD7 | Email uniqueness: store the normalised (ASCII-lowercase) email, `CHECK (email = lower(email))`, plain `UNIQUE (email)` | `citext` column; `UNIQUE INDEX ON lower(email)` | The application must normalise correctly, but the CHECK makes a mistake fail loudly. `citext` needs an extension and privilege. The functional index is redundant when data is already lowercase. |
| DD8 | API contract for the frontend: OpenAPI generated from code (springdoc), TypeScript types generated from it, thin hand-written fetch client | Hand-written types and client; contract-first YAML | The skill requires generation. Cost: two build-time tools to verify against Boot 4 (springdoc, `openapi-typescript`), and the controllers use a JSON tree, so the schema must be declared with explicit annotations. Fallback: hand-written types for three endpoints. OpenAPI endpoints are off by default and on only in `local` (NFR-3); the tools are build-time only and absent from the runtime artifact (ST-45). |
| DD9 | Password blocklist: a larger public list, filtered at build time to entries of 12 or more code points, bundled as a classpath text file and loaded into an in-memory `Set`; plus an email-derived check (section 5.10) | Keep the top-10k list only; database table; online breached-password API | The top-10k list blocks almost nothing at 12 or more characters (F-07). Cost of the chosen option: a bigger file and set in memory (size measured and recorded at build time), a licence and provenance check, restart to change. The online API is a non-goal. |
| DD10 | Identity owns the `SecurityFilterChain` | Chain in `shared` | Other modules rely on `identity` for authentication, which is a dependency direction we want. Cost: deviation from the skill's layout. |
| DD11 | Plain-HTTP refusal: the proxy refuses it (primary), the app also refuses it (defence in depth, fail-closed default) | App only; proxy only | The app check duplicates proxy config and trusts the forwarded scheme only from trusted proxies. Proxy-only has no fallback if the route is misconfigured. |
| DD12 | Persistence: Spring Data JPA for `identity_user`, `JdbcClient` for the rate-limit upsert | JPA for both; JDBC for both | Two styles in one module. The upsert with `RETURNING` is awkward in JPA. |
| DD13 | Unknown `/api` paths answer 404 `NOT_FOUND` for every caller (API-C12), implemented in the entry point and the MVC fallback; everything defined stays authenticated by default | Make all `/api/**` `permitAll` so MVC returns 404; return 401 to anonymous callers on unknown paths | `permitAll` on all `/api/**` would make any future endpoint public by mistake. A uniform 401 would leak slightly less, but spec v1.2 (API-C12, AC-95) says 404, and the spec wins. Cost: a small registry of defined paths (section 5.5). |

---

## 4. Decision summary

| DD | Recommended (approved by the user) | Alternatives considered | Principal cost accepted |
|---|---|---|---|
| DD1 | Memory plus `sessionStorage`, Bearer header (no spec change) | `localStorage`; HttpOnly cookie plus CSRF (spec change); memory only | Token readable by XSS for up to 30 minutes; per-tab sign-in |
| DD2 | Argon2id, 64 MiB, t=3, p=1; 4 permits, queue of 8, 1 s wait, 503 | bcrypt; scrypt; PBKDF2 | Memory per hash; BC provider; benchmark before prod; 503 under flood |
| DD3 | HS256 JWT, Spring/Nimbus, custom expiry validator, per-environment secret, `iss`, `aud` | EdDSA or ES256; RS256; opaque token | Leaked secret allows forgery; rotation logs everyone out |
| DD4 | PostgreSQL counters, fixed window upsert, five scopes, re-check after permit | In-memory; Redis | Extra DB writes per attempt; overshoot of at most 4 per burst; targeted throttling of a known email |
| DD5 | Own resolver, trusted list in config, IPv6 keyed by /64 | Tomcat RemoteIpValve; `ForwardedHeaderFilter` | Security-critical code to own and test; shared-/64 users share counters |

---

## 5. Backend design

### 5.1 Module layout (modular monolith)

Base package `com.smallapp1` and Gradle group `com.smallapp1` (UD7, sample). Gradle project in `/backend`, single module for now (skill: Gradle Kotlin DSL, version catalog `gradle/libs.versions.toml`).

```
backend/
  settings.gradle.kts, build.gradle.kts, gradle/libs.versions.toml, gradlew
  gradle/verification-metadata.xml          dependency checksums (section 9.5)
  src/main/java/com/smallapp1/
    Smallapp1Application.java
    shared/                         kept small
      web/        ApiError, ApiException, ApiErrorWriter, GlobalExceptionHandler
      time/       ClockConfig (Clock bean, UTC)
    identity/
      api/                          the ONLY package other modules may use
        AuthenticatedUser           record(UUID userId)
        CurrentUserProvider         interface: Optional<AuthenticatedUser> current()
      internal/
        web/        AuthController, JsonBodyReader, ApiHeadersFilter, ErrorBoundaryFilter,
                    BodyLimitFilter, SecureTransportFilter, DefinedApiPaths, ErrorMessages
        application/ RegistrationService, LoginService, CurrentUserService, RateLimitGate
        domain/     Email (normalise, validate), PasswordPolicy, CommonPasswordList,
                    FieldError, User (JPA entity), UserRepository
        security/   SecurityConfig, TokenService, TokenValidators, BearerEntryPoint,
                    JwtProperties, ClientAddressResolver, CurrentUserProviderImpl,
                    StartupGuards
        password/   PasswordHasher (Argon2id), HashBulkhead
        ratelimit/  RateLimitStore (JdbcClient), RateLimitPolicy, RateLimitPurgeJob, KeyHasher
        logging/    AuthEventLogger, OpsSignals, EmailMasker, SafeErrorLogger, RequestIdFilter
        config/     IdentityProperties
  src/main/resources/
    application.yml (prod-safe base), application-local.yml (explicit opt-out), application-dev.yml, application-prod.yml
    logback-spring.xml
    db/migration/V1__identity_create_user.sql, V2__identity_create_rate_limit.sql
    identity/common-passwords-12plus.txt  (+ SOURCE.md: upstream URL, version, licence, sha256, filter command)
  src/test/...
```

Boundary rules:

- `identity.api` exposes only `AuthenticatedUser` and `CurrentUserProvider`. Future modules call `CurrentUserProvider.current()`. They never see the JWT, the entity, the repository or the hash.
- `shared` holds no identity knowledge. It provides the error body type and the global handler. `identity` throws `ApiException(status, code, message, fields, headers)`.
- Data ownership: `identity` owns `identity_user` and `identity_rate_limit`. Other modules never read these tables, never join them, and never hold a foreign key to them. A future module stores the user id (UUID) and gets details through `identity.api`.
- Verification: a Spring Modulith test (`ApplicationModules.of(Smallapp1Application.class).verify()`) fails the build on a boundary break. `shared` is declared an open module (verify the annotation at build time). The Spring Modulith version aligned with Boot 4: verify at build time.
- Failure behaviour at the interface: `CurrentUserProvider.current()` returns empty when unauthenticated; it never throws.

### 5.2 Request pipeline (implements API-C8 of spec v1.2)

Servlet filters run outermost first. Orders are explicit constants.

| Order | Component | Applies to | Does |
|---|---|---|---|
| 1 | `ApiHeadersFilter` (with `RequestIdFilter`) | all `/api/**` | Sets `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` before anything else can write a response (API-C5). Generates a random request id (a server-made UUID; any incoming request id header is ignored) and puts it in the logging context (section 5.9). |
| 2 | `ErrorBoundaryFilter` | all `/api/**` | Catches any uncaught exception from the rest of the chain and writes the generic 500 body (API-15). Also catches `StackOverflowError` (recoverable, answer 500). Other `Error` types (for example `OutOfMemoryError`) are rethrown, because the JVM state is not trustworthy; the container restarts the process (section 12.3). Safe error logging (section 5.9). |
| 3 | `SecureTransportFilter` | the three defined endpoints (`DefinedApiPaths`), any method; active when `require-https=true` | First check of API-C8 (API-C9): if the request arrived over plain HTTP, answer 403 `HTTPS_REQUIRED` before reading the body or any other work, never a redirect. Adds HSTS on secure responses (section 5.6). An undefined path is not matched here, so it gets 404 even over plain HTTP, as spec AC-62 and AC-95 say (RC-7). Path matching uses the container-normalised path without path parameters, so `/api/auth/me;x=1` is matched like `/api/auth/me`. |
| 4 | `BodyLimitFilter` | `POST` to `/api/auth/register` and `/api/auth/login` only | Wrong methods pass through so MVC returns 405 first. Rejects `Content-Length` over 16,384 with 413 without reading. Otherwise reads at most 16,385 bytes; if the 16,385th byte exists, 413; else caches the bytes for later. Then content type: must be `application/json`, charset absent or UTF-8, else 415 (API-C7, API-C2). No JSON parsing here. |
| 5 | Spring Security chain | all | Stateless bearer authentication, deny by default. See 5.5. |
| 6 | `AuthController` | | `JsonBodyReader` (below), then the service: rate-limit gate, validation, business outcome. |

`JsonBodyReader` (API-C3, API-C11, RC-7, RC-14):

- It reads the cached bytes with a streaming parser and builds a tree. Duplicate keys, trailing tokens, a BOM, UTF-16, a non-object top level and an empty body give 400 `MALFORMED_REQUEST` with no `fields`.
- Character check (API-C11, scope aligned to spec v1.2): while streaming, every string, that is every property value and every property name, including unknown properties, is checked. An unpaired UTF-16 surrogate, or a control character U+0000 to U+001F or U+007F (raw or as an escape such as `\u0000`, `\n`, `\t`), gives 400 `MALFORMED_REQUEST`. Valid surrogate pairs are allowed. U+0080 to U+009F are not covered (spec: "not rejected by API-C11"). The value is never logged. This runs before the rate-limit gate (API-C8).
- Parser limits (RC-14, F-15), set on the streaming reader and verified against the Jackson version in Boot 4 at build time: maximum nesting depth 10, maximum number length 20 characters, maximum string length 16,384 (so a 10,000-character password still reaches validation and gets `TOO_LONG`, VAL-G3), maximum property name length 256. Exceeding a limit gives 400 `MALFORMED_REQUEST`. Test ST-10 (nesting 10,000 levels, 5,000-digit number, 16 KiB string, BOM, UTF-16).
- Unknown properties are ignored after the character check (API-C6).

Timeouts (RC-14): `server.tomcat.connection-timeout=10s` (also bounds slow bodies), `server.tomcat.threads.max=200`, `server.tomcat.accept-count=100`, `server.tomcat.max-http-header-size` left at its default of 8 KB. The proxy sets its own body, header and time-to-first-byte timeouts (devops, ST-26).

Order inside the services is exactly API-C8: gate, validation, business. Details in 5.3.

### 5.3 Component flows

Register (`POST /api/auth/register`):

1. Parse and character check (400 `MALFORMED_REQUEST`).
2. `RateLimitGate.hitRegister(limitKey)`: atomic upsert; over 10 gives 429 with `Retry-After`. Event reason `limit_register_ip`.
3. Validate (spec section 4): email VAL-E1..E8; password VAL-P1..P7 on the NFKC form, then the email-derived check (section 5.10); `confirmPassword` VAL-C1..C3. All failing fields in one 400, each field once. Password over 128 code points is rejected before hashing (VAL-G3). No log event for 400 (SD-Q22).
4. Normalise email: `strip()`, then explicit ASCII lowercase (not locale `toLowerCase()`).
5. `existsByEmail` then 409 (cheap, before the hash). Event `duplicate_email`.
6. Acquire a hashing permit (bounded queue, 1 s wait; otherwise 503, section DD2). Hash. Release the permit. Insert in a short transaction (`saveAndFlush`). The unique constraint is the real guard (API-4): a `DataIntegrityViolationException` for constraint `identity_user_email_uq` is caught outside the transaction and mapped to the same 409. Any other integrity violation is a 500. No hashing or permit wait happens inside a transaction.
7. 201 `{"email": "<normalised>"}`. No cookie, no token (API-2, AC-23). Event `registered`.

Two concurrent registrations of one email: both can pass step 5, both hash, one insert succeeds and one hits the constraint. Exactly one 201 and one 409 (API-4).

Login (`POST /api/auth/login`):

1. Parse and character check.
2. Gate (reads only, before validation, RL-3): `login_verify_ip`, `login_email_ip`, `login_ip`, and `login_email` (the email keys only when `email` is a string). Blocked gives 429, event `throttled` with the reason of the blocking scope (`limit_login_verify_ip`, `limit_login_email_ip`, `limit_login_ip`, `limit_login_email`; the largest `Retry-After` wins).
3. Validate per API-7a only: presence, type, email non-empty after trim and at most 254 code points, password non-empty and at most 128 code points after NFKC. No format, minimum or common-list check (SD-Q7). 400 `VALIDATION_FAILED`, counted nowhere (RL-1).
4. Ceiling (RC-1): upsert `login_verify_ip` for the address key; `hits > 60` gives 429 (`limit_login_verify_ip`).
5. Normalise email (strip, ASCII lowercase) and password (NFKC). Look up the user by email (no transaction held while hashing).
6. Acquire a hashing permit (at most 8 waiting, at most 1 s). If none: 503 `SERVICE_UNAVAILABLE`, `Retry-After: 2`. No failure is recorded, no auth event, an operational signal is counted.
7. Re-check (RC-3): read `login_email_ip`, `login_ip`, `login_email` again. If any is now blocked, release the permit and return 429 without verifying.
8. Verify: if found, `matches(password, storedHash)`; if not found, `matches(password, dummyHash)` and ignore the result (API-8a, AC-93). Release the permit.
9. Mismatch or unknown: upsert `login_email_ip`, `login_ip` and `login_email` (RL-1), event `login_failed` with internal reason `wrong_credentials` or `unknown_email`, return 401 `INVALID_CREDENTIALS`, message `Email or password is incorrect.`, no `fields` (API-7).
10. Match: delete the `login_email_ip` and `login_email` rows for that key (RL-10), issue the token, event `login_succeeded`, 200 `{accessToken, tokenType:"Bearer", expiresIn:1800}`.

The 401 for wrong password and unknown email shares one code path for building the response, so status, headers and body cannot diverge (AC-34). Counting is identical for known and unknown emails, so throttle behaviour does not reveal existence.

Current user (`GET /api/auth/me`): the security chain validates the JWT (5.5). The controller loads the user by `sub` and returns `{"email": ...}` (API-10). A missing user gives the same 401 (API-11). No rate limit (spec 3.5). It never touches the hashing bulkhead.

### 5.4 Data model and Flyway migrations

Naming follows the skill: `V<n>__<module>_<what>.sql`, tables prefixed `identity_`. Forward-only. Time is `timestamptz` (UTC). Hibernate runs with `ddl-auto=validate` and `open-in-view=false`.

`V1__identity_create_user.sql`:

```sql
CREATE TABLE identity_user (
    id            uuid         PRIMARY KEY,
    email         varchar(254) NOT NULL,
    password_hash varchar(255) NOT NULL,
    created_at    timestamptz  NOT NULL,
    CONSTRAINT identity_user_email_uq    UNIQUE (email),
    CONSTRAINT identity_user_email_lower CHECK (email = lower(email)),
    CONSTRAINT identity_user_email_len   CHECK (char_length(email) BETWEEN 3 AND 254)
);
```

- Case-insensitive uniqueness comes from storing only the lowercased value plus the CHECK (DD7).
- `id` is a random UUID generated by the application, used as `sub`. It holds no personal data. The user accepted the surrogate id (UD8).
- No other columns.
- `password_hash` holds the Argon2id encoded string (about 100 characters).

`V2__identity_create_rate_limit.sql`:

```sql
CREATE TABLE identity_rate_limit (
    scope        varchar(32) NOT NULL,
    key_hash     char(64)    NOT NULL,
    window_start timestamptz NOT NULL,
    expires_at   timestamptz NOT NULL,
    hits         integer     NOT NULL,
    PRIMARY KEY (scope, key_hash),
    CONSTRAINT identity_rate_limit_hits_pos CHECK (hits > 0)
);
CREATE INDEX identity_rate_limit_expires_idx ON identity_rate_limit (expires_at);
```

The key is an HMAC-SHA-256 hex value (DD4), so the table holds no raw email or address and cannot be tested against candidate pairs without the key. The user accepted this table as non-account data (UD8).

Database roles (RC-9, F-13), required in `dev` and `prod`:

- Two database users. The migration user (used by Flyway, env `DB_MIGRATION_USER`, `DB_MIGRATION_PASSWORD`) owns the tables and may run DDL. The runtime user (env `DB_USER`, `DB_PASSWORD`) has no DDL right and no ownership. Grants for the runtime user: `identity_user` SELECT and INSERT; `identity_rate_limit` SELECT, INSERT, UPDATE and DELETE. The grants are applied by a deployment step after migration (a documented SQL file `docker/postgres/grants.sql`, which the local compose setup also runs). Migrations themselves do not name roles, so they apply on any empty database.
- Startup guard (section 5.12): in `dev` and `prod` the application fails if the runtime user is a superuser or owns the identity tables.
- In `local`, one user may be used for both (a convenience, flagged in `.env.example`).
- Connection: `sslmode=verify-full` with a root certificate in `dev` and `prod` (startup guard on the JDBC URL). Pool: `spring.datasource.hikari.maximum-pool-size=10`, below the database `max_connections` (default 100). Hashing never holds a connection (flows above).
- PostgreSQL server settings (deployment): `log_statement=none` (or `ddl`), no parameter logging, `log_error_verbosity=terse` so error DETAIL lines (which carry `Key (email)=(...)` and failing rows with the hash) are not written, restricted access to the database log.
- Backups encrypted at rest with restricted access and a documented retention (UD21). No erasure feature; account deletion stays out of scope (R27, D13).

Flyway: in Boot 4 the Flyway starter and the PostgreSQL support artifact (`flyway-database-postgresql`) are separate; verify the names at build time. A migration test runs against an empty PostgreSQL container.

### 5.5 Spring Security configuration

- Stateless: `SessionCreationPolicy.STATELESS`. No `HttpSession`, no `JSESSIONID`, no `Set-Cookie` anywhere (AC-23). `spring.web.resources.add-mappings=false`, so no static resource handler exists on the backend.
- Disabled: CSRF (there is no cookie or other ambient credential; if DD1 moves to option C this must be re-enabled), `formLogin`, `httpBasic`, `logout`, `requestCache`, CORS (no `CorsConfigurationSource`, so no `Access-Control-*` headers; preflight is not approved, AC-94).
- Spring Security's own cache-control and content-type-options header writers are disabled, so `ApiHeadersFilter` is the single writer.
- Authorisation rules, in this order (RC-13, RC-7):
  1. `POST /api/auth/register`, `POST /api/auth/login`: `permitAll`.
  2. `GET /api/auth/me`: `authenticated`.
  3. Any other method on those three paths: `permitAll`, so MVC answers 405 with an `Allow` header (API-C4).
  4. Any other `/api/**` request: `authenticated` (fail closed for endpoints added later).
  5. `anyRequest().denyAll()` for everything outside `/api` on the backend port. There is no static content on the backend.
- Unknown `/api` paths (API-C12, AC-95, DD13): the authentication entry point does the dispatch. If the request path is under `/api` and matches no defined path (`DefinedApiPaths`, built at startup from the registered `@RequestMapping` patterns, any method), the answer is 404 `NOT_FOUND` with the standard body, for anonymous callers and for callers with a bad token alike. If the path is defined, the answer is 401 `UNAUTHENTICATED` with `WWW-Authenticate: Bearer`. For paths outside `/api` the answer is 404 `NOT_FOUND`. A caller with a valid token on an unknown path gets 404 from the MVC fallback. Defined paths of future modules are registered automatically, so they stay protected by rule 4.
- Request-rejected paths (Spring Security's strict firewall rejecting `//`, `%2e`, `%2f`, `;` variants): a `RequestRejectedHandler` writes 404 `NOT_FOUND` in the standard body with the two headers (never an HTML page). Path variants are tested (ST-14).
- Resource server: `oauth2ResourceServer(jwt)` with the decoder and validators of DD3, a `JwtAuthenticationConverter` that grants no authorities, header-only bearer resolution, and the custom `BearerEntryPoint` (exactly `WWW-Authenticate: Bearer`). There are no roles, so `AccessDeniedHandler` is unreachable; if it fires it returns the generic 401 shape.
- No `UserDetailsService` bean is defined. Boot's default user auto-configuration backs off when a `JwtDecoder` bean exists (verify; a generated default password in the log would violate R20).
- Password encoder: `PasswordHasher` wraps `Argon2PasswordEncoder`. It is not registered as a global authentication manager; login is a service method.
- Method security: not needed in v1 (no roles). Future modules call `CurrentUserProvider`.

### 5.6 Transport, headers and proxy assumptions (NFR-4, NFR-9, NFR-10, API-C9)

- TLS ends at the proxy (D12), a generic reverse proxy or ingress (UD1). The proxy-to-app hop is plain HTTP on a private network (UD16). This is an accepted risk: passwords are in clear inside that network. It holds only if the backend port 8080 and the management port 8081 are reachable from the proxy and nothing else (network policy or security group, devops, section 12.3). Direct access would bypass the proxy's TLS and header cleaning.
- Fail-closed configuration (RC-4, F-05): `app.identity.require-https` defaults to true in the base configuration. A start with no profile, or an unknown profile, behaves as `prod`: HTTPS required, OpenAPI off, only health exposed. `local` is the explicit opt-out (`application-local.yml`, which also sets `server.address=127.0.0.1` so a laptop does not expose a plain-HTTP API on the LAN, F-19). A test starts the application with no profile and asserts `HTTPS_REQUIRED` over plain HTTP and 404 on `/v3/api-docs` (ST-22).
- `SecureTransportFilter` (section 5.2): effective scheme is `X-Forwarded-Proto` only when the socket address is in the trusted-proxy list, otherwise `request.getScheme()`. If not `https`, the answer is 403 `HTTPS_REQUIRED` (UD4). It never redirects.
- The proxy must overwrite `X-Forwarded-Proto` and append to `X-Forwarded-For`. A client-supplied `X-Forwarded-Proto: https` on the proxy's plain-HTTP listener must not reach the app unchanged (ST-26).
- HSTS: `Strict-Transport-Security: max-age=31536000` on secure responses, exactly that value (SD-Q23), written by the filter. No `includeSubDomains` while the host topology is unknown.
- `Server` header: `server.server-header` set to empty, `X-Powered-By` not set (AC-59). Verified by test.
- Frontend document and asset headers (RC-8, NFR-10 becomes MUST in the spec). The security review's header set is adopted, delivered as HTTP response headers by the proxy on every frontend document and asset, never as a `<meta>` tag (devops, ST-38):

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; manifest-src 'self'
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
X-Frame-Options: DENY
Strict-Transport-Security: max-age=31536000
Cache-Control: no-cache            (index.html only; hashed assets may be cached long)
```

  Notes: `img-src data:` is dropped by the engineer if the bundle uses no data-URI images (smaller surface). The frontend must not use inline `style` attributes (`style-src 'self'`). The production build emits no inline scripts. The Vite dev server injects inline scripts for hot reload, so the CSP is verified against the production build behind the real proxy configuration (ST-37), not against `npm run dev`. Optional later hardening: `require-trusted-types-for 'script'`.
- Source maps: `build.sourcemap=false` for the production build; no `*.map` in the served directory (ST-36).
- The proxy must not route the management port or `/actuator`, `/v3/api-docs`, dotfiles; it serves only `/api/**` and the static frontend (ST-24, ST-26).

### 5.7 Diagnostic endpoints (NFR-3, SD-Q20)

- Actuator: only `health` (liveness and readiness), on a separate management port (`management.server.port=8081`) that the proxy does not route. `management.endpoints.web.exposure.include=health`, `management.endpoint.health.show-details=never`.
- OpenAPI endpoints (`springdoc.api-docs.enabled`, Swagger UI) are false in the base configuration and true only in `local`.
- `server.error.whitelabel.enabled=false`, `server.error.include-message=never`, `include-stacktrace=never`, `include-binding-errors=never`, `include-exception=false`.
- No `/h2-console`, no `/actuator/env`, no `/actuator/heapdump`. A test asserts those paths and `/error` give 404 on the public port (ST-15).

### 5.8 Error handling to the API-14 body

One `ApiError` record in `shared.web`:
`{ error: { code, message, fields?, retryAfterSeconds? } }`. `fields` and `retryAfterSeconds` are omitted when null. Content type `application/json`.

Two writers produce it: `GlobalExceptionHandler` (`@RestControllerAdvice`, MVC level) and `ApiErrorWriter` (filter level, used by the filters, the security entry point and the request-rejected handler). Both build from the same factory so wording and shape cannot drift.

| Condition | Status | `error.code` | Notes |
|---|---|---|---|
| Plain HTTP to the three defined endpoints (`require-https=true`) | 403 | `HTTPS_REQUIRED` | First check (API-C9). No redirect, body never read. |
| Undefined path under `/api`, any method, any caller | 404 | `NOT_FOUND` | API-C12, AC-95. Also for caller with bad or missing token, and for firewall-rejected path variants. |
| Wrong method on a defined path | 405 | `METHOD_NOT_ALLOWED` | `Allow` header from Spring |
| Body over 16,384 bytes | 413 | `PAYLOAD_TOO_LARGE` | Filter. |
| Content type not JSON/UTF-8, or missing | 415 | `UNSUPPORTED_MEDIA_TYPE` | Filter |
| Invalid JSON, non-object top level, duplicate key, empty body, parser limit exceeded, unpaired surrogate or control character (U+0000 to U+001F, U+007F) in any string or property name | 400 | `MALFORMED_REQUEST` | API-C3, API-C11. No `fields`. |
| Any rate limit hit (five scopes) | 429 | `RATE_LIMITED` | `Retry-After` header and `retryAfterSeconds` equal; capped at that scope's window (up to 86,400 for `login_email`) |
| Field rules fail | 400 | `VALIDATION_FAILED` | `fields` as in the spec |
| Duplicate email | 409 | `EMAIL_ALREADY_REGISTERED` | one field entry, `ALREADY_REGISTERED` |
| Wrong password or unknown email | 401 | `INVALID_CREDENTIALS` | |
| Missing, bad, expired, tampered, `alg none`, other-key token, deleted user, on a defined path | 401 | `UNAUTHENTICATED` | `WWW-Authenticate: Bearer` exactly |
| Hashing capacity: queue full, or no permit within 1 s | 503 | `SERVICE_UNAVAILABLE` | `Retry-After: 2` and `retryAfterSeconds: 2`. Not a failed login, no auth event, operational signal. |
| Any other uncaught exception, including database unavailable | 500 | `INTERNAL_ERROR` | exactly the generic shape, no `fields` (API-15) |

Rules:

- Messages are fixed strings from one `ErrorMessages` class (spec wording). No message is built from exception text. The 404 message is the spec's: `The requested resource was not found.`
- No exception message, class name, SQL or path reaches a response (R18, AC-59). The frontend never renders server `message` strings verbatim (ST-31).
- `ErrorBoundaryFilter` and the MVC handler log unexpected errors only through `SafeErrorLogger` (5.9).
- Spring MVC exceptions mapped explicitly: `HttpRequestMethodNotSupportedException` to 405, `HttpMediaTypeNotSupportedException` to 415, `HttpMessageNotReadableException` to 400 `MALFORMED_REQUEST`, `NoResourceFoundException` and `NoHandlerFoundException` to 404, the hashing-capacity exception to 503, everything else to 500.

### 5.9 Logging and operational signals (R20, R22, R27, LOG-1 to LOG-7, RC-5, RC-10)

Auth events, logger `auth.events`:

- One structured line per event, using Spring Boot's built-in structured logging (JSON to stdout, UD2, UD19) and the SLF4J key-value API. No new logging technology.
- Fields: `event` (`registered`, `duplicate_email`, `login_succeeded`, `login_failed`, `throttled`), `timestamp` (UTC, ISO-8601), `outcome`, `reason` (`wrong_credentials`, `unknown_email`, `duplicate_email`, `limit_login_email_ip`, `limit_login_ip`, `limit_login_verify_ip`, `limit_login_email`, `limit_register_ip`), `email_masked`, `source_ip` (full resolved address, SD-Q2), `request_id` (RC-10) and `user_id` (UD19: the account UUID, present when an account is identified: `registered`, `login_succeeded`, `login_failed` with `wrong_credentials`, `duplicate_email`; absent for `unknown_email` and throttles without an account). The UUID is pseudonymous and carries no email.
- Masking (LOG-3): first code point of the local part, `***`, then the domain: `j***@example.com`. Login input is not format-validated, so the masker never trusts it: the first character is kept only if it is a printable ASCII letter or digit, otherwise `?`. The domain is kept only if it matches `[A-Za-z0-9.-]{1,253}`, otherwise `invalid`. A value with no `@` gives `***`. Control characters cannot reach it (API-C11), and it still does not trust its input.
- Never logged: request bodies, passwords, hashes, tokens, `Authorization` headers, query strings. The Tomcat access log is off in all profiles, or logs method and path only.
- Registration validation failures (400), 403, 404, 413, 415, 503 and `MALFORMED_REQUEST` create no auth event (SD-Q22, ST-54, ST-62). Logout is client-side and not logged (LOG-4).

Operational signals, logger `auth.ops` (RC-10, F-11), separate from `auth.events`, no secrets:

- Counters kept in memory and emitted as one JSON line per signal at most once every 10 seconds, carrying `signal`, `count` since the last line and `interval_seconds`. Signals: `hash_capacity_saturated` (503s), `me_unauthenticated` (401 on `/me`, forged or expired tokens), `rate_limited` by reason (429s, including `limit_login_email`), `duplicate_registrations`, `request_rejected_malformed`. No emails, no addresses, no tokens. Alert thresholds are a devops task.
- Purpose: make the attacks in the security review visible (registration probing, token forging, flood, targeted throttling) without logging per-request noise.

Framework and error logging (RC-5, F-06):

- `SafeErrorLogger` is the only error output of our code: it logs the exception class, the SQLState for SQL exceptions and the stack frames, never exception messages (PostgreSQL messages carry `Key (email)=(...)` and `Failing row contains (...)` with the hash).
- Framework loggers that print SQL exception text are silenced: `org.hibernate.engine.jdbc.spi.SqlExceptionHelper` set to OFF, `org.postgresql` OFF, and the HikariCP pool loggers at ERROR without exception messages (exact logger names verified against the chosen versions at build time). As a catch-all, `logback-spring.xml` carries a filter that drops any log event whose throwable chain contains a `java.sql.SQLException` unless it came from `SafeErrorLogger`.
- Other settings: `spring.jpa.show-sql=false`; Hibernate SQL and binder loggers at WARN or above in every profile; `spring.mvc.log-request-details=false`; `logging.level.org.springframework.security` not above INFO in prod; no `DEBUG` in prod.
- Tests: canary scan of all stdout and stderr (ST-60) and forced duplicate race and constraint failure (ST-61), including at DEBUG for `com.smallapp1`, Spring and Hibernate, and the database container log.
- Heap dumps (F-16): the JVM runs without `-XX:+HeapDumpOnOutOfMemoryError` (or the dump path is a restricted volume treated as secret) and with `-XX:+ExitOnOutOfMemoryError`. A dump would contain plain passwords and the JWT secret.

Retention (LOG-5, AC-64, UD2, UD19): 90 days. The application writes structured JSON to stdout only. The log platform and the retention setting are a deployment task (section 12.3). Until a platform exists, R22 retention is open, not met (security F-22); the deploy note must record the 90-day value, who may read the logs, and where it is configured. If a file appender is ever used, the logback policy is a daily `TimeBasedRollingPolicy` with `maxHistory` 90. Logs are not exposed through any endpoint (LOG-7).

### 5.10 Password blocklist and email-derived check (VAL-P5, RC-6, DD9, UD20)

- Source: a larger public password list bundled with the app instead of only the SecLists `10k-most-common` list. Candidate: one of the SecLists top-one-million lists (exact upstream file name, path and licence: verify at build time; a licence and provenance check is part of the story). The raw download is not committed. A small script (`scripts/build-password-list.*`) downloads a pinned version, applies NFKC, keeps only entries with 12 or more code points, lowercases with `Locale.ROOT`, removes duplicates and writes `identity/common-passwords-12plus.txt` plus `SOURCE.md` (upstream URL, commit or version, licence, SHA-256 of the upstream file, command). The filtered file is committed. The top-10k entries of 12 or more characters are a subset and are not needed separately.
- The effective entry count (entries of 12 or more characters) is measured when the list is built and recorded in `SOURCE.md` and the PR (ST-35). I did not count it here. If the count is too small to be useful, a larger source is chosen before release (decision recorded in the PR).
- Loaded once at startup into a `Set<String>`. Startup fails if the file is missing or has fewer than the minimum entry count stated in `SOURCE.md` (guards against truncation; the checksum is pinned by a test, ST-35). Memory: sized from the measured count; I expect a few megabytes to tens of megabytes (verify, and include it in the heap sizing).
- Match: NFKC-normalise the candidate, lowercase with `Locale.ROOT`, `contains` (no trimming, VAL-P5). A test registers a set of obviously weak 12-character passwords (keyboard walks, common word plus digits) and expects `COMMON_PASSWORD` (ST-56).
- Email-derived check (new rule, proposed spec rule VAL-P8, field code `CONTAINS_EMAIL`): on register only, after VAL-P5, the NFKC-normalised, lowercased password is rejected when it equals the normalised email, or contains the full normalised email, or contains the local part of the normalised email when that local part has 4 or more code points. The message is chosen by the spec author (proposed: `Password must not contain your email address.`). Not applied at login (SD-Q7). The check uses the email as sent after trimming and lowercasing, and runs when `email` is a non-empty string, even if the email itself has a format error.
- Entries shorter than 12 code points can never match at registration because `TOO_SHORT` is reported first (G7), so the filtered list loses nothing.
- Tests read entries from this same resource (spec section 9 preamble).

### 5.11 Configuration properties

Bound at startup into one immutable `@ConfigurationProperties` record (`app.identity`), validated with `@Validated`. Changes take effect on restart (RL-8, SD-Q13). Environment variable overrides use Spring's relaxed binding. No secret has a default.

| Property | Default | Notes |
|---|---|---|
| `app.identity.jwt.secret` | none, required outside `test` (env `IDENTITY_JWT_SECRET`) | base64, at least 32 bytes, weak-value guard, not printed |
| `app.identity.jwt.issuer` | none outside `local` and `test` (`smallapp1-local` in local) | per environment (UD22) |
| `app.identity.jwt.audience` | none outside `local` and `test` (`smallapp1-api-local` in local) | per environment (UD22) |
| (token lifetime) | constant 1800 s | spec: `expiresIn` MUST equal 1800 |
| (request body limit) | constant 16,384 bytes | spec constant (SD-Q12) |
| `app.identity.password.argon2.memory-kib` | 65536 | startup check: at least 19456 |
| `app.identity.password.argon2.iterations` | 3 | startup check: at least 2 |
| `app.identity.password.argon2.parallelism` | 1 | at least 1 |
| `app.identity.password.max-concurrent-hashes` | 4 | permits |
| `app.identity.password.max-waiting` | 8 | waiting requests beyond this get 503 immediately |
| `app.identity.password.hash-wait` | `PT1S` | maximum wait for a permit |
| `app.identity.password.retry-after` | `PT2S` | 503 `Retry-After` |
| `app.identity.rate-limit.key-secret` | none, required outside `test` (env `IDENTITY_RATE_LIMIT_KEY`) | base64, at least 32 bytes, not the JWT secret |
| `app.identity.rate-limit.login.window` | `PT15M` | RL-8 (applies to the three 15-minute scopes) |
| `app.identity.rate-limit.login.max-per-email-ip` | 5 | RL-8 |
| `app.identity.rate-limit.login.max-per-ip` | 20 | RL-8 |
| `app.identity.rate-limit.login.max-verify-per-ip` | 60 | RC-1 ceiling; review after the benchmark |
| `app.identity.rate-limit.login-account.window` | `PT24H` | UD15 |
| `app.identity.rate-limit.login-account.max-failures` | 100 | UD15 |
| `app.identity.rate-limit.register.window` | `PT1H` | RL-8 |
| `app.identity.rate-limit.register.max-per-ip` | 10 | RL-8 |
| `app.identity.trusted-proxies` | empty list | IPs or CIDRs (SD-Q6); must be set when `require-https=true` |
| `app.identity.trusted-proxies-min-prefix-ipv4` / `-ipv6` | 16 / 64 | startup guard |
| `app.identity.require-https` | true (false only in `local`, `test`) | fail closed (RC-4) |
| `app.identity.ops.signal-interval` | `PT10S` | operational signal emission |
| `server.tomcat.threads.max` | 200 | reserved capacity argument (DD2) |
| `server.tomcat.connection-timeout` | `10s` | slow-body bound (RC-14) |
| `spring.datasource.url`, `.username`, `.password` | env `DB_URL`, `DB_USER`, `DB_PASSWORD`, no defaults | runtime user, no DDL |
| `spring.flyway.user`, `.password` | env `DB_MIGRATION_USER`, `DB_MIGRATION_PASSWORD` | migration user; may equal the runtime user only in `local` |
| `spring.datasource.hikari.maximum-pool-size` | 10 | below database `max_connections` |

Profiles: `local`, `dev`, `prod` (spec D12). `test` is a Gradle test profile only. The base `application.yml` is the prod-safe configuration. No secret is committed. Local values come from a git-ignored `.env`; `.env.example` holds placeholders only.

### 5.12 Startup guards (RC-4, RC-9, ST-05, ST-22, ST-23)

`StartupGuards` runs at startup and stops the application with a clear message that contains no secret. Applied in every profile except `local` and `test` (so `dev`, `prod` and any unknown or missing profile):

- `require-https` is true.
- `trusted-proxies` is non-empty, has no `0.0.0.0/0` or `::/0`, no entry shorter than the configured minimum prefix.
- JWT secret and rate-limit key: valid base64, at least 32 bytes, not identical bytes or a short repeating pattern, not the `.env.example` placeholder; the two secrets differ; issuer and audience are set.
- Argon2 parameters at or above the floor.
- Database URL requires TLS with verification (`sslmode=verify-full`); the runtime user is not a superuser (`rolsuper`) and does not own the identity tables.
- `management.endpoints.web.exposure.include` is exactly `health`; OpenAPI is disabled.
- Password list loaded and above the minimum entry count.

---

## 6. Frontend design

Conventions come from the `react-frontend` skill: Vite, TypeScript `strict`, React Router, TanStack Query, React Hook Form with Zod, Vitest, React Testing Library, MSW, Playwright, ESLint and Prettier. React, React Router, TanStack Query, React Hook Form and Zod: latest stable majors at scaffold time (React 19, React Router 7, TanStack Query 5, React Hook Form 7 and Zod 4 as I know them; verify at build time). Node: current LTS, pinned in `.nvmrc` and `engines` (verify at build time). No library beyond this list without asking, except the security lint plugin and axe package named in section 9.5 and 8.2.

### 6.1 Structure

```
frontend/
  index.html, vite.config.ts, tsconfig.json, eslint.config.js, package.json, .nvmrc, .npmrc
  playwright.config.ts, vitest.config.ts
  src/
    main.tsx
    app/
      router.tsx            routes, lazy-loaded pages
      providers.tsx         QueryClientProvider, AuthProvider, FlashProvider
      RequireAuth.tsx       guard for /account
      RedirectIfSignedIn.tsx guard for /register and /login (FE-16)
      RouteFocus.tsx        focus h1 and set document.title on navigation
    features/
      auth/
        api/        authApi.ts (register, login, me), types.ts
        model/      tokenStore.ts, AuthContext.tsx, useAuth.ts, flash.ts
        schemas/    emailSchema.ts, registerSchema.ts, loginSchema.ts (Zod), characters.ts
        components/ RegisterForm.tsx, LoginForm.tsx, AccountPage.tsx
        pages/      RegisterPage.tsx, LoginPage.tsx, AccountPageRoute.tsx
        messages.ts all user-visible wording in one place
        __tests__/
    shared/
      api/httpClient.ts      fetch wrapper
      ui/                    TextField, PasswordField, FormMessage, LiveRegion, BusyButton, Spinner
      a11y/                  focusFirstInvalid.ts
    api/generated/           generated types (DD8). Never hand-edited.
  e2e/                       Playwright specs
```

Features do not import each other's internals (only `auth` exists today; future features call `useAuth` through a public `features/auth/index.ts`).

### 6.2 Routes and guard (FE-11, FE-12, FE-15, FE-16)

| Path | Page | Guard |
|---|---|---|
| `/register` | RegisterPage | `RedirectIfSignedIn` |
| `/login` | LoginPage | `RedirectIfSignedIn` |
| `/account` | AccountPage | `RequireAuth` |
| `*` and `/` | redirect to `/login` (or `/account` when signed in) | |

Guards redirect only to these fixed routes. A `returnTo` parameter is not used; if one is ever added it must be an allow-listed relative path (security FE-E2).

`RequireAuth`:

1. No token in the store: `<Navigate to="/login" replace />`. Nothing from the page renders.
2. Token present: run the `me` query. While pending, show a loading indicator (live region "Loading your account") and no protected content (FE-11, AC-83).
3. 200: render the page with the email.
4. 401: the HTTP client's unauthorised handler calls `signOut('expired')`, which clears token, query cache and sets the flash `sessionEnded`, then navigation goes to `/login` (FE-12, AC-82).
5. Network error, timeout or 5xx: show "We could not load your account. Try again." with a retry control, and the Sign out button, no other content.

`RedirectIfSignedIn`: no token means render the screen. A token means run the `me` query: pending shows the loading indicator; 200 navigates to `/account` with `replace`; 401 clears the token and shows the screen without a "session ended" message. A test guards against redirect loops (security FE-D1).

Back/forward cache (FE-15): `AuthProvider` registers a `pageshow` listener. If `event.persisted` is true it re-reads the store and re-evaluates the guards.

### 6.3 Auth context and token store (DD1)

- `tokenStore` (module-level): `get()`, `set({accessToken, expiresAt})`, `clear()`. `expiresAt = Date.now() + expiresIn * 1000`, used only to skip requests with an obviously expired token. It mirrors to `sessionStorage` under one key and reads it at module start. A malformed value or past `expiresAt` is discarded. Only `tokenStore` touches the token key (lint-enforced, ST-30).
- `AuthContext` exposes `status` (`signedOut` or `hasToken`), `signIn(loginResponse)`, `signOut(reason?: 'user' | 'expired')`. `signOut` clears the store and `queryClient.clear()`, sets the flash, and navigates with `replace`.
- Flash messages (FE-3, FE-12, FE-14, SD-Q19): an in-memory `FlashProvider` holds one message kind (`registered`, `signedOut`, `sessionEnded`). The login page reads it, announces it, and clears it on unmount or on the next submit. It is not in history state or storage, so it shows once and not after a reload.

### 6.4 API client

- `httpClient.ts`: relative URLs under `/api` only, so the token is attached only to the same origin. `Authorization: Bearer <token>` is added only when a token exists and the target starts with `/api/` (ST-32 spies on `fetch`). No cookies are involved.
- Timeout 10 s with `AbortSignal.timeout(10_000)` (SD-Q21). A timeout, a network failure, a 5xx and any unexpected status (including 413, 403, 404) map to one error shown as "Something went wrong. Please try again."
- Status mapping beyond that (spec v1.2): 503 `SERVICE_UNAVAILABLE` shows "The service is busy. Try again in N seconds." from `Retry-After` (FE-21, AC-96); 400 `MALFORMED_REQUEST` shows "Remove characters that are not allowed and try again." above the form with the email kept (AC-101); 429 as in 6.5.
- Errors are parsed into a typed `ApiError` (`code`, `message`, `fields`, `retryAfterSeconds`). The server `message` and `fields[].message` are never rendered; the UI uses its own wording from `messages.ts` selected by `code` and field code (ST-31).
- A 401 on a request that carried a token calls the registered `onUnauthorized` handler (FE-12). A 401 `INVALID_CREDENTIALS` from login does not.
- Types come from `src/api/generated` (DD8).

### 6.5 Forms (R1 to R3, R7, FE-1 to FE-10, FE-17, FE-18, FE-21)

- React Hook Form with a Zod resolver. `<form noValidate>`. Password inputs allow paste (ST-33).
- Register schema mirrors the spec's section 4 (VAL-E1..E8, VAL-P1..P4, VAL-P6 NFKC then code-point length, VAL-C1..C3). The common-password check and the email-derived check are server-side; the client shows the server's result by field code. Login schema: presence and maximum length only (API-7a).
- Control characters (AC-101): a client check rejects U+0000 to U+001F and U+007F in the three fields before sending, with the field message "Remove characters that are not allowed." (wording from the spec). Unpaired surrogates cannot be typed and are left to the server.
- Email rule: one `isValidEmail` function implementing VAL-E8 (hand-written, not a permissive library regex). Frontend and backend run the same vector file (section 9.4).
- Server `fields` errors are applied with `setError` per field and focus moves to the first invalid field after a failed submit (FE-18). The email is kept; passwords may be cleared (R3, AC-16).
- 409: email field error "This email is already registered. Sign in instead." with a link to `/login` (FE-6).
- 401 on login: one form-level message `Email or password is incorrect.`, email kept, password cleared (FE-9).
- 429: "Too many attempts. Try again in N minutes." with N rounded up from `Retry-After`; under 60 seconds "Try again in N seconds." (FE-17, AC-58a). The account ceiling (`login_email`) can give a `Retry-After` up to 86,400 s; for 3,600 s or more the message uses whole hours ("Try again in about N hours."), a spec change (section 12.2). Email kept. The message never says the credentials were wrong.
- Busy state: the submit button is disabled and shows a busy indicator while pending, a ref guard blocks a second submit before React re-renders (AC-80), and a visually hidden `role="status"` text announces "Creating account" or "Signing in".
- Accessibility: every input has a visible `<label>`, errors are linked with `aria-describedby` and `aria-invalid`, form-level and flash messages use `role="alert"` or `role="status"`, focus goes to the page `<h1>` on route change, colour is never the only indicator, contrast at least 4.5:1 (FE-18, R25).
- Autocomplete attributes as FE-2.
- All user-visible wording lives in `messages.ts` and equals the spec's wording.

### 6.6 Account page (FE-10, UD22)

Shows the email from `me` and a "Sign out" button, nothing else (UD21 below: the page stays "show my email" only until DD1 and D5 are revisited). Rendered as text only.

### 6.7 Build output (RC-8, ST-36)

`vite build` with `build.sourcemap=false`, no inline scripts, no third-party origin in any asset URL, no secrets in the bundle. `index.html` is served with `Cache-Control: no-cache` by the proxy; hashed assets may be cached.

---

## 7. Dev setup (local and dev)

### 7.1 Services and repository hygiene

- `/.gitignore` is created before the first code commit (F-19, ST-21). It covers at least: `.env`, `.env.*` except `.env.example`, `*.pem`, `*.key`, `*.p12`, `*.hprof`, `build/`, `.gradle/`, `node_modules/`, `dist/`, `coverage/`, `playwright-report/`, `test-results/`, IDE folders, `*.log`.
- `/docker-compose.yml`:
  - Service `db`: image `postgres:18` (a version I am confident exists; verify the tag at build time), port bound to `127.0.0.1:5432:5432` only, a named volume, a `pg_isready` healthcheck. Server settings passed as `-c log_statement=none -c log_error_verbosity=terse`. An init script creates the two roles (migration user and runtime user) and a database; `grants.sql` applies the runtime grants after migration (section 5.4).
  - Credentials come from `.env` (git-ignored). `.env.example` is committed with placeholders only, and the placeholder for each secret is instruction text that fails the startup guard (`IDENTITY_JWT_SECRET=<run: openssl rand -base64 32>`, `IDENTITY_RATE_LIMIT_KEY=<run: openssl rand -base64 32>`).
- The backend and frontend run on the host. The `local` profile binds the backend to `127.0.0.1`.
- The backend is built as a container image for dev and prod by the devops-engineer (generic container deployment, UD1): non-root user, no `.env`, no secrets in layers or build arguments, no dev tooling in the image (ST-24).

### 7.2 Same origin through the Vite proxy (NFR-9)

`vite.config.ts` proxies `/api` to `http://localhost:8080` and does not enable CORS. The browser only talks to `http://localhost:5173`, so the API sends no `Access-Control-*` header. In local, the backend sees the Vite process as the socket address. The trusted-proxy list stays empty (AC-92 default). Plain HTTP is allowed in local (`require-https=false`).

In `dev` and `prod`, the proxy or ingress terminates TLS, serves the built frontend from `/` with the headers of 5.6, and routes `/api` to the backend. Details belong to the devops-engineer.

### 7.3 Ports

Frontend dev server 5173, backend 8080, management (health) 8081, PostgreSQL 5432.

---

## 8. Test strategy

Rules from the skills: one test per acceptance criterion, named with the AC id; security tests are also named with their ST id from `docs/security/user-auth.md` section 8; deterministic, no sleeps; MSW at the network boundary; Testcontainers for PostgreSQL.

### 8.1 Backend

| Layer | What | Tools | ACs and STs |
|---|---|---|---|
| Unit | Email normalise and VAL-E8 vectors; password rules, NFKC, code-point length, blocklist, email-derived check; masker; `ClientAddressResolver` table (empty list, trusted socket, spoofed leftmost entry, all-trusted chain, garbage entry, more than 32 entries, port and zone id and octal and hex, IPv6 /64 grouping, IPv4-mapped IPv6, hostnames never resolved, other forwarded headers ignored); rate-limit SQL semantics with a fake clock; token service and expiry validator at 0, 1, 1799, 1800, 1801 s; Argon2 parameter floor; character check (lone surrogate, NUL, tab, CR, LF, U+007F raw and escaped, in names and unknown properties; accepted: space, U+3000, U+0080 to U+009F, valid emoji pair) | JUnit 5, Mockito, fixed `Clock` | AC-4..13, 17..22, 39, 56, 65, 86, 87, 92, 98, 99, 100; ST-02, 03, 12, 13, 56 |
| JWT matrix | Every row of the negative matrix against `/me` (alg none, other algorithms, tampering, wrong `iss`/`aud`, `exp` boundary, header tricks `jku`/`kid`/`crit` with a network-denying double, two headers, query string, Basic, empty bearer) | JUnit parameterised | AC-39, 40, 41; ST-01, 03, 04 |
| Integration | Full Spring context with a PostgreSQL Testcontainer, Flyway on an empty database, real filters and security chain | Testcontainers, Spring Boot Test | all API ACs |
| Concurrency | Two threads register the same email, 50 repetitions: always exactly one 201 and one 409, no 500, no duplicate row | JUnit 5 | AC-17, API-4; ST-18 |
| Rate limiting | 5/6, 20/21, 10/11 sequences; reset on success; 400 not counted; `Retry-After` bounds; boundary at one second before and at expiry; two IPv6 addresses in one /64; config change after restart; new ceiling (60 successful logins then 429, failure counters unchanged); account ceiling (100 failures over several addresses then 429 even with correct credentials, unknown emails counted alike, success resets, expiry after 24 h); race test with blocked hasher (overshoot at most 4) | JUnit 5 | AC-51..58, 89..92, 99, 100; ST-50, 52, 53 |
| Bulkhead | `max-concurrent-hashes=1`, `max-waiting=1`: queue full gives immediate 503, wait over 1 s gives 503, `Retry-After: 2`, no failure counted, no auth event; while saturated `GET /me` with a valid token returns 200 within a fixed deadline, using more callers than a reduced Tomcat thread pool | JUnit 5 | AC-96, 97; ST-51, 54 |
| Unknown-email path | Test double `PasswordHasher` records calls: the unknown-email path verifies once, as for a wrong password; the dummy is built from the live configuration | JUnit 5 | AC-93; ST-55 |
| Response shape | Identical 401 for wrong password and unknown email; headers on every status; no `Access-Control-*`, `Server`, `X-Powered-By`; no stack trace on forced DB fault; 404 for undefined `/api` paths for anonymous, bad-token and valid-token callers; 405 with `Allow` | MockMvc | AC-33, 34, 59, 85, 94, 95; ST-07, 16 |
| Input hardening | AC-46 matrix generated from a table; AC-47 bodies; AC-48 content types; AC-49 sizes; AC-84 extra property; parser abuse (nesting, huge numbers, 16 KiB string, BOM, UTF-16, duplicate keys) never 5xx | JUnit parameterised | AC-46..50, 84, 98; ST-10, 11 |
| Paths | Path and method matrix (`/api/auth/me/`, `;x=1`, `ME`, `//`, `%6d`, `%2f`, `..`, method override headers, OPTIONS, TRACE, HEAD) all give JSON 401, 404 or 405; non-`/api` paths give 404, never static, error page or Actuator | MockMvc | ST-14, 15 |
| Transport | Profiles: plain HTTP to the three endpoints gives 403 `HTTPS_REQUIRED`, no redirect, no account; undefined path over plain HTTP gives 404; `X-Forwarded-Proto` believed only from a trusted address; HSTS exact; `local` works; no-profile start behaves as prod | Boot test | AC-62; ST-22 |
| Startup guards | Each guard of 5.12 refuses to start; the application starts when all hold | JUnit 5 | ST-05, 06, 12, 23 |
| Logging | Logback `ListAppender` on `auth.events` and `auth.ops`: one event per type with expected fields (`request_id`, `user_id` rules), masked email, no secret; scan of all captured stdout and stderr and the database container log at default and DEBUG for canary passwords, hashes, tokens, full emails and `Failing row contains`; injection values (`"`, `\`, `}`, U+0085, `%s`, `${jndi:...}`) stay one valid JSON line | JUnit 5 | AC-61, 63, 71; ST-19, 60, 61, 62 |
| Boundary | `ApplicationModules.of(...).verify()` | Spring Modulith | skill checklist |
| Migration | Flyway on empty DB; uppercase email fails the CHECK; duplicate fails the UNIQUE; runtime user cannot run DDL | Testcontainers | DD7; ST-17, 23 |
| Review items | AC-60 (hash method sign-off), AC-64 (retention), AC-72 (ASVS), ST-02, ST-20, ST-25, ST-44, ST-63, ST-64 | security-engineer | |

AC-65 note: a Boot test replaces the `Clock` bean with a mutable test clock.

### 8.2 Frontend

| Layer | What | Tools | ACs and STs |
|---|---|---|---|
| Unit | Zod schemas against the shared vectors; `isValidEmail`; control-character check; Retry-After to message (minutes, seconds, hours); tokenStore expiry discard | Vitest | AC-4..13 (client side), 58a, 101 |
| Component | Forms by role and label: field errors, kept email, 409 link, 401 message, 429 message, 503 message, malformed-request message, busy state and single request, timeout/5xx/413 generic message, flash shown once; guard cases including no loops; sign out then Back; `pageshow` persisted; server `message` containing HTML is never rendered; `/account` renders the email as text; paste allowed | Vitest, React Testing Library, MSW | AC-14..16, 24, 26, 30, 31, 35..37, 40, 42..44, 80..83, 96, 101; ST-31, 32, 33, 34 |
| Static checks | ESLint `react/no-danger` as error, a lint rule or CI grep forbidding `localStorage`, `document.cookie`, `eval`, `new Function`, `innerHTML` in `src/`; token key only in `tokenStore` | ESLint | ST-30 |
| Accessibility | Automated scan per screen per state with the WCAG 2.2 AA rule set (axe-core based; package and `wcag22aa` tag support: verify at build time) | Vitest plus axe | AC-68 |
| Build and headers | Production build has no `*.map`, no inline script, no third-party origin; a script injected into the page is blocked by CSP; zero `securitypolicyviolation` events and console errors during the flows; document and asset headers as 5.6 | Playwright against the built bundle behind the real proxy configuration | ST-36, 37, 38 |
| End to end | Real backend, PostgreSQL and built frontend: register, login, `/account`, sign out; Back after sign out; reload within 30 minutes keeps the session; forged or expired token injected into `sessionStorage` by an init script goes to `/login` | Playwright | AC-24, 32, 37..40, 43, 44, 67, 82 |
| Browsers | Playwright projects Chromium, Firefox, WebKit, plus Edge through the `msedge` channel; "latest two versions" checked by running the latest in CI and the previous on a schedule or manually, with the date recorded | Playwright | AC-70 |
| Manual | Keyboard-only pass and screen reader pass | tester | AC-69 |

### 8.3 Not testable by machine, handed to review

AC-60, AC-64, AC-67 (design half, this document), AC-69, AC-72.

---

## 9. Build, run and security-scan commands (to be copied into `CLAUDE.md`)

I may only write under `docs/design/`, so I propose this text for the parent agent or the user to merge into `CLAUDE.md`. The Kafka and OIDC lines in the current starter do not apply and should be replaced.

```
## Project
- Name and purpose: smallapp1, a sample app demonstrating registration and login.
- Repository layout: /backend (Spring Boot, module `identity`, package com.smallapp1), /frontend (React + TypeScript), /docs, /contract (shared test vectors), /scripts, docker-compose.yml at the root.

## Stack
- Backend: Java 25, Spring Boot (latest stable), Gradle (Kotlin DSL), PostgreSQL, Flyway, Spring Modulith. No Kafka.
- Frontend: React + TypeScript, Vite, React Router, TanStack Query, React Hook Form + Zod.
- Auth: the app's own email + password, Argon2id hashes, HS256 JWT access tokens (30 minutes), no OIDC.

## Commands
- Local services: `docker compose up -d db` (needs .env, copy from .env.example)
- Backend build and test: `cd backend && ./gradlew build`   (tests, Modulith verification, static checks)
- Backend dependency scan: `cd backend && ./gradlew dependencyCheckAnalyze`   (OWASP Dependency-Check; needs NVD_API_KEY in the environment)
- Backend run: `cd backend && set -a && . ../.env && set +a && ./gradlew bootRun --args='--spring.profiles.active=local'`
- Frontend install: `cd frontend && npm ci`
- Frontend dev server (proxies /api to :8080): `cd frontend && npm run dev`
- Frontend lint / typecheck / unit tests: `cd frontend && npm run lint && npm run typecheck && npm test`
- Frontend dependency audit: `cd frontend && npm audit --audit-level=high`
- Frontend end-to-end: `cd frontend && npm run test:e2e`  (needs db and backend running)
- Generate API types: `cd frontend && npm run gen:api`
- Secret scan: `./scripts/secret-scan.sh`   (runs gitleaks over the working tree and history)
- All local security checks: `./scripts/security-check.sh`   (dependencyCheckAnalyze, npm audit, secret scan)
- Rebuild the password blocklist: `./scripts/build-password-list.sh`

## Environments and access
- Environments: local, dev, prod. TLS ends at the reverse proxy; plain HTTP only in local. Unknown or missing profile behaves as prod.
- Required environment variables: DB_URL, DB_USER, DB_PASSWORD, DB_MIGRATION_USER, DB_MIGRATION_PASSWORD, IDENTITY_JWT_SECRET, IDENTITY_RATE_LIMIT_KEY, plus the issuer and audience for dev and prod (never committed). Secrets differ per environment.
- Risk owner for accepted risks: the user (project owner).
```

Backend task names beyond `build`, `test`, `bootRun` come from the plugins named; `npm` script names and the scripts under `/scripts` are the contract the engineer implements.

### 9.4 Shared validation vectors

A single JSON file `/contract/validation-vectors.json` holds the spec section 10 table as data: field, input, expected code. Both the backend unit tests and the frontend Vitest suite read it, which supports R16. Recipes for the 253/254/255-character emails are generated in test code from the spec's recipe. Control-character and surrogate vectors expect `MALFORMED_REQUEST` (server) or the client message (screen). Email-derived password cases are included.

### 9.5 Local dependency and secret scanning (UD18, ST-21, ST-40 to ST-45)

The CI platform is TBD (INT-4), so the checks exist first as local tasks, and the CI job later runs the same commands:

- Backend: the OWASP Dependency-Check Gradle plugin (`org.owasp.dependencycheck`; version verify at build time) fails the build on High and Critical advisories, with a dated and reviewed allow-list file. Gradle dependency verification (`gradle/verification-metadata.xml`, checksums) is enabled and committed. Versions are pinned in the catalog. Optional static analysis with SpotBugs and find-sec-bugs (versions verify at build time) as a Gradle task.
- Frontend: `npm ci` only; lockfile committed; `npm audit --audit-level=high` fails the check; `.npmrc` sets `ignore-scripts=true` (scripts allow-listed per package when needed); Node pinned in `.nvmrc` and `engines`; no `latest` ranges; ESLint with a security plugin (package: verify at build time).
- Secrets: `scripts/secret-scan.sh` runs gitleaks (an approved-tool decision is part of the engineer story; any equivalent is acceptable) on the full history and the working tree; a pre-commit hook is recommended.
- Container image scan, SBOM, pinned base image digest, pinned CI actions, minimal CI token permissions and a protected main branch are deployment and CI tasks (section 12.3), because the platform is unknown.

---

## 10. Traceability: design element to spec and requirements

| Design element | Spec items | Requirements |
|---|---|---|
| DD1 token storage, `tokenStore`, `pageshow`, FE-20 record | FE-8, FE-12 to FE-16, FE-20, API-8, API-12, AC-67, SD-Q1, SD-Q28 | R24, R12, R11 |
| DD2 Argon2id, dummy verify, NFKC input, bulkhead, 503 | DD2, DD6, NFR-1, NFR-5, NFR-8, API-8a, API-C10, VAL-P6, FE-21, AC-60, AC-86, AC-87, AC-93, AC-96, AC-97 | R19, R4a, R9, R18 |
| DD3 HS256 JWT, custom expiry validator, entry point | API-9 to API-12, AC-39 to AC-41, AC-65, AC-66 | R23, R11, R14 |
| DD4 PostgreSQL fixed-window limiter, five scopes | RL-1 to RL-10, RL-12, section 5, AC-51 to AC-58a, AC-89 to AC-91 (plus new rules in 12.2) | R17 |
| DD5 `ClientAddressResolver`, IPv6 /64 key | RL-11, RL-12, AC-92, AC-99, AC-100, SD-Q6, SD-Q33 | R17 |
| DD6 hand-written validators, character check | section 4, API-1, API-5, API-7a, API-C11, VAL-G1 to G6, AC-1 to AC-14, AC-46, AC-50, AC-98, AC-101 | R2, R4, R15, R16 |
| DD7, migration V1 | VAL-E5, VAL-E6, API-3, API-4, NFR-6, AC-17, AC-18, AC-71 | R4, R6, R27 |
| Migration V2 | RL-2, RL-5 | R17 |
| DD9, 5.10 blocklist and email-derived check | VAL-P5, SD-Q3, G7, AC-8 (plus new rule in 12.2) | R2 |
| DD13, pipeline, filters (5.2, 5.5) | API-C1 to API-C12, AC-95 | R15, R16, R18 |
| Error handling (5.8) | API-14, API-15, section 3.2, AC-59 | R3, R18 |
| Headers, CORS off, management port, HSTS, fail-closed config (5.6, 5.7, 5.12) | API-C5, API-C9, NFR-3, NFR-4, NFR-9, NFR-10, AC-62, AC-85, AC-94 | R18, R21 |
| Logging and signals (5.9) | LOG-1 to LOG-7, NFR-2, AC-61, AC-63, AC-64, AC-71 | R20, R22, R27 |
| Config properties, startup guards (5.11, 5.12) | RL-8, AC-58, NFR-11 | R17, R21, R28 |
| Frontend routes, guard, forms (section 6) | FE-1 to FE-21, section 6.3 | R1 to R3, R5 to R13, R25, R26 |
| Dev setup, scans (sections 7, 9.5) | NFR-9, NFR-11, SD-Q26 | R21, R28 |
| Test strategy (section 8) | section 9 of the spec | all |
| ASVS chapter mapping (11.3) | NFR-7, AC-72 | R28 |

Every R-number R1 to R28 (including R4a) is covered by at least one row.

---

## 11. Consequences, risks and accepted deviations

### 11.1 Consequences

Positive: spec contract unchanged for DD1 to DD5 apart from the decided additions (section 12.2); no technology added beyond the stack and the libraries Spring Security already needs, plus Bouncy Castle, springdoc, `openapi-typescript` (with fallback) and scanning tools run locally; security-critical pieces are isolated behind interfaces (`TokenService`, `RateLimitStore`, `PasswordHasher`, `tokenStore`) so each can be replaced locally.

Risks and accepted costs (carried to the threat model, owner in 11.2):

1. XSS can read the token from `sessionStorage` (DD1). Mitigated by CSP and lifetime, not eliminated.
2. No server-side revocation (D5), so a copied token is valid until it expires; sign out in one tab does not affect another tab (FE-20). Operator response to mass compromise: rotate `IDENTITY_JWT_SECRET` and restart.
3. HS256 secret leak allows token forgery (DD3). Protection depends on the platform's handling of environment variables and process inspection (UD16).
4. Login failure limits can be exceeded by at most 4 attempts per burst (DD4, the number of permits).
5. Limits do not stop an attacker with many IPv4 addresses, or many IPv6 prefixes larger than /64. /64 grouping closes the single-prefix bypass at the cost of shared-prefix users sharing counters.
6. Targeted throttling: anyone who knows an email can block login for that account for up to 24 hours with 100 failures (DD4, UD15). Detectable by the operational signal.
7. Registration enumeration (D3) is explicit and accepted. The duplicate path is slightly faster than the new-account path (no hash).
8. Argon2id in Bouncy Castle is pure Java, slower than native and memory-heavy: heap sizing and the benchmark in DD2 are required before prod. A login flood can fill the bulkhead; then legitimate logins get 503 for as long as it lasts, while `/me` and other routes keep working (intended failure mode, UD9, RC-2).
9. Hand-written validators, JSON scanner and address parser carry bug risk. They are covered by the shared vectors and parameterised tables.
10. Rejecting every control character (API-C11) means a password with a pasted tab or newline cannot be used.
11. Retention and access control of auth logs depend on a platform that does not exist yet (UD2, UD19); until it does, the 90-day requirement (R22) is not met in practice.
12. Plain HTTP between proxy and app (UD16): passwords in clear inside a private network that only the proxy can reach.
13. Timing parity of the unknown-email path degrades after an Argon2 parameter change until accounts are rehashed (RC-12, UD11).
14. Registration squatting (F-18): email ownership is never proven. No feature may treat the email as verified until verification exists.

### 11.2 Risk owner and scoped-out deviations (UD13, UD14, UD21, UD22)

The user is the risk owner who accepts the risks above and signs off the deviations below (UD13). `CLAUDE.md` "who approves releases" stays "not applicable" (D12).

Scoped-out deviations from ASVS L2 and NIST (recorded for AC-72; each is a deliberate scope decision, not an oversight):

| Deviation | Reason | Re-open trigger |
|---|---|---|
| No multi-factor authentication | Non-goal (requirements section 4). A phished or guessed password gives full access. | Any protected feature beyond "show my email"; any sensitive data |
| No password change, no password reset or recovery | Non-goal. A forgotten password is a dead account; a user cannot rotate a compromised password. | Same; or first support request |
| No email verification | Non-goal. Registration squatting possible (F-18). | A feature that sends mail or trusts the email |
| No server-side session revocation, no idle timeout | D5, R23 | Same as DD1 triggers |
| No pepper for password hashes | UD14. Argon2id with per-hash salt only. | Security-engineer request, or any database exposure incident |
| Argon2id is not on the NIST SP 800-63B rev 3 list as I recall it (PBKDF2, Balloon) | OWASP first choice and accepted by ASVS practice | Strict NIST conformance claimed |
| No erasure or account deletion feature | Non-goal; D13 "GDPR-style" is limited to minimisation (UD21). Backups are encrypted. | A data-subject request process is defined |
| Log retention and access depend on a future platform | UD2, UD19 | Before first prod release (deployment gate) |

### 11.3 ASVS 4.0.3 chapter names (UD14)

Chapter names used for AC-72; the security-engineer's section 11 gives the status per topic and owns clause numbers: V2 Authentication (DD2, DD4, 5.10), V3 Session Management (DD1, DD3), V4 Access Control (5.5, DD13), V5 Validation, Sanitization and Encoding (5.2, DD6), V7 Error Handling and Logging (5.8, 5.9), V8 Data Protection (5.4, 5.9, 11.2), V9 Communications (5.6, 5.4 database TLS), V14 Configuration (5.7, 5.11, 5.12, 9.5).

---

## 12. Deviations and requests

### 12.1 Deviations from skills (for the reviewer)

1. Tokens in `sessionStorage` (react-frontend skill: memory). DD1.
2. `/api/auth/*` not `/api/v1/*`; custom error body not `ProblemDetail`; no Bean Validation. Spec wins.
3. Security configuration in `identity`, not `shared`. DD10.
4. Application issues tokens and stores password hashes (skill: resource server only). Spec wins.
5. OpenAPI generation follows the skill, with a documented fallback. DD8.

### 12.2 Exact spec changes this design needs (for the spec author)

Spec v1.2 already contains the decisions SD-Q30 to SD-Q33 and API-C9 to API-C12, RL-12; this design is aligned with them (RC-7 needs no spec change). The changes below are still required. Numbers are proposals; the spec author may renumber.

| # | Where | Exact change | Source |
|---|---|---|---|
| S1 | Spec section 5 table | Add a row: `Login, per address, all verifications` / counted events: every login request that reaches credential verification, any outcome including success and 503 / key: client address key / limit 60 / window 15 minutes. | RC-1 |
| S2 | New rule RL-13 | Define the ceiling: counted after validation (API-C8) and before credential verification; the request that makes the counter exceed 60 returns 429 `RATE_LIMITED` with `Retry-After` per RL-5; the counter is not reduced by success, 400 or 503 results; configurable like RL-8. State that AC-90 (failure counters) stays true. | RC-1 |
| S3 | RL-3 | Extend: a login request is also rejected with 429 if the ceiling counter has reached 60 in its window. | RC-1 |
| S4 | Section 5 table | Add a row: `Login, per account` / failed credential attempts (401), known or unknown email counted alike / key: normalised email only (no address) / limit 100 / window 24 hours. | UD15 |
| S5 | New rule RL-14 | Per-account ceiling: same counted events as RL-1; checked with the other limits before validation; at 100 failures login returns 429 with `Retry-After` equal to the time left (even with correct credentials, as RL-6); a successful login resets this counter; expires by itself (RL-7); configurable. Note the accepted targeted-throttling trade-off. | UD15 |
| S6 | RL-5 | Change the cap: `Retry-After` MUST NOT exceed the window length of the limit that blocked (900 s, 3,600 s, 86,400 s for the account limit), and the largest value applies when several block. | UD15 |
| S7 | RL-9 | Add the exception: the per-account limit is keyed by email only, so it applies from every address. | UD15 |
| S8 | RL-8 | Say five limits and three window lengths are configurable (setting names are the design's, section 5.11). | RC-1, UD15 |
| S9 | FE-17 and AC-58a | For `Retry-After` of 3,600 s or more show whole hours: "Try again in about N hours." (N rounded up). | UD15 |
| S10 | LOG-2 | Add reasons `limit_login_verify_ip` and `limit_login_email`. Add fields `request_id` (server-generated, per request) and `user_id` (account UUID, when an account is identified). | RC-10, UD19 |
| S11 | LOG-6, NFR-6, R27 text | Permit the pseudonymous `user_id` UUID and `request_id` in auth events and operational signals; the account table still stores email, hash and creation time plus the surrogate `id` (UD8). | UD8, UD19 |
| S12 | New LOG-8 | Operational signals, separate from auth events and without secrets: hashing-capacity saturation, 401 rate on `/me`, 429 rate by reason, duplicate registrations, rejected malformed requests. State that 503 stays "not an auth event" (confirm in AC-63). New AC for the signals. | RC-10 |
| S13 | API-C10, DD6, NFR-8, AC-97 | State the configured values: 4 permits, at most 8 waiting, wait at most 1 s, `Retry-After` 2 s; a request that finds the queue full gets 503 at once; `GET /api/auth/me` is not delayed by hashing load. Make AC-97 testable: under saturation, `/me` with a valid token returns 200 within a fixed deadline. | RC-2 |
| S14 | VAL-P5, SD-Q3, G7 | Replace the top-10,000 list by a larger public list filtered to entries of 12 or more code points (source, version and licence recorded at build time). Keep the case-insensitive exact match. Update AC-8 so it reads an entry of 12 or more characters from the new file. | RC-6, UD20 |
| S15 | New VAL-P8, field code `CONTAINS_EMAIL`, message, AC | On register, after VAL-P5, reject a password that equals the normalised email, contains it, or contains its local part when the local part has 4 or more code points (compared after NFKC and lowercase). Add the field code to the list, the check order (P1, P2, P4, P3, P5, P8), the error message wording (proposed `Password must not contain your email address.`), a frontend message, and AC and section 10 rows. Not applied at login (SD-Q7). | RC-6, UD20 |
| S16 | NFR-10, SD-Q18 | Change SHOULD to MUST: the frontend documents and assets carry the header set of design 5.6 as HTTP headers (CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `X-Frame-Options`, HSTS, `Cache-Control: no-cache` on `index.html`); no source maps in the production build; add an AC. | RC-8 |
| S17 | NFR-4, NFR-11 | Add: the default is fail closed: HTTPS enforcement, OpenAPI off and health-only management are the defaults, `local` is the explicit opt-out, and an unknown or missing environment behaves as prod. | RC-4 |
| S18 | New NFR-13 | Deployment security requirements: database connection with TLS and certificate verification in dev and prod; separate migration and runtime database users with the runtime user unable to run DDL; database logs without statements or error detail; encrypted backups with restricted access; backend and management ports reachable only from the proxy; proxy-to-app hop plain HTTP on that private network (accepted risk). | RC-9, UD16, UD21 |
| S19 | NFR-5 | Add the limitation: timing parity of the unknown-email path holds while all stored hashes use the configured parameters; a parameter change needs a rehash or forced-reset plan, and rehash-on-login is future work. | RC-12, UD11 |
| S20 | NFR-7, AC-72 | Name ASVS 4.0.3 as the reference version for chapter names; list the scoped-out deviations of design 11.2 (MFA, password change and recovery, email verification, server-side revocation, pepper, erasure) as explicit accepted risks owned by the user; note log retention depends on a future platform. | UD13, UD14, UD21 |
| S21 | R23, FE-10, NFR-7 | Add the condition that no protected feature beyond "show my email" is added on this token without revisiting DD1 and D5. | UD22 |
| S22 | Decisions table | Add SD-Q34 and following for the above, each "decided: user-delegated sample default". | all |
| S23 | Section 10 boundary tables and traceability | Rows for the new limits, the new password rule and the new `Retry-After` hour values. | S1 to S15 |

### 12.3 Requests to other roles

- Security-engineer: re-check the applied required changes against this version; confirm the AC-72 text (11.2); own the ASVS clause numbers.
- Devops-engineer (deployment tasks, none are code in this feature): proxy refusal of plain HTTP on `/api/auth/*` without redirect; the proxy overwrites `X-Forwarded-Proto` and appends to `X-Forwarded-For`; routing only `/api/**` and static files; backend port 8080 and management port 8081 reachable only from the proxy; TLS 1.2 or higher, HSTS, the header set of 5.6 on frontend documents; request body, header and time-to-first-byte timeouts and a per-address connection and request cap on `/api/auth/*`; generic proxy error pages; proxy access logs without query strings on `/api`; injection of the secrets as environment variables (or mounted files) per environment; trusted-proxy value; JVM heap and container memory for the bulkhead (4 x 64 MiB plus the password list plus normal use), no automatic heap dumps, restart on out-of-memory; database TLS, two users and grants, `log_statement`, `log_error_verbosity=terse`, encrypted backups, connection pool below `max_connections`; stdout log collection with 90-day retention, a documented access list, and alert thresholds for the operational signals (UD2, UD19, gate before prod); container image scan, SBOM, pinned base image digest, pinned CI actions, minimal CI permissions and a protected main branch once the CI platform is chosen (UD18); runbook entry for secret rotation (ST-25); NTP on all instances.
- Engineer: `.gitignore` before the first commit, secret scanning, scripts of section 9.
- Product-manager: align R4a text to SD-Q4 (already noted in the spec, G1).

---

## 13. Decisions on open questions and remaining build-time tasks

All of these are "decided: user-delegated sample default". They replace the open questions of the earlier design versions and of the security review (its Q1 to Q10).

| ID | Was | Decision |
|---|---|---|
| UD1 (design v1.1 Q1) | Hosting is TBD | Design for a generic reverse proxy plus container deployment. No cloud provider or orchestrator assumed. |
| UD2 (Q2) | Logging stack and retention | Structured JSON logs to stdout. 90-day retention is enforced by the platform later. Deployment task. |
| UD3 (Q3) | Secrets | Environment variables, never in the repository. |
| UD4 (Q4) | New error codes | `NOT_FOUND` (404) and `HTTPS_REQUIRED` (403). Now in spec v1.2. |
| UD5 (Q5) | Surrogates and control characters | Rejected as 400 `MALFORMED_REQUEST`. Scope as spec v1.2 (API-C11). |
| UD6 (Q6) | IPv6 grouping | Rate-limit keys use the /64 prefix for IPv6. |
| UD7 (Q7) | Package and group | `com.smallapp1` for both (sample). |
| UD8 (Q8) | NFR-6 surrogate id and hashed-key table | Both accepted. |
| UD9 (Q9) | Hash bulkhead timeout status | 503 `SERVICE_UNAVAILABLE` with `Retry-After`. Concrete values in DD2 (RC-2). |
| UD10 (Q10) | Argon2 benchmark | A build-time task before prod; the ceiling default (60) is reviewed with it. |
| UD11 (Q11) | Rehash on login | Not in v1. Future work. Kept by RC-12; the timing claim is corrected in DD2. |
| UD12 (Q12) | Versions | Verify at build time. The user approved all recommendations of design v1.0. |
| UD13 (security Q1) | Risk owner | The user is the risk owner who accepts the risks and deviations in 11.1 and 11.2. |
| UD14 (security Q2) | MFA, password change, recovery, pepper, ASVS version | Documented as scoped-out deviations from ASVS L2 (11.2); no pepper; ASVS 4.0.3 chapter names. |
| UD15 (security Q3) | Per-account failure ceiling | Add one: about 100 failures per 24 hours per normalised email, temporary expiring block, 429 with `Retry-After`; the targeted-throttling trade-off is documented (DD4, 11.1). |
| UD16 (security Q4) | Proxy and secrets | Generic proxy; the proxy-to-app hop is plain HTTP on a private network; secrets from environment variables; trusted proxies configurable. |
| UD17 (security Q9 part) | Re-open triggers | See UD22. |
| UD18 (security Q5) | CI/CD platform and scanners | CI platform TBD. Local build tasks for dependency scanning (Gradle Dependency-Check, `npm audit`) and a secret scan (section 9.5). |
| UD19 (security Q6) | Logs, user id, request id | Stdout logs; `user_id` and `request_id` are added to events; platform and retention are a deployment task. |
| UD20 (security Q7) | Password blocklist | Bundle a larger breached-password list filtered to 12 or more characters, plus an email-derived check (RC-6). |
| UD21 (security Q8) | Backups and erasure | Encrypted backups; no erasure feature. |
| UD22 (security Q9, Q10) | Protected page scope; environment separation | The protected page stays "show my email" only until DD1 and D5 are revisited. Distinct secret, `iss` and `aud` per environment. |

Open questions: none. Two items remain as build-time tasks, not questions:

1. Verify at build time every library and tool version not named here as a confident major line (Spring Boot 4.1.x and Gradle 9.x per the skill; Spring Modulith, springdoc, Testcontainers, Bouncy Castle, Flyway artifacts, Jackson stream constraints, OWASP Dependency-Check plugin, SpotBugs, gitleaks, Node, Vite, Vitest, Playwright, axe and ESLint security packages, the password list source file and licence, the Postgres image tag).
2. Run the Argon2id benchmark (UD10) and sign off the parameters and the ceiling default with the security-engineer and devops-engineer before prod.

---

## 14. Required changes from the threat model, and where they are applied

| RC | Applied in | Summary |
|---|---|---|
| RC-1 | DD4 (scope `login_verify_ip`), 5.3 login steps 2 and 4, 5.11, 12.2 S1 to S3 | Ceiling of 60 verifications per address per 15 minutes, any outcome. |
| RC-2 | DD2 (hashing capacity), 5.3, 5.8, 5.11, 12.2 S13 | 4 permits, queue of 8, wait 1 s, `Retry-After` 2 s, at most 12 threads in hashing of 200, `/me` unaffected. |
| RC-3 | DD4 (re-check), 5.3 login step 7 | Counters re-read after the permit; overshoot bounded by 4. |
| RC-4 | 5.6, 5.11, 5.12 | `require-https` true by default, no profile behaves as prod, startup guards. |
| RC-5 | 5.9 | Hibernate, driver and pool loggers silenced; `SafeErrorLogger` only; catch-all filter; log scan tests. |
| RC-6 | DD9, 5.10, 12.2 S14, S15 | Larger list filtered to 12 or more characters plus the email-derived check. |
| RC-7 | 5.2, 5.5, 5.6, 5.8, DD13 | Character check on names and unknown values, U+0080 to U+009F not covered, 404 for any undefined `/api` path, transport filter only on the three endpoints. |
| RC-8 | 5.6, 6.7, 12.2 S16 | Header set adopted, source maps off, `index.html` not cached. |
| RC-9 | 5.4 (roles, TLS, logging, pool, backups), 5.12, 7.1, 12.2 S18, 12.3 | Database TLS, two users, log settings, encrypted backups, network policy, plain HTTP hop accepted. |
| RC-10 | 5.9, 12.2 S10 to S12 | Operational signals, request id on events, `user_id`. |
| RC-11 | DD4 (scope `login_email`), UD15, 12.2 S4 to S9 | Per-account ceiling of 100 per 24 hours. |
| RC-12 | DD2 (dummy verification), 11.1 item 13, 12.2 S19 | Rehash stays out of v1; timing claim corrected. |
| RC-13 | 5.5 rule 5, 5.7 | `denyAll` outside `/api`, no static resources, path-variant tests. |
| RC-14 | 5.2 (parser limits, timeouts, `StackOverflowError`) | Nesting 10, number length 20, string 16,384, name 256; Tomcat timeouts. |
