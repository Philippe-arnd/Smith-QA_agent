# Playwright QA Agent — Project Context

This repo is the **source** for a Claude Code skill that enables autonomous QA testing. The files here get installed into `.claude/skills/qa-agent/` of each target project.

You are working on the skill itself, not on a project being tested.

## File roles

| File | Role |
|------|------|
| `SKILL.md` | Skill entrypoint — Claude reads this when the skill is triggered in a target project |
| `SETUP.md` | Installation guide for adopting this skill in a new project |
| `README.md` | Public-facing documentation |
| `references/cli-patterns.md` | Playwright CLI best practices — stable, change only if playwright-cli API changes |
| `references/auth-patterns.md` | Auth strategies for different app types (form, token, none) |
| `references/config-schema.md` | Full spec of `qa-agent.config.json` |
| `references/naming-conventions.md` | `data-testid` naming convention for stable selectors |
| `references/github-issue-template.md` | GitHub issue format used in Phase 4 |

## Architecture

The skill is a set of Markdown files that instruct Claude how to behave when triggered. There is no runtime code — Claude is the runtime.

**Orchestration layer:** `SKILL.md` defines the phases and calls `read references/X.md` for detail.

**Detail layers:** `references/` files contain patterns, templates, and schemas. They are read on demand during skill execution, not upfront.

## The 4-phase workflow

```
Phase 0: Setup
  - Read qa-agent.config.json from the target project root
  - Grep data-testid attributes from source files
  - Read key route/page files to understand app structure
  - Read credentials from env vars named in config

Phase 1: Explore
  - playwright-cli open {baseUrl}
  - Take baseline screenshot
  - Snapshot DOM, identify main sections

Phase 2: Reproduce
  - Parse bug description from user
  - Execute steps with playwright-cli (always snapshot before interacting)
  - Capture console errors after each significant action
  - Screenshot each step

Phase 3: Validate (human checkpoint)
  - Present: steps taken, what was observed, verdict (confirmed / not reproducible)
  - Ask: "Should I create the GitHub issue?"
  - Stop if user says no

Phase 4: Report
  - Build issue body from references/github-issue-template.md
  - Call mcp__plugin_github_github__issue_write
  - Report the issue URL to user
```

## Key design decisions

- **Claude Code subscription, not API** — no billing surprises, runs in the user's session
- **playwright-cli over Playwright MCP** — gives Claude direct shell control, easier to debug
- **Code-first understanding** — reading source before browsing makes the agent smarter (finds data-testid, understands routes)
- **Human-in-the-loop at Phase 3** — Claude never files an issue without explicit confirmation
- **`data-testid` convention** — defined here, adopted by target projects, makes generated selectors CI-safe
- **Text-only GitHub issues** — screenshot upload via GitHub API is non-trivial; deferred to v2

## When editing this skill

- Modify `SKILL.md` to change phase logic or triggers
- Modify `references/` files to change patterns, templates, or schemas
- `cli-patterns.md` is intentionally stable — it documents playwright-cli behavior, not our logic
- Test any changes against a real local app before committing
- Do not add Supabase-specific logic — this skill is auth-agnostic by design

## What this skill is NOT

- Not a test runner — it does not execute `playwright test` or generate test files (v1)
- Not a crawler — it tests specific URLs, not the whole app
- Not a CI tool — it runs locally in a Claude Code session
- Not a replacement for unit tests — it finds UI-level bugs that unit tests miss
