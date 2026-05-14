wiki/Troubleshooting.md

md
# Troubleshooting

## Common Issues & Solutions

### Installation & Setup Issues

#### Port 3000 Already in Use

**Error:** `Error: listen EADDRINUSE: address already in use :::3000`

**Solutions:**

```bash
# Run on different port
npm run dev -- -p 3001

# Kill process using port 3000
# macOS/Linux
lsof -ti:3000 | xargs kill -9

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
npm install Fails
Error: npm ERR! code ERESOLVE

Solutions:

bash
# Clear npm cache
npm cache clean --force

# Remove node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install

# Or use legacy peer deps flag
npm install --legacy-peer-deps
Missing .env.local
Error: Error: NEXT_PUBLIC_SUPABASE_URL is not defined

Solution:

bash
cp .env.example .env.local
# Fill in Supabase credentials
Supabase Connection Issues
Cannot Connect to Supabase
Error: Error: Failed to fetch from Supabase

Checklist:

 .env.local has correct NEXT_PUBLIC_SUPABASE_URL
 .env.local has correct NEXT_PUBLIC_SUPABASE_ANON_KEY
 Supabase project is active (not paused)
 Internet connection is working
 Firewall isn't blocking connection
Solution:

bash
# Test connection manually
curl https://YOUR_SUPABASE_URL/rest/v1/

# Should return 404 (expected since no route specified)
Database Queries Return Empty Results
Error: data is empty array

Possible causes:

Data doesn't exist - Check Supabase Table Editor
RLS policies blocking access - Check policies are correct
Wrong table name - Verify spelling
Query filter too restrictive - Check .where() conditions
Debug:

TypeScript
// Log query and results
const { data, error } = await supabase
  .from('tasks')
  .select('*');

console.log('Data:', data);
console.log('Error:', error);

if (error) {
  console.error('RLS policy issue:', error.message);
}
RLS Policy Denying Access
Error: new row violates row-level security policy

Solution:

Go to Supabase dashboard → Authentication → Policies
Check RLS policy for table
Verify policy allows SELECT, INSERT, etc.
Ensure auth.uid() matches user ID in policy
Debug tip: Temporarily disable RLS to test

Authentication Issues
User Can't Sign In
Error: Invalid login credentials

Checklist:

 Email address is correct
 Password is correct
 Email is verified (if required)
 User exists in Supabase Users table
 User account not disabled
Solution:

bash
# Check users in Supabase dashboard
# Go to Authentication → Users
# Verify user exists and is active
Session Lost After Page Refresh
Error: User logged out unexpectedly

Possible causes:

JWT token expired
Browser cookies disabled
Supabase client not initialized correctly
Solution:

TypeScript
// Ensure Supabase session is restored
import { useEffect, useState } from 'react';
import supabase from '@/lib/supabase';

export function useAuth() {
  const [session, setSession] = useState(null);

  useEffect(() => {
    // Get current session
    supabase.auth.getSession().then(({ data }) => {
      setSession(data.session);
    });

    // Listen for auth changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setSession(session);
      }
    );

    return () => subscription.unsubscribe();
  }, []);

  return session;
}
Build & Deployment Issues
Build Fails with TypeScript Errors
Error: error TS2345: Argument of type X is not assignable to type Y

Solution:

Read error message carefully - notes exact line
Fix type annotation:
TypeScript
// ✅ Correct
const value: string = "hello";

// ❌ Wrong
const value: number = "hello";
Rebuild: npm run build
Build Succeeds Locally but Fails on Vercel
Possible causes:

Environment variables not set in Vercel
Different Node.js version
Dependency version mismatch
Solutions:

Check Vercel environment variables match .env.local
Lock Node.js version:
Code
// vercel.json
{
  "nodeVersion": "18.x"
}
Install exact versions:
bash
npm ci
Deployment Works but App Crashes
Error: Blank page or error in browser

Debug:

Check Vercel logs: vercel logs
Check browser console for errors (F12)
Check Supabase logs
Try rolling back to previous deployment
bash
# Rollback via CLI
vercel rollback
Performance Issues
Slow Page Load
Possible causes:

Large bundle size
Unoptimized images
Slow Supabase queries
Missing caching
Solutions:

bash
# Check bundle size
npm run build

# Analyze bundle
npm install --save-dev webpack-bundle-analyzer
Use Next.js <Image> for images:

TypeScript
import Image from 'next/image';

<Image
  src="/image.jpg"
  alt="Description"
  width={400}
  height={300}
  priority={true} // For above-the-fold images
/>
Slow Queries
Optimize Supabase queries:

TypeScript
// ❌ Slow - fetches all columns
const { data } = await supabase
  .from('tasks')
  .select('*');

// ✅ Fast - only needed columns
const { data } = await supabase
  .from('tasks')
  .select('id, title, status');

// ✅ Fast - with filtering
const { data } = await supabase
  .from('tasks')
  .select('id, title')
  .eq('user_id', userId)
  .order('created_at', { ascending: false })
  .limit(10);
Testing Issues
Tests Fail Locally but Pass in CI
Possible causes:

Timing issues in async tests
Mock data different in CI
Environment variables not set
Solutions:

TypeScript
// Increase timeout for slow tests
jest.setTimeout(10000);

// Wait for async operations
it('should load data', async () => {
  render(<Component />);
  const element = await screen.findByText('Loaded', {}, { timeout: 5000 });
  expect(element).toBeInTheDocument();
});
Mock Not Working
Issue: Real API called instead of mock

TypeScript
// ❌ Wrong - mock doesn't work in this position
import supabase from '@/lib/supabase';
jest.mock('@/lib/supabase');

// ✅ Correct - mock before import
jest.mock('@/lib/supabase');
import supabase from '@/lib/supabase';
Debug Tips
Enable Verbose Logging
TypeScript
// Supabase debug mode
const supabase = createClient(url, key, {
  auth: {
    debug: true
  }
});
Check Network Requests
Open browser DevTools (F12)
Go to Network tab
Look for failed requests
Check request/response headers
Test in Incognito Mode
Eliminates browser cache issues:

Code
Ctrl+Shift+N (Windows/Linux)
Cmd+Shift+N (macOS)
Clear Browser Cache
Code
DevTools → Application → Clear storage → Clear all
FAQ
Q: How do I reset my Supabase database?
A: In Supabase dashboard → Settings → Reset Project. This drops all data and resets schema.

Q: How do I export my data?
A:

Go to Settings → Backups
Click Download on a backup
Or use SQL query to export specific tables
Q: Can I use environment variables in the browser?
A: Only if prefixed with NEXT_PUBLIC_. Never expose secrets to browser.

Q: How do I debug RLS policies?
A:

Temporarily disable RLS
Test query
Check policy syntax
Re-enable RLS
Q: How do I see Supabase logs?
A: Go to Project → Logs → Choose log type (API, Auth, Database, etc.)

Getting Help
If you can't find a solution:

Search existing issues: https://github.com/motiv8advisors77/m8bizz/issues
Check documentation: See [Home](https://github.com/copilot/c/Home) page
Open a new issue with:
Error message (full stack trace)
Steps to reproduce
Environment info (Node version, OS)
Screenshot if applicable
Last updated: 2026-05-14

Code