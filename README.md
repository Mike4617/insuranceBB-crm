
# Insurance CRM — Clean Vercel-Ready Starter

This is a **cleaned** project with the correct folder structure for Vercel.

## What’s included
- Next.js 14 app in `src/` with `pages/`
- Prisma schema at `prisma/schema.prisma`
- NextAuth credentials provider at `src/pages/api/auth/[...nextauth].ts`
- Path alias configured: `@/*` → `src/*`
- Seed script with Admin & Producer users

## One-time local init (to prep your DB)
1) Copy env: `cp .env.example .env` and set `DATABASE_URL` and `NEXTAUTH_SECRET`
2) Install: `npm i`
3) Create tables: `npx prisma db push`
4) Seed: `npm run seed`
5) Run dev: `npm run dev` → http://localhost:3000

## Vercel settings
- Env vars (Production & Build/Runtime):
  - `DATABASE_URL` = your Neon/Supabase URL
  - `NEXTAUTH_SECRET` = a long random string
  - (optional) `NEXTAUTH_URL` = your site URL
- Build command (optional but helpful): `npx prisma generate && next build`

Then **Deploy**.
