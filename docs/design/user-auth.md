# Design: user-auth (registration, login, current user)

Project: smallapp1. Feature slug: `user-auth`. Design version: 1.1. Date: 2026-12-10. Status: proposed (ADR-first), user decisions UD1 to UD12 recorded in section 13.
Inputs: `docs/specs/user-auth.md` v1.1, `docs/requirements/user-auth.md` v3, `CLAUDE.md`, `.sdlc-agents/WORKFLOW.md`, `.claude/skills/spring-boot-backend`, `.claude/skills/react-frontend`.
Next readers: security-engineer (threat model, `docs/security/user-auth.md`), planner (stories).
Baseline: OWASP ASVS L2, NIST SP 800-63B, OWASP Top 10. ASVS clause numbers are the security-engineer's job (SD-Q20); this document does not cite any.

Version 1.1 change: the user approved the recommendations of v1.0 and decided its open questions (UD1 to UD12, section 13), each "decided: user-delegated sample default". They change the design in these places: control characters and unpaired surrogates (UD5), IPv6 keys by /64 (UD6), 503 for the hash bulkhead (UD9), two new error codes (UD4), no rehash-on-login (UD11).

Versions: only major lines I am confident exist are named. Every other version is "verify at build time". Spring Boot 4.1.x and Gradle 9.x are the skill's values, not independently checked.

---

## 0. Reference check

| File | State | Effect on this design |
|---|---|---|
| `docs/reference/architecture-context.md` | PLACEHOLDER, "Read on: never", all owners TBD | See table below. No org standard is cited. |
| `docs/reference/sources.md` | PLACEHOLDER, all rows TBD, SRC-1..4 "never" read | Nothing to read. INT-1 Confluence and INT-2 SharePoint are "not connected", so no source page can override anything. |
| `docs/reference/integrations.md` | PLACEHOLDER | INT-6 (OIDC) and INT-7 (Kafka) are not applicable (D16). |
| `docs/reference/mcp-setup.md` | PLACEHOLDER | Not used. |

`architecture-context.md` sections, which are TBD, and what I did instead:

| Section | Status | Handling here |
|---|---|---|
| 1 Landscape | TBD | Not needed. Greenfield, no integrations. |
| 2 Platform and hosting | TBD | Design for a generic reverse proxy plus container deployment (UD1): a proxy or ingress terminates TLS, routes `/api` to the backend and everything else to the static frontend (spec NFR-4, NFR-9, D12). No cloud provider or orchestrator is assumed. |
| 3 Approved technologies | Partly filled: "Java, Spring Boot, React (this project)", PostgreSQL. "Not allowed" and Observability are TBD. | Stack as fixed by the user. Kafka and OIDC rows are overridden (D16). Logging: structured stdout (UD2). |
| 4 Integration rules | TBD | Not applicable. |
| 5 Data and compliance | TBD | Spec D13 and D14 are used (confidential personal data, 90-day auth log retention). Retention is a deployment task (UD2). |
| 6 Security baseline | TBD | Secrets come from environment variables, never from the repository (UD3). |
| 7 Non-functional baselines | TBD | Spec NFR-8 only (1,000 users, about 10 req/s). |
| 8 Existing ADRs | none (`ADR-TBD`) | None apply. |

---

## 1. Context

### 1.1 Survey of existing code

Greenfield. The repository holds only `CLAUDE.md` (a starter with TODOs), `docs/`, `.claude/` and `.sdlc-agents/`. There is no `/backend`, no `/frontend`, no build file, no migration, no docker compose file. Nothing to reuse or to stay compatible with. The conventions that exist are the two skills, and they conflict with the spec in places (section 1.2).

### 1.2 Conflicts between the skills and the spec, and how they are resolved

The spec is newer and user-approved, so it wins. Each deviation is listed in section 12 for the reviewer.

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
- Spec contract fixed unless this document proposes a change: Bearer token in the login body (API-8, API-12), fixed 1800 s lifetime, no refresh, no server revocation, same-origin, no CORS. Spec changes this design needs are listed in section 12.2 and decided in UD4, UD5, UD6 and UD9.
- Scale: 1,000 users, about 10 req/s peak (NFR-8). No latency or availability target (SD-Q25).

---

## 2. Decision drivers (ranked)

Ranked from the spec's non-functional items. Security items outrank everything because the feature exists to protect credentials.

| Rank | Driver | Source |
|---|---|---|
| 1 | Credential and token confidentiality (no secret in logs, storage, responses) | R19, R20, NFR-1, NFR-2 |
| 2 | Abuse resistance (rate limits that cannot be bypassed or spoofed) | R17, RL-1 to RL-11 |
| 3 | Fit to the spec contract (observable behaviour, check order, error body) | API-*, section 3 to 5 |
| 4 | Account and enumeration hygiene (identical 401, comparable timing) | R9, API-7, API-8a |
| 5 | Simplicity and no new technology without a requirement | architect constraint, scale NFR-8 |
| 6 | Operability (config at restart, log retention, health) | RL-8, LOG-5, NFR-3 |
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
| C. `HttpOnly; Secure; SameSite=Strict` cookie plus CSRF defence | Server sets the cookie on login, reads it on `/me` | Script cannot read the token, but can still call the API as the user while the page is compromised | Needs defence: `SameSite=Strict`, a custom request header check (for example `X-Requested-With`) or double-submit token, and an `Origin` check | -- needs spec changes | Needs a server logout call to clear the cookie |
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

Recommendation: A (approved by the user, UD12 covers the approval of all recommendations; see section 13). The spec contract (API-8, API-12) stands. This is a partial deviation from the react-frontend skill ("keep tokens in memory"): the skill assumed a refresh flow through an identity provider, which R23 removes. A is the smallest storage that meets R24.

Why A is acceptable, and what must hold for it to stay so (input for the threat model):

1. CSP `default-src 'self'; script-src 'self'` (full proposal in section 5.6). No inline script, no third-party script, no CDN.
2. No `dangerouslySetInnerHTML` (ESLint `react/no-danger` set to error). No user-supplied HTML is rendered anywhere. The only user data on screen is the email, rendered by React as text.
3. Token never appears in a URL, a log, `console`, an error message or the query cache (the token is not stored in TanStack Query).
4. `npm audit` (or equivalent) runs in CI, and the lockfile is committed, to limit supply-chain XSS.
5. 30-minute lifetime, fixed, no refresh (R23).

If the security-engineer later rejects A, the fallback is C, with these spec revisions: API-8 (login returns 200 with a `Set-Cookie` and no `accessToken`), API-12 (cookie, not header), AC-32, AC-39 to AC-41, AC-45, AC-65, FE-8, FE-12 to FE-14, plus a new `POST /api/auth/logout` endpoint and its CSRF rule. The design is built so the swap is local: the frontend isolates storage behind `tokenStore` and the backend isolates the credential source behind a bearer-token resolver (section 5.5).

Recorded behaviours (FE-13, FE-15, FE-20):

- Reload within the lifetime: the store reads `sessionStorage` at start. If the client clock says expired, the token is discarded without a request. The server is the authority. A token the client believes valid but the server rejects gives a 401, then FE-12.
- Sign out: the token is removed from memory and from `sessionStorage`, the TanStack Query cache is cleared, and navigation to `/login` uses `replace`, so the `/account` history entry is gone. Back and Forward land on a route that the guard re-evaluates. A `pageshow` listener with `event.persisted === true` re-runs the guard, which covers restoration from the back/forward cache (FE-15).
- Other tabs (FE-20, SD-Q28): `sessionStorage` is per tab, so a sign out in tab A does not touch tab B. Tab B stays signed in on its own token until the token expires or it is reloaded after expiry. This is not synchronised and is allowed by SD-Q28. Because there is no server revocation, a reload of tab B before expiry still works. A tab created by "duplicate tab" or `window.open` copies the `sessionStorage` at the time of creation, so it holds its own copy of the token.

### DD2. Password hashing (R19, NFR-1, VAL-P6)

Input to the hash: the NFKC-normalised password, UTF-8 encoded, up to 128 code points after normalisation (up to about 512 bytes).

| Option | Parameters (OWASP Password Storage Cheat Sheet, as I know it; re-check at build time) | Fit | Principal cost |
|---|---|---|---|
| A. Argon2id | Floor: m=19 MiB (19456 KiB), t=2, p=1. Equivalent floors: m=46 MiB t=1, m=12 MiB t=3, m=9 MiB t=4, m=7 MiB t=5, all p=1 | ++ OWASP first choice. No input length limit that clashes with 128 code points. | Memory per concurrent hash. Needs the Bouncy Castle provider on the classpath when using Spring Security's `Argon2PasswordEncoder` (pure Java, slower than a native library). |
| B. bcrypt | Work factor 10 or more | - | Silently truncates input at 72 bytes. A 128-character password is up to about 512 bytes in UTF-8, so characters beyond byte 72 would be ignored. This contradicts VAL-P6 "never truncated". A pre-hash (SHA-256 then base64) fixes it but adds a custom construction that must be reviewed. Not memory-hard. |
| C. scrypt | N=2^17, r=8, p=1 (128 MiB) floor, or N=2^16 p=2, N=2^15 p=3, N=2^14 p=5, N=2^13 p=10 | + | Memory use of the floor profile is high (128 MiB per hash). Less common in the Spring ecosystem, so more own code. |
| D. PBKDF2-HMAC-SHA256 | 600,000 iterations (OWASP figure) | + | Not memory-hard, so weaker against GPU attack. Only attractive for FIPS needs, which are not stated. |

