# user-auth: GitHub issues

Published to https://github.com/sivapokuriacn/smallapp1 from `docs/stories/user-auth.md` (v1.2). Source of truth for story content stays in that file.

Labels: epics carry `type:epic`; stories carry `type:story`, one `track:` and one `risk:` label (GitHub's native Type field is unavailable on personal-account repos); the release-steps issue carries `release-step`. Applied after the first publish, because the first token could not edit issues.

## Epics

| Epic | Issue | URL |
|---|---|---|
| E1 Foundation | #1 | https://github.com/sivapokuriacn/smallapp1/issues/1 |
| E2 Identity backend | #2 | https://github.com/sivapokuriacn/smallapp1/issues/2 |
| E3 Abuse protection | #3 | https://github.com/sivapokuriacn/smallapp1/issues/3 |
| E4 Frontend | #4 | https://github.com/sivapokuriacn/smallapp1/issues/4 |
| E5 Release gates and verification | #5 | https://github.com/sivapokuriacn/smallapp1/issues/5 |

## Stories (build order)

| Story | Issue | URL |
|---|---|---|
| F1: Repository hygiene before the first code commit | #6 | https://github.com/sivapokuriacn/smallapp1/issues/6 |
| BE1: Backend scaffold, profiles, Modulith, test infrastructure | #7 | https://github.com/sivapokuriacn/smallapp1/issues/7 |
| WEB1: Frontend scaffold, lint rules, app shell | #8 | https://github.com/sivapokuriacn/smallapp1/issues/8 |
| F5: Local security scan tasks | #9 | https://github.com/sivapokuriacn/smallapp1/issues/9 |
| F3: Local docker compose with PostgreSQL, roles and grants | #10 | https://github.com/sivapokuriacn/smallapp1/issues/10 |
| F4: Shared validation vectors | #11 | https://github.com/sivapokuriacn/smallapp1/issues/11 |
| F2: Project facts and commands in CLAUDE.md | #12 | https://github.com/sivapokuriacn/smallapp1/issues/12 |
| BE6: Client address resolver and trusted-proxy matcher | #13 | https://github.com/sivapokuriacn/smallapp1/issues/13 |
| BE3: API error model, response headers, error boundary | #14 | https://github.com/sivapokuriacn/smallapp1/issues/14 |
| BE5: Configuration, startup guards, fail-closed profiles, HTTPS refusal | #15 | https://github.com/sivapokuriacn/smallapp1/issues/15 |
| BE2: Flyway migrations and user entity | #16 | https://github.com/sivapokuriacn/smallapp1/issues/16 |
| BE11: Argon2id password hasher, dummy hash, benchmark harness | #17 | https://github.com/sivapokuriacn/smallapp1/issues/17 |
| BE17: Token service: HS256 JWT, validators, secret guard | #18 | https://github.com/sivapokuriacn/smallapp1/issues/18 |
| BE13: Rate-limit store, key hashing, key-check row, purge | #19 | https://github.com/sivapokuriacn/smallapp1/issues/19 |
| BE12: Hashing bulkhead and 503 | #20 | https://github.com/sivapokuriacn/smallapp1/issues/20 |
| BE14: Rate-limit gate: five scopes, Retry-After, reset, re-check | #21 | https://github.com/sivapokuriacn/smallapp1/issues/21 |
| BE4: Deny-by-default security chain, unknown paths, diagnostics off | #22 | https://github.com/sivapokuriacn/smallapp1/issues/22 |
| BE15: Auth event logging, masking, safe error logging, canary scan | #23 | https://github.com/sivapokuriacn/smallapp1/issues/23 |
| BE7: Body size and content-type filter, Tomcat timeouts | #24 | https://github.com/sivapokuriacn/smallapp1/issues/24 |
| BE8: Streaming JSON reader: character check and parser limits | #25 | https://github.com/sivapokuriacn/smallapp1/issues/25 |
| BE9: Validation domain: email and password rules | #26 | https://github.com/sivapokuriacn/smallapp1/issues/26 |
| BE10: Password blocklist and email-derived rule | #27 | https://github.com/sivapokuriacn/smallapp1/issues/27 |
| BE16: Operational signals | #28 | https://github.com/sivapokuriacn/smallapp1/issues/28 |
| BE18: Current-user endpoint and bearer authentication | #29 | https://github.com/sivapokuriacn/smallapp1/issues/29 |
| BE20: Login endpoint | #30 | https://github.com/sivapokuriacn/smallapp1/issues/30 |
| BE19: Register endpoint | #31 | https://github.com/sivapokuriacn/smallapp1/issues/31 |
| BE21: Login throttling acceptance suite and burst bound | #32 | https://github.com/sivapokuriacn/smallapp1/issues/32 |
| BE22: OpenAPI export, local only | #33 | https://github.com/sivapokuriacn/smallapp1/issues/33 |
| WEB3: HTTP client, token store, auth context, contract mock | #34 | https://github.com/sivapokuriacn/smallapp1/issues/34 |
| WEB2: Messages, shared form components, accessibility helpers | #35 | https://github.com/sivapokuriacn/smallapp1/issues/35 |
| WEB4: Client validation schemas and Retry-After formatter | #36 | https://github.com/sivapokuriacn/smallapp1/issues/36 |
| WEB6: Login screen | #37 | https://github.com/sivapokuriacn/smallapp1/issues/37 |
| WEB5: Register screen | #38 | https://github.com/sivapokuriacn/smallapp1/issues/38 |
| WEB7: Protected page, route guards, sign out | #39 | https://github.com/sivapokuriacn/smallapp1/issues/39 |
| WEB8: Accessibility automated sweep | #40 | https://github.com/sivapokuriacn/smallapp1/issues/40 |
| F6: Reference nginx proxy for transport and header checks | #41 | https://github.com/sivapokuriacn/smallapp1/issues/41 |
| WEB9: Production build, CSP and header verification | #42 | https://github.com/sivapokuriacn/smallapp1/issues/42 |
| QA1: End-to-end and cross-browser run | #43 | https://github.com/sivapokuriacn/smallapp1/issues/43 |
| WEB10: Generated API types (optional) | #44 | https://github.com/sivapokuriacn/smallapp1/issues/44 |
| QA2: Manual keyboard and screen-reader pass | #45 | https://github.com/sivapokuriacn/smallapp1/issues/45 |
| QA3: AC coverage check and test report | #46 | https://github.com/sivapokuriacn/smallapp1/issues/46 |

## Release steps

| Item | Issue | URL |
|---|---|---|
| RS1-RS9 checklist | #47 | https://github.com/sivapokuriacn/smallapp1/issues/47 |
