# Requirements: user-auth (registration and login)

Project: smallapp1, a sample app demonstrating registration and login.
Status: DRAFT v3. All previously open questions are closed as decisions. No open questions remain (section 8).
Date: 2026-12-10
Source of business content: none external. The user's brief is the source (D17). SRC-3 in `docs/reference/sources.md` is TBD and is not needed. INT-1 (Confluence) and INT-2 (SharePoint) are "not connected".

## Reference docs check and standards baseline
- `docs/reference/sources.md`, `integrations.md`, `architecture-context.md`, `mcp-setup.md` are all PLACEHOLDER. Every owner, URL and standard in them is TBD, so no org-standards document exists to cite.
- Therefore the standards baseline for this feature is: OWASP ASVS Level 2, NIST SP 800-63B, and the OWASP Top 10. Every "industry default" and "sample-project default" decision below rests on these. Exact ASVS clause numbers were not checked against the published version; the spec stage should cite them.
- Overrides from the requester, which take precedence over the starter context: this is not an order-management project; Kafka and the "external OIDC provider" line do not apply. Auth is the app's own email and password with JWT access tokens. The OIDC and Kafka rows in `integrations.md` (INT-6, INT-7) and the Identity and Messaging rows in `architecture-context.md` are not applicable to this project. Reference files are not edited (D16).
- `CLAUDE.md` is still a starter template with TODOs; the project facts it lacks are settled in D11 and D12.

## 1. Problem
The app has no way to know who a visitor is. Visitors cannot create an account, return to it later, or see anything meant only for signed-in people. Without this, no later feature can be personal or protected.

## 2. Target users
- Visitor (new): wants to create an account with an email and password.
- Returning user: wants to sign in, see a page only for signed-in people, and sign out.
- Operators and security reviewers (secondary): need login abuse limited and credentials never exposed.

## 3. Desired outcomes and metrics
No baselines exist (new feature), so all baselines are "unknown". Targets accepted by the user (D9).

| ID | Outcome | Metric | Baseline | Target | Window |
|---|---|---|---|---|---|
| O1 | A new visitor can create an account unaided | Share of registration attempts with valid input that end in an account | unknown | at least 95% | first 30 days after release |
| O2 | A returning user can sign in quickly | Share of login attempts with correct credentials (not throttled) that succeed | unknown | at least 99% | first 30 days |
| O3 | Users understand errors | Share of failed registrations followed by a successful one in the same session | unknown | at least 70% | first 30 days |
| O4 | Credentials are never exposed | Plain-text passwords found in storage, logs or responses | unknown | 0 | every release, checked in test and review |
| O5 | Login guessing is slowed | Login attempts accepted beyond the limits in R17 | unknown | 0 | continuous |

Scale assumption for these metrics: up to 1,000 users and about 10 requests per second at peak (D15).

## 4. Non-goals
- Password reset or recovery.
- Social or third-party login.
- Email verification.
- Roles, permissions or authorisation levels beyond "signed in or not".
- Refresh tokens, remember-me, idle timeout, server-side token revocation (v1).
- Breached-password online check (optional, out of scope for v1).
- Internationalised (non-ASCII) email local parts (v1).
- Profile editing, account deletion, multi-factor authentication.
- Load testing beyond the scale in D15.
- A formal release gate or approval process (D12).

## 5. Requirements
Priorities are an assumption: no usage data, research or support volume exists. Validate by having the product owner confirm that registration, login and the protected page are the minimum for first release. Evidence is the request unless stated; "Dn" refers to section 7.

### Registration
- R1 (MUST) A visitor can open a registration screen with fields for email, password and confirm password.
- R2 (MUST) Submitting with an empty field, a malformed email, an email over 254 characters, a password outside 12 to 128 characters, a password on the common-password list, or a confirm-password value that differs from password is rejected, and no account is created. Acceptance: for each case the screen shows an error next to the offending field and the account count does not change. (D1, D2)
- R3 (MUST) Errors are shown in plain language, name the field and say how to fix it, and keep what the user typed (password fields may be cleared). Acceptance: reviewed against each case in R2 with no technical codes or stack traces visible.
- R4 (MUST) Email is trimmed of surrounding spaces and lowercased before the uniqueness check and before storage. Plus-addressing is accepted. Only ASCII local parts and punycode domains are accepted in v1. Acceptance: registering the same email twice, including with different capitalisation or surrounding spaces, yields one account; `a+b@example.com` is accepted. (D2)
- R4a (MUST) Passwords are never trimmed or truncated; the only transformation is Unicode NFKC normalisation before hashing and length check (amended by spec decision SD-Q4, per NIST SP 800-63B). Spaces are allowed, and no composition rules (required character classes) apply. Acceptance: a password with leading and trailing spaces logs in only when entered exactly the same way; a password of exactly 12 and exactly 128 characters is accepted; 11 and 129 are rejected. (D1)
- R5 (MUST) After successful registration the user is redirected to the login screen with a visible success message. Registration issues no token and does not sign the user in. Acceptance: no credential is present after registering, and the message is shown. (D4)
- R6 (MUST) Registering an email that already exists returns an explicit "already registered" result (HTTP 409) with a clear message on the screen. Registration is rate-limited (R17). The resulting email-enumeration risk is an ACCEPTED RISK, to be carried into the security threat model. (D3)