Recommendation: A, Argon2id, through Spring Security's `Argon2PasswordEncoder` (no new technology beyond the Spring Security and Bouncy Castle it needs). Concrete parameters (all configurable, section 5.11):

- memory 65536 KiB (64 MiB), iterations 3, parallelism 1, salt 16 bytes (random per hash), hash length 32 bytes.
- This exceeds the OWASP floor on both memory and iterations. The floor stays a hard minimum: a startup check rejects memory below 19456 KiB, iterations below 2, or parallelism below 1.
- Acceptance: a benchmark on production-sized hardware must show a single verification between 100 ms and 500 ms. If it does not, adjust iterations first and memory second, never below the floor. This is a build-time task before prod (UD10), because I cannot measure it here.
- Stored format: the standard encoded string (`$argon2id$v=19$m=...,t=...,p=...$salt$hash`), so parameters travel with each hash and can be raised later without a migration of existing rows. Rehash-on-login is not in v1 (UD11); future work. The stored parameters make it possible later.
- No pepper. Cost accepted: a database leak alone gives the attacker salted Argon2id hashes with no second secret to defeat. A pepper adds secret management and complicates rotation; revisit if the security-engineer wants it.
- Input: `Normalizer.normalize(raw, NFKC)`, then UTF-8. Lengths use `codePointCount`. Unpaired surrogates and control characters never reach this step: they are rejected earlier as `MALFORMED_REQUEST` (UD5, section 5.2). That also removes the risk that UTF-8 encoding would replace a lone surrogate with `?` and make different passwords collide.
- Dummy verification (API-8a, NFR-5): at startup, hash a random string with the live parameters and keep the result. For an unknown email, run `matches(password, dummyHash)` and discard the result. Because the dummy uses the same parameters as real hashes, timing stays comparable after any parameter change.
- Memory bulkhead: a `Semaphore` limits concurrent hash operations (default 4). Worst case about 256 MiB of heap for hashing plus normal use (Bouncy Castle allocates on the heap, so the JVM heap must be sized for it; a devops item). A request waits up to 5 seconds for a permit; if none frees up, the response is 503 `SERVICE_UNAVAILABLE` with `Retry-After` (UD9, section 5.8). Without the bulkhead, 200 Tomcat threads each holding 64 MiB could exhaust the heap during a spread-out login flood that per-address limits do not stop.
- Library fallback: `argon2-jvm` (JNA, native) is faster but adds a native dependency. Rejected for now (no stated latency requirement, NFR-8, SD-Q25).
- Verify at build time: the Bouncy Castle artifact and version (`bcprov-jdk18on` line), the exact `Argon2PasswordEncoder` constructor argument order (salt length, hash length, parallelism, memory in KiB, iterations).

### DD3. Token format, signing, claims, keys, library (R23, API-8 to API-12)

| Option | Signing | Fit | Principal cost |
|---|---|---|---|
| A. JWT, HS256 | One shared secret, 256 bits or more | ++ | Whoever can verify can also forge. The signer and verifier are the same process today, so this is not a new exposure, but any future separate verifier would need the secret, which is the trigger to move to asymmetric. Rotation: swapping the key logs everyone out (acceptable, 30-minute tokens). |
| B. JWT, EdDSA (Ed25519) or ES256 | Private key signs, public key verifies | + | Key pair provisioning and PEM handling. Spring's `NimbusJwtDecoder.withPublicKey` covers RSA only as far as I know, so EC or EdDSA verification needs a custom `JWKSource` or processor (verify at build time). More code for a single-process system. |
| C. JWT, RS256 (RSA 2048 or more) | Private key signs, public key verifies | + | Same key handling as B, larger tokens, slower signing. Well supported by Spring. No requirement needs asymmetric verification. |
| D. Opaque random token with a table | Server-side lookup | + | New table read on every `/me`, and it gives revocation that D5 says is out of scope. Would also change API-9 semantics (expiry in the DB). More moving parts than the spec asks for. |

Recommendation: A, HS256 JWT. Reasoning: single deployable, no separate verifier, no requirement for asymmetric keys ("no technology for its own sake"). The cost is the forgeability of a leaked secret, mitigated by the secret handling rules below. The signer is behind a `TokenService` interface in `identity/internal/security`, so moving to B or C changes only that class and its configuration.

Details:

- Library: Spring Security's JOSE support (`NimbusJwtEncoder`, `NimbusJwtDecoder`, which wrap Nimbus JOSE+JWT). No second JWT library. Starter and artifact names in Spring Boot 4 changed from 3.x; confirm at build time.
- Header: `alg=HS256`, `typ=JWT`. The decoder is built with `withSecretKey(...).macAlgorithm(MacAlgorithm.HS256)`, so `alg: none`, RS256-for-HS256 confusion and any other algorithm are rejected (AC-39).
- Claims:

| Claim | Value | Why |
|---|---|---|
| `iss` | configured, default `smallapp1` | validated |
| `aud` | configured, default `smallapp1-api` | validated |
| `sub` | user id (UUID string) | stable subject, not the email (NFR-6, the email is looked up on `/me`) |
| `iat` | issue time, whole seconds | API-9 |
| `exp` | `iat` + 1800 | API-9 |
| `jti` | random UUID | traceability only, never logged with the token |

No email, no roles, no other personal data in the token (R27). `expiresIn` in the login body is the constant 1800.

- Expiry validation (must be custom): the default Spring `JwtTimestampValidator` allows 60 seconds of clock skew and, as far as I know, treats `now == exp` as still valid. SD-Q10 requires no leeway and invalid at exactly 1800 s (AC-65). So the decoder gets its own validator: reject unless `iat <= now` (no skew) and `now < exp`, using the injected `Clock`. Verify the default behaviour at build time, but write the custom validator regardless. `iat` and `exp` are whole seconds, so a token issued at 10.9 s has `iat=10` and expires at 1810.0 s, an age of 1799.1 s. This sub-second truncation is accepted; tests use whole-second clocks.
- Validators: issuer, audience, own expiry validator, `sub` present. No other claims are required.
- Key handling (UD3): the secret comes from the environment (`IDENTITY_JWT_SECRET`, base64, at least 32 random bytes), never from the repository or a default. The application refuses to start if it is missing, not valid base64, or shorter than 32 bytes, in every profile except `test` (which uses a generated key). The properties class must not print the secret in `toString`. Generation instruction: `openssl rand -base64 32`. How the platform injects the variable is a deployment task.
- Rotation: replace the secret and restart. All sessions end. Dual-key overlap is out of scope (YAGNI).
- Source of the token: `Authorization` header only (API-12). Spring's `DefaultBearerTokenResolver` ignores the query parameter and form body parameter by default; a test pins this (AC-41).
- 401 body: a custom `AuthenticationEntryPoint` returns exactly `WWW-Authenticate: Bearer` and the generic `UNAUTHENTICATED` body. Spring's default entry point adds `error="invalid_token"` and a description that would reveal why (API-11 forbids that).
- Deleted account: `/me` loads the user by `sub`. Missing row or unparsable `sub` gives the same 401 (API-11).

### DD4. Rate-limit storage and algorithm (R17, RL-1 to RL-11)

Algorithm is fixed by the spec: fixed window per key, starting at the first counted event (RL-2), `Retry-After` is the time left (RL-5). The open question was where the counters live.

| Option | Fit | Principal cost |
|---|---|---|
| A. In-memory `ConcurrentHashMap` in the JVM | ++ simplest, fastest | Counters vanish on restart or deploy, so an attacker (or a routine deploy) resets every limit. With N instances the effective limits are N times larger. Needs its own eviction and a size cap to resist memory growth from many distinct keys. Deployment topology is unknown. |
| B. PostgreSQL table | + | One or two extra statements per login or register request, and attacker-driven writes to the database (one row per distinct key, bounded by the per-address limit but not by distinct addresses). Needs a purge job. Time comes from the application, so multi-instance clock skew can shift a window by the skew. |
| C. Redis | + | A new component (server, client library, config, container, ops) that no stated requirement needs. At 10 req/s it buys nothing PostgreSQL cannot do. Rejected under "no technology for its own sake". |

Recommendation: B, PostgreSQL. It survives restarts, works for one or many instances, adds no technology, and the load (about 10 req/s peak) is trivial for it. The store is behind a `RateLimitStore` interface so A or C can replace it.

Design:

