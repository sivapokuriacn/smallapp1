# user-auth spec

Project: smallapp1 (sample app demonstrating registration and login).
Feature slug: `user-auth`. Spec version: 1.4. Date: 2026-12-10.
Input: `docs/requirements/user-auth.md` (v3, decisions D1 to D17), the design-stage decisions SD-Q30 to SD-Q33, the spec changes S1 to S23 of `docs/design/user-auth.md` v1.2 section 12.2 (SD-Q34 to SD-Q45), and the required changes RC-15 and RC-16 of `docs/security/user-auth.md` section 19.1 (SD-Q46, SD-Q47). Next readers: architect, security-engineer, planner, qa-engineer.

Reference check: `docs/reference/sources.md` and `architecture-context.md` are PLACEHOLDER (all owners, URLs and org standards TBD), so no org standard is cited. Baseline is OWASP ASVS L2, NIST SP 800-63B and OWASP Top 10, as set in the requirements. The Kafka, OIDC and retail-order-management material is not applicable (D16).

Version history:
- 1.1: all 29 questions from v1.0 closed as decisions SD-Q1 to SD-Q29. One of them deliberately amends R4a (SD-Q4).
- 1.2: SD-Q30 to SD-Q33: error codes `NOT_FOUND`, `HTTPS_REQUIRED`, `SERVICE_UNAVAILABLE`; rejection of unpaired surrogates and control characters; IPv6 rate-limit keys grouped by /64.
- 1.3: SD-Q34 to SD-Q45 (design changes S1 to S23): per-address verification ceiling; per-account failure ceiling; concrete 503 values; larger password list and `CONTAINS_EMAIL`; operational signals and `request_id` and `user_id`; mandatory frontend headers; fail-closed defaults; deployment security requirements; scoped-out ASVS deviations; protected-page scope condition.
- 1.4: SD-Q46 (RC-15): JSON parser limits (nesting 10, number length 20, string length 16,384, property name length 256) give 400 `MALFORMED_REQUEST`; SD-Q47 (RC-16): the concurrent-burst overshoot bound of up to 4 applies to the three failure counters (including the account limit), while the verification ceiling and the register limit are exact. The two garbled passages of v1.3 (AC-58a and the `Retry-After` display table) are corrected.
Open questions: none (section 13).

Conventions: MUST/SHOULD/MAY as in RFC 2119. Spec item IDs: SC (scope), API (contract), VAL (validation), RL (rate limit), FE (frontend), LOG, NFR, AC (acceptance), DD (deferred design decision), SD (decision). Lengths are counted in Unicode code points.

---

## 1. Scope

In scope:
- SC1 Registration, login and current-user capabilities of the backend, under `/api`.
- SC2 Frontend screens: register, login, protected page (shows the signed-in email), logout, route guard.
- SC3 Validation, rate limiting, auth-event logging, operational signals, session lifetime, accessibility, browser support, deployment security requirements.

Out of scope (requirements section 4): password reset or recovery, social login, email verification, roles and permissions, refresh tokens, remember-me, idle timeout, server-side token revocation, online breached-password check, non-ASCII email local parts, profile editing, account deletion, MFA, load testing beyond D15, formal release gate, analytics (SD-Q27), cross-origin (CORS) access (SD-Q26).

Deferred to the architect (design decisions, not questions; the design document records them):
- DD1 Where the browser keeps the token (R24, D7). The contract in API-8, API-9 and API-12 stands unless the design document changes it (SD-Q1); if it does, this spec is revised.
- DD2 Password hashing algorithm, parameters and cost (R19). The input to the hash is the NFKC-normalised password (VAL-P6).
- DD3 Token format, signing algorithm and claims, apart from the observable properties in API-9 to API-12.
- DD4 Rate-limit counter storage, apart from the observable behaviour in section 5.
- DD5 The mechanism for reading the trusted-proxy list and the forwarded protocol (used by API-C9 and RL-11).
- DD6 Decided, no longer deferred: the hashing-capacity values are in API-C10 (SD-Q37).

---

## 2. Traceability (requirement to spec items)

| Req | Spec items | Acceptance criteria |
|---|---|---|
| R1 | FE-1, FE-2 | AC-30 |
| R2 | VAL-E1..E4, VAL-P1..P5, VAL-P8, VAL-C1..C3, API-1, API-5, FE-4 | AC-1 to AC-14, AC-103, AC-112 |
| R3 | FE-4, FE-5, API-14 | AC-15, AC-16 |
| R4 | VAL-E5..E8, API-2 | AC-17 to AC-20 |
| R4a (amended, SD-Q4) | VAL-P6, VAL-P7 | AC-21, AC-22, AC-86, AC-87 |
| R5 | API-2, FE-3 | AC-23, AC-24 |
| R6 | API-3, RL-4, FE-6 | AC-25, AC-26 |
| R7 | FE-7 | AC-31 |
| R8 | API-6, FE-8 | AC-32 |
| R9 | API-7, API-7a, API-8a, FE-9, NFR-5 | AC-33, AC-34, AC-35, AC-88, AC-93 |
| R10 | API-10, FE-10 | AC-36, AC-83 |
| R11 | API-11, FE-11, FE-12 | AC-37 to AC-41, AC-82 |
| R12 | FE-14, FE-15 | AC-42, AC-43 |
| R13 | FE-16 | AC-44 |
| R14 | API-1, API-6, API-10 | AC-45 |
| R15 | VAL-G1..G6, API-14, API-C2, API-C3, API-C6 to API-C8, API-C11, API-C13 | AC-46 to AC-49, AC-84, AC-95, AC-98, AC-113 |
| R16 | VAL-G6 | AC-50 |
| R17 | RL-1 to RL-14, FE-17 | AC-51 to AC-58a, AC-89 to AC-92, AC-99, AC-100, AC-104 to AC-107, AC-114 |
| R18 | API-15, NFR-3, API-C10 | AC-59, AC-95, AC-97 |
| R19 | DD2, NFR-1 | AC-60 (review) |
| R20 | NFR-2, LOG-3 | AC-61 |
| R21 | NFR-4, NFR-11, API-C9 | AC-62, AC-109 |
| R22 | LOG-1 to LOG-8 | AC-63, AC-64, AC-108, AC-111 |
| R23 | API-9, API-11, NFR-7 (scope condition) | AC-65, AC-66 |
| R24 | FE-13, DD1 | AC-67 |
| R25 | FE-18 | AC-68, AC-69 |
| R26 | FE-19 | AC-70 |
| R27 | LOG-3, LOG-6, NFR-6, NFR-13 | AC-71, AC-110 |
| R28 | NFR-7, NFR-10, NFR-13 | AC-72 (review), AC-102, AC-110 |

Every R-number (R1 to R28 including R4a) appears above. Mapping of design changes S1 to S23 to spec items: S1 to S3 RL-3, RL-13 (SD-Q34); S4 to S9 RL-14, RL-5, RL-8, RL-9, FE-17 (SD-Q35); S10 to S12 LOG-2, LOG-6, LOG-8, NFR-6 (SD-Q36); S13 API-C10, NFR-8 (SD-Q37); S14 VAL-P5 (SD-Q38); S15 VAL-P8 (SD-Q39); S16 NFR-10 (SD-Q40); S17 NFR-4, NFR-11, API-C9 (SD-Q41); S18 NFR-13 (SD-Q42); S19 NFR-5 (SD-Q43); S20 NFR-7, AC-72 (SD-Q44); S21 FE-10, NFR-7 (SD-Q45); S22 section 12; S23 sections 2 and 10. Security review: RC-15 maps to API-C13 (SD-Q46), RC-16 to RL-3, RL-4, RL-13, RL-14 (SD-Q47).

---

## 3. API contracts

### 3.1 Common rules
- API-C1 All endpoints MUST be served under the `/api` path prefix.
- API-C2 Requests with a body MUST use `Content-Type: application/json` (UTF-8). Any other content type MUST return 415 `UNSUPPORTED_MEDIA_TYPE`.
- API-C3 A body that is not valid JSON, or whose top level is not a JSON object, MUST return 400 `MALFORMED_REQUEST`. The same applies to a body that exceeds a parser limit of API-C13.
- API-C4 A wrong HTTP method on a defined path MUST return 405 `METHOD_NOT_ALLOWED` with an `Allow` header.
- API-C5 Every response from the three endpoints and from unknown `/api` paths, success or error (including 401, 403, 404, 429, 500 and 503), MUST carry `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` (SD-Q18).
- API-C6 Unknown properties in a request body MUST be ignored (not stored, not logged, not an error) (SD-Q9), but their names, values and nesting are subject to API-C11 and API-C13.
- API-C7 A request body larger than 16 KiB (16,384 bytes) MUST return 413 `PAYLOAD_TOO_LARGE` without parsing the body. Exactly 16,384 bytes is accepted for processing (SD-Q12).
- API-C8 Order of checks for register and login: transport (API-C9), path and method (404, 405), body size (413), content type (415), JSON parse, parser limits and string-content check (400 `MALFORMED_REQUEST`, API-C3, API-C11 and API-C13), rate-limit check (429), field validation (400 `VALIDATION_FAILED`), then the business outcome (409, 401 or success), where API-C10 may return 503. For login, the verification ceiling (RL-13) is counted after validation and before credential verification. For the current-user endpoint: transport, path and method, then the token check (401).
- API-C9 Outside the local environment, a request to `/api/auth/register`, `/api/auth/login` or `/api/auth/me` that arrived over plain HTTP MUST return 403 `HTTPS_REQUIRED` with the standard error body, before any other check, without reading or processing the body, creating an account, checking credentials or issuing a token (SD-Q30, R21). It MUST NOT redirect. In the local environment plain HTTP is processed normally. An unknown or missing environment setting is treated as prod, not as local (SD-Q41, NFR-11).
- API-C10 Password-hashing capacity (SD-Q31, SD-Q37). At most 4 password hashes or verifications run at the same time. At most 8 further requests wait for capacity, each for at most 1 second. A request that finds 8 already waiting MUST return 503 immediately, without waiting. A waiting request that gets no capacity within 1 second MUST return 503. Every 503 `SERVICE_UNAVAILABLE` has the header `Retry-After: 2` and the standard error body with `retryAfterSeconds: 2`. No account is created, no session is established, no token is issued, and the result is not a credential failure (it is not counted by RL-1). The rule applies to register and login, including the dummy verification for an unknown email (API-8a), so 503 reveals nothing about whether an email is registered. `GET /api/auth/me` does no hashing and MUST NOT be delayed by hashing load: while hashing capacity is exhausted, `/me` with a valid token returns 200 within 1 second. The four values (4, 8, 1 s, 2 s) are configuration (RL-8 style, applied at restart).
- API-C11 Every JSON string in a request body (property values and property names, including those of unknown properties) MUST NOT contain an unpaired UTF-16 surrogate (a lone high or low surrogate, for example from the escape `\ud800`) or a control character (U+0000 to U+001F and U+007F, whether written raw or as an escape such as `\u0000`, `\n` or `\t`). Such a body MUST return 400 `MALFORMED_REQUEST` with no `fields`, before rate limiting and validation (SD-Q32). Valid surrogate pairs (for example an emoji) are allowed. Characters in U+0080 to U+009F are not covered by this rule.
- API-C12 Any path under `/api` that is not defined (any method) MUST return 404 `NOT_FOUND` with the standard error body (SD-Q30). A defined path with a wrong method returns 405 (API-C4).
- API-C13 JSON parser limits (SD-Q46, RC-15). A request body that exceeds any of these limits MUST return 400 `MALFORMED_REQUEST` with no `fields`, before rate limiting and validation, and the request is not counted by any rate limit. The limits apply to the whole body, including unknown properties and values nested inside them:
  - maximum nesting depth 10, where the top-level object is depth 1 and each further array or object inside it adds 1 (depth 10 is accepted, depth 11 is rejected);
  - maximum number length 20 characters, counted on the number as written in the body, including sign, digits, decimal point and exponent (20 is accepted, 21 is rejected);
  - maximum string length 16,384 characters (a longer string is rejected; within the 16 KiB body limit of API-C7 this can only be reached by a body that API-C7 already limits, so a string of up to the body limit minus the JSON overhead is processed normally, and a 10,000-character password reaches validation and gets `TOO_LONG`, VAL-G3);
  - maximum property name length 256 characters (256 is accepted, 257 is rejected).
  Input within the limits is handled by the normal rules: for example a number of 20 characters or fewer in `email` is `INVALID_TYPE`, and an array nested up to depth 10 in `email` is `INVALID_TYPE` (VAL-G2).

