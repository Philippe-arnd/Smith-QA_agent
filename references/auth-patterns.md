# Auth Patterns

How the QA agent handles authentication. Read the section matching `auth.strategy` in `qa-agent.config.json`.

---

## Strategy: `"none"` — No authentication

Nothing to do. Skip login entirely and navigate directly to the target URL in Phase 1.

---

## Strategy: `"form"` — Email/password login form

### Read credentials

```bash
echo $QA_TEST_EMAIL
echo $QA_TEST_PASSWORD
```

Replace with the env var names from `auth.emailEnvVar` and `auth.passwordEnvVar`. If either is empty, **STOP** and tell the user:

```
Missing credentials. Please set:
  export QA_TEST_EMAIL=your-test-email@example.com
  export QA_TEST_PASSWORD=YourTestPassword2025
```

> **Password note:** Avoid `!`, `\`, `$` — playwright-cli escapes shell-special characters and they also cause issues in curl payloads.

### Navigate to login page

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli goto "{baseUrl}{auth.loginUrl}"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli eval "() => new Promise(r => setTimeout(r, 1500))"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli snapshot
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli screenshot --filename=qa-screenshots/login-page.png
```

### Fill and submit the form

Check if the form has `data-testid` attributes (from Phase 0 scan). Prefer stable selectors:

```bash
# Preferred — data-testid selectors:
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli run-code "async (page) => {
  await page.locator('[data-testid=\"login-form-email\"]').fill(process.env.QA_TEST_EMAIL);
  await page.locator('[data-testid=\"login-form-password\"]').fill(process.env.QA_TEST_PASSWORD);
  await page.locator('[data-testid=\"login-form-submit\"]').click();
}"

# Fallback — snapshot refs (read snapshot output first to find refs):
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli fill {email-ref} "{QA_TEST_EMAIL}"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli fill {password-ref} "{QA_TEST_PASSWORD}"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli click {submit-ref}
```

### Wait for auth redirect

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli eval "() => new Promise(r => setTimeout(r, 3000))"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli snapshot
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli screenshot --filename=qa-screenshots/after-login.png
```

**Why 3s:** Auth redirects involve a server round-trip + client-side redirect chain. No single DOM element reliably signals "auth complete + redirect finished."

### Verify redirect outcome

| URL contains | Meaning | Action |
|-------------|---------|--------|
| Dashboard or home path | Login succeeded | Continue to Phase 2 |
| Login path (same page) | Login failed | **STOP** — credentials may be wrong |
| Email verification path | Account not verified | **STOP** — tell user to verify the test account manually |
| Any error page | Server error | **STOP** — report the error |

### Save auth state (for multi-page sessions)

If Phase 2 will navigate across multiple pages, save auth state after login to recover from session loss:

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli state-save qa-screenshots/auth-state.json
```

Restore if session drops mid-test:

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli state-load qa-screenshots/auth-state.json
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli reload
```

---

## Strategy: `"token"` — Token-based auth

Read `auth.notes` in the config for project-specific instructions. Common patterns:

### localStorage token

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli open "{baseUrl}"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli eval "() => localStorage.setItem('auth_token', '$QA_ACCESS_TOKEN')"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli reload
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli eval "() => new Promise(r => setTimeout(r, 1500))"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli snapshot
```

### Session cookie

```bash
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli open "{baseUrl}"
export PATH="$HOME/.npm-global/bin:$PATH" && playwright-cli run-code "async (page) => {
  await page.context().addCookies([{
    name: 'session',
    value: process.env.QA_SESSION_COOKIE,
    domain: 'localhost',
    path: '/'
  }]);
  await page.reload();
}"
```

Read the env var name from `auth.notes`. If the var is empty, **STOP** and tell the user which var to set.
