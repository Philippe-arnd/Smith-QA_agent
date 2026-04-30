# Naming Conventions — data-testid

These conventions are defined by the QA Agent and adopted by projects that use it. They let the agent build stable, CI-ready selectors from source code instead of relying on fragile snapshot refs.

## The rule

```
data-testid="[component]-[element]"
```

- **`component`** — the feature or UI component name, kebab-case (e.g. `login-form`, `product-card`, `nav`)
- **`element`** — the specific element's role or purpose, kebab-case (e.g. `email`, `submit`, `add-to-cart`)

## Examples by category

### Forms

```html
<input   data-testid="login-form-email" type="email" />
<input   data-testid="login-form-password" type="password" />
<button  data-testid="login-form-submit">Sign in</button>
<span    data-testid="login-form-error">Invalid credentials</span>

<input   data-testid="signup-form-name" />
<input   data-testid="signup-form-email" />
<button  data-testid="signup-form-submit">Create account</button>

<input   data-testid="settings-form-email" />
<input   data-testid="settings-form-display-name" />
<button  data-testid="settings-form-save">Save changes</button>
<button  data-testid="settings-form-cancel">Cancel</button>
```

### Navigation

```html
<a      data-testid="nav-dashboard">Dashboard</a>
<a      data-testid="nav-settings">Settings</a>
<button data-testid="nav-user-menu">Account</button>
<button data-testid="nav-logout">Sign out</button>
```

### Cards and list items

```html
<div data-testid="product-card">
  <h3     data-testid="product-card-title">Product name</h3>
  <span   data-testid="product-card-price">$12.00</span>
  <button data-testid="product-card-add-to-cart">Add to cart</button>
</div>

<tr data-testid="invoice-row">
  <td     data-testid="invoice-row-number">INV-001</td>
  <td     data-testid="invoice-row-amount">$120.00</td>
  <button data-testid="invoice-row-pay">Pay now</button>
</tr>
```

### Empty states and feedback

```html
<div data-testid="product-list-empty-state">No products yet</div>
<div data-testid="dashboard-loading-skeleton">Loading...</div>
<div data-testid="form-success-message">Saved!</div>
<div data-testid="form-error-banner">Something went wrong</div>
```

### Dialogs and modals

```html
<dialog data-testid="confirm-delete-dialog">
  <p      data-testid="confirm-delete-dialog-message">Are you sure?</p>
  <button data-testid="confirm-delete-dialog-confirm">Delete</button>
  <button data-testid="confirm-delete-dialog-cancel">Cancel</button>
</dialog>
```

## Anti-patterns

```html
<!-- Too vague — which button? -->
<button data-testid="button">Submit</button>

<!-- Index-based — breaks when order changes -->
<div data-testid="item-0">...</div>
<div data-testid="item-1">...</div>

<!-- Implementation detail — breaks on refactor -->
<div data-testid="MuiButton-root">...</div>

<!-- No separator -->
<button data-testid="loginformsubmit">...</button>

<!-- Nested path — overly verbose, hard to grep -->
<button data-testid="page.sidebar.widget.button.submit">...</button>
```

## Where NOT to add data-testid

- Purely decorative elements (icons used as decoration, dividers, backgrounds)
- Elements already uniquely identifiable by accessible role + name (e.g. a unique `<h1>`)
- Every single DOM node — only elements the agent might interact with or assert on

## How the agent uses these

In Phase 0, the agent scans your source:

```bash
grep -r 'data-testid=' {sourceDir}/ --include="*.tsx" --include="*.jsx" --include="*.vue" --include="*.html" -h \
  | grep -o 'data-testid="[^"]*"' | sort -u
```

It then prefers stable CSS selectors over snapshot refs:

```bash
# Preferred (stable across sessions):
playwright-cli run-code "async (page) => {
  await page.locator('[data-testid=\"settings-form-email\"]').fill('new@example.com');
  await page.locator('[data-testid=\"settings-form-save\"]').click();
}"

# Fallback (fragile — ref changes on next snapshot):
playwright-cli fill e93 "new@example.com"
```

Selectors built from `data-testid` work in CI without modification. Snapshot refs do not.
