
md
# Architecture

## Tech Stack

- **Frontend Framework:** Next.js 14 with App Router
- **UI Library:** React 18
- **Styling:** Tailwind CSS
- **Backend & Database:** Supabase (PostgreSQL)
- **Language:** TypeScript
- **Testing:** Jest
- **Linting:** ESLint

## Project Structure

m8bizz/ ├── app/ # Next.js App Router pages and layouts │ ├── (auth)/ # Auth-related pages │ ├── (dashboard)/ # Dashboard pages │ ├── layout.tsx # Root layout │ └── page.tsx # Home page ├── components/ # Reusable React components │ ├── ui/ # UI components (buttons, modals, etc.) │ └── features/ # Feature-specific components ├── lib/ # Shared utilities and logic │ ├── auth.ts # Authentication helpers │ ├── supabase.ts # Supabase client setup │ └── utils.ts # General utilities ├── public/ # Static assets ├── supabase/ │ └── migrations/ # SQL migrations ├── scripts/ # Node scripts for maintenance ├── .env.example # Environment variables template ├── package.json # Dependencies and scripts └── README.md # Project overview

Code

## Architecture Layers

### 1. **Presentation Layer (UI)**
- Located in `app/` and `components/`
- Next.js pages and React components
- Tailwind CSS styling
- Server components and client components

### 2. **Logic Layer**
- Located in `lib/`
- Authentication helpers
- Supabase client initialization
- Business logic utilities
- API integration

### 3. **Data Layer**
- Supabase backend
- PostgreSQL database
- Real-time subscriptions
- RLS (Row Level Security) policies

## Data Flow

User Input (UI) ↓ React Component (Client/Server) ↓ Lib Functions (Business Logic) ↓ Supabase Client (API calls) ↓ PostgreSQL (Data persistence) ↓ Supabase (Real-time updates) ↓ Component State Update ↓ UI Re-render

Code

## Key Concepts

### Server Components vs Client Components

- **Server Components:** Default in Next.js 14; run on server, better for data fetching
- **Client Components:** Marked with `'use client'`; run in browser, handle interactivity

### Supabase Integration

- **Client-side:** Anon key for public data access
- **Server-side:** Service role key for privileged operations
- **Real-time:** Subscribe to database changes

### Authentication Flow

1. User signs up/logs in via Supabase Auth
2. JWT token stored in browser
3. Token sent with requests to API
4. RLS policies protect data

## Deployment Architecture

GitHub (Source) ↓ Vercel (CI/CD) ↓ Next.js Production Build ↓ Vercel Hosting (Frontend) ↓ Supabase (Backend)

Code

---

For more details, see:
- [Development Guide](Development-Guide) - Coding patterns and standards
- [Database & Supabase](Database-&-Supabase) - Schema and data design
- [Deployment](Deployment) - Production deployment

Please confirm you want Copilot to make this change in the motiv8advisors77/m8bizz repository on the default branch.

Backup and Recovery
Manual Backup
Go to Settings → Backups
Click "Request backup"
Download backup file when ready
Restore from Backup
Go to Settings → Backups
Click "Restore" on a backup
Choose target (creates new project or overwrites)
Performance Tips
Use indexes on frequently queried columns
Paginate large queries with .range(start, end)
Use filters early (before selecting)
Enable RLS to improve security and query optimization
Troubleshooting
Cannot Connect to Supabase
Check .env.local has correct credentials
Verify Supabase project is active
Check IP whitelist in Supabase firewall
RLS Blocking All Queries
Ensure RLS policies are correctly set up
Check auth.uid() is available in auth context
Temporarily disable RLS to debug (use anon key)
Slow Queries
Check if migrations were properly applied
Add indexes to frequently filtered columns
Use .select('*') only when needed; specify columns instead
For more help, see [Troubleshooting](https://github.com/copilot/c/Troubleshooting) or Supabase docs at https://supabase.io/docs

Code