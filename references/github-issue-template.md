# GitHub Issue Template

Format for issues created in Phase 4. Build the `body` as a markdown string, then call `mcp__plugin_github_github__issue_write`.

## Title format

```
[Bug] {concise description} on {page or feature}
```

Max 70 characters. Examples:
- `[Bug] Save button does not persist email change on /settings`
- `[Bug] Invoice total ignores discounts on /dashboard/invoices`
- `[Bug] Signup form accepts passwords shorter than 8 characters`

## Body template

```markdown
## Description

{1-2 sentences describing the bug as observed. Reference both what the user reported and what the agent confirmed.}

## Steps to Reproduce

| # | Step | Result |
|---|------|--------|
| 1 | Navigate to `{url}` | Page loaded |
| 2 | {action} | {what happened} |
| 3 | {action} | {what happened} |
| N | {final action} | **{the bug — make this bold}** |

## Expected Behavior

{What should have happened, stated clearly.}

## Actual Behavior

{What actually happened. Be specific — include values, error messages, UI state.}

## Environment

| | |
|-|-|
| URL | `{baseUrl}{targetUrl}` |
| Date | {YYYY-MM-DD} |
| Browser | Chromium (playwright-cli) |
| Viewport | 1440×900 |
| Tech stack | {from config.techStack, comma-separated} |

## Console Errors

{Paste JS errors captured during reproduction. If none: "None detected."}

## Network Errors

{List failed requests (4xx/5xx) with method, path, and status code. If none: "None detected."}

---
*Reproduced by QA Agent (Claude Code + playwright-cli)*
```

## Filled example

**Title:** `[Bug] Save button does not persist email change on /settings`

**Body:**
```markdown
## Description

The Save button on /settings shows a success toast but the email address reverts to its original value after page reload. The user reported this after noticing their email change was not applied.

## Steps to Reproduce

| # | Step | Result |
|---|------|--------|
| 1 | Navigate to `/settings` | Settings page loaded, email field shows current email |
| 2 | Clear the email field and type `new@example.com` | Field updated |
| 3 | Click the Save button (`data-testid="settings-form-save"`) | Success toast appeared: "Settings saved" |
| 4 | Reload the page | **Email reverted to original value — change was not persisted** |

## Expected Behavior

The new email address should persist after saving and remain visible after a page reload.

## Actual Behavior

The success toast fires but the change is not persisted. The email reverts to its original value on reload, suggesting the PATCH request either fails silently or the form sends an empty payload.

## Environment

| | |
|-|-|
| URL | `http://localhost:3000/settings` |
| Date | 2025-01-15 |
| Browser | Chromium (playwright-cli) |
| Viewport | 1440×900 |
| Tech stack | nextjs, react, typescript |

## Console Errors

- `Warning: Form submitted with empty required fields` (logged after Save click)

## Network Errors

- `PATCH /api/user/settings` → 422 Unprocessable Entity

---
*Reproduced by QA Agent (Claude Code + playwright-cli)*
```

## mcp__plugin_github_github__issue_write call

```
owner:  from github.owner in qa-agent.config.json
repo:   from github.repo in qa-agent.config.json
title:  the [Bug] title above
body:   the markdown body above
labels: ["bug"]
```
