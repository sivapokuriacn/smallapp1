# SDLC workflow cheat sheet

Run the stages in order for each feature. Every agent reads the previous stage's file and writes its own. Use a kebab-case `<feature>` slug, the same in every file. Skip a stage only on purpose.

| # | Stage | Agent | Reads | Writes | Starter prompt |
|---|---|---|---|---|---|
| 1 | Define | product-manager | your request, evidence | `docs/requirements/<feature>.md` | "Write requirements for <feature>: <two-line goal>. Ask me about gaps." |
| 2 | Specify | spec | requirements | `docs/specs/<feature>.md` | "Write the spec for <feature> from its requirements." |
| 3 | Design | architect | spec, existing code | `docs/design/<feature>.md` | "Design <feature>. Give two or more alternatives and the cost you accept." |
| 4 | Threat model | security-engineer | design, spec | `docs/security/<feature>.md` | "Threat-model the <feature> design." |
| 5 | Plan | planner | spec, design, security | `docs/stories/<feature>.md` | "Break <feature> into stories by track." |
| 5b | Publish (optional) | planner | `docs/stories/<feature>.md` | GitHub issues, `docs/stories/<feature>-issues.md` | "Publish the <feature> stories to GitHub. Show me the dry run first." |
| 6 | Build | engineer | one story, spec | code, tests, `docs/build/<feature>.md` | "Implement story S1 of <feature>." |
| 7 | Review | reviewer, security-engineer | the diff, story, spec | verdict in the reply, findings in `docs/security/` | "Review the current diff against story S1 of <feature>." |
| 8 | Test | qa-engineer | spec, stories, build note | tests, `docs/test-reports/<feature>.md` | "Test <feature> against its acceptance criteria." |
| 9 | Deploy | devops-engineer | test report, build note | pipeline changes, `docs/deploy/<feature>.md` | "Prepare rollout and rollback for <feature>." |

## Habits that make it work
- Give one story at a time to the engineer. Review before the next story.
- Answer the open questions the agents raise. They are told not to guess.
- Keep the files in git. They are the history of why the feature looks the way it does.
- Agents never see each other's chat. If it is not in a file, the next agent does not know it.
- Treat "done" as: tests ran and you saw the real output.

## Skills the agents use
- `spec-driven-development`: how requirements become specs and stories.
- `retail-order-management`: order lifecycle, rules and events for online and store channels.
- `spring-boot-backend`: Java 25, Spring Boot, Gradle, PostgreSQL, Kafka modular monolith.
- `react-frontend`: React and TypeScript conventions.
- `org-engineering-standards`: placeholder until your org standards are filled in.
