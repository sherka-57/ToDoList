# TagList V3 Rework Plan
 
## Instructions for Claude Code
- Work on a new branch, `rework`, created from `V3`.
- Do one phase at a time. Stop after each for review.
- Read the existing code before replacing it. `public/` holds the current app.
- Ask before changing the database or deleting data.
- Never commit `.env`, database files or secret keys.
 
## Goal
Rebuild TagList, a note and to-do app with tags and due dates, with a new interface and a cleaner codebase.
 
## Tech stack
| Area | Choice |
|---|---|
| UI | React with TypeScript |
| Build | Vite |
| Styling | CSS Modules |
| Login and database | Supabase (existing project), called directly from the app |
| Tests | Vitest and React Testing Library |
| CI | GitHub Actions |
| Hosting | Netlify |
 
## Must keep
- Each note is its own card component (`<article>`).
- The due date and timer on each card.
- Tags and tag filtering (several tags selected means a note needs all of them).
- Search across title, text and tags.
- Sign up, sign in, sign out, and create, edit and delete notes.
 
## Design
Reference: `docs/mockup.png`. If it is missing, follow this section.
 
**Screen:** top bar (title, search, sort, theme toggle, account menu), left sidebar (All notes, tags with counts, Archive), main area with a "Take a note" box, then Pinned and Others card grids. On phones the sidebar collapses.
 
**Background:** soft lavender (`#eee8ff`) with a fine dot pattern and faint gold, mint and pink washes. Not a flat color.
 
**Card:**
- White, rounded, soft shadow.
- Colorful gradient header (purple, raspberry or teal) with done checkbox, title, pin button and "⋯" menu (edit, color, archive, delete).
- Body text with "Show more" for long notes. This replaces the card flip.
- Tag chips.
- Footer with the due date, "days left" and a rounded timer bar.
 
**Timer rules:** red (`#ff5555`) fills from the left, the rest is blue (`#57c7ff`).
- 10 or more days left: 0% red.
- 1 to 9 days left: `(10 - days) * 10` percent red.
- Due today or overdue: 100% red.
- No due date: hide the footer.
 
Count days by local calendar date. Do not parse `YYYY-MM-DD` with `new Date(string)`, which reads it as UTC.
 
## Phase 1: Layout (sample data)
- [ ] Set up React, TypeScript and Vite.
- [ ] Define a `Note` type.
- [ ] Build the top bar, tag sidebar, note box and card grid.
- [ ] Add the background and phone layout.
 
**Done when:** the screen matches the design on desktop and phone.
 
## Phase 2: Notecards (sample data)
- [ ] Build the card component with header, body, tags and timer.
- [ ] Add "Show more" and the card menu.
- [ ] Build the create and edit form.
- [ ] Add tag filtering and search.
 
**Done when:** cards, filters and search work on sample data.
 
## Phase 3: New features (sample data)
- [ ] Pinned notes
- [ ] Header color choice
- [ ] Checklists and "done" marking
- [ ] Sort by due date
- [ ] Archive view
- [ ] Undo after delete
- [ ] Dark mode
- [ ] Welcome and sign-in screen
 
**Done when:** every feature works on sample data.
 
## Phase 4: Backend setup
- [ ] Inspect the current `Todos` table and its access policies.
- [ ] Add columns for pinned, color, done, archived and checklist items, with defaults so existing notes keep working.
- [ ] Save schema changes and policies as SQL migration files.
- [ ] Put the Supabase URL and publishable key in environment variables.
 
**Done when:** the new columns exist and existing notes are intact.
 
## Phase 5: Connect
- [ ] Connect sign-in (it should survive a page refresh; remove the sign-out on page close).
- [ ] Connect notes, tags and filters to Supabase.
- [ ] Add loading and error messages. Keep typed text if a save fails.
- [ ] Display note text as plain text, never as raw HTML.
- [ ] Confirm with two test accounts that neither can access the other's notes.
- [ ] Add tests for timer rules, filtering, search and saving, run by GitHub Actions.
 
**Done when:** the app works with real data and tests pass.
 
## Phase 6: Deployment
- [ ] Set Netlify's build command to `npm run build` and publish folder to `dist`.
- [ ] Add the environment variables in Netlify.
- [ ] Remove old code, `.env` and `db/todos.db` from the repository.
- [ ] Test the deploy preview on desktop and phone.
- [ ] Rewrite the README with screenshots and run steps.
- [ ] Merge and confirm the live site.
 
**Done when:** the live site runs the new version and the README matches it.
 
