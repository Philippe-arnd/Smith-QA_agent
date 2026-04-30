# Playwright QA Agent

A Claude Code skill that acts as an autonomous QA agent for your local apps. Describe a bug in plain language — the agent explores your app, attempts to reproduce it, and creates a structured GitHub issue.

## What it does

1. **Understands your app** — reads your codebase (routes, components, config) before touching the browser
2. **Reproduces bugs** — navigates your running app with Playwright, following the steps you describe
3. **Creates GitHub issues** — generates structured bug reports with reproduction steps, expected vs actual, and environment info

## How it works

```
Phase 0: Setup      → reads qa-agent.config.json + scans codebase for data-testid selectors
Phase 1: Explore    → opens the app, takes a baseline screenshot, understands the page structure
Phase 2: Reproduce  → follows the bug description step by step with playwright-cli
Phase 3: Validate   → presents findings, waits for your confirmation before doing anything
Phase 4: Report     → creates a GitHub issue via GitHub MCP (text only, no attachments)
```

The agent always pauses at Phase 3. You decide whether the bug is real and whether to file the issue.

## Prerequisites

- [Claude Code](https://claude.ai/code) with an active subscription
- `playwright-cli` installed globally: `npm install -g playwright-cli`
- GitHub MCP configured in your Claude Code settings

## Installation

1. Copy this repo's contents into `.claude/skills/qa-agent/` inside your target project
2. Create `qa-agent.config.json` at your project root — see [Configuration](#configuration)
3. Set auth environment variables if your app requires login — see [Auth setup](#auth-setup)
4. Add `data-testid` attributes to your key UI elements — see [Naming conventions](#naming-conventions)

## Configuration

Create `qa-agent.config.json` at your project root and commit it. Keep credentials out of this file — use environment variable references instead.

```json
{
  "baseUrl": "http://localhost:3000",
  "github": {
    "owner": "your-username",
    "repo": "your-repo"
  },
  "auth": {
    "strategy": "form",
    "loginUrl": "/login",
    "emailEnvVar": "QA_TEST_EMAIL",
    "passwordEnvVar": "QA_TEST_PASSWORD"
  },
  "techStack": ["nextjs", "react", "typescript"]
}
```

`auth.strategy` options:

| Value | Description |
|-------|-------------|
| `"none"` | App has no authentication |
| `"form"` | Standard email/password login form |
| `"token"` | Auth via HTTP header or cookie (describe in `auth.notes`) |

Full schema reference: [references/config-schema.md](references/config-schema.md)

## Auth setup

For `strategy: "form"`, export credentials in your shell or add them to `.env.local` (never commit these):

```bash
export QA_TEST_EMAIL=qa@yourapp.local
export QA_TEST_PASSWORD=TestPassword2025
```

> **Password note:** Avoid `!`, `\`, `$` — playwright-cli escapes shell-special characters and they cause issues with curl payloads too.

## Naming conventions

The agent uses `data-testid` attributes to build stable selectors when reading your source code. Without them, it falls back to fragile snapshot refs.

**Convention:** `data-testid="[component]-[element]"`

```html
<!-- Forms -->
<input data-testid="login-form-email" />
<input data-testid="login-form-password" />
<button data-testid="login-form-submit">Sign in</button>

<!-- Navigation -->
<a data-testid="nav-dashboard">Dashboard</a>
<button data-testid="nav-user-menu">Account</button>

<!-- Feature components -->
<button data-testid="invoice-card-pay-now">Pay now</button>
<div data-testid="product-list-empty-state">No products yet</div>
```

Full convention reference: [references/naming-conventions.md](references/naming-conventions.md)

## Usage

Start a Claude Code session in your project directory and trigger the skill with natural language:

```
Reproduce this bug: clicking Save on /settings doesn't persist the email change
```

```
QA /dashboard/invoices — I think the total calculation is wrong when there are discounts
```

```
Verify this: the signup form accepts passwords shorter than 8 characters
```

Claude will explore the page, attempt to reproduce the bug, show you a summary with screenshots and console errors, then ask: *"Bug confirmed in N steps. Should I create the GitHub issue?"*

## File structure

```
qa-agent/
├── SKILL.md                         # Main skill — the agent's playbook
├── SETUP.md                         # Step-by-step installation guide
├── README.md                        # This file
└── references/
    ├── cli-patterns.md              # Playwright CLI interaction patterns (waiting, forms, dialogs)
    ├── auth-patterns.md             # Auth strategies by type
    ├── config-schema.md             # Full qa-agent.config.json spec
    ├── naming-conventions.md        # data-testid convention
    └── github-issue-template.md     # GitHub issue format used in Phase 4
```

## Design decisions

- **No API key needed** — runs entirely within your Claude Code subscription
- **Code-first** — the agent reads your source before opening a browser, so it understands what it's looking at
- **Human-in-the-loop** — confirmation required before any GitHub issue is created
- **Text-only issues** — no screenshot uploads in v1 (GitHub API limitations)
- **playwright-cli, not Playwright MCP** — CLI commands give Claude fine-grained control over each browser action
