---
name: qa-agent
description: "Autonomous QA agent using playwright-cli. Reads the codebase, explores a running local app, attempts to reproduce a bug described in plain language, then creates a structured GitHub issue after human confirmation. Trigger with: 'reproduce this bug', 'QA this URL', 'verify this issue', 'test this page', 'I think there is a bug on'."
allowed-tools: Read, Bash, mcp__plugin_github_github__issue_write
---

# QA Agent

Autonomous bug reproduction and GitHub issue creation using `playwright-cli`.

## CRITICAL: playwright-cli only

Do NOT use `mcp__plugin_playwright_playwright__*` tools. Use ONLY `playwright-cli` bash commands via the Bash tool. If `playwright-cli` is not found, **STOP** and tell the user:

```
playwright-cli is not installed. Run: npm install -g playwright-cli
```

## PATH setup — prefix EVERY playwright-cli command

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli ...
```

## Trigger phrases

Use this skill when the user says: "reproduce this bug", "QA this", "verify this issue", "test this page", "I think there's a bug on", "check if this works".

## Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `url` | Page to test (path or full URL) | `/dashboard` |
| `bug` | Bug description in plain language | "clicking Save doesn't update the email" |

If `url` is missing, ask before proceeding. If `bug` is missing, complete Phase 1 first then ask — seeing the page often helps the user articulate the bug.

---

## Phase 0: Setup

### Read config

Read `qa-agent.config.json` from the project root. If not found, **STOP**:

```
qa-agent.config.json not found at project root.
Run the setup guide: read .claude/skills/qa-agent/SETUP.md
```

Extract and store:
- `baseUrl`
- `github.owner`, `github.repo`
- `auth.strategy`, `auth.loginUrl`, `auth.emailEnvVar`, `auth.passwordEnvVar`, `auth.notes`
- `techStack`, `sourceDir` (default `"src"` if absent)

See `references/config-schema.md` for full field definitions.

### Read credentials (if auth.strategy is not "none")

```bash
echo ${AUTH_EMAIL_VAR}     # replace with value of auth.emailEnvVar
echo ${AUTH_PASSWORD_VAR}  # replace with value of auth.passwordEnvVar
```

If either is empty, **STOP** and tell the user which variables to set.

### Scan for data-testid attributes

```bash
grep -r 'data-testid=' {sourceDir}/ \
  --include="*.tsx" --include="*.jsx" --include="*.vue" --include="*.html" \
  -h 2>/dev/null | grep -o 'data-testid="[^"]*"' | sort -u
```

Store the results. These are the stable selectors to prefer during Phase 2.

### Read key route files

Identify 2–3 source files relevant to the target URL. For Next.js: the `app/` or `pages/` file for that route. For React Router: the component mapped to that path.

Read them to understand: what the page does, what components are rendered, what data-testid attributes exist in the template.

---

## Phase 1: Explore

### Open the app

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli open "{baseUrl}"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli resize 1440 900
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli screenshot --filename=qa-screenshots/00-baseline.png
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli snapshot
```

### Login (if auth.strategy is not "none")

**Read `references/auth-patterns.md`** and follow the section matching `auth.strategy`.

If login fails, **STOP** and report the failure. Do not proceed to Phase 2.

### Navigate to target URL

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli goto "{baseUrl}{targetUrl}"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli eval "() => new Promise(r => setTimeout(r, 2000))"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli snapshot
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli screenshot --filename=qa-screenshots/01-target-page.png
```

Report briefly to the user: what sections you see, what interactive elements are present, any anomalies visible at first glance.

---

## Phase 2: Reproduce

**Read `references/cli-patterns.md`** for detailed interaction patterns (waiting strategies, forms, dialogs, scrolling).

### Parse the bug description

Break the user's description into discrete, executable steps. Example:

> "clicking Save on /settings doesn't update the email"

→ Steps:
1. Locate the email input on the settings page
2. Change the email to a new value
3. Click Save
4. Verify whether the change persisted (reload page, check field value)

### Execute each step

**Golden rule: always `snapshot` before interacting with a new page or after significant DOM changes.** Element refs change — re-snapshot after navigation, dialog open/close, or tab switch.

For each step:

1. Snapshot to get current element refs
2. Perform the interaction — **prefer `data-testid` selectors** (stable) over snapshot refs (fragile):

```bash
# Preferred — data-testid via run-code:
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli run-code "async (page) => {
  await page.locator('[data-testid=\"settings-form-email\"]').fill('new@example.com');
}"

# Fallback — snapshot ref (use only if no data-testid available):
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli fill {ref} "new@example.com"
```

3. Wait for the result — use eval-based waits, not blind sleep (see cli-patterns.md):

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli eval "() => new Promise(r => setTimeout(r, 2000))"
```

4. Screenshot the result:

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli screenshot --filename=qa-screenshots/02-step-description.png
```

5. Check for errors after each significant action:

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli console error
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli network
```

### Screenshot naming

```
qa-screenshots/
├── 00-baseline.png
├── 01-target-page.png
├── 02-{step-description}.png
├── 03-{step-description}.png
└── ...
```

---

## Phase 3: Validate — human checkpoint

**Always stop here. Never create a GitHub issue without explicit user confirmation.**

Present a summary in this format:

```
─────────────────────────────────────────
Bug: [user's original description]
URL: [page tested]

Steps taken:
  1. [what you did]
  2. [what you did]
  3. [what you did]

Observed:  [what actually happened]
Expected:  [what should have happened]

Console errors: [list, or "none"]
Network errors: [list, or "none"]

Verdict: BUG CONFIRMED ✗  /  NOT REPRODUCIBLE ✓
─────────────────────────────────────────
Should I create a GitHub issue?
```

**If NOT REPRODUCIBLE:** explain what you tried and what you saw. Ask if the user wants to try a different approach or different steps. Do not close the browser yet.

**If the user says no:** close the browser and stop.

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli close
```

---

## Phase 4: Report

**Read `references/github-issue-template.md`** for the exact issue format.

Build the title and body from the Phase 3 summary, then create the issue:

```
mcp__plugin_github_github__issue_write
  owner:  {github.owner from config}
  repo:   {github.repo from config}
  title:  [Bug] {concise description} on {page}
  body:   {markdown body from template}
  labels: ["bug"]
```

**If GitHub MCP is unavailable:** write the issue body to `qa-issue-draft.md` at the project root using the Write tool, and tell the user to paste it manually.

After creating the issue, close the browser:

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli close
```

Report the issue URL to the user.

---

## Error handling

| Scenario | Action |
|----------|--------|
| `playwright-cli` not found | STOP. Tell user: `npm install -g playwright-cli`. Do NOT use MCP playwright tools. |
| `qa-agent.config.json` not found | STOP. Tell user to run setup: read SETUP.md |
| Credentials env vars empty | STOP. Tell user which vars to export. |
| Login fails (stays on login page) | STOP. Report credentials may be wrong. |
| Login redirects to email verification | STOP. Tell user to verify the test account manually. |
| Element ref not found | Re-snapshot — refs change after DOM updates. |
| Stale browser session | `playwright-cli kill-all` then retry `open`. |
| Page stuck on loading spinner | Wait with eval, then re-snapshot (see cli-patterns.md). |
| GitHub MCP unavailable | Write issue body to `qa-issue-draft.md` instead. |