- Table `identity_rate_limit` (section 5.4): `scope`, `key_hash`, `window_start`, `expires_at`, `hits`. Primary key `(scope, key_hash)`.
- Keys are hashed (SHA-256, hex) from `scope|normalised email|address key` or `scope|address key`, where the address key is the canonical address for IPv4 and the /64 prefix for IPv6 (DD5, UD6). Raw email and address are not stored in this table (UD8 accepts the hashed-key table as non-account data). Rows live at most one window (15 minutes or 1 hour) plus the purge delay.
- Scopes: `login_email_ip` (5 per 15 min), `login_ip` (20 per 15 min), `register_ip` (10 per 1 h). Names match the LOG-2 reason categories.
- Time: the application's injected `Clock` is passed as a parameter. SQL does not use `now()`, so tests control time (AC-56) and the same instant is used for the check and the Retry-After.
- Check (login, before validation, RL-3), per applicable key: `SELECT hits, expires_at WHERE scope=? AND key_hash=? AND expires_at > :now`. Blocked when `hits >= limit`. `Retry-After` is `ceil(expires_at - now)` in seconds, at least 1, capped at the window; with two blocking keys, the larger value (RL-5). Both keys are checked in one request; the email key is skipped when `email` is not a string (nothing to normalise), and only the address key applies.
- Record a failure (login 401, RL-1): upsert both keys:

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
- Register (RL-4): the same upsert is the check. `hits > 10` after the increment means 429. The 429 request itself is counted, which is allowed because RL-4 counts every request that reaches the limiter. Atomic, so concurrent registrations cannot overshoot.
- Successful login (RL-10): delete the `login_email_ip` row for that key. The `login_ip` row is untouched.
- Counters are not touched by 400, 429 or success results (RL-1, AC-91).
- Throttled correct credentials get 429 before any password check (RL-6, AC-55).
- Purge: a scheduled job (`@Scheduled`, every 5 minutes) deletes rows with `expires_at < now - 1 minute`. Reads already ignore expired rows, so purge only bounds table size.
- Accepted race: for login, "check then record the failure" is not atomic, so a parallel burst can exceed 5 or 20 by the number of requests already in flight (bounded by the hash bulkhead and the thread pool). Spec tests are sequential. The alternative (reserve a slot up front and give it back on success, 400 or 429) needs compensating updates in every branch and is not worth the complexity at this scale.
- Failure behaviour: if the database is unavailable, the request fails with the generic 500 (fail closed). A limiter that fails open would disable R17 exactly when the system is stressed.
- Configuration: section 5.11. Read once at startup (SD-Q13).

### DD5. Client address derivation (RL-11, SD-Q6, AC-92)

| Option | Fit | Principal cost |
|---|---|---|
| A. Own `ClientAddressResolver` in `identity` | ++ implements RL-11 exactly | Own code to test, in a security-sensitive spot. |
| B. Tomcat `RemoteIpValve` through `server.tomcat.remoteip.*` | + same walk right to left | Trusted list is a regex, not a list of CIDR ranges. Its built-in `internal-proxies` default matches private ranges, so "empty by default" needs an explicit non-matching regex. It rewrites the remote address globally for every consumer, so a mistake affects more than the limiter. |
| C. Spring `ForwardedHeaderFilter` or `server.forward-headers-strategy=framework` | -- | Trusts forwarded headers from any client, so an attacker rotates `X-Forwarded-For` to dodge every limit (violates AC-92). |

Recommendation: A. Cost accepted: about 60 lines of security-critical code and a thorough unit test table.

Algorithm (RL-11):

1. `remote = request.getRemoteAddr()`. Forwarded-header processing in Tomcat and Spring stays off (`server.forward-headers-strategy=none`, the default, pinned in config).
2. If `remote` is not in `app.identity.trusted-proxies` (list of IP or CIDR, default empty), the answer is `remote`. `X-Forwarded-For` is ignored.
3. Otherwise gather all `X-Forwarded-For` header lines, split on commas, trim. Walk from the right. The first entry not in the trusted list is the client. If every entry is trusted, the answer is the left-most entry. If there is no header, the answer is `remote`.
4. Parse before match. Each entry must be an IPv4 dotted quad or an IPv6 literal, checked by a strict hand-written parser with no DNS. `IpAddressMatcher` from Spring Security (or `InetAddress.getByName`) can resolve host names, which would let an attacker trigger DNS lookups, so it is only called on already-validated literals. If an entry reached during the walk is not a valid literal, fall back to `remote` (safe: it throttles the proxy as a whole rather than trusting garbage).
5. Canonical form: IPv4-mapped IPv6 becomes IPv4, IPv6 is lowercase and compressed, so one client has one key.
6. IPv6 grouping (UD6): for rate-limit keys, an IPv6 address is reduced to its /64 prefix (the first 64 bits, rendered as `<prefix>::/64`). A client with a /64 has 2^64 addresses, so per-address limits on full addresses would be trivially bypassed. IPv4 uses the full address. This is a deliberate deviation from the literal wording of RL-11 ("address") and AC-92, and the spec will be revised to say so. Cost accepted: users who share one /64 (some mobile carriers and shared networks) share one set of counters, so one abusive user can throttle the others in that prefix. The trusted-proxy match in step 2 and 3 still uses full addresses and CIDRs.
7. Logging keeps the full resolved address, not the /64 key (LOG-2, SD-Q2). The resolver therefore returns two values: `address` (canonical, for logs) and `limitKey` (IPv4 address or IPv6 /64, for counters).

The same trusted list decides whether `X-Forwarded-Proto` is believed for the HTTPS check (section 5.6), so there is one trust decision.

### Further decisions (smaller, each with alternatives)

| ID | Decision | Alternatives | Principal cost accepted |
|---|---|---|---|
| DD6 | Hand-written validators returning `FieldError` lists; request body read as a JSON tree, not bound to a typed DTO | Bean Validation on DTOs; typed DTO with Jackson binding | Bean Validation cannot give `INVALID_TYPE` vs `REQUIRED` vs the spec's fixed rule order, and typed binding turns wrong-type input into a generic parse error. Cost: more code, covered by shared test vectors (section 9.4). |
| DD7 | Email uniqueness: store the normalised (ASCII-lowercase) email, `CHECK (email = lower(email))`, plain `UNIQUE (email)` | `citext` column; `UNIQUE INDEX ON lower(email)` | The application must normalise correctly, but the CHECK makes a mistake fail loudly. `citext` needs an extension and privilege and gives the database a second definition of "equal". The functional index is redundant when data is already lowercase. |
| DD8 | API contract for the frontend: OpenAPI generated from code (springdoc), TypeScript types generated from it, thin hand-written fetch client | Hand-written types and client; contract-first YAML | The skill requires generation. Cost: two build-time tools to verify against Boot 4 (springdoc, `openapi-typescript`), and the controllers use a JSON tree, so the OpenAPI schema must be declared with explicit annotations or the spec drifts. Fallback if either tool does not support Boot 4 at build time: hand-written types for three endpoints, kept honest by the shared vectors and MSW handlers. The OpenAPI endpoints (`/v3/api-docs`, Swagger UI) are disabled in dev and prod (NFR-3). |
| DD9 | Common-password list: classpath text file loaded into an in-memory `Set` at startup | Database table; external breached-password API | Restart to change the list. The table adds a mutable data source for no gain, and the online check is out of scope (non-goal). |
| DD10 | Identity owns the `SecurityFilterChain` | Chain in `shared` | Other modules rely on `identity` for authentication, which is a dependency direction we want. Cost: deviation from the skill's layout. |
| DD11 | Plain-HTTP refusal: the proxy refuses it (primary), the app also refuses it in `dev` and `prod` (defence in depth) | App only; proxy only | The app check duplicates proxy config and trusts forwarded scheme only from trusted proxies. Proxy-only has no fallback if the route is misconfigured. App-only cannot stop a redirect configured at the proxy. |
| DD12 | Persistence: Spring Data JPA for `identity_user`, `JdbcClient` for the rate-limit upsert | JPA for both; JDBC for both | Two styles in one module. The upsert with `RETURNING` is awkward in JPA, and the skill's entity rules are cheap for one table. |

---

## 4. Decision summary

| DD | Recommended (approved by the user) | Alternatives considered | Principal cost accepted |
|---|---|---|---|
| DD1 | Memory plus `sessionStorage`, Bearer header (no spec change) | `localStorage`; HttpOnly cookie plus CSRF (spec change); memory only | Token readable by XSS for up to 30 minutes; per-tab sign-in |
| DD2 | Argon2id, 64 MiB, t=3, p=1 | bcrypt; scrypt; PBKDF2 | Memory per hash (bulkhead of 4, 503 when saturated); BC provider; benchmark before prod |
| DD3 | HS256 JWT, Spring/Nimbus, custom expiry validator | EdDSA or ES256; RS256; opaque token | Leaked secret allows forgery; rotation logs everyone out |
| DD4 | PostgreSQL counters, fixed window upsert | In-memory; Redis | Extra DB writes per attempt; small overshoot under parallel bursts |
| DD5 | Own resolver, trusted list in config, empty default, IPv6 keyed by /64 | Tomcat RemoteIpValve; `ForwardedHeaderFilter` | Security-critical code to own and test; shared-/64 users share counters |

---

## 5. Backend design

### 5.1 Module layout (modular monolith)

Base package `com.smallapp1` and Gradle group `com.smallapp1` (UD7, sample). Gradle project in `/backend`, single module for now (skill: Gradle Kotlin DSL, version catalog `gradle/libs.versions.toml`).

```
backend/
  settings.gradle.kts, build.gradle.kts, gradle/libs.versions.toml, gradlew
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
                    BodyLimitFilter, SecureTransportFilter, ErrorMessages
        application/ RegistrationService, LoginService, CurrentUserService, RateLimitGate
        domain/     Email (normalise, validate), PasswordPolicy, CommonPasswordList,
                    FieldError, User (JPA entity), UserRepository
        security/   SecurityConfig, TokenService, TokenValidators, BearerEntryPoint,
                    JwtProperties, ClientAddressResolver, CurrentUserProviderImpl
        password/   PasswordHasher (Argon2id), HashBulkhead
        ratelimit/  RateLimitStore (JdbcClient), RateLimitPolicy, RateLimitPurgeJob
        logging/    AuthEventLogger, EmailMasker, SafeErrorLogger
        config/     IdentityProperties
  src/main/resources/
    application.yml, application-local.yml, application-dev.yml, application-prod.yml
    db/migration/V1__identity_create_user.sql, V2__identity_create_rate_limit.sql
    identity/common-passwords.txt
  src/test/...
```