### 3.2 Error body format (API-14)
Every non-2xx response from `/api` MUST have `Content-Type: application/json` and this shape:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Please correct the highlighted fields.",
    "fields": [
      { "field": "password", "code": "TOO_SHORT", "message": "Password must be at least 12 characters." }
    ]
  }
}
```

- `error.code` (string, required): one of the codes in the table below.
- `error.message` (string, required): plain language, no internals (R3, R18).
- `error.fields` (array): present only for `VALIDATION_FAILED` and `EMAIL_ALREADY_REGISTERED`. One entry per offending field, each with `field` (`email`, `password` or `confirmPassword`), `code` and `message`. A field appears at most once: if several rules fail, the first failing rule in the order in section 4 is reported. All failing fields are reported together in one response.
- `error.retryAfterSeconds` (integer): present only for `RATE_LIMITED` and `SERVICE_UNAVAILABLE`, equal to the `Retry-After` header.

| HTTP | `error.code` | Used by |
|---|---|---|
| 400 | `VALIDATION_FAILED` | register, login |
| 400 | `MALFORMED_REQUEST` | register, login |
| 401 | `INVALID_CREDENTIALS` | login |
| 401 | `UNAUTHENTICATED` | current-user |
| 403 | `HTTPS_REQUIRED` | register, login, current-user (outside local) |
| 404 | `NOT_FOUND` | any undefined `/api` path |
| 405 | `METHOD_NOT_ALLOWED` | all |
| 409 | `EMAIL_ALREADY_REGISTERED` | register |
| 413 | `PAYLOAD_TOO_LARGE` | register, login |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | register, login |
| 429 | `RATE_LIMITED` | register, login |
| 500 | `INTERNAL_ERROR` | all |
| 503 | `SERVICE_UNAVAILABLE` | register, login |

Field-level codes: `REQUIRED`, `INVALID_TYPE`, `TOO_LONG`, `TOO_SHORT`, `INVALID_FORMAT`, `COMMON_PASSWORD`, `CONTAINS_EMAIL`, `MISMATCH`, `ALREADY_REGISTERED`.

- API-15 Error messages and bodies MUST NOT contain stack traces, SQL or query text, library or framework names, file paths, hashes, tokens or passwords (R18, R20). A 500 body MUST be exactly the generic `INTERNAL_ERROR` shape with no `fields`.

### 3.3 POST /api/auth/register

Request:

```json
{ "email": "string", "password": "string", "confirmPassword": "string" }
```

- API-1 All three properties are required JSON strings. Rules are in section 4. Invalid input MUST return 400 `VALIDATION_FAILED` with `fields` and MUST NOT create an account.
- API-2 On success the response MUST be 201 with body `{ "email": "<normalised email>" }`. It MUST NOT contain a token, password data or any other property, and MUST NOT set any authentication credential (R5).
- API-3 If the normalised email already belongs to an account, the response MUST be 409 `EMAIL_ALREADY_REGISTERED` with `fields: [{ "field": "email", "code": "ALREADY_REGISTERED", "message": "This email is already registered. Sign in instead." }]` (R6). No account is created or changed. A duplicate is answered before password hashing, so it is not affected by hashing capacity (API-C10).
- API-4 Two concurrent registrations of the same normalised email MUST result in exactly one account: one returns 201 and the other 409.
- API-5 Order of checks is API-C8. A request that is both invalid and a duplicate returns 400 (SD-Q8).

Responses: 201, 400, 403 (outside local), 409, 413, 415, 429, 500, 503.

### 3.4 POST /api/auth/login

Request:

```json
{ "email": "string", "password": "string" }
```

- API-6 On correct credentials the response MUST be 200 with the body in API-8. Email is normalised (VAL-E5, VAL-E6) before lookup. The password is NFKC-normalised (VAL-P6) and otherwise compared exactly as sent.
- API-7 On wrong password or unknown email the response MUST be 401 `INVALID_CREDENTIALS` with message `Email or password is incorrect.` The status, body, headers and message MUST be identical for the two cases (R9). No `fields` array is returned.
- API-7a Login validation is limited to presence, type and maximum length (SD-Q7): `email` and `password` are required strings; `email` is non-empty after trimming and at most 254 characters after trimming; `password` is non-empty and at most 128 characters after NFKC normalisation. The email format check, password minimum length, common-password list and email-derived password rule are NOT applied at login. A malformed email that passes these checks is processed as an unknown email (401). Failures return 400 `VALIDATION_FAILED` with `fields` and establish no session. "Malformed input" in R9 is read as missing, wrong-type, over-length, or containing characters or structure rejected by API-C11 and API-C13.
- API-8 Success body:

```json
{ "accessToken": "string", "tokenType": "Bearer", "expiresIn": 1800 }
```

`expiresIn` is the token lifetime in seconds and MUST equal 1800 (R23, D6). The body MUST NOT contain the email, password data or other properties.
- API-8a For an unknown email the server MUST still perform a password-hash verification against a dummy hash, so the unknown-email path does the same slow-hash work as the wrong-password path (SD-Q24, NFR-5).

Responses: 200, 400, 401, 403 (outside local), 413, 415, 429, 500, 503.

### 3.5 GET /api/auth/me (current user)

Request: no body. Header `Authorization: Bearer <accessToken>`.

- API-9 The access token lifetime MUST be exactly 30 minutes from issue (1800 s). A token is valid while its age is less than 1800 s and invalid from 1800 s on. No clock-skew leeway is allowed (SD-Q10). There is no refresh, idle timeout or remember-me, and calling this endpoint does not extend the expiry.
- API-10 With a valid token the response MUST be 200 with body `{ "email": "<normalised email>" }` and no other property (SD-Q11). It MUST NOT contain password data, a hash or a token.
- API-11 With a missing, malformed, expired, tampered or unsigned token (including an "alg none" token), a token signed with another key, or a token for an account that no longer exists, the response MUST be 401 `UNAUTHENTICATED` with header `WWW-Authenticate: Bearer` (exactly that value, no error description), and no user data. The body does not say which reason applied.
- API-12 The token MUST be accepted only in the `Authorization` header. A token in a URL or query parameter MUST be ignored (resulting in 401), and the server MUST NOT place a token in any URL.

Responses: 200, 401, 403 (outside local), 405, 500. This endpoint has no rate limit and no hashing, so it never returns 429 or 503 in v1.

### 3.6 Examples

Register 201: `{"email":"a+b@example.com"}`.
Register 400:

```json
{"error":{"code":"VALIDATION_FAILED","message":"Please correct the highlighted fields.","fields":[{"field":"confirmPassword","code":"MISMATCH","message":"The passwords do not match."}]}}
```

Register 400, password contains the email:

```json
{"error":{"code":"VALIDATION_FAILED","message":"Please correct the highlighted fields.","fields":[{"field":"password","code":"CONTAINS_EMAIL","message":"Password must not contain your email address."}]}}
```

Login 401: `{"error":{"code":"INVALID_CREDENTIALS","message":"Email or password is incorrect."}}`
Rate limited (429) with header `Retry-After: 540`:

```json
{"error":{"code":"RATE_LIMITED","message":"Too many attempts. Try again later.","retryAfterSeconds":540}}
```

Per-account limit reached (429) with header `Retry-After: 80000`: same shape with `retryAfterSeconds` 80000. The body is identical in form to every other 429 and does not say which limit applied.
Payload too large (413): `{"error":{"code":"PAYLOAD_TOO_LARGE","message":"The request is too large."}}`
Malformed (400), also used for parser-limit violations: `{"error":{"code":"MALFORMED_REQUEST","message":"The request could not be read. Remove unsupported characters and try again."}}`
HTTPS required (403): `{"error":{"code":"HTTPS_REQUIRED","message":"Use a secure (HTTPS) connection."}}`
Not found (404): `{"error":{"code":"NOT_FOUND","message":"The requested resource was not found."}}`
Service unavailable (503) with header `Retry-After: 2`:

```json
{"error":{"code":"SERVICE_UNAVAILABLE","message":"The service is busy. Try again shortly.","retryAfterSeconds":2}}
```

---

## 4. Validation rules (R2, R4, R4a, R15, R16)

Enforced by the backend (VAL-G6) and mirrored by the screens, except where stated. "Reported code" is the field-level `code`. Bodies with unpaired surrogates, control characters or parser-limit violations never reach these rules: they are rejected earlier by API-C11 and API-C13 (400 `MALFORMED_REQUEST`).

### 4.1 Email (register; login uses API-7a)

| ID | Rule | Reported code |
|---|---|---|
| VAL-E1 | Value is a JSON string. A number, boolean, array or object is rejected. | `INVALID_TYPE` (missing or null: `REQUIRED`) |
| VAL-E2 | After trimming (VAL-E5), the value is not empty. A missing property, `null` or whitespace-only value is rejected. | `REQUIRED` |
| VAL-E3 | After trimming, length is at most 254. Exactly 254 is accepted, 255 is rejected. | `TOO_LONG` |
| VAL-E4 | Order of checks: required and type (E1, E2), length (E3), format (E8). | n/a |
| VAL-E5 | The value is trimmed of leading and trailing whitespace (spaces and other Unicode white-space characters that are not control characters, for example U+0020 and U+3000) before any check and before storage or lookup. Tab and newline are control characters and are rejected by API-C11 instead. | n/a |
| VAL-E6 | The value is lowercased (ASCII) before the uniqueness check, lookup and storage. `A@Example.COM` and `a@example.com` are one account. | n/a |
| VAL-E7 | Plus-addressing is accepted: `a+b@example.com` is valid and is a different account from `a@example.com`. The `+tag` is not removed. | n/a |
| VAL-E8 | Format (SD-Q5): exactly one `@`. Local part is 1 to 64 ASCII characters from letters, digits and ``!#$%&'*+/=?^_`{|}~-`` and `.`, with no leading, trailing or consecutive `.`. Domain is at most 253 characters made of at least two dot-separated labels; each label is 1 to 63 ASCII letters, digits or hyphens and does not start or end with a hyphen; the last label is at least 2 characters and not all digits. Quoted local parts, comments, domain literals (`[1.2.3.4]`) and single-label domains (`a@localhost`) are rejected. Non-ASCII characters in the local part or domain are rejected; an internationalised domain is accepted only in punycode form (`xn--...`). | `INVALID_FORMAT` |

### 4.2 Password (register)

The value is NFKC-normalised first (VAL-P6). All lengths below are counted after normalisation.

| ID | Rule | Reported code |
|---|---|---|
| VAL-P1 | Value is a JSON string. | `INVALID_TYPE` |
| VAL-P2 | Not empty. A missing property, `null` or `""` is rejected. | `REQUIRED` |
| VAL-P3 | Length is at least 12. 12 is accepted, 11 is rejected. | `TOO_SHORT` |
| VAL-P4 | Length is at most 128. 128 is accepted, 129 is rejected. | `TOO_LONG` |
| VAL-P5 | The normalised value, compared case-insensitively and exactly (no trimming), is not an entry of the bundled common-password list (SD-Q38). The list is a larger public breached or common-password list, filtered at build time to entries of 12 or more code points, bundled with the app. Its source, version and licence are recorded when the list is built. | `COMMON_PASSWORD` |
| VAL-P6 | AMENDS R4a (SD-Q4). The password is never trimmed or truncated. It is Unicode NFKC-normalised, and only that, before the length checks, common-list check, email-derived check, hashing and comparison. Leading and trailing spaces are significant. Code points are counted after normalisation. | n/a |
| VAL-P7 | No composition rules: no required upper case, digit or symbol. Spaces (U+0020 and other non-control white space) are allowed anywhere. A 12-character all-space password is accepted unless it is on the list. Tab, newline and other control characters are not allowed (API-C11). | n/a |
| VAL-P8 | Email-derived check (SD-Q39), register only, after VAL-P5. Let E be the normalised email (trimmed, ASCII-lowercased) and L the text before the first `@` of E (if E has no `@`, only the first two tests apply). The password, after NFKC and lowercasing (`Locale.ROOT`, locale independent), is rejected if it equals E, contains E, or contains L when L has 4 or more code points. The check runs whenever `email` is a non-empty string, even if the email also has a format error. Passwords containing only a part of L (for example `jane` when L is `jane.doe`), and any password when L has 3 or fewer code points (unless it equals or contains E), pass this rule. Not applied at login (SD-Q7). Message: `Password must not contain your email address.` | `CONTAINS_EMAIL` |

Check order: P1, P2, P4, P3, P5, P8. Only the first failing rule per field is reported.

### 4.3 Confirm password (register)

| ID | Rule | Reported code |
|---|---|---|
| VAL-C1 | Value is a JSON string. | `INVALID_TYPE` |
| VAL-C2 | Not empty (missing, null or `""`). | `REQUIRED` |
| VAL-C3 | Equals `password` after both are NFKC-normalised, with no trimming. Checked when both are strings. | `MISMATCH` |

If `password` already has an error, a mismatch is still reported on `confirmPassword` when the two values differ.

### 4.4 General (R15, R16)

