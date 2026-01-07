Folder structure

/app
  /(auth)
    /login
    /signup
  /(app)
    /dashboard
      page.tsx
    /c
      /[chapterId]
        page.tsx
    layout.tsx
  /api
    /... (optional, if you use route handlers)
  layout.tsx
  globals.css

/components
  /ui
    ...shadcn components...
  /layout
    TopBar.tsx
    SplitPane.tsx
  /chapters
    ChapterCanvas.tsx
    ChapterCard.tsx
    ChapterContextMenu.tsx
    ChapterListView.tsx
    Breadcrumbs.tsx
    SearchBar.tsx
  /sources
    SourcesPanel.tsx
    SourceItem.tsx
  /editor
    NotesEditor.tsx
    SummaryEditor.tsx
  /common
    LoadingSpinner.tsx
    EmptyState.tsx
    ErrorBanner.tsx

/lib
  /supabase
    client.ts          (browser client)
    server.ts          (server client helpers)
    middleware.ts      (auth session helpers if needed)
  /db
    repositories
      chapters.repo.ts
      links.repo.ts
      sources.repo.ts
      deleteSessions.repo.ts
    queries
      chapters.queries.ts (optional: shared SQL-like query builders)
  /domain
    /chapters
      chapter.types.ts
      chapter.rules.ts     (title uniqueness checks, invariants)
      dag.ts               (cycle detection utilities)
      breadcrumbs.ts       (path selection, path building)
      deletion.ts          (soft delete, restore logic)
      layout.ts            (reset layout, canvas full calculation)
      sorting.ts           (breadcrumb-path sort key)
  /actions
    chapters.actions.ts     (server actions entrypoints)
    links.actions.ts
    sources.actions.ts
    deletion.actions.ts
    search.actions.ts
  /utils
    debounce.ts
    clamp.ts
    invariant.ts
    ids.ts
  /config
    env.ts

/tests
  /unit
    dag.test.ts
    deletion.test.ts
    layout.test.ts
    breadcrumbs.test.ts
  /e2e
    ...playwright tests...

/types
  supabase.ts (generated types if you use them)