Boundary rules:

- `identity.api` exposes only `AuthenticatedUser` and `CurrentUserProvider`. Future modules call `CurrentUserProvider.current()` to learn who the caller is. They never see the JWT, the entity, the repository or the hash.
- `shared` holds no identity knowledge. It provides the error body type and the global handler. `identity` throws `ApiException(status, code, message, fields, headers)`.
- Data ownership: `identity` owns `identity_user` and `identity_rate_limit`. Other modules never read these tables, never join them, and never hold a foreign key to them (skill rule). A future module that needs a user reference stores the user id (UUID) and gets any detail through `identity.api`.
- Verification: a Spring Modulith test (`ApplicationModules.of(Smallapp1Application.class).verify()`) fails the build on a boundary break. With one module this mainly checks that `shared` does not depend on `identity` and nothing reaches into `identity.internal`. `shared` is declared an open module (verify the annotation at build time). The Spring Modulith version aligned with Boot 4: verify at build time.
- Failure behaviour at the interface: `CurrentUserProvider.current()` returns empty when unauthenticated; it never throws.

### 5.2 Request pipeline (implements API-C8)

Servlet filters run outermost first. Orders are explicit constants.

| Order | Component | Applies to | Does |
|---|---|---|---|
| 1 | `ApiHeadersFilter` | all `/api/**` | Sets `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` before anything else can write a response (API-C5, so even filter-level errors carry them). |
| 2 | `ErrorBoundaryFilter` | all `/api/**` | Catches any uncaught exception from the rest of the chain and writes the generic 500 body (API-15). Safe error logging (section 5.9). |
| 3 | `SecureTransportFilter` | `/api/**`, profiles `dev` and `prod` | Refuses plain HTTP (NFR-4). Adds HSTS on secure responses (section 5.6). |
| 4 | `BodyLimitFilter` | `POST` to `/api/auth/register` and `/api/auth/login` only | Wrong methods pass through so MVC returns 405 first. Rejects `Content-Length` over 16,384 with 413 without reading. Otherwise reads at most 16,385 bytes; if the 16,385th byte exists, 413; else caches the bytes for later. Then content type: must be `application/json`, charset absent or UTF-8, else 415 (API-C7, API-C2). No JSON parsing here. |
| 5 | Spring Security chain | all | Stateless bearer authentication. See 5.5. |
| 6 | `AuthController` | | `JsonBodyReader` parses to a tree: strict (duplicate keys, trailing tokens and non-object top level give 400 `MALFORMED_REQUEST`, API-C3). Then the character check (UD5): every string value of the known properties (`email`, `password`, `confirmPassword`) is scanned once; an unpaired surrogate or any control character (Unicode category Cc: U+0000 to U+001F and U+007F to U+009F, which includes tab, CR and LF) gives 400 `MALFORMED_REQUEST` with the generic message. This is part of the parse step, so it runs before the rate-limit gate (API-C8) and it never logs the value. Non-string values are left for validation (`INVALID_TYPE`). Unknown properties are ignored and not scanned (API-C6). Then the service runs: rate-limit gate, validation, business outcome. |

Order inside the services (`RegistrationService`, `LoginService`) is exactly: rate-limit gate, then validation, then business (API-C8, API-5).

Consequence of UD5: an email with a control character used to be `INVALID_FORMAT`; it is now `MALFORMED_REQUEST` (a whole-request 400 without `fields`). The spec will align VAL-E8, AC-46 and the section 10 table. Spaces (including U+3000 ideographic space) are not control characters, so VAL-P7, AC-21 and AC-87 are unaffected. A password with a tab pasted into it is rejected, and the frontend shows the generic form-level message for `MALFORMED_REQUEST` (section 6.4).

### 5.3 Component flows

Register (`POST /api/auth/register`):

1. Parse tree and character check (400 `MALFORMED_REQUEST` if malformed).
2. `RateLimitGate.hitRegister(limitKey)`: atomic upsert; over 10 gives `ApiException` 429 with `Retry-After`. Logged as `limit_register_ip` (LOG-1).
3. Validate (section 4 of the spec): email by VAL-E1..E8, password by VAL-P1..P7 on the NFKC form, `confirmPassword` by VAL-C1..C3. All failing fields in one 400, each field once, first failing rule per field. Password over 128 code points is rejected before hashing (VAL-G3). No log event for 400 (SD-Q22).
4. Normalise email: `strip()`, then explicit ASCII lowercase (not `toLowerCase()` with a locale; the Turkish-locale `I` problem).
5. `existsByEmail` then 409 (cheap, before the hash). Event `duplicate_email`.
6. Hash (inside the bulkhead). Insert in a short transaction (`saveAndFlush`). The unique constraint is the real guard (API-4): a `DataIntegrityViolationException` for constraint `identity_user_email_uq` is caught outside the transaction and mapped to the same 409. Any other integrity violation is a 500.
7. 201 `{"email": "<normalised>"}`. No cookie, no token (API-2, AC-23). Event `registered`.

Two concurrent registrations of one email: both can pass step 5, both hash, one insert succeeds and one hits the constraint. Exactly one 201 and one 409 (API-4).

Login (`POST /api/auth/login`):

1. Parse tree and character check.
2. `RateLimitGate.checkLogin(emailIfString, limitKey)`: checks `login_email_ip` and `login_ip` (RL-3). Blocked gives 429, event `limit_login_email_ip` or `limit_login_ip` (the larger-`Retry-After` one, or both reasons in the event).
3. Validate per API-7a only: presence, type, email non-empty after trim and at most 254 code points, password non-empty and at most 128 code points after NFKC. No format, minimum or common-list check (SD-Q7). 400 `VALIDATION_FAILED`, not counted (RL-1).
4. Normalise email (strip, ASCII lowercase). Normalise password (NFKC).
5. Look up the user by email (no transaction held while hashing).
6. If found: `matches(password, storedHash)` inside the bulkhead. If not found: `matches(password, dummyHash)` inside the bulkhead, result ignored (API-8a, AC-93). If the bulkhead cannot give a permit within 5 seconds, 503 `SERVICE_UNAVAILABLE` (UD9); no failure is recorded and nothing about the credentials is revealed.
7. Mismatch or unknown: record failure on both keys (RL-1), event `login_failed` with internal reason `wrong_credentials` or `unknown_email` (LOG-2; the response is identical), return 401 `INVALID_CREDENTIALS`, message `Email or password is incorrect.`, no `fields` (API-7).
8. Match: delete the `login_email_ip` row (RL-10), issue the token, event `login_succeeded`, 200 `{accessToken, tokenType:"Bearer", expiresIn:1800}`.

The 401 for wrong password and unknown email must share one code path for building the response, so that status, headers and body cannot diverge (AC-34).

Current user (`GET /api/auth/me`): the security chain validates the JWT (5.5). The controller loads the user by `sub` and returns `{"email": ...}` (API-10). A missing user gives the same 401 (API-11). No rate limit (spec section 3.5).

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

- Case-insensitive uniqueness comes from storing only the lowercased value plus the CHECK (DD7). A row with an uppercase email cannot be inserted.
- `id` is a random UUID (`UUID.randomUUID()`) generated by the application. It is a surrogate key used as `sub`. It holds no personal data. NFR-6 lists only email, hash and creation time; the user accepted the surrogate id (UD8) and the spec will note it.
- No other columns: no name, no last-login time, no failed-attempt counters (they live in the rate-limit table and are not per account).
- `password_hash` holds the Argon2id encoded string (about 100 characters). The column is wide enough for stronger parameters.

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

The key is a SHA-256 hash so the table holds no raw email or address. Rows live one window. The user accepted this table as non-account data (UD8).

Flyway: in Boot 4 the Flyway starter and the PostgreSQL support artifact (`flyway-database-postgresql`) are separate; verify the names at build time. A migration test runs against an empty PostgreSQL container (checklist: "applies on an empty database").

### 5.5 Spring Security configuration

- Stateless: `SessionCreationPolicy.STATELESS`. No `HttpSession`, no `JSESSIONID`, no `Set-Cookie` anywhere (AC-23).
- Disabled: CSRF (there is no cookie or other ambient credential; if DD1 moves to option C this must be re-enabled), `formLogin`, `httpBasic`, `logout`, `requestCache`, the default `anonymous` principal where not needed, and CORS (no `CorsConfigurationSource`, so no `Access-Control-*` headers; the preflight is not approved, AC-94).
- Spring Security's own cache-control and content-type-options header writers are disabled, so `ApiHeadersFilter` is the single writer. Spring's default `Cache-Control` value is a longer string than `no-store`, and AC-85 expects the header to be present as specified.
- Authorisation rules, in this order:
  1. `POST /api/auth/register`, `POST /api/auth/login`: `permitAll`.
  2. `GET /api/auth/me`: `authenticated`.
  3. Any other method on those three paths: `permitAll`, so MVC answers 405 with an `Allow` header (API-C4) instead of a 401 hiding it.
  4. Any other `/api/**` request: `authenticated`.
