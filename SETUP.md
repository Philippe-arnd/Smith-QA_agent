# Setup Guide — QA Agent

How to install the QA Agent skill into a project you want to test.

## Prerequisites

- [Claude Code](https://claude.ai/code) with an active subscription
- `playwright-cli` installed globally:
  ```bash
  npm install -g playwright-cli
  ```
- GitHub MCP configured in your Claude Code MCP settings

## Step 1 — Install the skill

Copy the `qa-agent/` folder into your project's `.claude/skills/` directory:

```bash
cp -r path/to/Playwright-Agent .claude/skills/qa-agent
```

Your project structure should look like:

```
your-project/
├── .claude/
│   └── skills/
│       └── qa-agent/
│           ├── SKILL.md
│           ├── SETUP.md
│           └── references/
├── src/
├── package.json
└── qa-agent.config.json   ← you'll create this next
```

## Step 2 — Create qa-agent.config.json

Create `qa-agent.config.json` at your **project root** and commit it. This file is safe to commit — it contains no credentials, only references to environment variable names.

Start from the template that matches your app:

### No authentication

```json
{
  "baseUrl": "http://localhost:3000",
  "github": {
    "owner": "your-github-username",
    "repo": "your-repo-name"
  },
  "auth": {
    "strategy": "none"
  },
  "techStack": ["nextjs", "typescript"],
  "sourceDir": "src"
}
```

### Form login (email + password)

```json
{
  "baseUrl": "http://localhost:3000",
  "github": {
    "owner": "your-github-username",
    "repo": "your-repo-name"
  },
  "auth": {
    "strategy": "form",
    "loginUrl": "/login",
    "emailEnvVar": "QA_TEST_EMAIL",
    "passwordEnvVar": "QA_TEST_PASSWORD"
  },
  "techStack": ["nextjs", "react", "typescript"],
  "sourceDir": "src"
}
```

See [references/config-schema.md](references/config-schema.md) for all fields and options.

## Step 3 — Set credentials (form auth only)

If `auth.strategy` is `"form"`, create a test account in your app and export its credentials:

```bash
export QA_TEST_EMAIL=qa-test@yourapp.local
export QA_TEST_PASSWORD=TestPassword2025
```

Add these to your shell profile or `.env.local` (never commit them).

> **Password note:** Avoid `!`, `\`, `$` — these characters cause issues with playwright-cli and curl.

## Step 4 — Add data-testid attributes

The agent builds stable selectors from `data-testid` attributes in your source. Without them it falls back to fragile snapshot refs.

Read [references/naming-conventions.md](references/naming-conventions.md) for the full convention. In short:

```
data-testid="[component]-[element]"
```

Start by adding them to the forms and buttons on the pages you plan to test:

```html
<input   data-testid="login-form-email" />
<input   data-testid="login-form-password" />
<button  data-testid="login-form-submit">Sign in</button>
```

You don't need full coverage before using the agent — add them incrementally as you test.

## Step 5 — Run the agent

1. Start your app locally
2. Open a Claude Code session in your project directory
3. Trigger the skill with natural language:

```
Reproduce this bug: clicking Save on /settings doesn't persist the email change
```

```
QA /dashboard/invoices — I think the total is wrong when there are discounts
```

The agent will read your config, scan your source, explore the page, attempt to reproduce the bug, and ask for your confirmation before creating a GitHub issue.

## Checklist

- [ ] `qa-agent/` folder is in `.claude/skills/`
- [ ] `qa-agent.config.json` exists at project root with correct `baseUrl` and `github` fields
- [ ] Credentials are exported in your shell (if `auth.strategy` is `"form"`)
- [ ] `playwright-cli` is installed (`playwright-cli --version`)
- [ ] GitHub MCP is configured in Claude Code settings
- [ ] At least a few `data-testid` attributes on the page you want to test
