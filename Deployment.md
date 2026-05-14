wiki/Deployment.md

md
# Deployment

## Overview

M8 Business Suite is deployed on **Vercel** with a **Supabase** backend.

Live application: https://m8b.vercel.app

## Pre-Deployment Checklist

Before deploying to production:

- [ ] All tests passing: `npm test`
- [ ] No ESLint errors: `npm run lint`
- [ ] Build successful: `npm run build`
- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] Security review completed
- [ ] Performance testing done

## Deployment to Vercel

### Prerequisites

- Vercel account (sign up at https://vercel.com)
- GitHub repository connected
- Environment variables configured in Vercel dashboard

### Initial Setup

1. Go to https://vercel.com/dashboard
2. Click "Add New..." → "Project"
3. Select your GitHub repository
4. Configure environment variables
5. Click "Deploy"

### Environment Variables

Add the following to Vercel dashboard:

NEXT_PUBLIC_SUPABASE_URL=your_supabase_url NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key SUPABASE_SERVICE_ROLE_KEY=your_service_role_key NEXT_PUBLIC_SITE_URL=https://m8b.vercel.app/

Code

**Never commit `.env.local` to GitHub.**

### Automatic Deployments

Vercel automatically deploys on every push to `main` branch.

### Manual Deployment

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
Database Migrations in Production
Before Deploying
Apply any new migrations to production database:

bash
# Using Supabase CLI
supabase link --project-ref YOUR_PROD_PROJECT_ID
supabase migration up
Or manually via Supabase dashboard:

Go to SQL Editor
Create new query
Paste migration SQL
Execute
Zero-Downtime Deployments
Best practices for safe migrations:

Add column before changing code to use it
Remove code references before dropping columns
Test migrations on staging first
Backup production before major changes
Staging Environment
Create Staging Project
For testing before production:

Create new Supabase project for staging
Set up staging branch on Vercel
Deploy to staging first:
bash
# Deploy to staging
vercel deploy --confirm
Test thoroughly
Promote to production
Monitoring & Logs
Vercel Logs
View real-time logs in Vercel dashboard:

Go to Deployments
Click deployment
View Logs
Or via CLI:

bash
vercel logs
Error Tracking
Monitor errors in Vercel dashboard:

Go to Monitoring → Errors
View error stack traces
Filter by date range
Performance Analytics
Check Vercel Analytics:

Go to Analytics
View:
Page load times
CLS (Cumulative Layout Shift)
FID (First Input Delay)
LCP (Largest Contentful Paint)
Rollback
If something goes wrong:

Rollback in Vercel
Go to Deployments
Find previous working deployment
Click "Promote to Production"
Rollback Database
Restore Supabase backup:

Go to Settings → Backups
Click "Restore" on previous backup
Confirm (this creates new project or overwrites)
Custom Domain
Configure Custom Domain
Go to Vercel project settings
Go to Domains
Add custom domain
Update DNS records (provided by Vercel)
Wait for DNS propagation (up to 48 hours)
SSL/HTTPS
Vercel automatically provides SSL certificates.

All deployments include HTTPS
Auto-renewal of certificates
No additional configuration needed
Performance Optimization
Bundle Size
Check bundle size:

bash
npm run build
Look for warnings about large chunks.

Image Optimization
Use Next.js <Image> component:

TypeScript
import Image from 'next/image';

<Image
  src="/logo.png"
  alt="Logo"
  width={200}
  height={100}
/>
Caching Strategy
Configure Next.js caching:

TypeScript
// next.config.js
module.exports = {
  headers: async () => {
    return [
      {
        source: '/api/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=60'
          }
        ]
      }
    ];
  }
};
Environment-Specific Configuration
Development
bash
npm run dev
Uses .env.local with local Supabase project.

Staging
Deployed to staging subdomain with staging Supabase.

Production
Deployed to https://m8b.vercel.app/ with production Supabase.

Monitoring & Alerts
Uptime Monitoring
Set up uptime checks in Vercel:

Go to project settings
Enable monitoring
Set alert email
Error Alerts
Configure email alerts for deployment failures.

Security Best Practices
Rotate secrets regularly
Use service role key only on server-side
Enable 2FA on GitHub and Vercel accounts
Review RLS policies before deploying
Audit database access regularly
Monitor audit logs for suspicious activity
Troubleshooting
Deployment Fails
Check build logs in Vercel dashboard
Verify environment variables are set
Check for lint errors: npm run lint
Ensure all dependencies are installed
Application Crashes After Deploy
Check Vercel logs
Review recent changes
Rollback to previous deployment
Fix issue locally and redeploy
Database Connection Issues
Verify NEXT_PUBLIC_SUPABASE_URL is correct
Check Supabase project is active
Verify IP is whitelisted (if needed)
Test connection locally first
For help, see [Troubleshooting](https://github.com/copilot/c/Troubleshooting) or contact Vercel support.

Code