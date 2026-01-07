Tech Stack

Core stack

Next.js (App Router) + TypeScript

Tailwind CSS

shadcn/ui (Radix-based components)

Backend / Auth / Database

Supabase (Postgres + Auth + Storage optional)

Row Level Security (RLS) on all tables (mandatory for multi-user correctness)

Supabase CLI for local dev + migrations

Data validation + forms

Zod (validate inputs in server actions)

(Optional but nice) React Hook Form + @hookform/resolvers/zod for forms like login/signup/rename dialogs

Dragging (fixed canvas, free placement)

react-rnd (simple “drag anywhere, store x/y”)

Great fit for your left-pane canvas and position persistence.

State + fetching

Start with Server Actions + router.refresh() (simple and very “Next-native”)

(Optional later if you feel pain) TanStack Query for client caching/optimistic updates on canvas drag & autosave

Testing (hireable, practical)

Vitest for unit tests (perfect for /lib/domain/**)

Playwright for E2E (login → create chapter → drag → search → delete → restore)

Code quality / workflow

ESLint + Prettier

lint-staged + Husky (format/lint on commit)

GitHub Actions CI: typecheck + unit + e2e (at least unit initially)

Deployment

Vercel for Next.js

Supabase hosted for DB/Auth