- Resource server: `oauth2ResourceServer(jwt)` with the decoder and validators from DD3, a `JwtAuthenticationConverter` that grants no authorities, header-only bearer resolution, and the custom `BearerEntryPoint`. There are no roles, so `AccessDeniedHandler` is unreachable; if it fires it returns the generic 401 shape.
- No `UserDetailsService` bean is defined. Boot's default user auto-configuration backs off when a `JwtDecoder` bean exists (verify; a generated default password in the log would violate R20).
- Password encoder: `PasswordHasher` wraps `Argon2PasswordEncoder`. It is not registered as the global `PasswordEncoder` bean of an authentication manager, because no `AuthenticationManager` login flow is used. Login is a service method.
- Method security: not needed in v1 (no roles). Future modules call `CurrentUserProvider`.

### 5.6 Transport, headers and proxy assumptions (NFR-4, NFR-9, NFR-10)

- TLS ends at the proxy (D12), generic reverse proxy or ingress (UD1). The application listens on plain HTTP behind it.
- `SecureTransportFilter` (profiles `dev`, `prod`; property `app.identity.require-https`, default false so `local` works): effective scheme is `X-Forwarded-Proto` only when the socket address is in the trusted-proxy list, otherwise `request.getScheme()`. If not `https`, the response is 403 `HTTPS_REQUIRED` (new code, UD4) and the body is never read. It is never a redirect.
- HSTS: `Strict-Transport-Security: max-age=31536000` on secure responses in `dev` and `prod`, exactly that value (SD-Q23). Written by the same filter, not by Spring's HSTS writer, whose trust of the scheme is decided differently.
- The proxy must also refuse or drop port 80 for `/api/auth/*` and never redirect it (devops item, section 12). The app check is the second layer.
- The proxy must not route the management port (section 5.7) and must pass the original remote address in `X-Forwarded-For` and the scheme in `X-Forwarded-Proto`. The proxy's address must be put in `app.identity.trusted-proxies` for those headers to be believed.
- `Server` header: `server.server-header` set to empty, `X-Powered-By` not set (AC-59). Verified by test.
- CSP and `frame-ancestors 'none'` apply to frontend documents, which the proxy serves (the backend serves no HTML). Proposal for the security-engineer to finalise (NFR-10):
  `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`.
  The production Vite build emits no inline scripts. The Vite dev server injects inline scripts for hot reload, so the CSP is enforced against `vite build` plus `vite preview` or the real proxy, not against `npm run dev`. The frontend must not use inline `style` attributes, or `style-src` needs relaxing.

### 5.7 Diagnostic endpoints (NFR-3, SD-Q20)

- Actuator: only `health` (liveness and readiness), on a separate management port (`management.server.port=8081`, default for the app 8080) that the proxy does not route. All other Actuator endpoints are not exposed (`management.endpoints.web.exposure.include=health`). `management.endpoint.health.show-details=never`.
- OpenAPI endpoints (`/v3/api-docs`, Swagger UI) are on only in `local`. Generation for the frontend happens at build time (DD8).
- `server.error.whitelabel.enabled=false`, `server.error.include-message=never`, `include-stacktrace=never`, `include-binding-errors=never`, `include-exception=false`.
- No `/h2-console`, no `/actuator/env`, no `/actuator/heapdump`. A test asserts those paths give 404 on the public port.

### 5.8 Error handling to the API-14 body

One `ApiError` record in `shared.web`:
`{ error: { code, message, fields?, retryAfterSeconds? } }`. `fields` and `retryAfterSeconds` are omitted when null (Jackson non-null inclusion). Content type `application/json`.

Two writers produce it: `GlobalExceptionHandler` (`@RestControllerAdvice`, MVC level) and `ApiErrorWriter` (filter level, used by the filters and the security entry point). Both build from the same factory so wording and shape cannot drift.

| Condition | Status | `error.code` | Notes |
|---|---|---|---|
| Body over 16,384 bytes | 413 | `PAYLOAD_TOO_LARGE` | Filter. Message `The request is too large.` |
| Content type not JSON/UTF-8, or missing | 415 | `UNSUPPORTED_MEDIA_TYPE` | Filter |
| Invalid JSON, non-object top level, duplicate key, empty body, unpaired surrogate or control character in `email`, `password` or `confirmPassword` | 400 | `MALFORMED_REQUEST` | UD5 |
| Limit hit | 429 | `RATE_LIMITED` | `Retry-After` header and `retryAfterSeconds` equal |
| Field rules fail | 400 | `VALIDATION_FAILED` | `fields` as in the spec |
| Duplicate email | 409 | `EMAIL_ALREADY_REGISTERED` | one field entry, `ALREADY_REGISTERED` |
| Wrong password or unknown email | 401 | `INVALID_CREDENTIALS` | |
| Missing, bad, expired, tampered, `alg none`, other-key token, deleted user | 401 | `UNAUTHENTICATED` | `WWW-Authenticate: Bearer` |
| Wrong method on a defined path | 405 | `METHOD_NOT_ALLOWED` | `Allow` header from Spring |
| Unknown path | 404 | `NOT_FOUND` (new, UD4) | For an anonymous caller on an unknown `/api/**` path the security rule gives 401 first. |
| Plain HTTP in `dev`/`prod` | 403 | `HTTPS_REQUIRED` (new, UD4) | |
| Hash bulkhead saturated (no permit within 5 s) | 503 | `SERVICE_UNAVAILABLE` (new, UD9) | Header `Retry-After: 5`; the body repeats it as `retryAfterSeconds` like the 429 body (the spec will confirm the body field). Generic message, no `fields`. Not recorded as a failed login and not logged as an auth event. |
| Any other uncaught exception, including database unavailable | 500 | `INTERNAL_ERROR` | exactly the generic shape, no `fields` (API-15) |

Rules:

- Messages are fixed strings from one `ErrorMessages` class (spec wording for 401, 409, 429, 400 summary). No message is built from exception text.
- No exception message, class name, SQL or path reaches a response (R18, AC-59).
- `ErrorBoundaryFilter` and the MVC handler log unexpected errors through the safe path in 5.9.
- Spring MVC exceptions mapped explicitly: `HttpRequestMethodNotSupportedException` to 405, `HttpMediaTypeNotSupportedException` to 415, `HttpMessageNotReadableException` to 400, `NoResourceFoundException` to 404, the bulkhead timeout exception to 503, everything else to 500.

### 5.9 Logging (R20, R22, R27, LOG-1 to LOG-7)

- One dedicated logger `auth.events` writes one structured line per event, using Spring Boot's built-in structured logging (JSON to stdout, so the platform collects it, UD2) and the SLF4J key-value API. No new logging technology.
- Event fields: `event` (`registered`, `duplicate_email`, `login_succeeded`, `login_failed`, `throttled`), `timestamp` (UTC, ISO-8601), `outcome`, `reason` (`wrong_credentials`, `unknown_email`, `duplicate_email`, `limit_login_email_ip`, `limit_login_ip`, `limit_register_ip`), `email_masked`, `source_ip` (full resolved address, SD-Q2).
- Masking (LOG-3): first code point of the local part, `***`, then the domain: `j***@example.com`. Login input is not format-validated, so the masker never trusts it: the first character is kept only if it is a printable ASCII letter or digit, otherwise `?`. The domain is kept only if it matches `[A-Za-z0-9.-]{1,253}`, otherwise `invalid`. A value with no `@` gives `***`. Control characters cannot reach the masker (rejected earlier, UD5), and it still does not trust its input (log injection).
- Never logged: request bodies, passwords, hashes, tokens, `Authorization` headers, query strings with tokens (API-12 says tokens in the URL are ignored, but they must also not appear in access logs). The Tomcat access log is off in all profiles, or logs method and path only.
- Registration validation failures (400) log no auth event (SD-Q22). Logout is client-side and not logged (LOG-4).
- Unexpected errors: log the exception class, the SQLState (for SQL exceptions) and the stack frames, but not exception messages. Reason: PostgreSQL messages for constraint violations contain the failing row, including the email and, for the `identity_user` table, the password hash (`Failing row contains (...)`). Implemented in one `SafeErrorLogger` used by both the filter and the MVC handler.
- Other settings: `spring.jpa.show-sql=false`; Hibernate SQL and binder loggers at WARN or above in every profile (TRACE binder logging prints bound values); `spring.mvc.log-request-details=false`; `logging.level.org.springframework.security` not above INFO in `prod`.
- Retention (LOG-5, AC-64): 90 days. The application writes structured JSON to stdout only; retention is enforced by the platform's log system later, which is a deployment task (UD2). The deploy note must record the 90-day value and where it is configured. If a file appender is ever used, the logback policy is a daily `TimeBasedRollingPolicy` with `maxHistory` 90.
- Logs are not exposed through any endpoint (LOG-7).

### 5.10 Common-password list (VAL-P5, SD-Q3)

- File `identity/common-passwords.txt` on the classpath: the top 10,000 entries of the SecLists `10k-most-common` list (the exact upstream file name and path: verify at build time; SecLists is MIT licensed, keep its notice next to the file).
- Loaded once at startup into a `Set<String>`: line ending stripped, NFKC applied, lowercased with `Locale.ROOT`. Blank lines skipped. Startup fails if the file is missing or has fewer than 1,000 entries (guards against truncation).
- Match: NFKC-normalise the candidate, lowercase with `Locale.ROOT`, `contains` (exact otherwise: no trimming, VAL-P5).
- Entries shorter than 12 code points can never match at registration because `TOO_SHORT` is reported first (G7). They are kept, so the file stays a faithful copy of the source.
- Tests read entries of 12 or more characters from this same resource (spec section 9 preamble).
- Cost: about 100 KB of text, under 1 MB in memory.