- VAL-G1 Missing, `null`, wrong-type, oversized and malformed values for every property of every endpoint MUST produce a 4xx response, never a 5xx. (503 for hashing capacity, API-C10, is a defined transient condition and is not a validation outcome.)
- VAL-G2 A property sent as an object or array, within the parser limits of API-C13, MUST be reported as `INVALID_TYPE`.
- VAL-G3 A password of 10,000 characters (within the 16 KiB body limit) MUST be rejected with `TOO_LONG` without being hashed or logged (R20).
- VAL-G5 Validation MUST run before any account is created or credential checked.
- VAL-G6 The backend enforces every rule in this section on direct API calls, with the same results as through the screens (R16), including the `confirmPassword` rule. The common-password check (VAL-P5) and the email-derived check (VAL-P8) are enforced by the backend only; the screens show the server result (FE-4).

---

## 5. Rate limiting (R17, D8)

Defaults (all configurable, RL-8):

| Scope | Counted events | Key | Limit | Window |
|---|---|---|---|---|
| Login, per email and address | failed credential attempts (401) | normalised email + client address key | 5 | 15 minutes |
| Login, per address | failed credential attempts (401) | client address key | 20 | 15 minutes |
| Login, per address, all verifications | every login request that reaches credential verification, any outcome including success and 503 | client address key | 60 | 15 minutes |
| Login, per account | failed credential attempts (401), known and unknown email counted alike | normalised email only (no address) | 100 | 24 hours |
| Register | every register request that reaches the limiter (API-C8) | client address key | 10 | 1 hour |

The client address key is defined in RL-11 and RL-12.

- RL-1 The failure counters (the first, second and fourth rows) count only failed credential attempts, that is, 401 `INVALID_CREDENTIALS` results (wrong password or unknown email). Validation failures (400), 429 and 503 results and successes are not counted by them (SD-Q14). The verification ceiling (RL-13) is separate and has its own counting rule.
- RL-2 A window is fixed: it starts at the first counted event for the key and ends after the window length (SD-Q15). When it ends the counter returns to zero.
- RL-3 Before validation (API-C8), a login request is rejected with 429 if any of these has been reached in its current window: the email+address counter (5), the address failure counter (20), the verification ceiling (60), or the account counter (100). So, for sequential requests, the first 5 failed attempts for one email and address key each return 401 and the 6th request returns 429; the first 20 failed attempts from one address key return 401 and the 21st request returns 429. The email key is read only when `email` is a string. Concurrency bound (SD-Q47): the three failure counters (email+address, address failure, and account, RL-14) are re-read after a request obtains hashing capacity and before it is verified. Because at most 4 verifications run at the same time (API-C10), a burst of concurrent failing requests can record at most 4 failures beyond the limit of any one of these counters: a counter with limit N can reach at most N + 4 within a burst. Once the limit has been reached, later requests return 429. The verification ceiling (RL-13) and the register limit (RL-4) are exact: they never exceed their limit, concurrent or not. Sequential behaviour is exact for every limit.
- RL-4 Register: the first 10 requests from one address key within 1 hour are processed and the 11th returns 429. This includes requests that end in 400 `VALIDATION_FAILED`, 409 or 503. The count is exact, also under concurrency (SD-Q47). Requests rejected earlier (403, 404, 405, 413, 415, 400 `MALFORMED_REQUEST`) do not reach the limiter and are not counted.
- RL-5 A 429 response MUST have status 429, header `Retry-After` as an integer number of seconds (at least 1, rounded up) equal to the time left in the window of the limit that blocked the request (the largest value if more than one limit blocks), and the body in API-14 with `retryAfterSeconds` equal to the header. `Retry-After` MUST NOT exceed the window length of the limit that blocked: 900 s for the three 15-minute login limits, 3,600 s for register, 86,400 s for the account limit.
- RL-6 Once throttled, correct credentials MUST NOT bypass the limit: such a login returns 429, establishes no session and issues no token.
- RL-7 The throttle expires by itself when the window ends. There is no permanent lockout and no manual unlock.
- RL-8 The five limits and the three window lengths (15 minutes, 1 hour, 24 hours) MUST be settable in configuration without a code change. A change takes effect at application restart (SD-Q13). The setting names are the design's (section 5.11 of the design document).
- RL-9 A 429 for one key MUST NOT throttle other keys: a different email at the same address key is limited only by the per-address counters, and a different address key is unaffected. Exception: the account limit (RL-14) is keyed by email only, so it applies from every address.
- RL-10 A successful login resets the email+address counter and the account counter (RL-14) for that email to zero. It does not reset the per-address failure counter or the verification ceiling (SD-Q14).
- RL-11 Source address (SD-Q6): the socket remote address of the connection, unless that address is in the configured trusted-proxy list. In that case the address is the right-most `X-Forwarded-For` entry that is not in the trusted list (if every entry is trusted, the left-most entry). The trusted-proxy list is configurable and EMPTY by default, so `X-Forwarded-For` is ignored unless proxies are configured.
- RL-12 Client address key (SD-Q33): an IPv4 address is used in full. An IPv6 address is reduced to its /64 prefix (the first 64 bits), so all addresses in one /64 share the same counters. An IPv4-mapped IPv6 address (`::ffff:a.b.c.d`) is treated as the IPv4 address a.b.c.d. This key is used for all address-based limits in the table. The logs record the full source address (LOG-3).
- RL-13 Verification ceiling (SD-Q34). Each login request that passes validation (API-C8) and is about to be verified is counted against the address key, whatever its later outcome (200, 401 or 503). The counter is not reduced by successes, 400 or 503 results. A login request is not counted if it was rejected earlier (400, 429, 403, 404, 413, 415). When the counter has reached 60 in its window, the next login request from that address key returns 429 `RATE_LIMITED` with `Retry-After` per RL-5, even with correct credentials (RL-6). The ceiling is counted before the request waits for hashing capacity, so it is exact (RL-3). The failure counters keep their meaning: AC-90 still holds for them.
- RL-14 Account limit (SD-Q35). Failed credential attempts (401) are counted per normalised email, from every address, in a fixed 24-hour window; unknown emails are counted exactly like known ones, so the 429 does not reveal whether an account exists. At 100 failures a login for that email returns 429 `RATE_LIMITED` with `Retry-After` equal to the time left in the window (up to 86,400), even with correct credentials (RL-6). A successful login resets this counter (RL-10). The block expires by itself (RL-7). Under concurrent bursts the account counter can exceed 100 by at most 4 (RL-3, SD-Q47); sequential behaviour is exact. Accepted trade-off: anyone who knows an email can block login for that account for up to 24 hours by causing 100 failures (targeted throttling); this is temporary, costs the attacker 100 attempts, is visible through the signal in LOG-8, and is carried to the threat model.

---

## 6. Frontend behaviour

Route paths (SD-Q16): `/register`, `/login`, `/account` (protected page). Each is a page of the React app. All text is English (SD-Q17).

### 6.1 Screens
- FE-1 Register screen (`/register`) has labelled fields Email, Password, Confirm password, a submit button "Create account", and a link to the login screen.
- FE-2 Password and Confirm password hide input by default (a show/hide control MAY be provided). Email uses `autocomplete="email"`; password fields use `autocomplete="new-password"` on register and `current-password` on login.
- FE-3 After a 201 the screen MUST navigate to `/login` and show "Account created. Please sign in." announced to assistive technology (FE-18). No token is stored and the user is not signed in (R5). The message appears once and is not required after a reload.
- FE-4 On register, client-side checks mirror section 4 (required, email format, email length, password length, confirm match, no control characters). A failing check shows the error next to the field and sends no request. Server `fields` errors are shown against the same fields. The common-password error (`COMMON_PASSWORD`) and the email-derived error (`CONTAINS_EMAIL`) come only from the server. On login, client-side checks are only presence, maximum length and no control characters (API-7a). A control character in a field shows "Remove characters that are not allowed." at that field.
- FE-5 Messages are plain language and name the field and the fix. Guidance wording: `Enter your email address.`, `Enter a valid email address, like name@example.com.`, `Email must be 254 characters or fewer.`, `Password must be at least 12 characters.`, `Password must be 128 characters or fewer.`, `That password is too common. Choose a different one.`, `Password must not contain your email address.`, `The passwords do not match.`, `Remove characters that are not allowed.` No error code, HTTP status, JSON or stack trace is shown. The UI never shows a server `message` string verbatim; it uses its own wording by code.
- FE-6 On 409 the email field shows "This email is already registered. Sign in instead." with a link to `/login`. The typed email is kept.
- FE-7 Login screen (`/login`) has labelled fields Email and Password, a submit button "Sign in", and a link to `/register`.
- FE-8 On 200 the screen keeps the token as decided in DD1, then navigates to `/account`.
- FE-9 On 401 `INVALID_CREDENTIALS` the screen shows one form-level message "Email or password is incorrect." (identical for wrong password and unknown email), keeps the email, clears the password, and does not navigate. On 400 `VALIDATION_FAILED` the field errors are shown. On 400 `MALFORMED_REQUEST` the form-level message "Remove characters that are not allowed and try again." is shown and the typed email is kept.
- FE-17 On 429 the screen shows a message that names the wait, from `Retry-After` (SD-Q35). Under 60 seconds: "Too many attempts. Try again in N seconds." From 60 up to 3,599 seconds: "Too many attempts. Try again in N minutes." with N rounded up to whole minutes (singular "1 minute" when N is 1). From 3,600 seconds up to 86,400: "Too many attempts. Try again in about N hours." with N rounded up to whole hours (singular "about 1 hour" when N is 1). The typed email is kept. The message does not say the credentials were wrong and is the same for every limit.
- FE-21 On 503 the screen shows the form-level message "The service is busy. Try again in N seconds." with N from Retry-After (with the same rounding rules as FE-17). Typed values are kept, the button is enabled again, and no credential-error message is shown.
- FE-10 Protected page (`/account`) shows the signed-in user's email (from API-10) and a "Sign out" button. It shows no other personal data. Scope condition (SD-Q45): no protected feature that reads or changes more than the signed-in user's own email may be added on this token without first revisiting DD1 (token storage) and D5 (no revocation).

### 6.2 Route guard and session
- FE-11 If there is no token, the app MUST send a visitor who opens `/account` to `/login` and MUST NOT render protected content before authentication is confirmed.
- FE-12 If the current-user call (or any API call from the protected page) returns 401, the app MUST discard the token, send the user to `/login` and show no protected content. The login screen shows once "Your session has ended. Please sign in again." (SD-Q19).
- FE-13 On a reload within the 30-minute lifetime the user stays signed in (R24). After the lifetime, FE-12 applies. How the token is held is DD1.
- FE-14 "Sign out" discards the token on the client, clears user data held in memory, and navigates to `/login`, where "You have been signed out." is shown once and announced (SD-Q19). No server call is required (D5).
- FE-15 After sign out, the protected page MUST NOT be reachable without signing in again, including by the browser Back or Forward buttons or restoration from the back/forward cache: protected content MUST NOT be displayed and the user ends at `/login`.
- FE-16 A signed-in user (token accepted by the current-user call) who opens `/register` or `/login` is sent to `/account` (SHOULD, R13). A user with an expired or invalid token is treated as not signed in and sees the screen.
- FE-20 Behaviour across several open tabs is not synchronised: a tab that was open before sign out in another tab is not required to change until its next API call or reload. What the other tab does then follows from DD1, and the architect records it (SD-Q28).

### 6.3 States

| State | Behaviour |
|---|---|
| Idle | Empty form. |
| Loading (submit pending) | Submit button disabled and shows a busy indicator, repeated submits are blocked (one request per submit), fields keep their values. The busy state is announced to assistive technology. |
| Field error | Error text beside the field, field marked invalid, typed values kept (passwords may be cleared). |
| Form error | Message above the form for 401, 429, 503, 400 `MALFORMED_REQUEST` and network or server errors. |
| Success | Register: navigate to login with message. Login: navigate to protected page. |
| Network or server error (no response within 10 seconds, 5xx other than 503, or any other unexpected status including 403, 404 and 413) | Form-level message "Something went wrong. Please try again." Typed email kept, no technical detail shown, button enabled again (SD-Q21). |
| Service busy (503) | FE-21. |
| Protected page loading | While the current-user call is pending the page shows a loading indicator and no protected content. |
| Protected page error | 401: FE-12. Network error, timeout or 5xx: "We could not load your account. Try again." with a retry control; no protected content other than the sign out button. |

### 6.4 Accessibility and browsers
- FE-18 All three screens MUST meet WCAG 2.2 AA (R25): every control operable by keyboard alone in a logical order, visible focus, every input has a visible label programmatically associated with it, errors are associated with their field and announced to assistive technology (for example via a live region), focus moves to the first invalid field or to an error summary after a failed submit, success and busy messages are announced, colour is not the only error indicator, text contrast is at least 4.5:1.
- FE-19 The main flows (register, login, protected page, sign out) MUST work in the latest two released versions of Chrome, Edge, Firefox and Safari (R26), evaluated on the test date.

---

## 7. Logging and operational signals (R20, R22, R27)

