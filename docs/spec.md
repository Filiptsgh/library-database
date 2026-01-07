spec.md

Project Name

(Working title) Knowledge Chapters

1. Purpose & Vision

This application is a personal knowledge system built around Chapters.
A Chapter represents a unique concept or topic and can appear in multiple contexts without duplication.

The app is designed to help users:

break complex subjects into smaller parts,

navigate knowledge structurally and intentionally,

collect notes and sources,

synthesize understanding over time.

The system prioritizes:

clarity of navigation,

structural consistency,

automatic persistence,

deep nesting without visual clutter.

2. Core Concepts
2.1 Chapter

A Chapter is a unique, reusable knowledge unit.

Properties:

Each Chapter has a globally unique title.

Each Chapter has exactly one page.

A Chapter may have zero or more parents.

A Chapter may have zero or more children.

Chapters cannot form cycles (no Chapter can be its own ancestor or descendant).

A Chapter does not store its position or ordering directly.
Positioning and ordering are contextual and belong to relationships (see Chapter Links).

2.2 Chapter Links (Hierarchy Model)

The hierarchy is not a tree, but a directed acyclic graph (DAG).

A Chapter Link represents:

“Chapter B appears under Chapter A.”

Chapter Links enable:

multiple parents,

per-parent layout,

drag-based organization,

future backlinks.

Each Chapter Link includes:

parentId

childId

posX (normalized 0–1)

posY (normalized 0–1)

deletedAt (for soft deletion)

deleteSessionId (optional, for restore grouping)

2.3 Dashboard

The Dashboard is the entry page of the app.

It is not a Chapter.

It has its own layout template.

Chapters directly linked from the Dashboard are considered Level 1 Chapters.

The Dashboard functions as the root context for navigation and creation.

3. Chapter Levels

Chapter Levels are derived structurally, not semantically.

Level 1: Chapters directly under Dashboard

Level 2: Children of Level 1 Chapters

Level 3: Children of Level 2 Chapters

…

All Chapters: Every Chapter regardless of depth

Chapter Levels are used only for browsing and filtering, not for meaning.

4. Page Templates

There are two page templates:

Dashboard Template

Chapter Template

5. Global Top Bar

Appears on all pages.

5.1 Search Bar

Positioned at the top, above breadcrumbs.

Keyboard shortcut:

Tab focuses the search bar.

Arrow Up / Down navigates suggestions.

Enter navigates to selected Chapter.

Search behavior:

Searches Chapter titles only.

Case-insensitive.

Shows up to 4 suggestions.

Suggestions navigate directly to the Chapter page.

No search of notes, summaries, or sources in v1.

5.2 Breadcrumbs

Displayed below the search bar on Chapter pages only.

Shows one valid path to the current Chapter.

Example:

Dashboard → Mathematics → Algebra → Linear Algebra


Each segment is clickable.

Breadcrumb paths must never contain cycles.

If a Chapter has multiple parents, one path is chosen deterministically (e.g. first-created link).

6. Chapter Template Layout

All Chapter pages share the same layout.

6.1 Left Pane: Chapter Canvas
Purpose

To represent local structure visually and spatially.

Canvas Properties

Fixed-size, non-scrollable.

Represents a bounded 2D space.

Chapters are displayed as draggable cards.

Positions persist per parent via Chapter Links.

Interactions

Left-click empty space → context menu:

Create Chapter

Right-click chapter card → context menu:

Rename Chapter

Left-click chapter card → navigate to Chapter page

Left-click + hold → drag card

Dragging Rules

Cards can be dropped anywhere inside the canvas.

Positions are clamped to remain within bounds.

Perfect overlap is disallowed.

Partial overlap (including ~50%) is allowed.

No snapping or automatic alignment.

No scrolling or panning.

Layout Reset

A “Reset layout” action is available.

Reset behavior:

Cards sorted alphabetically by Chapter title.

Placement order:

left → right

bottom → top

Cards placed adjacent with small spacing.

Crowding rules:

If spacing reaches zero, overlap is allowed.

If overlap reaches ~50% between adjacent cards:

Canvas is marked Full

Layout still applies

UI shows subtle “Canvas Full” indicator

6.2 Right Pane (Split Vertically)
Top Right: Notes

Free-form text.

Intended for drafts, rough thoughts, and exploration.

Auto-saved continuously.

Shows placeholder text when empty.

Bottom Right: Sources

Structured list of references.

Each source is either:

URL

Plain text

Auto-saved.

Shows placeholder text when empty.

6.3 Bottom Section: Summary

Long-form text area.

Vertically scrollable.

Infinite height.

Intended for synthesis and distilled understanding.

Auto-saved.

Shows placeholder text when empty.

7. Dashboard Template

The Dashboard has:

Global top bar (search)

Left pane: Chapter Canvas (Level 1 Chapters)

Right pane bottom: Chapter List View

No Sources section

Optional dashboard notes (future)

8. Chapter List View (Dashboard Only)
Purpose

Provide global navigation independent of spatial layout.

Behavior

Scrollable list area (does not fill entire screen).

Default mode: All Chapters.

View Modes

Chapters (Level 1)

Chapters (Level 2)

Chapters (Level 3)

All Chapters

Sorting

Alphabetical by breadcrumb path, not by depth.

Example:

Mathematics / Topology

Physics / Mechanics

Because “Mathematics” comes before “Physics”, Topology appears before Mechanics.

List Items

Display Chapter title.

Display breadcrumb path.

Each item is clickable and navigates to the Chapter.

Chapters with multiple parents may appear multiple times (once per path).

9. Deletion & Restoration
9.1 Soft Delete

Deleting a Chapter performs a soft delete.

The deletion applies to:

the Chapter

all descendant Chapters reachable through that parent

Chapters with other non-deleted parents remain accessible there.

Deletions are grouped by a Delete Session.

9.2 Restore

Restoring a deleted Chapter restores:

the Chapter

all Chapters and links deleted in the same session

Shared Chapters are restored only where they were deleted.

9.3 Hard Delete

Hard delete (from Trash) permanently removes:

Chapters

Links

Same cascading rules as soft delete.

9.4 Link Removal

Removing a Chapter from a parent removes the link only.

The Chapter is deleted only if it has no remaining parents.

10. Constraints & Rules

Chapter titles must be globally unique.

Cycles are forbidden.

Chapters cannot be their own ancestor or descendant.

All changes are auto-saved.

No manual “Save” actions exist.

11. Data Model (Conceptual)
Chapters

id

title (unique)

notes

summary

createdAt

updatedAt

deletedAt

ChapterLinks

parentId

childId

posX

posY

deletedAt

deleteSessionId

Sources

id

chapterId

type

value

createdAt

12. Non-Goals (v1)

Collaboration

Permissions

Graph visualization

Tagging

Full-text search

Version history

Offline sync

13. Future-Friendly Design Decisions

This design intentionally supports future additions:

Backlinks (via ChapterLinks)

Tags

Search expansion

Templates

Export

Keyboard-first navigation

14. Success Criteria

The app is successful if a user can:

Create deeply nested, reusable Chapters

Navigate confidently using search, breadcrumbs, and lists

Organize knowledge spatially and structurally

Restore mistakes without data loss

Think without worrying about saving or formatting