### 5.11 Configuration properties

Bound at startup into one immutable `@ConfigurationProperties` record (`app.identity`), validated with `@Validated`. Changes take effect on restart (RL-8, SD-Q13). Environment variable overrides use Spring's relaxed binding.

| Property | Default | Notes |
|---|---|---|
| `app.identity.jwt.secret` | none, required (env `IDENTITY_JWT_SECRET`) | base64, at least 32 bytes, not printed |
| `app.identity.jwt.issuer` | `smallapp1` | |
| `app.identity.jwt.audience` | `smallapp1-api` | |
| (token lifetime) | constant 1800 s | not configurable: spec says `expiresIn` MUST equal 1800 |
| (request body limit) | constant 16,384 bytes | spec constant (SD-Q12) |
| `app.identity.password.argon2.memory-kib` | 65536 | startup check: at least 19456 |
| `app.identity.password.argon2.iterations` | 3 | startup check: at least 2 |
| `app.identity.password.argon2.parallelism` | 1 | at least 1 |
| `app.identity.password.max-concurrent-hashes` | 4 | bulkhead |
| `app.identity.password.hash-wait` | `PT5S` | wait for a permit before 503; also the `Retry-After` value in seconds |
| `app.identity.rate-limit.login.window` | `PT15M` | RL-8 |
| `app.identity.rate-limit.login.max-per-email-ip` | 5 | RL-8 |
| `app.identity.rate-limit.login.max-per-ip` | 20 | RL-8 |
| `app.identity.rate-limit.register.window` | `PT1H` | RL-8 |
| `app.identity.rate-limit.register.max-per-ip` | 10 | RL-8 |
| `app.identity.trusted-proxies` | empty list | IPs or CIDRs (SD-Q6) |
| `app.identity.require-https` | false (true in `dev`, `prod`) | NFR-4 |
| `spring.datasource.url`, `.username`, `.password` | env `DB_URL`, `DB_USER`, `DB_PASSWORD`, no defaults | no secret in the repo (UD3) |

Profiles: `local`, `dev`, `prod` (skill: `local`, `test`, `prod`; the spec adds `dev`, D12). `test` is a Gradle test profile only. No secret is committed. Local values come from a git-ignored `.env`; `.env.example` holds placeholders only.

---

## 6. Frontend design

Conventions come from the `react-frontend` skill: Vite, TypeScript `strict`, React Router, TanStack Query, React Hook Form with Zod, Vitest, React Testing Library, MSW, Playwright, ESLint and Prettier. React, React Router, TanStack Query, React Hook Form and Zod: latest stable majors at scaffold time (React 19, React Router 7, TanStack Query 5, React Hook Form 7 and Zod 4 as I know them; verify at build time). Node: current LTS, pinned in `.nvmrc` and `engines` (verify at build time). No library beyond this list without asking.

### 6.1 Structure

```
frontend/
  index.html, vite.config.ts, tsconfig.json, eslint.config.js, package.json, .nvmrc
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
        schemas/    emailSchema.ts, registerSchema.ts, loginSchema.ts (Zod)
        components/ RegisterForm.tsx, LoginForm.tsx, AccountPage.tsx
        pages/      RegisterPage.tsx, LoginPage.tsx, AccountPageRoute.tsx
        messages.ts all FE-5 wording in one place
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

`RequireAuth`:

1. No token in the store: `<Navigate to="/login" replace />`. Nothing from the page renders.
2. Token present: run the `me` query (`GET /api/auth/me`). While pending, show a loading indicator (live region "Loading your account") and no protected content (FE-11, AC-83).
3. 200: render the page with the email.
4. 401: the HTTP client's unauthorised handler calls `signOut('expired')`, which clears token, query cache and sets the flash `sessionEnded`, then navigation goes to `/login` (FE-12, AC-82).
5. Network error, timeout or 5xx: show "We could not load your account. Try again." with a retry control, and the Sign out button, no other content (section 6.3 of the spec).

`RedirectIfSignedIn`: no token means render the screen. A token means run the `me` query: pending shows the loading indicator (avoids flashing a form then redirecting); 200 navigates to `/account` with `replace`; 401 clears the token and shows the screen without a "session ended" message.

Back/forward cache (FE-15): `AuthProvider` registers a `pageshow` listener. If `event.persisted` is true it re-reads the store and re-evaluates the guards. Combined with `replace` navigation at sign out and the cleared query cache, protected content cannot be shown after sign out.

### 6.3 Auth context and token store (DD1)

- `tokenStore` (module-level): `get()`, `set({accessToken, expiresAt})`, `clear()`. `expiresAt = Date.now() + expiresIn * 1000`, used only to skip requests with an obviously expired token. It mirrors to `sessionStorage` under one key and reads it at module start. On read, a malformed value or past `expiresAt` is discarded. The token is never put in TanStack Query, React state that is logged, a URL, or `console`.
- `AuthContext` exposes `status` (`signedOut` or `hasToken`), `signIn(loginResponse)`, `signOut(reason?: 'user' | 'expired')`. `signOut` clears the store and `queryClient.clear()`, sets the flash, and navigates with `replace`.
- Flash messages (FE-3, FE-12, FE-14, SD-Q19): an in-memory `FlashProvider` holds one message kind (`registered`, `signedOut`, `sessionEnded`). The login page reads it, announces it in a live region, and clears it on unmount or on the next submit. It is deliberately not in history state or storage, so it shows once and not after a reload.

### 6.4 API client

- `httpClient.ts`: relative URLs under `/api` only, so the token is attached only to the same origin (skill security rule). `Authorization: Bearer <token>` is added only when a token exists and the target starts with `/api/`. `credentials: 'same-origin'` and no cookies are involved.
- Timeout 10 s with `AbortSignal.timeout(10_000)` (SD-Q21). A timeout, a network failure, a 5xx and any unexpected status (including 413, 503 and 400 `MALFORMED_REQUEST`) map to one `NetworkOrServerError` shown as "Something went wrong. Please try again." (6.3 of the spec). The client does not show a status or code.
- Errors are parsed into a typed `ApiError` (`code`, `message`, `fields`, `retryAfterSeconds`). `Retry-After` header is the source for FE-17, with the body value as a fallback.
- A 401 on a request that carried a token calls the registered `onUnauthorized` handler (FE-12). A 401 `INVALID_CREDENTIALS` from login does not (no token was sent).
- Types come from `src/api/generated` (DD8). The thin client uses them and does not duplicate the shapes.

### 6.5 Forms (R1 to R3, R7, FE-1 to FE-10, FE-17, FE-18)

- React Hook Form with a Zod resolver. `<form noValidate>` so browser tooltips do not replace our messages.
- Register schema mirrors the spec's section 4 (VAL-E1..E8, VAL-P1..P4, VAL-P6 NFKC then code-point length, VAL-C1..C3). The common-password check is server-only (FE-4). Login schema: presence and maximum length only (API-7a). The client does not duplicate the UD5 control-character rule; the server answer is handled as in 6.4.
- Email rule: one `isValidEmail` function implementing VAL-E8 (a hand-written check, not a permissive library regex). Both frontend and backend run the same vector file (section 9.4).
- Server `fields` errors are applied with `setError` per field and focus moves to the first invalid field after a failed submit (FE-18). Passwords may be cleared after a failure, the email is kept (R3, AC-16).
- 409: the email field error is "This email is already registered. Sign in instead." with a link to `/login` (FE-6).
- 401 on login: one form-level message above the form, `Email or password is incorrect.`, email kept, password cleared (FE-9).
- 429: "Too many attempts. Try again in N minutes." with N rounded up from `Retry-After`; under 60 seconds "Try again in N seconds." (FE-17, AC-58a: 540 gives 9 minutes, 45 gives 45 seconds, 541 gives 10 minutes). Email kept.
- Busy state: the submit button is disabled and shows a busy indicator while pending, a ref guard blocks a second submit before React re-renders (AC-80), and a visually hidden `role="status"` text announces "Creating account" or "Signing in" (FE-18).
- Accessibility: every input has a visible `<label>`, errors are linked with `aria-describedby` and `aria-invalid`, form-level and flash messages use `role="alert"` or `role="status"`, focus management on route change goes to the page `<h1>`, colour is never the only indicator (icon or text prefix), contrast at least 4.5:1 (FE-18, R25).
- Autocomplete attributes as FE-2. Show/hide password toggle is a real button with an accessible name and `aria-pressed`; optional, may be omitted in v1.
- All user-visible wording lives in `messages.ts` and equals FE-5 and the 6.3 table, so review (G8) reads one file.

### 6.6 Account page (FE-10)

Shows the email from `me` and a "Sign out" button, nothing else. Rendered as text only. No `dangerouslySetInnerHTML`.

---

## 7. Dev setup (local and dev)

### 7.1 Services

`/docker-compose.yml`:

- Service `db`: image `postgres:18` (a version I am confident exists; any supported major works; verify the tag at build time), `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` from `.env`, port bound to `127.0.0.1:5432:5432` only, a named volume, and a `pg_isready` healthcheck.
- `.env` is git-ignored. `.env.example` is committed with placeholders and the instruction `IDENTITY_JWT_SECRET=<run: openssl rand -base64 32>`. No real credential or secret is committed (UD3).
- The backend and frontend run on the host (hot reload). No Spring Boot Docker Compose integration, no extra tooling.
- The backend is also built as a container image for dev and prod by the devops-engineer (generic container deployment, UD1). The design does not depend on a particular orchestrator.

### 7.2 Same origin through the Vite proxy (NFR-9)

`vite.config.ts` proxies `/api` to `http://localhost:8080` and does not enable CORS. The browser only ever talks to `http://localhost:5173`, so there is no cross-origin request and the API sends no `Access-Control-*` header. In local, the backend sees the Vite process as the socket address (loopback) for every client, which is fine for one developer. The trusted-proxy list stays empty (AC-92 default). Plain HTTP is allowed in local (NFR-4, `require-https=false`).

