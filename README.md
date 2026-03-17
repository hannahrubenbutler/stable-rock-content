# Stable Rock Content Tracker

Internal content management hub for Stable Rock, built for coordination between the client team and Archway Digital.

## Tech Stack

- **Frontend**: React 18 + TypeScript, Vite
- **Styling**: Tailwind CSS + shadcn/ui (Radix primitives)
- **Backend**: Supabase (Postgres, Auth, Storage, Edge Functions)
- **Data Fetching**: TanStack React Query
- **Testing**: Vitest (unit), Playwright (e2e)

## Features

- **Dashboard** -- at-a-glance stats, weekly schedule, and action items
- **Content requests** -- clients submit requests specifying service line, content type, priority, and timeline
- **Review workflow** -- creative preview with approve / request-changes flow
- **Admin panel** -- user management (invite, role assignment, deactivation)
- **File attachments** -- upload and preview images, PDFs, and documents per request
- **Comments** -- per-request thread with unread indicators
- **Asset tracking** -- track blocking/waiting assets per request

## Getting Started

### Prerequisites

- Node.js 18+
- A Supabase project with the required schema (see `supabase/migrations/`)

### Setup

```bash
# Install dependencies
npm install

# Copy environment template and fill in your Supabase credentials
cp .env.example .env

# Start dev server
npm run dev
```

### Environment Variables

| Variable | Description |
|---|---|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase anon/public key |
| `VITE_SUPABASE_PROJECT_ID` | Supabase project ID |

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview production build |
| `npm run test` | Run Vitest unit tests |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run lint` | Run ESLint |

## Project Structure

```
src/
  components/       # UI components
    dashboard/      # Dashboard sub-components
    ui/             # shadcn/ui primitives
  hooks/            # Custom React hooks (useAuth, useData)
  integrations/     # Supabase client & generated types
  lib/              # Constants, utilities, shared styles
  pages/            # Route-level page components
  test/             # Test utilities
supabase/
  functions/        # Supabase Edge Functions
  migrations/       # Database migrations
```

## Roles

- **Admin** (Archway Digital) -- full CRUD on requests, stage management, user admin, creative uploads
- **Client** (Stable Rock team) -- submit requests, review/approve creatives, comment, upload files