### Login
- R7 (MUST) A returning user can open a login screen with email and password fields.
- R8 (MUST) Correct credentials sign the user in and take them to the protected page (R10). Email is normalised as in R4 before lookup. Acceptance: success rate per O2.
- R9 (MUST) Wrong password, unknown email and malformed input each show a clear error, and no session is established. For wrong password and unknown email the message is identical, so login does not reveal which emails are registered. Acceptance: both cases produce the same visible message. (Registration still reveals existence per R6; accepted.)

### Protected page and logout
- R10 (MUST) After login the user sees a simple page that shows the signed-in user's email.
- R11 (MUST) A visitor who is not signed in, or whose token has expired or been tampered with, who opens the protected page is sent to the login screen and sees no protected content. Acceptance: tested with no credential, an expired credential and a tampered credential.
- R12 (MUST) A logout button is visible on the protected page. Logout discards the token on the client; there is no server-side revocation in v1. After logout the protected page is not reachable without logging in again, including via the browser back button. Acceptance: after logout, the page shows login. The residual risk (a copied token stays valid until it expires, at most 30 minutes) is ACCEPTED, mitigated by the short lifetime in R23, and carried into the threat model. (D5)
- R13 (SHOULD) A signed-in user who opens the registration or login screen is sent to the protected page (assumption, low cost; validate with product owner).

### Backend capabilities (WHAT, not HOW)
- R14 (MUST) The system offers three capabilities: register an account, log in, and return the current signed-in user's identity. The current-user response contains only non-sensitive fields (at minimum email) and never password data. Acceptance: response inspection shows no password or hash.
- R15 (MUST) Every input at every system boundary is validated for presence, type, length and format before use, and invalid input is rejected with a client-correctable error, never a server failure. Acceptance: tests with missing, null, wrong-type, oversized and malformed values for each capability return client errors, not server errors. Limits are those in R2 and R4a.
- R16 (MUST) Validation is enforced by the backend itself, not only by the screens. Acceptance: invalid input sent directly to the backend capabilities is rejected the same way.
- R17 (MUST) Rate limiting, with all thresholds configurable without a code change (D8):
  - Login: 5 failed attempts per 15 minutes per email and source address combination, and 20 attempts per 15 minutes per source address.
  - Registration: 10 attempts per hour per source address.
  - When a limit is hit the response is HTTP 429 with a Retry-After value, and the screen tells the user to wait and for how long.
  - The throttle is temporary and expires automatically; there is no permanent lockout.
  - Correct credentials supplied while throttled do not bypass the limit.
  - Acceptance: exceeding each threshold in test yields 429 with Retry-After, and the limit lifts after the window.
- R18 (MUST) Errors returned by the system do not reveal internals (stack traces, query text, library names).

### Credential protection and data handling
- R19 (MUST) Passwords are stored only as a salted hash made with a currently recommended slow password-hashing method (ASVS L2 / NIST SP 800-63B), and are never stored or recoverable in plain text. The specific method and cost are an architect and security-engineer decision. Acceptance: inspection of stored data shows no plain-text password; security review signs off the method.
- R20 (MUST) Plain-text passwords, password hashes and issued tokens never appear in logs, error messages, analytics or responses. Acceptance: log inspection after running every registration and login scenario (success and failure) finds none.
- R21 (MUST) In dev and prod, credentials are only accepted over an encrypted connection, terminated at a reverse proxy or ingress. Plain HTTP is allowed only in the local environment. Acceptance: in dev and prod, a plain-HTTP request to any auth capability is refused or redirected and never processed; local runs on plain HTTP. (D12)
- R22 (MUST) These auth events are logged without secrets: registration, login success, login failure, and throttle hit. Auth event logs are retained for 90 days and then removed. Logout is client-side only (R12), so it is not a server event in v1. Acceptance: each event type appears in the logs in test, and the 90-day retention is configured and documented. (D10, D14)
- R27 (MUST) Data minimisation (GDPR-style): the system stores only what login needs, namely the normalised email, the password hash and the account creation time. Email is treated as personal data classed confidential, so it is not written to logs more than needed to investigate abuse, and is never exposed to other users. Account data is kept until deleted; account deletion is out of scope. Acceptance: a review of stored fields and log samples finds nothing beyond this set. (D13, D14)

### Session
- R23 (MUST) A signed-in session is proven by an access token with a 30-minute lifetime. There is no idle timeout, no refresh token and no remember-me. After expiry the user must sign in again, and R11 applies. (D6)
- R24 (MUST) The session survives a page reload within the token lifetime. Where the browser keeps the token is an ARCHITECT DECISION: the design must weigh the cross-site-scripting and cross-site-request-forgery trade-offs across at least two alternatives and record the accepted cost. (D7)