In `dev` and `prod`, the proxy or ingress terminates TLS, serves the built frontend from `/`, and routes `/api` to the backend, which is the same-origin arrangement. Details belong to the devops-engineer.

### 7.3 Ports

Frontend dev server 5173, backend 8080, management (health) 8081, PostgreSQL 5432.

---

## 8. Test strategy

Rules from the skills: one test per acceptance criterion, named with the AC id; deterministic, no sleeps (await helpers with timeouts); mock the network at the boundary with MSW; Testcontainers for PostgreSQL.

### 8.1 Backend

| Layer | What | Tools | ACs |
|---|---|---|---|
| Unit | Email normalise and VAL-E8 vectors; password rules, NFKC, code-point length, common list; masker; `ClientAddressResolver` table (empty list, trusted socket, all-trusted chain, garbage entry, IPv6 /64 grouping with two addresses in one /64 giving one `limitKey` and one in another /64 giving another, IPv4-mapped IPv6, hostnames never resolved); rate-limit SQL semantics with a fake clock; token service and expiry validator at 0, 1, 1799, 1800, 1801 s; `alg none`, altered payload, altered signature, other key; Argon2 parameter floor check; character check (lone surrogate, NUL, tab, CR, LF, U+0085, accepted: space, U+3000) | JUnit 5, Mockito, fixed `Clock` | AC-4..13, AC-17..22, AC-39, AC-65, AC-86, AC-87, AC-92, AC-56 |
| Integration | Full Spring context with a PostgreSQL Testcontainer (`@ServiceConnection` where available), Flyway applied on an empty database, real filters and security chain, HTTP-level calls with MockMvc or the Boot test client | Testcontainers, Spring Boot Test | all API ACs |
| Concurrency | Two threads register the same email released by a latch: exactly one 201 and one 409, repeated several times (deterministic by assertion on outcome, not on timing) | JUnit 5 | AC-17, API-4 |
| Rate limiting | 5/6, 20/21, 10/11 sequences; reset on success; 400 not counted; `Retry-After` bounds; boundary at one second before and at expiry using a mutable clock bean; two IPv6 addresses in one /64 share counters; config change after restart (second context with other properties) | JUnit 5 | AC-51..58, AC-89..92 |
| Bulkhead | With `max-concurrent-hashes=1` and a blocked hasher test double, a second login gets 503 `SERVICE_UNAVAILABLE` with `Retry-After: 5`, no failure counted, no auth event | JUnit 5 | UD9 (new AC to be added by the spec) |
| Unknown-email path | Test double `PasswordHasher` records calls: the unknown-email path calls verify once, same as wrong password. No timing assertion | JUnit 5 | AC-93 |
| Response shape | Identical 401 for wrong password and unknown email (status, body, headers except `Date`); all headers on every status (`no-store`, `nosniff`), no `Access-Control-*`, no `Server`/`X-Powered-By`; no stack trace on forced DB fault (stop the container or inject a failing repository); 404 `NOT_FOUND` and 405 bodies | MockMvc | AC-33, AC-34, AC-59, AC-85, AC-94 |
| Input hardening | AC-46 matrix (every property by every bad value, each endpoint) generated from a table, with control characters now expecting 400 `MALFORMED_REQUEST`; AC-47 bodies; AC-48 content types; AC-49 16,384 and 16,385 bytes; AC-84 extra property | JUnit parameterised | AC-46..50, AC-84 |
| Transport | `dev` profile: plain HTTP refused with 403 `HTTPS_REQUIRED` and not redirected, no account created; `X-Forwarded-Proto` believed only from a trusted address; HSTS value exact; `local`: plain HTTP works | Boot test with profile | AC-62 |
| Logging | Logback `ListAppender` on `auth.events`: one event per type with expected fields, masked email, no secret; scan all captured logs and responses for the test passwords, their hashes and every issued token; 500 path logs no exception message | JUnit 5 | AC-61, AC-63, AC-71 |
| Boundary | `ApplicationModules.of(...).verify()` | Spring Modulith | skill checklist |
| Migration | Flyway on empty DB; insert of uppercase email fails the CHECK; duplicate fails the UNIQUE | Testcontainers | DD7 |
| Review items | AC-60 (hash method sign-off), AC-64 (retention), AC-72 (ASVS) | security-engineer | |

AC-65 note: a Boot test replaces the `Clock` bean with a mutable test clock to move from T+1799 to T+1801.

### 8.2 Frontend

| Layer | What | Tools | ACs |
|---|---|---|---|
| Unit | Zod schemas against the shared vectors (section 9.4); `isValidEmail`; Retry-After to message; tokenStore expiry discard | Vitest | AC-4..13 (client side), AC-58a |
| Component | Forms by role and label: field errors, kept email, 409 link, 401 message, 429 message, busy state and single request, timeout/5xx/413/503/400-malformed generic message, flash shown once; guard cases (no token, expired, tampered, slow `me`, 401 mid-session); sign out then Back; `pageshow` persisted | Vitest, React Testing Library, MSW | AC-14..16, 24, 26, 30, 31, 35..37, 40, 42..44, 80..83 |
| Accessibility | Automated scan per screen per state with the WCAG 2.2 AA rule set (axe-core based; package and the `wcag22aa` tag support: verify at build time) | Vitest plus axe | AC-68 |
| End to end | Real backend plus real PostgreSQL plus built frontend behind Vite preview or a local proxy: register then login then `/account` then sign out; Back button after sign out; reload within 30 minutes keeps the session; expired or forged token injected into `sessionStorage` by an init script goes to `/login` (the server rejects it, no need to move the server clock) | Playwright | AC-24, 32, 37..40, 43, 44, 67, 82 |
| Browsers | Playwright projects Chromium, Firefox, WebKit, plus Edge through the `msedge` channel. "Latest two versions" is checked in CI by running the latest and recording the date; the previous version is a manual or scheduled check | Playwright | AC-70 |
| Manual | Keyboard-only pass and screen reader pass | tester | AC-69 |

### 8.3 Not testable by machine, handed to review

AC-60, AC-64, AC-67 (design half, this document), AC-69, AC-72.

---

## 9. Build and run commands (to be copied into `CLAUDE.md`)

I may only write under `docs/design/`, so I propose this text for the parent agent or the user to merge into `CLAUDE.md`. The Kafka and OIDC lines in the current starter do not apply and should be replaced.

```
## Project
- Name and purpose: smallapp1, a sample app demonstrating registration and login.
- Repository layout: /backend (Spring Boot, module `identity`, package com.smallapp1), /frontend (React + TypeScript), /docs, docker-compose.yml at the root.

## Stack
- Backend: Java 25, Spring Boot (latest stable), Gradle (Kotlin DSL), PostgreSQL, Flyway, Spring Modulith. No Kafka.
- Frontend: React + TypeScript, Vite, React Router, TanStack Query, React Hook Form + Zod.
- Auth: the app's own email + password, Argon2id hashes, HS256 JWT access tokens (30 minutes), no OIDC.

## Commands
- Local services: `docker compose up -d db` (needs .env, copy from .env.example)
- Backend build and test: `cd backend && ./gradlew build`   (includes tests, Modulith verification, static checks)
- Backend run: `cd backend && set -a && . ../.env && set +a && ./gradlew bootRun --args='--spring.profiles.active=local'`
- Frontend install: `cd frontend && npm ci`
- Frontend dev server (proxies /api to :8080): `cd frontend && npm run dev`
- Frontend lint / typecheck / unit tests: `cd frontend && npm run lint && npm run typecheck && npm test`
- Frontend end-to-end: `cd frontend && npm run test:e2e`  (needs db and backend running)
- Generate API types: `cd frontend && npm run gen:api`

## Environments and access
- Environments: local, dev, prod. TLS ends at the reverse proxy; plain HTTP only in local.
- Required environment variables: DB_URL, DB_USER, DB_PASSWORD, IDENTITY_JWT_SECRET (never committed).
```

Backend task names are standard Gradle (`build`, `test`, `bootRun`). `npm` script names above are the contract the engineer implements in `package.json`.

### 9.4 Shared validation vectors

A single JSON file `/contract/validation-vectors.json` (root of the repo) holds the spec section 10 table as data: field, input, expected code. Both the backend unit tests and the frontend Vitest suite read it, which supports R16 (same results through screen and API). Recipes for the 253/254/255-character emails are generated in test code from the spec's recipe, not stored as long literals. Control-character and surrogate vectors (UD5) are included with the expected `MALFORMED_REQUEST`.

---

