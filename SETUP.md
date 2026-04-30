# Setup Guide — Playwright QA (CLI Variant)

This skill automates QA testing using `playwright-cli` bash commands (headed browser) and Supabase MCP. Before using, configure the placeholders below for your project.

## Prerequisites

1. **`playwright-cli`** installed globally: `npm install -g playwright-cli`
2. **Supabase MCP server** configured in your Claude Code MCP settings
3. A Supabase project with auth enabled

## Configuration

Replace all `{PLACEHOLDER}` tokens in the skill files:

| Placeholder | Where to Find | Example |
|-------------|---------------|---------|
| `{SUPABASE_PROJECT_ID}` | Supabase dashboard → Settings → General | `abcdefghijklmnop` |
| `{TEST_EMAIL}` | Choose any email for your test user | `playwright-e2e@yourapp.test` |
| `{TEST_PASSWORD}` | Choose a password (avoid `!`, `\`, `$`) | `TestPassword2025` |
| `{PROD_URL}` | Your production URL | `https://www.yourapp.com` |

### Files to update:

1. **`SKILL.md`** — Configuration table, base URL
2. **`references/provision.md`** — All SQL/API calls
3. **`references/cleanup.md`** — All SQL calls

### Customize for your schema:

1. **`references/provision.md`** — Add your tables to the reset SQL block and profile creation
2. **`references/cleanup.md`** — Add your tables to the cleanup SQL block (delete in dependency order)
3. **`SKILL.md`** — Update the route detection mapping and expected elements tables

## Installation

1. Copy the `playwright-qa-cli/` folder into `.claude/skills/` in your project
2. Replace all placeholders listed above
3. Customize the SQL in `provision.md` and `cleanup.md` for your database schema
4. Update route mappings in `SKILL.md` for your app's pages

## Usage

Once installed, trigger with natural language:
- "QA this change"
- "Verify this bug exists"
- "Check if the fix works"
- "Run playwright QA CLI on /dashboard"

## MCP vs CLI Variant

This is the **CLI variant** — it uses `playwright-cli` bash commands and opens a visible browser window. If you prefer headless testing via Playwright MCP tools, use the `playwright-qa` skill instead.
