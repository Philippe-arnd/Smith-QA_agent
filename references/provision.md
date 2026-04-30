# Test User Provisioning

Run SQL via `mcp__plugin_supabase_supabase__execute_sql` with project_id `{SUPABASE_PROJECT_ID}`.

## Prerequisites

Read service role key and Supabase URL from `.env.local`:

```bash
grep SUPABASE_SERVICE_ROLE_KEY .env.local | cut -d= -f2-
grep NEXT_PUBLIC_SUPABASE_URL .env.local | cut -d= -f2-
```

Store as `{SERVICE_ROLE_KEY}` and `{SUPABASE_URL}`.

## Step 1: Check if User Exists

```sql
SELECT id FROM auth.users WHERE email = '{TEST_EMAIL}';
```

## If User EXISTS → Reset Data

Customize this SQL block for your project's tables. Delete all user-generated data to reset the test user to a clean state.

```sql
DO $$
DECLARE
  v_user_id UUID;
BEGIN
  SELECT id INTO v_user_id FROM auth.users WHERE email = '{TEST_EMAIL}';
  IF v_user_id IS NULL THEN RETURN; END IF;

  -- Clear foreign key references first
  -- DELETE FROM public.{your_child_table} WHERE parent_id IN
  --   (SELECT id FROM public.{your_parent_table} WHERE user_id = v_user_id);

  -- Delete user data tables (customize for your schema)
  -- DELETE FROM public.{your_table_1} WHERE user_id = v_user_id;
  -- DELETE FROM public.{your_table_2} WHERE user_id = v_user_id;

  -- Reset usage/quota tracking if applicable
  -- UPDATE public.{your_usage_table} SET
  --   credits_used = 0
  -- WHERE user_id = v_user_id;
END $$;
```

## If User Does NOT Exist → Create via Admin API

### A: Create auth user

**Use Admin API — NOT raw SQL.** `crypt()` in raw SQL doesn't hash passwords in the format GoTrue expects, causing "Invalid email or password" errors.

```bash
curl -s -X POST "{SUPABASE_URL}/auth/v1/admin/users" \
  -H "Authorization: Bearer {SERVICE_ROLE_KEY}" \
  -H "apikey: {SERVICE_ROLE_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"email":"{TEST_EMAIL}","password":"{TEST_PASSWORD}","email_confirm":true,"user_metadata":{"full_name":"Playwright QA","email_verified_at":"2025-01-01T00:00:00Z"}}'
```

Capture returned `id` as `{USER_ID}`.

**Password note:** `{TEST_PASSWORD}` intentionally avoids `!`, `\`, `$` and other shell-special characters. The `playwright-cli fill` command escapes these, and they also cause `bad_json` errors in curl. Use only alphanumeric characters if changing.

### B: Create application-specific profile (customize for your schema)

DB triggers may auto-create some records (e.g., `profiles`, `subscriptions`) — check your schema. Only INSERT records that triggers don't create.

```sql
-- Wait ~2s after user creation for triggers to fire
-- INSERT INTO public.{your_profiles_table} (user_id, name)
-- VALUES ('{USER_ID}', 'Playwright Test User')
-- ON CONFLICT (user_id) DO NOTHING;
```

### C: Set up credits/quotas (if applicable)

```sql
-- UPDATE public.{your_usage_table} SET
--   credits_limit = 1000, credits_used = 0
-- WHERE user_id = '{USER_ID}';
```

### D: Verify email_verified_at

If your middleware checks `user.user_metadata.email_verified_at` for email provider users, verify it was set:

```sql
SELECT raw_user_meta_data->>'email_verified_at' as verified_at
FROM auth.users WHERE email = '{TEST_EMAIL}';
```

If NULL:
```sql
UPDATE auth.users
SET raw_user_meta_data = raw_user_meta_data || '{"email_verified_at": "2025-01-01T00:00:00Z"}'::jsonb
WHERE email = '{TEST_EMAIL}';
```

## Verify Provisioning

```sql
SELECT u.id, u.email,
  u.raw_user_meta_data->>'email_verified_at' as verified_at
FROM auth.users u
WHERE u.email = '{TEST_EMAIL}';
```

Expected: email_verified_at set, any required profiles exist.