- LOG-1 The backend MUST log one event for each of: registration success, registration rejected as duplicate (409), login success, login failure (401), throttle hit (429). Registration validation failures (400), malformed requests (including parser-limit violations), 403, 404 and 503 responses are not auth events (SD-Q22).
- LOG-2 Each event records at least: event type, UTC timestamp, outcome, reason category, email in masked form, source address, `request_id` and, when an account is identified, `user_id` (SD-Q36). Reason categories: `wrong_credentials`, `unknown_email`, `duplicate_email`, `limit_login_email_ip`, `limit_login_ip`, `limit_login_verify_ip`, `limit_login_email`, `limit_register_ip`. `request_id` is generated by the server for each request (a request id supplied by the client is ignored). `user_id` is the account's random UUID. It is present for registration success, duplicate registration, login success and login failure with a wrong password, and absent for unknown-email failures and throttle hits. The internal reason may separate wrong password from unknown email; no response may (API-7).
- LOG-3 Logs MUST NOT contain plain-text passwords, password hashes, tokens, or request bodies from auth endpoints (R20). Email is logged only masked: first character of the local part, `***`, then the domain (`j***@example.com`); a first character that is not a letter or digit is shown as `?`, a domain that does not look like a domain is shown as `invalid`, and a value with no `@` is shown as `***`. The source address is logged in full, not reduced to the /64 key (SD-Q2).
- LOG-4 Logout is client-side only and is not logged by the backend.
- LOG-5 Auth event logs are retained 90 days and then removed. The retention is configured and documented. Until a log platform exists the retention cannot be met in practice; it is a gate before the first prod release (SD-Q44, AC-64).
- LOG-6 No other personal data is written to logs. The pseudonymous `user_id` and `request_id` are permitted in auth events and operational signals (SD-Q36).
- LOG-7 Logs are not exposed to other users or through any API endpoint.
- LOG-8 Operational signals (SD-Q36), written separately from auth events and containing no email, source address, token or other secret. At most one line per signal every 10 seconds, each with the signal name, `count` since the previous line of that signal, and the interval in seconds. Signals: `hash_capacity_saturated` (503 results), `me_unauthenticated` (401 results on the current-user endpoint), `rate_limited` (429 results, with the reason category of LOG-2), `duplicate_registrations`, `request_rejected_malformed` (every 400 `MALFORMED_REQUEST`, including parser-limit violations). A 503 stays "not an auth event" (LOG-1). Alert thresholds are a deployment task.

---

## 8. Non-functional items

- NFR-1 (R19) Stored passwords are only salted hashes from a currently recommended slow method (DD2). No plain-text or reversibly encrypted password exists in storage. Verified by inspection and security review.
- NFR-2 (R20) No password, hash or token appears in logs, error messages, analytics or responses in any success or failure scenario.
- NFR-3 (R18) Unhandled errors return the generic 500 body (API-15). Diagnostic and management endpoints are not reachable by clients in dev and prod (SD-Q20); only a health endpoint is available, on a port that is not publicly routed. Unknown `/api` paths return the generic 404 body (API-C12).
- NFR-4 (R21) In dev and prod, credentials are accepted only over an encrypted connection ended at the reverse proxy or ingress. A plain-HTTP request to any `/api/auth/*` endpoint returns 403 `HTTPS_REQUIRED` and its body is never processed (API-C9); it is not redirected, because the credentials would already have been sent in clear. A plain-HTTP request for a frontend page MAY be redirected to HTTPS. HTTPS responses in dev and prod carry `Strict-Transport-Security: max-age=31536000` (SD-Q23). Plain HTTP is allowed only in local. The default is fail closed (SD-Q41): HTTPS enforcement, OpenAPI documentation endpoints off and health-only management are the defaults, `local` is the explicit opt-out, and an unknown or missing environment setting behaves as prod. The application does not start when HTTPS is required and no trusted-proxy list is configured.
- NFR-5 (R9) The unknown-email path performs a dummy hash verification (API-8a). Timing between wrong password and unknown email is comparable; there is no numeric tolerance in tests (SD-Q24). Limitation (SD-Q43): this holds only while all stored hashes use the same parameters as the dummy hash. Changing the hashing parameters needs a rehash or forced-reset plan, documented in the deploy note; rehash-on-login is future work. Registration already reveals existence through 409 (D3), so the impact is low.
- NFR-6 (R27) Stored per account: normalised email, password hash, creation time (UTC), and a random surrogate account id (UUID) (SD-Q36). Rate-limit counters are stored as keyed hashes of the key, with expiry (24 hours at most); they hold no readable email or address. Nothing else is stored. Email is confidential personal data and is returned only to its owner in the current-user response.
- NFR-7 (R28) The feature meets applicable OWASP ASVS L2 items for registration, login, session and logging, and is checked against the OWASP Top 10. The reference version for chapter names is ASVS 4.0.3; the security-engineer cites clause numbers in the threat model (SD-Q20, SD-Q44). Accepted risks, with the user as risk owner: email enumeration at registration (D3), no server-side revocation or idle timeout (D5), and the scoped-out deviations listed in AC-72 (MFA, password change and recovery, email verification, server-side revocation, no pepper, no erasure). The protected page stays "show my email" only (FE-10, SD-Q45); any wider use of this token reopens DD1 and D5. Log retention depends on a future platform (LOG-5).
- NFR-8 Capacity: up to 1,000 users and about 10 requests per second at peak (D15). No latency or availability target is set for this sample (SD-Q25). Hashing concurrency is bounded (API-C10): a login flood can fill it and legitimate logins then receive 503 while `/me` and other routes keep working.
- NFR-9 (SD-Q26) Frontend and API are served from the same origin in every environment (dev proxy in local and dev). CORS is disabled by default: the API sends no `Access-Control-Allow-*` headers and cross-origin browser calls are not supported.
- NFR-10 (SD-Q40) The frontend documents and assets MUST be served with these HTTP response headers (not as `<meta>` tags) in dev and prod:
  - `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; manifest-src 'self'` (the `data:` source MAY be dropped if the build uses no data-URI images);
  - `X-Content-Type-Options: nosniff`;
  - `Referrer-Policy: no-referrer`;
  - `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`;
  - `X-Frame-Options: DENY`;
  - `Strict-Transport-Security: max-age=31536000`;
  - `Cache-Control: no-cache` on `index.html` (hashed assets MAY be cached for long).
  The production build contains no source maps in the served directory and no secrets. The header set is verified against the production build behind the real proxy configuration, not against the development server.
- NFR-11 Environments are local, dev and prod (D12). All behaviour above applies in all three except NFR-4 and API-C9, which do not apply in local, and NFR-10, which is checked in dev and prod. In local the application listens only on the loopback address. An unknown or missing environment behaves as prod (SD-Q41).
- NFR-12 Outcomes O1 to O3 are informational for this sample. No analytics or measurement is built (SD-Q27). O4 is covered by AC-60 and AC-61, and O5 by AC-51 to AC-58, AC-104 to AC-107 and AC-114.
- NFR-13 (SD-Q42) Deployment security requirements, checked by review of the deployment configuration:
  - the database connection uses TLS with certificate verification in dev and prod;
  - migrations and runtime use separate database users, and the runtime user cannot run DDL;
  - database logs contain no statements and no error detail;
  - database backups are encrypted and access is restricted;
  - the backend port and the management port are reachable only from the proxy;
  - the proxy-to-application hop is plain HTTP on that private network. This is an accepted risk (passwords are in clear inside that network) carried to the threat model.

---

## 9. Acceptance criteria

"Fresh state" means no earlier counted requests from the client address key in the window and no failures for the email. Values are in section 10. Where a test needs a common-password entry, it reads an entry from the bundled list file (SD-Q38); every entry has 12 or more code points. Test passwords are chosen so that they do not contain the email's local part when that has 4 or more characters (VAL-P8): for example emails `x@example.com` or `ab@example.com` with passwords of any content, or other emails with passwords that do not contain their local part. Unless an AC says otherwise, tests run over HTTPS or in the local environment, and rate-limit tests send requests one after another (sequential); concurrent behaviour is tested only in AC-114.

### Registration validation (R2, R15, R16)
- AC-1 (R2): Given a fresh state, When POST register has an empty `email` and a valid matching password pair, Then 400 `VALIDATION_FAILED` with a `fields` entry `{field: email, code: REQUIRED}` and the account count is unchanged.
- AC-2 (R2): Given a fresh state, When `password` and `confirmPassword` are both `""`, Then 400 with `password` `REQUIRED` and `confirmPassword` `REQUIRED`, and no account is created.
- AC-3 (R2): Given a fresh state, When `confirmPassword` is missing, Then 400 with `confirmPassword` `REQUIRED`.
- AC-4 (R2): Given a fresh state, When `email` is `not-an-email`, `a@`, `@example.com`, `a b@example.com`, `a@@example.com`, `a@localhost`, `a..b@example.com` or `a@[1.2.3.4]`, Then each returns 400 `email` `INVALID_FORMAT` and no account is created.
- AC-5 (R2): Given a fresh state, When `email` is 255 characters after trimming (recipe in section 10), Then 400 `email` `TOO_LONG`.
- AC-6 (R2): Given a fresh state, When `password` has 11 characters, Then 400 `password` `TOO_SHORT`.
- AC-7 (R2): Given a fresh state, When `password` has 129 characters, Then 400 `password` `TOO_LONG`.
- AC-8 (R2, D1, SD-Q38): Given the bundled list, When `password` is an entry read from the list file, Then 400 `password` `COMMON_PASSWORD`; and When the same entry is sent in upper case, Then also 400 `COMMON_PASSWORD`; and When the entry has one extra character appended and the result is not on the list (the test checks the file), Then 201.
- AC-9 (R2): Given a fresh state, When `confirmPassword` differs from `password` by one character, Then 400 `confirmPassword` `MISMATCH`.
- AC-10 (R2): Given a fresh state, When `confirmPassword` equals `password` plus a trailing space, Then 400 `confirmPassword` `MISMATCH`.
- AC-11 (R2, R15): Given a fresh state, When `email` is whitespace only (`"   "`), Then 400 `email` `REQUIRED`.
- AC-12 (R2, R15): Given a fresh state, When several fields are invalid at once, Then one 400 response lists every invalid field, once each.
- AC-13 (R2): Given a fresh state, When `email` is exactly 254 characters (recipe in section 10) with a valid password pair that does not contain the email, Then 201.
- AC-14 (R2): Given the screen at `/register`, When the user submits each case in AC-1 to AC-11, Then an error is shown next to the offending field and the account count does not change.
- AC-103 (R2, SD-Q39): Given a fresh state and email `jane.doe@example.com`, When register is called with a valid matching pair whose password is `jane.doe@example.com`, `xx-jane.doe@example.com-xx`, `my-jane.doe-secret`, `MY-JANE.DOE-SECRET` or the full-width form `ｊａｎｅ.ｄｏｅ-abcdef`, Then each returns 400 `VALIDATION_FAILED` with `password` `CONTAINS_EMAIL` and no account is created. When the password is `jane-correct-horse` (contains only part of the local part), Then 201. Given email `abc@example.com` (local part 3 characters) and password `abc-correct-horse`, Then 201. Given email `abcd@example.com` (local part 4 characters) and password `xx-abcd-correct`, Then 400 `CONTAINS_EMAIL`. Given email `not-an-email` and password `my-not-an-email-pw`, Then 400 with both `email` `INVALID_FORMAT` and `password` `CONTAINS_EMAIL`. Given a password that is both on the list and contains the email, Then `COMMON_PASSWORD` is reported (check order). Given the same password on login for an existing account, Then it is not rejected by this rule.

### Messages (R3)
- AC-15 (R3): Given the screen at `/register`, When each case in AC-1 to AC-11 is submitted, Then the message names the field, says how to fix it, and shows no HTTP status, error code, JSON or stack trace.
- AC-16 (R3): Given the screen with email `a@example.com` typed and a failing password, When the form is rejected, Then the email field still contains `a@example.com`.
- AC-112 (R2, R3, SD-Q39): Given the screen at `/register`, When the server returns `CONTAINS_EMAIL` for the password, Then "Password must not contain your email address." appears at the password field, the email is kept, and no code is shown.

### Email normalisation (R4)
- AC-17 (R4): Given no accounts, When register is called with `Test@Example.com` and then `test@example.com` (with a valid password such as `correct-horse-battery`, which does not contain `test`), Then the first returns 201 `{"email":"test@example.com"}`, the second returns 409, and one account exists.
- AC-18 (R4): Given no accounts, When register is called with `  test@example.com  ` (spaces), Then 201 with email `test@example.com`, and a later call with `test@example.com` returns 409.
- AC-19 (R4): Given no accounts, When register is called with `a+b@example.com`, Then 201 with that email, and `a@example.com` can still be registered.
- AC-20 (R4): Given no accounts, When register is called with `jose@exämple.com`, `josé@example.com` or `a@例え.jp`, Then each returns 400 `INVALID_FORMAT`; and with `a@xn--r8jz45g.jp`, Then 201.

