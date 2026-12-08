# Life Compass Pro

A bilingual (Amharic/English) personal planner built with Next.js and Supabase.

## Features
- Email/password sign-up and sign-in
- Per-user cloud data storage protected by Supabase Row Level Security
- Tasks and daily time planning
- Income and expense tracking in ETB
- Goals with progress tracking
- Habit tracking
- Personal journal
- Responsive desktop/mobile layout
- Amharic and English interface

## Setup (accounts are created by you)
1. Create a free Supabase project at https://supabase.com.
2. In Supabase, open **SQL Editor**, paste `supabase/schema.sql`, and run it.
3. In Supabase Project Settings -> API, copy the Project URL and `anon` public key.
4. Copy `.env.example` to `.env.local` and fill in those two values.
5. Install Node.js (18.17+), then run:
   ```bash
   npm install
   npm run dev
   ```
6. Open http://localhost:3000 and create your account.
7. Push this project to a private GitHub repository.
8. Create a free account at https://vercel.com, import the repository, and add the same two environment variables in Vercel Project Settings -> Environment Variables.
9. Deploy. Vercel assigns a `*.vercel.app` URL.

## Important
- The app is not published online by this package alone. You must create the Supabase and Vercel projects and authorize deployment.
- Never share your Supabase password or service-role key. The browser app uses only the public anon key; Row Level Security ensures users can access only their own row.
- For production, enable email confirmation in Supabase Auth and configure your deployed URL under Authentication -> URL Configuration.
- This starter stores the planner's user data in one JSONB row per user. For a larger commercial product, consider normalizing tables, adding export/backup, and implementing stricter validation/audit logging.
