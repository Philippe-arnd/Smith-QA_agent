# Config Schema — qa-agent.config.json

Full specification of the `qa-agent.config.json` file placed at the root of each target project.

## Full schema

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
    "passwordEnvVar": "QA_TEST_PASSWORD",
    "notes": ""
  },
  "techStack": ["nextjs", "react", "typescript"],
  "sourceDir": "src"
}
```

## Fields

### `baseUrl` (required)

The base URL of the locally running app. All playwright-cli navigation is relative to this.

```json
"baseUrl": "http://localhost:3000"
```

### `github` (required)

| Field | Type | Description |
|-------|------|-------------|
| `owner` | string | GitHub username or org name |
| `repo` | string | Repository name (not the full URL) |

### `auth` (required)

| Field | Type | Required when | Description |
|-------|------|---------------|-------------|
| `strategy` | `"none"` \| `"form"` \| `"token"` | Always | Auth strategy — see below |
| `loginUrl` | string | strategy is `"form"` | Path to login page (e.g. `/login`, `/sign-in`) |
| `emailEnvVar` | string | strategy is `"form"` | Name of env var holding the test email |
| `passwordEnvVar` | string | strategy is `"form"` | Name of env var holding the test password |
| `notes` | string | strategy is `"token"` | Free-text instructions for the agent (e.g. "token is in localStorage key `auth_token`") |

#### Auth strategies

| Strategy | Description |
|----------|-------------|
| `"none"` | No authentication. Agent navigates directly to target URLs. |
| `"form"` | Standard email/password form. Agent fills `loginUrl`, waits for redirect. |
| `"token"` | Auth via localStorage/cookie/header. Use `notes` to describe the mechanism. |

### `techStack` (optional)

Array of strings describing the tech stack. Helps the agent locate route files and understand component conventions.

Common values: `"nextjs"`, `"react"`, `"vue"`, `"nuxt"`, `"remix"`, `"sveltekit"`, `"typescript"`, `"javascript"`

The agent uses this to know where to look — e.g. for Next.js it looks in `app/` or `pages/`, for React Router it looks in the route config.

### `sourceDir` (optional, default: `"src"`)

Directory to scan for `data-testid` attributes and component files. Use `"."` for monorepos or projects without a `src/` folder.

## Examples

### Public app (no auth)

```json
{
  "baseUrl": "http://localhost:3000",
  "github": { "owner": "acme", "repo": "marketing-site" },
  "auth": { "strategy": "none" },
  "techStack": ["nextjs", "typescript"]
}
```

### App with form login

```json
{
  "baseUrl": "http://localhost:4000",
  "github": { "owner": "acme", "repo": "dashboard" },
  "auth": {
    "strategy": "form",
    "loginUrl": "/sign-in",
    "emailEnvVar": "QA_TEST_EMAIL",
    "passwordEnvVar": "QA_TEST_PASSWORD"
  },
  "techStack": ["react", "typescript"],
  "sourceDir": "src"
}
```

### App with token auth

```json
{
  "baseUrl": "http://localhost:5173",
  "github": { "owner": "acme", "repo": "internal-tool" },
  "auth": {
    "strategy": "token",
    "notes": "Set localStorage key 'access_token' to the value of env var QA_ACCESS_TOKEN before navigating"
  },
  "techStack": ["vue", "typescript"],
  "sourceDir": "src"
}
```
