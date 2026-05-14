
md
# Authentication

## Overview

M8 Business Suite uses **Supabase Authentication** for user management. Supabase handles:

- Sign up / Sign in
- Email verification
- Password reset
- Session management
- Multi-factor authentication (optional)

## Authentication Flow

User → Sign In/Up → Supabase Auth → JWT Token → Browser Storage → API Requests

Code

### Step-by-Step

1. User submits email and password
2. Supabase Auth validates credentials
3. JWT token issued to client
4. Token stored in browser (via Supabase client)
5. Token included in all subsequent API requests
6. Server validates token and checks RLS policies

## Setting Up Authentication

### 1. Enable Auth in Supabase

1. Go to **Authentication** → **Providers** in Supabase dashboard
2. Ensure "Email" provider is enabled
3. Configure email templates if needed

### 2. Auth Configuration

Located in `lib/auth.ts`:

```typescript
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);

export const signUp = async (email: string, password: string) => {
  return supabase.auth.signUp({ email, password });
};

export const signIn = async (email: string, password: string) => {
  return supabase.auth.signIn({ email, password });
};

export const signOut = async () => {
  return supabase.auth.signOut();
};