### Password handling (R4a amended)
- AC-21 (R4a): Given an account registered with password `  twelve chars  ` (leading and trailing spaces), When login is called with `twelve chars`, Then 401; and with `  twelve chars  `, Then 200.
- AC-22 (R4a): Given a fresh state, When registering with passwords of exactly 12 and exactly 128 characters (not on the list), Then both return 201 and both log in with the exact value; passwords of 11 and 129 return 400.
- AC-86 (R4a, SD-Q4): Given an account registered with the full-width password `ｐａｓｓｗｏｒｄ１２３４５`, When login is called with the NFKC equivalent `password12345`, Then 200. Given a password of six `ﬁ` ligature characters (NFKC form `fififififififi`, 12 code points), When registered, Then 201. Given a password of 128 `ﬁ` characters (256 code points after normalisation), When registered, Then 400 `TOO_LONG`.
- AC-87 (R4a, SD-Q4): Given a password with leading and trailing spaces or ideographic spaces (U+3000), When registered and then used to log in, Then the surrounding spaces are not removed (the only change is NFKC, so U+3000 matches an ASCII space) and no character is truncated.

### Registration outcome (R5, R6)
- AC-23 (R5): Given a valid registration, When it succeeds, Then the response is 201 with no `accessToken`, no `Set-Cookie`, and no `Authorization`-type data.
- AC-24 (R5): Given the screen at `/register`, When registration succeeds, Then the browser is at `/login`, "Account created. Please sign in." is visible and announced, and a call to `/api/auth/me` from the app returns 401.
- AC-25 (R6): Given an existing account `x@example.com`, When register is called with the same email and a valid pair, Then 409 `EMAIL_ALREADY_REGISTERED` with the `email` field entry, and the account is unchanged.
- AC-26 (R6): Given the screen and an existing account, When the same email is submitted, Then "This email is already registered. Sign in instead." appears at the email field with a link to `/login`.

### Screens and login (R1, R7 to R9)
- AC-30 (R1): Given a visitor, When opening `/register`, Then the page shows Email, Password, Confirm password and a submit button.
- AC-31 (R7): Given a visitor, When opening `/login`, Then the page shows Email, Password and a submit button.
- AC-32 (R8): Given an account `x@example.com` with password P, When login is called with `X@Example.com ` and P, Then 200 with `accessToken`, `tokenType` `Bearer` and `expiresIn` 1800; and on the screen the browser ends at `/account`.
- AC-33 (R9): Given an account `x@example.com`, When login is called with a wrong password, Then 401 `INVALID_CREDENTIALS`, no `accessToken`, and no session.
- AC-34 (R9): Given no account `nobody@example.com`, When login is called with it and any password, Then status, body and headers equal those in AC-33 (ignoring headers such as `Date`).
- AC-35 (R9): Given the screen at `/login`, When wrong-password and unknown-email attempts are made, Then the same visible message "Email or password is incorrect." appears; and When login is called with a missing `password`, an empty `email`, an email of 255 characters, or a password of 129 characters, Then 400 `VALIDATION_FAILED` with field errors and no session; and When login is called with `email: "bad"` and any password, Then 401 `INVALID_CREDENTIALS` (SD-Q7).
- AC-88 (R9, SD-Q7): Given an account whose password is 12 characters, When login is called with an 11-character password and with a common-list entry, Then each returns 401 (not 400): the minimum length, common list and email-derived rule are not applied at login.

### Protected page (R10, R11)
- AC-36 (R10): Given a signed-in user `x@example.com` on `/account`, Then the page shows `x@example.com` and a "Sign out" button and nothing else personal.
- AC-37 (R11): Given no stored token, When the visitor opens `/account` directly, Then the browser ends at `/login` and no protected content was shown at any time.
- AC-38 (R11): Given a token aged 1800 s or more (test clock), When the visitor opens `/account`, Then the visitor ends at `/login` and no protected content was shown.
- AC-39 (R11): Given a token whose payload or signature was altered, an unsigned "alg none" token, or a token signed with another key, When GET `/api/auth/me` is called, Then 401 `UNAUTHENTICATED` with `WWW-Authenticate` exactly `Bearer` and no user data.
- AC-40 (R11): Given a tampered token held by the browser, When the visitor opens `/account`, Then the visitor ends at `/login`, the token is discarded and no protected content was shown.
- AC-41 (R11): Given no `Authorization` header, another scheme (`Basic ...`), an empty bearer value, or a valid token passed only as a query parameter, When GET `/api/auth/me` is called, Then 401 `UNAUTHENTICATED`.

### Logout (R12)
- AC-42 (R12): Given a signed-in user on `/account`, When the user presses "Sign out", Then the browser is at `/login`, "You have been signed out." is shown, and the client no longer holds the token.
- AC-43 (R12): Given the user has signed out, When the user presses Back (and Forward), Then protected content is not displayed and the user is at `/login`; and When `/account` is opened directly, Then the user ends at `/login`.

### Route guard (R13)
- AC-44 (R13): Given a signed-in user with a valid token, When the user opens `/login` or `/register`, Then the user ends at `/account`. Given an expired token, Then the screen is shown.

### Backend capabilities (R14 to R16, R18)
- AC-45 (R14): Given a signed-in user, When GET `/api/auth/me` is called, Then the body has exactly the property `email`. The login 200 body has exactly `accessToken`, `tokenType`, `expiresIn`; the register 201 body has exactly `email`. No property name or value contains a password or hash.
- AC-46 (R15): Given each endpoint, When each property is sent (one at a time, others valid) as missing, `null`, a number, a boolean, an array, an object, `""` and a 10,000-character string, Then every response is 4xx with the API-14 body and none is 5xx.
- AC-47 (R15): Given a body that is `[]`, `"text"`, `123`, `null`, or truncated JSON `{"email":`, When sent to register and login, Then 400 `MALFORMED_REQUEST`.
- AC-48 (R15): Given `Content-Type: text/plain` or no content type, When a body is sent to register or login, Then 415 `UNSUPPORTED_MEDIA_TYPE`.
- AC-49 (R15, SD-Q12): Given a body of 16,385 bytes, When sent to register or login, Then 413 `PAYLOAD_TOO_LARGE`; and a valid-JSON body of exactly 16,384 bytes is processed (a 4xx validation result, not 413).
- AC-84 (R15): Given an unknown extra property with a plain string value in a valid register request, When sent, Then it is ignored and the response equals that without the property.
- AC-113 (R15, SD-Q46): Given each of register and login, When a body is sent with the following, Then the result is as stated, there are no `fields`, no account is created, no credential is checked, and the request is not counted by any rate limit:
  - (a) an unknown property whose value is nested arrays 11 levels deep below the top-level object (depth 12 in total), or any value reaching depth 11 counting the top-level object as depth 1: 400 `MALFORMED_REQUEST`; the same with depth exactly 10: processed normally (the unknown property is ignored);
  - (b) `email` given as an array nested to depth 10 in total: 400 `VALIDATION_FAILED` with `email` `INVALID_TYPE`; nested to depth 11: 400 `MALFORMED_REQUEST`;
  - (c) `email` or an unknown property given as a number written with 21 characters (for example 21 digits): 400 `MALFORMED_REQUEST`; written with exactly 20 digits: for `email`, 400 `VALIDATION_FAILED` with `email` `INVALID_TYPE`, for an unknown property, ignored;
  - (d) an unknown property whose name is 257 characters long: 400 `MALFORMED_REQUEST`; whose name is exactly 256 characters long: ignored; the same for a name inside a nested object;
  - (e) a 10,000-character `password` within the 16 KiB body: 400 `VALIDATION_FAILED` with `password` `TOO_LONG` (string limit of 16,384 not exceeded);
  - (f) a body that is 4,000 levels of nested arrays within 16 KiB, or a 5,000-digit number: 400 `MALFORMED_REQUEST` and a normal response, never 5xx.
  Each 400 `MALFORMED_REQUEST` increments the `request_rejected_malformed` signal (LOG-8) and creates no auth event.
- AC-50 (R16): Given any invalid input from AC-1 to AC-11 and AC-103, When sent directly to the API without the screen, Then status, `code` and `fields` equal those from the screen path, and no account is created.
- AC-59 (R18): Given a forced server fault (for example the data store unavailable), an unknown path, a wrong method, and each 4xx case, When the response is read, Then no stack trace, SQL, library or framework name, file path or class name appears in the body or headers (including `Server` and `X-Powered-By`), and the fault returns the generic `INTERNAL_ERROR` body.
- AC-85 (R15, SD-Q18): Given any response from the three endpoints and from an unknown `/api` path (200, 201, 400, 401, 403, 404, 405, 409, 413, 415, 429, 500, 503), When headers are read, Then `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` are present.
- AC-95 (R15, R18, SD-Q30): Given any undefined path under `/api` (for example `/api/auth/logout`, `/api/unknown`, `/api/`) and any method, with or without a token, When requested, Then 404 `NOT_FOUND` with the standard error body (`Content-Type: application/json`, no `fields`) and no internal detail; and a defined path with a wrong method (for example GET `/api/auth/login`) returns 405 with an `Allow` header.
- AC-98 (R15, SD-Q32): Given each endpoint, When a JSON string value (including `password`, `confirmPassword`, `email`, an unknown property value, and a property name) contains the escape `\u0000`, `\u001f`, `\u007f`, `\n`, `\t` or `\r`, or a lone surrogate escape `\ud800` or `\udc00`, Then 400 `MALFORMED_REQUEST` with no `fields`, no account is created, no credential is checked, and the request is not counted by the rate limiter. When the string contains a valid surrogate pair (for example `😀`) or U+0080, Then it is not rejected by this rule. Raw control characters inside a JSON string (invalid JSON) also return 400 `MALFORMED_REQUEST`.

### Availability under load (R15, R18)
- AC-97 (R18, SD-Q31, SD-Q37): Given hashing capacity is fully used (4 hashes in progress, blocked in a test), When one more register or login request arrives and capacity does not free within 1 second, Then 503 `SERVICE_UNAVAILABLE` with `Retry-After: 2`, `error.retryAfterSeconds` 2, and the standard error body; no account is created, no token is issued, and no 401 is returned. Given 4 hashes in progress and 8 requests already waiting, When a further request arrives, Then it returns the same 503 immediately, without waiting for the 1 second timeout. When login is called for an unknown email in the same condition, Then the same 503 (not 401). When capacity is free again, Then the same requests are processed normally. Under saturation (4 in progress, 8 waiting), When GET `/api/auth/me` with a valid token is called, Then it returns 200 within 1 second. A 503 does not increase the failure counters (RL-1) and creates no auth event.