## 10. Traceability: design element to spec and requirements

| Design element | Spec items | Requirements |
|---|---|---|
| DD1 token storage, `tokenStore`, `pageshow`, FE-20 record | FE-8, FE-12 to FE-16, FE-20, API-8, API-12, AC-67, SD-Q1, SD-Q28 | R24, R12, R11 |
| DD2 Argon2id, dummy verify, NFKC input, bulkhead 503 | DD2, NFR-1, NFR-5, API-8a, VAL-P6, AC-60, AC-86, AC-87, AC-93 | R19, R4a, R9 |
| DD3 HS256 JWT, custom expiry validator, entry point | API-9 to API-12, AC-39 to AC-41, AC-65, AC-66 | R23, R11, R14 |
| DD4 PostgreSQL fixed-window limiter | RL-1 to RL-10, section 5, AC-51 to AC-58a, AC-89 to AC-91 | R17 |
| DD5 `ClientAddressResolver`, IPv6 /64 key | RL-11, AC-92, SD-Q6 | R17 |
| DD6 hand-written validators, character check | section 4, API-1, API-5, API-7a, VAL-G1 to G6, AC-1 to AC-14, AC-46, AC-50 | R2, R4, R15, R16 |
| DD7, migration V1 | VAL-E5, VAL-E6, API-3, API-4, NFR-6, AC-17, AC-18, AC-71 | R4, R6, R27 |
| Migration V2 | RL-2, RL-5 | R17 |
| Pipeline and filters (5.2) | API-C1 to API-C8 | R15, R16 |
| Error handling (5.8) | API-14, API-15, section 3.2, AC-59 | R3, R18 |
| Headers, CORS off, management port, HSTS (5.6, 5.7) | API-C5, NFR-3, NFR-4, NFR-9, NFR-10, AC-62, AC-85, AC-94 | R18, R21 |
| Logging (5.9) | LOG-1 to LOG-7, NFR-2, AC-61, AC-63, AC-64, AC-71 | R20, R22, R27 |
| Common-password list (5.10) | VAL-P5, SD-Q3, AC-8 | R2 |
| Config properties (5.11) | RL-8, AC-58, NFR-11 | R17 |
| Frontend routes, guard, forms (section 6) | FE-1 to FE-19, section 6.3 | R1 to R3, R5 to R13, R25, R26 |
| Dev setup (section 7) | NFR-9, NFR-11, SD-Q26 | R21 |
| Test strategy (section 8) | section 9 of the spec | all |

Every R-number R1 to R28 (including R4a) is covered by at least one row.

---

## 11. Consequences and risks

Positive: spec contract unchanged for DD1 to DD5 apart from the decided additions (section 12.2); no technology added beyond the stack and the libraries Spring Security already needs (plus Bouncy Castle, springdoc and `openapi-typescript`, the last two with a stated fallback); security-critical pieces are isolated behind interfaces (`TokenService`, `RateLimitStore`, `PasswordHasher`, `tokenStore`) so each can be replaced locally.

Risks and accepted costs (carry to the threat model):

1. XSS can read the token from `sessionStorage` (DD1). Mitigated by CSP and lifetime, not eliminated.
2. No server-side revocation (D5, already accepted), so a copied token is valid until it expires; sign out in one tab does not affect another tab (FE-20).
3. HS256 secret leak allows token forgery (DD3). The secret is an environment variable (UD3), so its protection depends on the platform's handling of environment variables and process inspection.
4. Login limit can be exceeded by the number of in-flight parallel requests (DD4).
5. Limits do not stop an attacker with many IPv4 addresses, or many /64 prefixes. Grouping by /64 closes the single-prefix bypass at the cost of shared-prefix users sharing counters (UD6). Password spraying across many addresses against one account is limited only by the per-address limits.
6. Registration enumeration (D3) is explicit and accepted. The duplicate path is slightly faster than the new-account path (no hash), which makes enumeration marginally cheaper, but the 409 already reveals it.
7. Argon2id in Bouncy Castle is pure Java, slower than native and memory-heavy: heap sizing and the benchmark in DD2 are required before prod. A login flood can fill the bulkhead and make legitimate logins get 503 for as long as it lasts (UD9).
8. Hand-written validators and a hand-written address parser carry bug risk. They are covered by the shared vectors and a parameterised table.
9. Rejecting every control character (UD5) means a password containing a pasted tab or newline cannot be used, and the user sees only a generic message.
10. Retention of auth logs depends on a platform that does not exist yet (UD2); until it does, the 90-day requirement (R22) is not met in practice.

---

## 12. Deviations and requests

### 12.1 Deviations from skills (for the reviewer)

1. Tokens in `sessionStorage` (react-frontend skill: memory). DD1.
2. `/api/auth/*` not `/api/v1/*`; custom error body not `ProblemDetail`; no Bean Validation. Spec wins.
3. Security configuration in `identity`, not `shared`. DD10.
4. Application issues tokens and stores password hashes (skill: resource server only). Spec wins.
5. OpenAPI generation follows the skill, with a documented fallback. DD8.

### 12.2 Spec changes this design depends on (user-decided; the spec author applies them)

| Change | Decision | Items to revise |
|---|---|---|
| New error codes `NOT_FOUND` (404) and `HTTPS_REQUIRED` (403) in the code table | UD4 | section 3.2 table, API-14, NFR-4, AC-62, AC-59 |
| Unpaired surrogates and control characters (Cc) in `email`, `password`, `confirmPassword` give 400 `MALFORMED_REQUEST` | UD5 | API-C3, VAL-E8 and `INVALID_FORMAT` cases, AC-46, AC-47, section 10 |
| IPv6 rate-limit keys use the /64 prefix; IPv4 uses the full address; logs keep the full address | UD6 | RL-11, AC-92, section 5 table key column |
| New code `SERVICE_UNAVAILABLE` (503) with `Retry-After` when the hash concurrency limit times out; new AC for it | UD9 | section 3.2 table, API-7, API-8a, API-3 responses lists, new AC |
| Surrogate `id` column and the hashed-key rate-limit table are permitted | UD8 | NFR-6, AC-71 |
| Rehash-on-login is future work, not v1 | UD11 | none (note only) |

### 12.3 Requests to other roles

- Security-engineer: confirm DD1 option A is acceptable for the threat model (UD12 approved it as the design recommendation; the security-engineer still owns the threat model), DD3 HS256, the Argon2id profile, the CSP text, the rate-limit table as personal data, ASVS clause mapping.
- Devops-engineer (deployment tasks): proxy refusal of plain HTTP on `/api/auth/*` without redirect, routing of `/api` and `/`, no routing of the management port, forwarded headers and the trusted-proxy value, injection of `IDENTITY_JWT_SECRET` and DB credentials as environment variables, JVM heap sizing for the Argon2 bulkhead, stdout log collection with 90-day retention enforced by the platform (UD2), Tomcat access log without query strings, CSP header on frontend documents, container image build.
- Product-manager: align R4a text to SD-Q4 (already noted in the spec, G1).

---

## 13. Decisions on open questions and remaining build-time tasks

All of these are "decided: user-delegated sample default". They replace the open questions of design v1.0.

| ID | Was | Decision |
|---|---|---|
| UD1 (was Q1) | Hosting is TBD | Design for a generic reverse proxy plus container deployment. No cloud provider or orchestrator assumed. |
| UD2 (was Q2) | Logging stack and retention | Structured JSON logs to stdout. 90-day retention is enforced by the platform later. Recorded as a deployment task (section 12.3). |
| UD3 (was Q3) | Secrets | Environment variables (`IDENTITY_JWT_SECRET`, `DB_URL`, `DB_USER`, `DB_PASSWORD`), never in the repository. |
| UD4 (was Q4) | New error codes | Yes. The spec adds `NOT_FOUND` (404) and `HTTPS_REQUIRED` (403). |
| UD5 (was Q5) | Surrogates and control characters | Reject unpaired surrogates and control characters in JSON string values (`email`, `password`, `confirmPassword`) as 400 `MALFORMED_REQUEST`. This replaces my earlier default of accepting control characters in passwords. |
| UD6 (was Q6) | IPv6 grouping | Rate-limit keys use the /64 prefix for IPv6. |
| UD7 (was Q7) | Package and group | `com.smallapp1` for both (sample). |
| UD8 (was Q8) | NFR-6 surrogate id and hashed-key table | Both accepted. |
| UD9 (was Q9) | Hash bulkhead timeout status | 503 `SERVICE_UNAVAILABLE` with `Retry-After` (the spec adds the code), not 500. |
| UD10 (was Q10) | Argon2 benchmark | A build-time task before prod (100 to 500 ms single verification on production-sized hardware, never below the OWASP floor). |
| UD11 (was Q11) | Rehash on login | Not in v1. Future work. |
| UD12 (was Q12) | Versions | Verify at build time. The user also approved all recommendations of design v1.0 (DD1 to DD5 and the smaller decisions). |

Open questions: none. Two items remain as build-time tasks, not questions:

1. Verify at build time every library and tool version not named here as a confident major line (Spring Boot 4.1.x and Gradle 9.x per the skill; Spring Modulith, springdoc, Testcontainers, Bouncy Castle, Flyway artifacts, Node, Vite, Vitest, Playwright, axe packages, the SecLists file path, the Postgres image tag).
2. Run the Argon2id benchmark (UD10) and sign off the parameters with the security-engineer and devops-engineer before prod.
