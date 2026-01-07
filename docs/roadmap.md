roadmap.md

Phase 0 — Repository & Tooling Foundation

Goal: A clean, professional project setup.

Tasks

Initialize Next.js (App Router, TypeScript)

Configure Tailwind CSS

Install and configure shadcn/ui

Add ESLint + Prettier

Add /lib/config/env.ts for environment validation

Create base layouts:

root layout

(auth) layout

(app) layout

Verify folder structure matches intended architecture

Exit Criteria

App runs locally

Layouts render correctly

Linting passes

No business logic yet

Phase 1 — Supabase Foundation (Auth + Database Skeleton)

Goal: Secure backend foundation with real-world patterns.

Tasks

Create Supabase project

Install Supabase CLI

Define initial tables:

chapters

chapter_links

sources

delete_sessions

Add user_id to all tables

Implement Row Level Security (RLS) policies

Create Supabase server + browser clients

Build login and signup pages

Ensure auth session persists across refresh

Exit Criteria

Users can sign up and log in

Data is isolated per user

DB schema matches spec

Phase 2 — Core Navigation: Chapters & Links

Goal: Create and navigate chapters.

Tasks

Dashboard page renders:

fixed left canvas (empty state)

Implement “Create Chapter” from dashboard canvas

Enforce globally unique chapter titles per user

Create Dashboard → Chapter link on creation

Implement chapter page route /c/[chapterId]

Load children for current parent context

Click chapter card navigates to its page

Exit Criteria

You can create a chapter on the dashboard

Clicking a chapter navigates correctly

URL routing works reliably

Phase 3 — Canvas Drag & Spatial Persistence

Goal: Freeform spatial organization.

Tasks

Implement ChapterCanvas using react-rnd

Store posX / posY on chapter_links

Clamp positions to canvas bounds

Prevent perfect overlap (allow partial overlap)

Implement Reset Layout logic (alphabetical, bottom → top)

Detect and display “Canvas Full” state

Add unit tests for layout logic

Exit Criteria

Drag positions persist after reload

Reset layout behaves exactly as specified

Canvas Full is detected correctly

Phase 4 — Notes, Summary, Sources (Autosave)

Goal: Core content editing works reliably.

Tasks

Implement Notes editor with debounced autosave

Implement Summary editor with debounced autosave

Implement Sources panel (URL + text)

Add placeholders for empty states

Ensure edits persist correctly across navigation

Exit Criteria

Notes, summaries, and sources save automatically

Reloading restores content correctly

Phase 5 — Search (Title-Only, Keyboard-First)

Goal: Fast global navigation.

Tasks

Add SearchBar to TopBar

Implement server action: title-only search (limit 4)

Show suggestions as user types

Implement keyboard navigation:

Tab → focus

Arrow keys → move

Enter → navigate

Navigate to chapter page on selection

Exit Criteria

Searching chapter titles works instantly

Keyboard navigation behaves like a browser omnibox

Phase 6 — Chapter List View (Dashboard)

Goal: Global overview and navigation.

Tasks

Implement scrollable list view on Dashboard (bottom-right)

Default view: “All Chapters”

Generate breadcrumb paths per parent

Show chapters multiple times if they have multiple parents

Sort list alphabetically by breadcrumb path

Clicking a row navigates correctly

Exit Criteria

List view reflects full structure accurately

Sorting matches spec exactly

Phase 7 — Deletion, Trash, Restore (Critical Logic)

Goal: Safe, reversible deletion with shared chapters.

Tasks

Implement soft delete via delete sessions

Apply cascading rules:

delete subtree links

delete chapters only if orphaned

Implement restore session logic

Implement hard delete from Trash

Add unit tests for delete/restore scenarios

Exit Criteria

Deleting a parent removes only its subtree

Shared chapters remain under other parents

Restore fully reverses deletion

Phase 8 — Testing & Portfolio Polish

Goal: Confidence, correctness, and professionalism.

Tasks

Unit tests for:

DAG cycle prevention

deletion/orphan logic

layout reset + fullness

breadcrumb sorting

Playwright E2E tests:

signup

create chapters

drag canvas

search

delete and restore

Fix UX rough edges

Clean up TODOs

Exit Criteria

Tests pass consistently

App is demo-ready

Codebase is readable and defensible in interviews