### Rate limiting (R17)
- AC-51 (R17): Given a fresh state and an existing account, When 5 login attempts with a wrong password for the same email come one after another from one address within 15 minutes, Then each returns 401 and the 6th request returns 429 with `Retry-After`.
- AC-52 (R17): Given the 429 in AC-51, When inspected, Then `Retry-After` is an integer from 1 to 900, `error.retryAfterSeconds` equals it, and the code is `RATE_LIMITED`.
- AC-53 (R17): Given a fresh state, When 20 login attempts with 20 different unknown emails come one after another from one address within 15 minutes, Then each returns 401 and the 21st request (any email, including an account with correct credentials) returns 429.
- AC-54 (R17): Given a fresh state, When 10 valid registrations for 10 different emails come from one address within 1 hour, Then each returns 201 and the 11th returns 429 with `Retry-After` from 1 to 3600. Requests ending in 400 `VALIDATION_FAILED` or 409 count toward the 10 as well; requests ending in 400 `MALFORMED_REQUEST`, 413 or 415 do not.
- AC-55 (R17): Given the email+address key is throttled (AC-51), When login is called with the correct password, Then 429, no `accessToken` and no session.
- AC-56 (R17): Given a throttled key, When the `Retry-After` time has passed (test clock), Then a login with correct credentials returns 200 with no manual unlock step; one second before it passes the request still returns 429. The same holds for register.
- AC-57 (R17): Given email A is throttled from address X, When login for email B is called from address X (under the per-address limits), and login for email A is called from a different address Y (in a different /64 if IPv6) while the account counter for A is below 100, Then both are processed (not 429).
- AC-58 (R17): Given the five limits changed in configuration and the application restarted, When AC-51, AC-53, AC-54, AC-104 and AC-105 are repeated, Then the new limits are enforced; and changing the configuration without restart does not change the limits.
- AC-58a (R17, SD-Q35): Given the screen at `/login` and a 429, Then the message (each prefixed "Too many attempts.") is: for `Retry-After` 45 "Try again in 45 seconds."; for 59 "Try again in 59 seconds."; for 60 "Try again in 1 minute."; for 540 "Try again in 9 minutes."; for 541 "Try again in 10 minutes."; for 3,599 "Try again in 60 minutes."; for 3,600 "Try again in about 1 hour."; for 3,601 "Try again in about 2 hours."; for 80,000 "Try again in about 23 hours."; for 86,400 "Try again in about 24 hours." The typed email is kept, no "wrong password" message appears, and the text is the same for every limit.
- AC-89 (R17, SD-Q14): Given an account and a fresh state, When 4 wrong-password logins and then one correct login come from one address, Then 401 x4 then 200, and 5 further wrong-password logins return 401 and the next returns 429 (the email+address counter was reset by the success).
- AC-90 (R17, SD-Q14): Given a fresh state, When 15 failed logins for different emails and then 10 successful logins (different accounts) come from one address within 15 minutes, Then the successes return 200 and do not reduce the per-address failure count: after 5 more failures the next request returns 429.
- AC-91 (R17, SD-Q14): Given a fresh state, When 30 login requests with a missing `password` (400) come from one address, Then all return 400 and none returns 429; and these requests are not counted by the verification ceiling (AC-105).
- AC-92 (R17, SD-Q6): Given the trusted-proxy list is empty, When requests carry a changing `X-Forwarded-For` header from one socket address, Then the limits in AC-51 and AC-53 still trigger (header ignored). Given the socket address is in the trusted list, When `X-Forwarded-For` is `203.0.113.7, 10.0.0.5` and `10.0.0.5` is also trusted, Then the counted address is `203.0.113.7`.
- AC-99 (R17, SD-Q33): Given a fresh state and client addresses `2001:db8:1:2::1`, `2001:db8:1:2::2` and `2001:db8:1:2:ffff:ffff:ffff:ffff` (one /64), When 20 failed logins are spread across these addresses within 15 minutes, Then each returns 401 and the 21st request from any of them returns 429; and When a request comes from `2001:db8:1:3::1` (a different /64), Then it is processed (not 429). The same grouping applies to the email+address key (5 failures), the verification ceiling and register (10 requests).
- AC-100 (R17, SD-Q33): Given IPv4 addresses `198.51.100.10` and `198.51.100.11`, When 20 failed logins come from the first address, Then the 21st request from it returns 429 and a request from the second address is processed (IPv4 is not grouped). Given the IPv4-mapped IPv6 address `::ffff:198.51.100.10`, Then it counts with `198.51.100.10`. The log still records the full source address.
- AC-104 (R17, SD-Q35): Given an existing account `x@example.com` and a fresh state, When 100 login attempts with a wrong password for `x@example.com` come one after another from 20 different IPv4 addresses (5 from each) within 24 hours, Then each returns 401; and When a login for `x@example.com` with the correct password comes from a 21st, unused address, Then 429 `RATE_LIMITED` with `Retry-After` an integer from 1 to 86,400, `error.retryAfterSeconds` equal to it, no `accessToken`, and the body identical in form to any other 429. Given the same sequence for an unknown email `ghost@example.com` (100 failures from 20 addresses), Then the 101st request from a new address also returns 429 with the same shape (unknown emails are counted alike). Given 99 failures only, Then the next request from a new address is processed (401 or 200). Given a throttled account, When a login for a different email is made from a new address, Then it is processed (the block is per email).
- AC-106 (R17, SD-Q35): Given 99 failures for `x@example.com` spread over addresses, When a correct login comes from a new address, Then 200 and the account counter is reset: 100 further failures are then needed before 429. Given an account blocked by the account limit, When the test clock advances past `Retry-After` (at most 86,400 s), Then a login with correct credentials returns 200 with no manual unlock; one second before, it still returns 429.
- AC-105 (R17, SD-Q34): Given an existing account and a fresh state, When 60 login requests that pass validation come one after another from one address within 15 minutes, made up of 15 wrong-password attempts and 45 correct logins (so the failure limit of 20 is not reached), Then each returns 401 or 200 as expected, and the 61st request (correct credentials) returns 429 `RATE_LIMITED` with `Retry-After` from 1 to 900 and no `accessToken`. Given 30 requests with a missing `password` (400) first, Then 60 verifications are still allowed afterwards (400 results are not counted). Given 60 login requests that each returned 503 (hashing blocked in a test), Then the 61st request returns 429, not 503 (503 results are counted). Given the address counter at 60, When a login comes from a different address, Then it is processed. Given the window passes (test clock), Then login works again; the failure counters keep their own meaning (AC-90).
- AC-107 (R17, SD-Q35): Given the account limit was reached, When the log is read, Then the throttle event has reason `limit_login_email`, and the `rate_limited` signal (AC-108) records that reason.
- AC-114 (R17, SD-Q47): Concurrent-burst bound, tested with a hashing step that a test can hold and release, hashing capacity 4 and 8 waiting (API-C10), and each wrong-password request being one that ends in 401 if verified.
  - (a) Failure counters. Given a fresh email+address key (limit 5) and 12 concurrent wrong-password login requests from one address for one existing account, with all 12 admitted to the hashing step before any verification finishes, When all requests complete, Then the number of 401 responses is at most 9 (limit 5 plus 4), every other response is 429 (re-check after capacity) or 503, no response is anything else, and a further sequential wrong-password request from the same key then returns 429. The same bound (limit plus 4) holds for the address failure counter (limit 20, with requests for different emails) and for the account counter (limit 100, reached with 99 prior failures and a burst of 12 concurrent requests from different addresses: at most 4 further 401 responses beyond the 100th, so at most 103 recorded failures in total after the 99; then 429 sequentially).
  - (b) Exact limits. Given a fresh address key and 80 concurrent login requests that pass validation (with the hashing step released as capacity allows, and enough time that none times out or each is a 429 or 503), When all complete, Then the number of requests that were counted by the verification ceiling never exceeds 60 (no request beyond the 60th reaches verification) and every request beyond that returns 429 with reason `limit_login_verify_ip`. Given a fresh address key and 30 concurrent register requests with distinct valid emails, Then at most 10 return 201 (or 400, 409, 503 counted as processed) and the rest return 429; the count of processed requests is exactly 10.
  - (c) Sequential. Given the same limits as AC-51, AC-53, AC-54, AC-104 and AC-105 tested sequentially, Then each limit is exact (no overshoot).