### Accessibility and browser support
- R25 (MUST) Both screens meet WCAG 2.2 AA: keyboard-only use, labelled fields, errors announced to assistive technology, sufficient contrast. Acceptance: automated check plus a manual keyboard and screen-reader pass with no AA failures. (D9)
- R26 (MUST) Both screens and the protected page work on the latest two versions of Chrome, Edge, Firefox and Safari. Acceptance: the main flows (register, login, protected page, logout) pass on each. (D9)

### Standards conformance
- R28 (MUST) The feature meets the OWASP ASVS Level 2 requirements that apply to registration, login, session and logging, and is checked against the OWASP Top 10. Acceptance: the security-engineer's threat model and review record the applicable ASVS items as met or as an explicit accepted risk (D3 and D5 are the known accepted risks). (D13)

## 6. Prioritization note
RICE scoring was not performed: there is no reach, impact or confidence evidence (no analytics, research or support data). MUST/SHOULD reflect dependency (nothing protected can exist without these) and the request, and are labelled assumption. Scale is bounded by D15 (up to 1,000 users).

## 7. Decisions
D1 to D10 are "decided: industry default, user-delegated" (user said to keep industry-standard rules). D11 to D17 are "decided: sample-project default, user-delegated" (user said this is a sample project and to enable all required standards). Basis for all is the baseline stated at the top: ASVS L2, NIST SP 800-63B, OWASP Top 10.

| ID | Decision | Folded into | Status |
|---|---|---|---|
| D1 | Password: min 12, max 128 characters, no composition rules, spaces allowed, never trimmed or truncated, reject entries on a common-password list. Breached-password API check optional, out of scope for v1. | R2, R4a | decided: industry default, user-delegated |
| D2 | Email: trim and lowercase before uniqueness; max 254 characters; standard format check; plus-addressing allowed; ASCII local part and punycode domain only in v1. | R2, R4, R8 | decided: industry default, user-delegated |
| D3 | Duplicate email at registration returns explicit "already registered" (409). A neutral response is not achievable without email verification. Registration rate-limited. Enumeration risk ACCEPTED, carried to the threat model. | R6, R17 | decided: industry default, user-delegated; accepted risk |
| D4 | After registration: redirect to login with a success message; no token issued by register. | R5 | decided: industry default, user-delegated |
| D5 | Logout: client discards the token; no server-side revocation in v1; short token lifetime is the mitigation. Accepted risk, carried to the threat model. | R12, R23 | decided: industry default, user-delegated; accepted risk |
| D6 | Access token lifetime 30 minutes; no idle timeout; no refresh tokens; no remember-me. | R23 | decided: industry default, user-delegated |
| D7 | Browser token storage left to the architect, who weighs the XSS and CSRF trade-off in the design alternatives. Must survive reload. | R24 | delegated to architect |
| D8 | Rate limits: login 5 failed per 15 min per email+IP and 20 per 15 min per IP; register 10 per hour per IP; then 429 with Retry-After; temporary, auto-expiring, no permanent lockout; configurable. | R17 | decided: industry default, user-delegated |
| D9 | WCAG 2.2 AA; latest two versions of Chrome, Edge, Firefox and Safari; section 3 metric targets accepted. | R25, R26, section 3 | decided: industry default, user-delegated |
| D10 | Auth events (register, login success and failure, throttle) logged with no secrets. | R22 | decided: industry default, user-delegated |
| D11 | Project: name "smallapp1"; purpose "sample app demonstrating registration and login"; layout `/backend` (Spring Boot) and `/frontend` (React and TypeScript). | header | decided: sample-project default, user-delegated |
| D12 | Environments: local, dev, prod. TLS terminates at a reverse proxy or ingress; plain HTTP allowed only in local. Release approver: not applicable (sample, no formal release gate). | R21, non-goals | decided: sample-project default, user-delegated |
| D13 | Compliance: sample, no formal regime. Email is treated as personal data with GDPR-style data minimisation. OWASP ASVS Level 2 is the security baseline. Data classification: confidential (personal data). | R27, R28 | decided: sample-project default, user-delegated |
| D14 | Retention: auth event logs 90 days; account data kept until deleted (account deletion out of scope). | R22, R27 | decided: sample-project default, user-delegated |
| D15 | Volume: assume up to 1,000 users and about 10 requests per second at peak. Not a load-test target beyond that. | section 3, non-goals | decided: sample-project default, user-delegated |
| D16 | No existing users to migrate. The OIDC and Kafka rows in `docs/reference/` are not applicable to this project; reference files are not edited. | reference check | decided: sample-project default, user-delegated |
| D17 | No external source page exists (SRC-3 not used); the user's brief is the source. | header | decided: sample-project default, user-delegated |

Note: because the throttle is temporary and auto-expiring (D8), a real user who trips it has a self-service path (wait).

## 8. Open questions
None. All earlier questions (project, environments, compliance, retention, volume, existing users, source page) are closed as D11 to D17.

Handed to the architect (a design decision, not a question for the user): browser token storage (D7), hashing method and cost (R19).
Carried to the security threat model as accepted risks: registration email enumeration (D3), no server-side revocation on logout (D5).
