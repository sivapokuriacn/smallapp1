# SDLC agents for Claude Code

Package: `sdlc-agents-claude`. Works with Claude Code in a terminal, VS Code or IntelliJ.

## What is in this package
| Folder | Kind | On update |
|---|---|---|
| `.claude/agents/` | 9 role agents | overwritten |
| `.claude/skills/` | skills the agents read on demand | overwritten |
| `.sdlc-agents/WORKFLOW.md`, `INSTALL.md`, `MANIFEST.json` | guides and a SHA-256 per file | overwritten |
| `.sdlc-agents/starter/` | files for you to own (see below) | **never copied over your files** |

Starter files are copied into your project once, then they are yours to edit:
- `CLAUDE.md` project instructions with TODOs
- `.claude/settings.sdlc-suggested.json` suggested permissions (Claude does not load it; merge what you want into `.claude/settings.json`)
- `.mcp.json.example` an example MCP config with every value TBD. Copy it to `.mcp.json` when your servers are approved (see `docs/reference/mcp-setup.md`)
- `docs/reference/` org knowledge placeholders (sources, integrations, architecture context, MCP setup)
- `docs/<stage>/README.md` for requirements, specs, design, security, stories, build, test-reports, deploy

## Install (first time)
1. Unzip into the root of your project.
2. Copy the starter files, **without overwriting anything that already exists**:
   - macOS / Linux: `cp -Rn .sdlc-agents/starter/. .`
   - Windows (PowerShell or cmd): `robocopy .sdlc-agents\starter . /E /XC /XN /XO`
3. If `CLAUDE.md` already existed, yours was kept (`node tools/install.mjs` prints a reminder). Open `.sdlc-agents/starter/CLAUDE.md` and merge the sections you are missing.
4. Fill in the TODOs in `CLAUDE.md`: project name, commands, identity provider, environments.
5. Commit `.claude/`, `docs/` and `CLAUDE.md` so the whole team shares them.

## Use
Read `.sdlc-agents/WORKFLOW.md`. It lists each stage, which agent to use, what it reads and writes, and a starter prompt. Run the stages in order for each feature.

## Update
1. Download the newer zip and unzip it over the project. Only the framework files in the table above are overwritten. Starter files stay in `.sdlc-agents/starter/` and your project copies are never touched.
2. Check `version` in `.sdlc-agents/MANIFEST.json` and the framework release notes. If a new starter file was added, copy it by hand.
3. Do not edit the framework files in your project. Raise changes against the framework repository.

## Rules
- Install only one target per project. Do not also unzip the Copilot package, because Copilot reads `.claude/agents` as well and would show duplicate agents.
- Fill in `docs/reference/*.md` before relying on org-specific skills.
- Agents that have Write may write only their own `docs/` file. That is an instruction, not enforcement. Use permissions or hooks for a hard guarantee.

## Quick check
1. In a new Claude Code session run `/agents`. All 9 should be listed.
2. Ask the spec agent to write a spec for a tiny feature from a two-line requirement. It should read `.claude/skills/spec-driven-development/SKILL.md` and write `docs/specs/<feature>.md` with numbered requirements and Given/When/Then criteria.