### Credentials, logs, transport (R19 to R22, R27)
- AC-60 (R19): Given stored data after registering a known password, When inspected, Then the stored value is not the password, is not reversible to it, and differs for two accounts with the same password; and the security-engineer signs off the method (DD2). Review item.
- AC-61 (R20): Given logs, error responses, analytics output and traces from running every scenario in this section, When searched for the test passwords, their hashes and every issued token, Then no match is found.
- AC-62 (R21, SD-Q30): Given dev or prod, When a plain-HTTP request (with a valid-looking body) is sent to register, login and me, Then each returns 403 `HTTPS_REQUIRED` with the standard error body and `Cache-Control: no-store`, is not redirected, creates no account, checks no credential, issues no token, and writes no auth event or credential data to logs; and HTTPS responses carry `Strict-Transport-Security: max-age=31536000`. A plain-HTTP request with an oversized body or wrong content type also returns 403 (the transport check comes first). A plain-HTTP request to an undefined `/api` path returns 404 `NOT_FOUND`. Given local, Then plain HTTP is processed normally.
- AC-63 (R22): Given a test run, When one registration, one duplicate registration, one login success, one login failure and one throttle hit are made, Then the log holds one event of each type (LOG-1, LOG-2), the email is masked as in LOG-3, and no secret appears (AC-61); and a registration validation failure, a malformed request, a 503 and a 403 create no auth event.
- AC-64 (R22): Given the deployment config, When reviewed, Then 90-day retention for auth event logs is configured and documented, and logout creates no server auth event. This criterion is a gate before the first prod release: until a log platform exists it cannot be met in practice (LOG-5, NFR-7).
- AC-71 (R27): Given the data store and log samples after all scenarios, When fields are reviewed, Then only normalised email, password hash, creation time and the surrogate account id are stored per account, rate-limit counters hold only keyed hashes with expiry, logs hold no other personal data than the masked email, source address, `user_id` and `request_id`, and no endpoint returns another user's email.
- AC-93 (R9, SD-Q24, SD-Q43): Given the login code path, When reviewed or tested with an instrumented hash verifier, Then a hash verification runs for an unknown email as for a wrong password. No timing threshold is asserted. The deploy note records that a hashing parameter change needs a rehash or forced-reset plan.
- AC-94 (SD-Q26): Given any API response, When headers are read, Then no `Access-Control-Allow-*` header is present, and a cross-origin preflight (`OPTIONS` with `Origin`) is not approved.
- AC-108 (R22, SD-Q36): Given a test run, When 3 requests return 503, 2 requests return 401 on `/me`, 4 login requests return 429 with reason `limit_login_ip` and 1 with reason `limit_login_email`, 2 duplicate registrations and 3 malformed requests (including one parser-limit violation) are made within one 10-second interval, Then the signal lines written after the interval give totals of exactly 3 for `hash_capacity_saturated`, 2 for `me_unauthenticated`, 4 and 1 for `rate_limited` with those reasons, 2 for `duplicate_registrations` and 3 for `request_rejected_malformed`; each line has the signal name, `count` and the interval in seconds; no signal writes more than one line per 10 seconds; and no line contains an email, source address, token or password.
- AC-111 (R22, SD-Q36): Given a login success, a wrong-password failure, an unknown-email failure, a registration success, a duplicate registration and a throttle hit, When the events are read, Then each has a `request_id` that differs between requests and is unaffected by any request-id header sent by the client; `user_id` is a UUID and equal to the account's id for the success, wrong-password, registration and duplicate events, and is absent for the unknown-email and throttle events; and no event contains the email unmasked.
- AC-109 (R21, SD-Q41): Given the application started with no environment setting, and again with an unknown environment name, When a plain-HTTP request is sent to `/api/auth/login`, Then 403 `HTTPS_REQUIRED`; and When the documentation endpoints (for example `/v3/api-docs`) are requested on the public port, Then 404; and only a health endpoint is available on the management port, which is not on the public port. Given the explicit `local` environment, Then plain HTTP is processed and the application listens only on the loopback address. Given HTTPS is required and the trusted-proxy list is empty, Then the application does not start.
- AC-110 (R27, R28, SD-Q42): Given the dev and prod deployment configuration, When reviewed, Then: the database connection uses TLS with certificate verification; migration and runtime database users are separate and the runtime user cannot run DDL; database logs contain no statements or error detail; backups are encrypted with restricted access; the backend and management ports are reachable only from the proxy; and the plain-HTTP proxy-to-application hop is recorded as an accepted risk. Review item.
- AC-102 (R28, SD-Q40): Given the production build served behind the proxy in dev and prod, When any frontend document and asset is requested, Then the response carries the Content-Security-Policy, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Permissions-Policy`, `X-Frame-Options: DENY` and `Strict-Transport-Security: max-age=31536000` headers with the values in NFR-10, as HTTP headers and not as `<meta>` tags; `index.html` carries `Cache-Control: no-cache`; the served directory contains no `*.map` file; and the page loads with no CSP violation reported in the browser.

### Session (R23, R24)
- AC-65 (R23): Given a login at time T, When GET `/api/auth/me` is called at T + 1799 s, Then 200; at T + 1800 s and at T + 1801 s, Then 401. The decoded expiry equals issue time plus 1800 s.
- AC-66 (R23): Given the access token, When `/api/auth/me` is called repeatedly before expiry, Then the expiry does not change, and no refresh token, remember-me option or idle-timeout extension exists.
- AC-67 (R24): Given a signed-in user on `/account`, When the page is reloaded within 30 minutes, Then the user is still on `/account` and the email shows; after 30 minutes a reload goes to `/login`. The storage design with at least two alternatives is in the design document (DD1).

### Accessibility and browsers (R25, R26)
- AC-68 (R25): Given each screen in each state of 6.3, When an automated scan runs (WCAG 2.2 AA ruleset), Then it reports no AA violation.
- AC-69 (R25): Given the register, login and protected flows, When done with keyboard only and again with a screen reader, Then every control is reachable and operable in logical order, labels are read, each field error and form message is announced when it appears, and focus is on the first invalid field or error summary after a failed submit.
- AC-70 (R26): Given the latest two versions of Chrome, Edge, Firefox and Safari, When register, login, protected page and sign out are run, Then all steps pass in each browser.

### Standards (R28)
- AC-72 (R28, SD-Q44): Given the threat model and review, When read, Then each applicable ASVS L2 item for registration, login, session and logging is listed as met or as an explicit accepted risk, using ASVS 4.0.3 as the reference version for chapter names; D3 and D5 are listed as accepted risks; the scoped-out deviations are listed as explicit accepted risks owned by the user: no multi-factor authentication, no password change and no password reset or recovery, no email verification, no server-side session revocation or idle timeout, no pepper for password hashes, and no erasure or account deletion feature; the note that log retention depends on a future platform is present; and the OWASP Top 10 check is recorded. Review item.

### States
- AC-80 (R3): Given the screen at `/login` and a request that stays pending, When the user presses "Sign in" twice quickly, Then one request is sent, the button is disabled and shows a busy state.
- AC-81 (R3): Given the screen at `/register` and no response within 10 seconds, a network failure, a 500, a 403, a 404 or a 413, When the form is submitted, Then "Something went wrong. Please try again." is shown, the typed email is kept, and the button is enabled again.
- AC-82 (R11): Given the user is on `/account` and the token then expires, When the next API call or reload happens, Then the user is sent to `/login` and "Your session has ended. Please sign in again." is shown.
- AC-83 (R10): Given a slow current-user response, When `/account` is opened, Then a loading indicator is shown and no email or other protected content appears until the response arrives.
- AC-96 (R3, SD-Q31): Given the screen at `/login` or `/register` and a 503 with `Retry-After: 2`, When the form is submitted, Then "The service is busy. Try again in 2 seconds." is shown, typed values are kept, the button is enabled again, and no "wrong password" message appears.
- AC-101 (R3, SD-Q32): Given the screen and a control character pasted into the email or password field, When the user submits, Then "Remove characters that are not allowed." appears at that field and no request is sent; and given a server 400 `MALFORMED_REQUEST`, Then "Remove characters that are not allowed and try again." is shown above the form with the typed email kept.

---

## 10. Boundary test values

Lengths are code points after normalisation (passwords) or after trimming (email). Test passwords are not on the common list, do not contain the email's local part (when 4 or more characters), and are not otherwise rejected.

| Field | Value | Expected |
|---|---|---|
| password | missing, `null`, `""` | 400 `REQUIRED` |
| password | 1 char | 400 `TOO_SHORT` |
| password | 11 chars | 400 `TOO_SHORT` |
| password | 12 chars | accepted |
| password | 13, 127 chars | accepted |
| password | 128 chars | accepted |
| password | 129 chars | 400 `TOO_LONG` |
| password | 10,000 chars | 400 `TOO_LONG` |
| password | 12 chars with leading and trailing spaces | accepted, spaces kept |
| password | 11 chars plus 1 trailing space | accepted (spaces count) |
| password | 12 space characters | accepted unless on the list |
| password | 6 x `ﬁ` (NFKC gives 12 code points) | accepted |
| password | 128 x `ﬁ` (NFKC gives 256 code points) | 400 `TOO_LONG` |
| password | 12 characters including a valid emoji pair (`😀`) | accepted (emoji is 1 code point) |
| password | contains `\u0000`, `\u001f`, `\u007f`, `\t`, `\n` | 400 `MALFORMED_REQUEST` |
| password | contains lone `\ud800` or lone `\udc00` | 400 `MALFORMED_REQUEST` |
| password | contains U+0080 | not rejected by API-C11 |
| password | an entry of the bundled list, same entry upper-cased | 400 `COMMON_PASSWORD` |
| password | equals the normalised email | 400 `CONTAINS_EMAIL` |
| password | contains the normalised email (any case, full-width form) | 400 `CONTAINS_EMAIL` |
| password | contains the local part, local part of 4 code points | 400 `CONTAINS_EMAIL` |
| password | contains the local part, local part of 3 code points | accepted |
| password | contains only a prefix of a longer local part | accepted |
| password | on the list and also contains the email | 400 `COMMON_PASSWORD` |
| confirmPassword | equal / one char different / trailing space added / missing | accepted / `MISMATCH` / `MISMATCH` / `REQUIRED` |
| email | missing, `null`, `""`, `"   "` | 400 `REQUIRED` |
| email | 253 chars (valid format) | accepted |
| email | 254 chars (valid format) | accepted |
| email | 255 chars | 400 `TOO_LONG` |
| email | 254 chars plus 2 padding spaces | accepted |
| email | 255 chars after trimming | 400 `TOO_LONG` |
| email | `a@b.co`, `a+b@example.com`, `A@EXAMPLE.COM` | accepted (last stored as `a@example.com`) |
| email | `a@`, `@b.co`, `a b@b.co`, `a@@b.co`, no `@`, `a@localhost`, `a..b@b.co`, `.a@b.co`, `a@-b.co`, `a@b.123` (all-digit last label), 65-character local part | 400 `INVALID_FORMAT` |
| email | non-ASCII local part, raw Unicode domain | 400 `INVALID_FORMAT` |
| email | `a@xn--r8jz45g.jp` | accepted |
| email | leading or trailing U+0020 or U+3000 | trimmed, accepted if otherwise valid |
| email | leading or trailing `\t` or `\n` | 400 `MALFORMED_REQUEST` |
| email | number, boolean, array, object (within parser limits) | 400 `INVALID_TYPE` |
| login email | missing, `""`, `"   "`, 255 chars | 400 `VALIDATION_FAILED` |
| login email | any other string, including `bad`, with no matching account | 401 `INVALID_CREDENTIALS` |
| login password | missing, `""`, 129 chars | 400 `VALIDATION_FAILED` |
| login password | 1 to 128 chars | processed (401 or 200) |
| unknown JSON property | plain string value / value with `\u0000` / name with `\ud800` | ignored / 400 `MALFORMED_REQUEST` / 400 `MALFORMED_REQUEST` |
| request body | 16,384 bytes | processed |
| request body | 16,385 bytes | 413 `PAYLOAD_TOO_LARGE` |
| JSON nesting depth (top-level object is depth 1) | 10 / 11 | processed (ignored or `INVALID_TYPE`) / 400 `MALFORMED_REQUEST` |
| JSON number length | 20 characters / 21 characters | processed (`INVALID_TYPE` for `email`, ignored if unknown) / 400 `MALFORMED_REQUEST` |
| JSON number length | 5,000 digits | 400 `MALFORMED_REQUEST` |
| JSON property name length | 256 characters / 257 characters | ignored if unknown / 400 `MALFORMED_REQUEST` |
| JSON string length | 10,000 characters (password) | 400 `TOO_LONG` (field rule) |
| JSON string length | more than 16,384 characters | not reachable within the 16 KiB body limit: 413 or 400 `MALFORMED_REQUEST` |
| JSON arrays | 4,000 levels deep within 16 KiB | 400 `MALFORMED_REQUEST`, never 5xx |
| path | `/api/auth/login` GET | 405 with `Allow` |
| path | `/api/auth/logout`, `/api/x`, `/api/` | 404 `NOT_FOUND` |
| transport (dev, prod, unknown environment) | plain HTTP to register, login, me | 403 `HTTPS_REQUIRED` |
| transport (local) | plain HTTP | processed |
| hashing capacity | 4 running, 8 waiting, 13th request | 503 at once, `Retry-After: 2` |
| hashing capacity | 4 running, request waits 1 s without a permit | 503, `Retry-After: 2` |
| hashing capacity | `/me` with valid token while saturated | 200 within 1 s |

Recipe for the 254-character email: local part of 64 `a`, `@`, then domain of a 63-character label, `.`, a 63-character label, `.`, a 57-character label, `.com` (65 + 189 = 254). For 255 make the third label 58 characters; for 253 make it 56. Domain length 189 is within the 253 limit. Use a password that does not contain a run of 4 or more `a` characters.

Rate limits, sequential requests (fixed window, starts at the first counted event):

| Scenario | Request | Expected |
|---|---|---|
| Login, same email and address key, wrong password (limit 5 per 15 min) | 1 to 5 | 401 |
| | 6 | 429 |
| Login, one address key, different unknown emails (limit 20 failures per 15 min) | 1 to 20 | 401 |
| | 21 | 429 |
| Login, one address key, verifications of any outcome (ceiling 60 per 15 min, failures kept under 20) | 1 to 60 | processed |
| | 61 | 429, `Retry-After` 1 to 900 |
| Login, one email from many addresses (limit 100 failures per 24 h, at most 5 per address) | 1 to 100 | 401 |
| | 101 (correct password, new address) | 429, `Retry-After` 1 to 86,400 |
| Login, 99 failures then a success | success | 200, counter reset |
| Register, one address key (limit 10 per hour) | 1 to 10 | processed |
| | 11 | 429 |
| 1 s before `Retry-After` has elapsed | next | 429 |
| When `Retry-After` has elapsed | next | processed |

Concurrent bursts (SD-Q47), with hashing capacity 4 and 8 waiting:

| Limit | Kind | Most requests that may be recorded or processed in a concurrent burst |
|---|---|---|
| Login email+address failures (5) | overshoot allowed | 5 + 4 = 9 |
| Login address failures (20) | overshoot allowed | 20 + 4 = 24 |
| Login account failures (100) | overshoot allowed | 100 + 4 = 104 |
| Login verification ceiling (60) | exact | 60 |
| Register (10) | exact | 10 |
| Any limit, sequential requests | exact | the limit |

`Retry-After` display values (UI), each message prefixed "Too many attempts.":

| `Retry-After` (s) | Message ending |
|---|---|
| 1 to 59 (for example 45) | `Try again in N seconds.` (for example `Try again in 45 seconds.`) |
| 60 | `Try again in 1 minute.` |
| 540 / 541 | `Try again in 9 minutes.` / `Try again in 10 minutes.` |
| 900 | `Try again in 15 minutes.` |
| 3,599 | `Try again in 60 minutes.` |
| 3,600 | `Try again in about 1 hour.` |
| 3,601 | `Try again in about 2 hours.` |
| 80,000 | `Try again in about 23 hours.` |
| 86,400 | `Try again in about 24 hours.` |

Address keys:

| Client address | Key | Expected grouping |
|---|---|---|
| `198.51.100.10` and `198.51.100.11` | each in full | separate counters |
| `2001:db8:1:2::1` and `2001:db8:1:2:ffff:ffff:ffff:ffff` | `2001:db8:1:2::/64` | shared counters |
| `2001:db8:1:2::1` and `2001:db8:1:3::1` | different /64 | separate counters |
| `::ffff:198.51.100.10` | `198.51.100.10` | shares with the IPv4 address |

Token age: valid at 0 s, 1 s, 1799 s; invalid at 1800 s and 1801 s. Also test: expiry in the past, changed payload, changed signature, algorithm "none", empty bearer value, token signed by another key.

---

## 11. Gap analysis of the requirements (all resolved)

Every R-number maps to at least one spec item (section 2). Gaps found in the requirements and their resolution:

- G1 R4a "never altered" conflicts with NIST SP 800-63B (Unicode normalisation). Resolved by SD-Q4 as a deliberate amendment: never trimmed or truncated, NFKC only. The requirements file still says "never altered"; product-manager should align R4a to this spec (informational).
- G2 R15 said limits are those of R2 and R4a, which would wrongly apply the minimum and common list at login. Resolved by SD-Q7 and API-7a.
- G3 R17 mixed "failed attempts" and "attempts". Resolved by SD-Q14 and RL-1 to RL-4, RL-10. "Source address" for IPv6 is resolved by SD-Q33. Successes were deliberately not counted by the failure limits, which let one valid user keep hashing busy: resolved by the verification ceiling (SD-Q34). A distributed guess against one account was bounded only by the number of addresses: resolved by the account limit (SD-Q35). Behaviour under concurrent bursts: resolved by SD-Q47.
- G4 R19, R28, the design half of R24 and the 90-day retention are review checks, not black-box tests. Accepted: AC-60, AC-64, AC-67, AC-72, AC-110 are marked as review items.
- G5 O1 to O3 had no measurement. Resolved by SD-Q27 (informational only).
- G6 Undefined terms and missing behaviour (common-password list, "standard format", token delivery, route paths, error format, success codes, body limit, parser limits, clock skew, CORS, log fields, unknown paths, plain-HTTP response, hashing overload and its values, control characters in input, operational visibility, frontend headers, fail-closed defaults): defined in SD-Q1, Q2, Q3, Q5, Q9 to Q12, Q16, Q26, SD-Q30 to SD-Q42, SD-Q46 and the contracts above.
- G7 With the earlier top-10,000 list, entries shorter than 12 could never be reached at registration, and the list blocked almost nothing at 12 or more characters. Resolved by SD-Q38 (larger list filtered to 12 or more) and SD-Q39 (email-derived rule).
- G8 R3 "plain language" is verified by review of the FE-5 wording and AC-15.
- G9 R21 said "refused or redirected". SD-Q30 narrows this to 403 `HTTPS_REQUIRED` with no redirect for auth endpoints.
- G10 R15 says invalid input never causes a server failure. The 503 under hashing overload (SD-Q31) is a defined transient capacity response, not a validation outcome, and is excluded from VAL-G1.
- G11 R2 lists the rejected password cases; the email-derived rule (VAL-P8) and the larger common list extend it. R27 lists stored fields; the surrogate account id and the hashed rate-limit counters extend it (NFR-6). The requirements file is not edited; product-manager should align R2 and R27 (informational).
- G12 R22 requires 90-day retention but no log platform exists. Treated as a gate before the first prod release (LOG-5, AC-64).
- G13 R15 did not say what happens to deeply nested, over-long-number or over-long-name input. Resolved by SD-Q46 (API-C13): such bodies are 400 `MALFORMED_REQUEST`, and behaviour inside the limits stays as before.

---

## 12. Decisions (formerly open questions, and design-stage decisions)

SD-Q1 to SD-Q29 are user-delegated ("use defaults for everything"). SD-Q30 to SD-Q33 are user-approved decisions from the design stage. SD-Q34 to SD-Q45 are "decided: user-delegated, from security review RC-1..RC-14", applied from design document v1.2 section 12.2 (the design references UD15 to UD22 for several of them). SD-Q46 and SD-Q47 are "decided: user-delegated" from the security review's remaining required changes RC-15 and RC-16 (`docs/security/user-auth.md` section 19.1). Baseline: ASVS L2, NIST SP 800-63B and OWASP Top 10.

| ID | Decision | Folded into | Status |
|---|---|---|---|
| SD-Q1 | Token returned in the login JSON body and sent as `Authorization: Bearer`. The architect may propose a change in the design; this contract stands unless changed there. | API-8, API-12, DD1 | decided: sample-project default, user-delegated |
| SD-Q2 | Logs hold the email masked (`j***@example.com`) and the source address in full. | LOG-2, LOG-3 | decided: industry default, user-delegated |
| SD-Q3 | Common-password list (superseded by SD-Q38): top 10,000 entries of a public list, bundled, matched case-insensitively against the exact NFKC-normalised password. | VAL-P5 | decided: industry default, user-delegated |
| SD-Q4 | Passwords are NFKC-normalised before length checks, common-list check, hashing and comparison; length is in code points after normalisation. This amends R4a: "never trimmed or truncated; NFKC-normalised only". | VAL-P6, VAL-C3, AC-86, AC-87 | decided: industry default, user-delegated |
| SD-Q5 | Email grammar as in VAL-E8 (ASCII, 64-character local part, labels up to 63, at least two labels, no quoted parts or literals). | VAL-E8 | decided: industry default, user-delegated |
| SD-Q6 | Source address is the socket remote address unless it is in the configured trusted-proxy list, then the right-most `X-Forwarded-For` entry not in the list. List is configurable, empty by default. | RL-11, AC-92 | decided: industry default, user-delegated |
| SD-Q7 | Login validates only presence, type and maximum length (email 254, password 128 code points). No format, minimum, common-list or email-derived checks. | API-7a, AC-35, AC-88 | decided: industry default, user-delegated |
| SD-Q8 | Register check order: rate limit, then 400, then 409. An invalid duplicate returns 400. | API-5, API-C8 | decided: industry default, user-delegated |
| SD-Q9 | Unknown JSON properties are ignored (their names, values and nesting are still checked by API-C11 and API-C13). | API-C6, AC-84 | decided: industry default, user-delegated |
| SD-Q10 | Token valid while age is under 1800 s; invalid at 1800 s; no clock-skew leeway. | API-9, AC-65 | decided: industry default, user-delegated |
| SD-Q11 | Current-user response is `email` only. | API-10 | decided: industry default, user-delegated |
| SD-Q12 | Request body maximum 16 KiB (16,384 bytes); larger returns 413 `PAYLOAD_TOO_LARGE`. | API-C7, AC-49 | decided: sample-project default, user-delegated |
| SD-Q13 | Rate-limit configuration is applied at restart. | RL-8, AC-58 | decided: sample-project default, user-delegated |
| SD-Q14 | Only failed credential attempts (wrong password, unknown email) count for the login failure limits; validation failures and successes do not. A success resets the email+address counter but not the per-address counter. Register counts every request that reaches the limiter. | RL-1, RL-4, RL-10, AC-89 to AC-91 | decided: industry default, user-delegated |
| SD-Q15 | Fixed window starting at the first counted event; `Retry-After` is the time left. | RL-2, RL-5 | decided: industry default, user-delegated |
| SD-Q16 | Paths: frontend `/register`, `/login`, `/account`; API `/api/auth/register`, `/api/auth/login`, `/api/auth/me`. | section 6, section 3 | decided: sample-project default, user-delegated |
| SD-Q17 | English only; no localisation in v1. | section 6 | decided: sample-project default, user-delegated |
| SD-Q18 | All auth responses carry `Cache-Control: no-store` and `X-Content-Type-Options: nosniff`. Frontend security headers: made mandatory by SD-Q40. | API-C5, NFR-10, AC-85 | decided: industry default, user-delegated |
| SD-Q19 | A "session ended" message is shown after expiry and a "signed out" message after logout, each once. | FE-12, FE-14 | decided: industry default, user-delegated |
| SD-Q20 | The security-engineer cites ASVS clause numbers from the published version in the threat model. Diagnostic and management endpoints are not exposed to clients in dev and prod. | NFR-3, NFR-7 | decided: industry default, user-delegated |
| SD-Q21 | Client request timeout is 10 seconds, then the network-error state. | 6.3, AC-81 | decided: sample-project default, user-delegated |
| SD-Q22 | Log registration success, duplicate registration (409), login success, login failure and throttle hits; registration validation failures (400) are not auth events. | LOG-1 | decided: industry default, user-delegated |
| SD-Q23 | Plain HTTP to auth endpoints in dev and prod is refused, not redirected (made precise by SD-Q30); HSTS `max-age=31536000` on HTTPS responses. | NFR-4, AC-62 | decided: industry default, user-delegated |
| SD-Q24 | Unknown email still performs a dummy hash verification so timing is comparable; no numeric tolerance in tests. | API-8a, NFR-5, AC-93 | decided: industry default, user-delegated |
| SD-Q25 | No latency, availability or recovery target for this sample; capacity per D15 only. | NFR-8 | decided: sample-project default, user-delegated |
| SD-Q26 | No CORS: frontend and API are same-origin (dev proxy); CORS disabled by default. | NFR-9, AC-94 | decided: sample-project default, user-delegated |
| SD-Q27 | O1 to O3 are informational for the sample; no analytics is built. | NFR-12 | decided: sample-project default, user-delegated |
| SD-Q28 | No cross-tab synchronisation required; the architect records what other tabs do after sign out (a consequence of DD1). | FE-20 | decided: sample-project default, user-delegated |
| SD-Q29 | The requirement priorities (including R13 as SHOULD) are accepted as stated. | section 2 | decided: sample-project default, user-delegated |
| SD-Q30 | New error codes with the standard JSON body: `NOT_FOUND` (404) for any undefined `/api` path, and `HTTPS_REQUIRED` (403) for plain HTTP to the auth endpoints outside local. The transport check comes first and the body is never processed; no redirect. | API-C9, API-C12, error table, NFR-4, AC-62, AC-95 | decided: user-delegated |
| SD-Q31 | New error code `SERVICE_UNAVAILABLE` (503) with an integer `Retry-After` and `retryAfterSeconds`, returned when the password-hashing capacity cannot be obtained. Not counted as a failed credential attempt. Values fixed by SD-Q37. | API-C10, FE-21, AC-96, AC-97 | decided: user-delegated |
| SD-Q32 | Unpaired UTF-16 surrogates and control characters (U+0000 to U+001F, U+007F) in any JSON string, including passwords, property names and unknown properties, are rejected with 400 `MALFORMED_REQUEST` before rate limiting and validation. | API-C11, AC-98, AC-101 | decided: user-delegated |
| SD-Q33 | Rate-limit keys group IPv6 addresses by /64; IPv4 uses the full address; IPv4-mapped IPv6 is treated as IPv4. Applies to all address-based limits. Logs keep the full address. | RL-12, AC-99, AC-100 | decided: user-delegated |
| SD-Q34 | Per-address login-verification ceiling (RC-1, S1 to S3): 60 login requests per client address key per 15 minutes that reach credential verification, any outcome including success and 503. Over the ceiling returns 429 with `Retry-After`, even with correct credentials. Failure counters keep their meaning (AC-90 holds). Configurable. | section 5 table, RL-3, RL-13, AC-105 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q35 | Per-account failure ceiling (RC-11, UD15, S4 to S9): 100 failed attempts (known or unknown email alike) per normalised email per 24 hours, from every address; 429 with `Retry-After` up to 86,400 even with correct credentials; success resets; expires by itself; configurable (five limits and three windows). `Retry-After` is capped at the window of the blocking limit, largest value wins. UI shows whole hours from 3,600 s: "Try again in about N hours." Targeted throttling accepted. | section 5 table, RL-5, RL-8, RL-9, RL-10, RL-14, FE-17, AC-58a, AC-104, AC-106, AC-107 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q36 | Logging additions (RC-10, UD19, S10 to S12): reasons `limit_login_verify_ip` and `limit_login_email`; fields `request_id` (server-generated) and `user_id` (account UUID when an account is identified); pseudonymous ids permitted in logs; account stores a surrogate UUID id and rate-limit counters are keyed hashes (UD8); operational signals in LOG-8 (503 stays not an auth event). | LOG-2, LOG-6, LOG-8, NFR-6, AC-63, AC-71, AC-108, AC-111 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q37 | Hashing capacity values (RC-2, S13): 4 concurrent hashes, at most 8 waiting, wait at most 1 second, `Retry-After` 2 seconds; a request that finds the queue full gets 503 at once; `/me` is not delayed by hashing load (200 within 1 second under saturation; the 1-second deadline is the spec's choice, equal to the hash wait). Replaces DD6. | API-C10, NFR-8, AC-97 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q38 | Common-password list (RC-6, S14): a larger public breached or common-password list, filtered to entries of 12 or more code points, bundled with the app; source, version and licence recorded at build time; case-insensitive exact match kept. Replaces the top-10,000 list of SD-Q3. | VAL-P5, AC-8, G7 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q39 | Email-derived password rule (RC-6, S15): new field code `CONTAINS_EMAIL`, rule VAL-P8, check order P1, P2, P4, P3, P5, P8, message `Password must not contain your email address.`, register only. | VAL-P8, error codes, FE-4, FE-5, AC-103, AC-112 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q40 | Frontend security headers are mandatory (RC-8, S16): NFR-10 changes from SHOULD to MUST, with the header set listed there, HTTP headers not meta tags, no source maps in the production build. | NFR-10, AC-102 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q41 | Fail-closed defaults (RC-4, S17): HTTPS enforcement, documentation endpoints off and health-only management are defaults; `local` is the explicit opt-out; an unknown or missing environment behaves as prod; no start when HTTPS is required without a trusted-proxy list; local listens on loopback only. | NFR-4, NFR-11, API-C9, AC-109 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q42 | Deployment security requirements (RC-9, S18): database TLS with certificate verification, separate migration and runtime users (no DDL for runtime), database logs without statements or error detail, encrypted backups with restricted access, backend and management ports reachable only from the proxy, plain-HTTP proxy-to-app hop accepted as a risk. | NFR-13, AC-110 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q43 | Timing limitation (RC-12, S19): unknown-email timing parity holds only while all stored hashes use the configured parameters; a parameter change needs a rehash or forced-reset plan; rehash-on-login is future work. | NFR-5, AC-93 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q44 | ASVS reference and deviations (S20, UD13, UD14, UD21): ASVS 4.0.3 chapter names; scoped-out deviations (MFA, password change and recovery, email verification, server-side revocation, pepper, erasure) are explicit accepted risks owned by the user; log retention depends on a future platform (gate before first prod release). | NFR-7, LOG-5, AC-64, AC-72 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q45 | Protected-page scope (S21, UD22): no protected feature beyond "show my email" is added on this token without revisiting DD1 and D5. | FE-10, NFR-7 | decided: user-delegated, from security review RC-1..RC-14 |
| SD-Q46 | JSON parser limits (RC-15, from design 5.2 and the security review SI-1): maximum nesting depth 10 (top-level object is depth 1), number length 20 characters, string length 16,384 characters, property name length 256 characters; a body exceeding any limit returns 400 `MALFORMED_REQUEST` with no `fields`, before rate limiting, uncounted by rate limits. Input within the limits keeps the normal behaviour. The depth-counting convention (top-level object is depth 1) is the spec's reading of the design's "nesting 10". | API-C3, API-C6, API-C8, API-C13, VAL-G2, LOG-1, LOG-8, AC-113, section 10 | decided: user-delegated |
| SD-Q47 | Concurrent-burst bound (RC-16, from the security review SI-2): under concurrent requests each of the three failure counters (email+address, address failure, account) can exceed its limit by at most 4 within a burst (the number of concurrent hashes); the verification ceiling and the register limit are exact; sequential behaviour is exact for every limit. | RL-3, RL-4, RL-13, RL-14, AC-114, section 10 | decided: user-delegated |

Design decisions deferred to the architect (not questions): DD1 browser token storage, DD2 hashing algorithm and cost, DD3 token format and claims, DD4 rate-limit counter storage, DD5 proxy-list and forwarded-protocol mechanism.

Accepted risks carried to the threat model: registration email enumeration (D3, R6); no server-side revocation on logout, with a copied token valid for up to 30 minutes (D5, R12); targeted throttling of an account by anyone who knows its email (RL-14); plain-HTTP hop between the proxy and the application (NFR-13); concurrent overshoot of up to 4 on the failure counters (RL-3); the scoped-out ASVS deviations (SD-Q44).

---

## 13. Open questions

None. All questions from v1.0 (Q1 to Q29) are closed as decisions SD-Q1 to SD-Q29; the design-stage and security-review decisions are SD-Q30 to SD-Q47 in section 12.
