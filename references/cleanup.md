# Test User Cleanup

Run via `mcp__plugin_supabase_supabase__execute_sql` with project_id `{SUPABASE_PROJECT_ID}`.

Customize this SQL block for your project's tables. Delete in dependency order (children before parents).

```sql
DO $$
DECLARE
  v_user_id UUID;
BEGIN
  SELECT id INTO v_user_id FROM auth.users WHERE email = '{TEST_EMAIL}';
  IF v_user_id IS NULL THEN RETURN; END IF;

  -- Clear foreign key references first
  -- UPDATE public.{table_a} SET {fk_column} = NULL
  --   WHERE user_id = v_user_id AND {fk_column} IS NOT NULL;

  -- Delete child tables first (those with foreign keys to other user tables)
  -- DELETE FROM public.{child_table} WHERE parent_id IN
  --   (SELECT id FROM public.{parent_table} WHERE user_id = v_user_id);

  -- Delete main user data tables
  -- DELETE FROM public.{your_table_1} WHERE user_id = v_user_id;
  -- DELETE FROM public.{your_table_2} WHERE user_id = v_user_id;

  -- Delete user profile/settings tables
  -- DELETE FROM public.{your_profiles_table} WHERE user_id = v_user_id;

  -- Delete auth records (always needed for Supabase)
  DELETE FROM auth.identities WHERE user_id = v_user_id;
  DELETE FROM auth.users WHERE id = v_user_id;
END $$;
```
