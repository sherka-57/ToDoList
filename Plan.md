# TagList Upgrade Plan
 
Base branch: `V3`. Stack: HTML, CSS, vanilla JavaScript, Supabase (auth and database), Netlify.
 
## Rules for Claude Code
- Do one stage at a time, on its own branch. Stop after each stage for review.
- Explain each change before making it.
- Keep the current stack and visual style. No framework rewrite.
- Never commit `.env`, database files or secret keys.
- Ask before changing the database schema or deleting data.
- The findings here come from reading the code, not running it. Confirm each one before fixing it.
 
## Feature summary
**Added:** error and loading messages, sign-in prompt, delete confirmation, "done" checkbox, sort by due date, mobile layout, tests.
 
**Removed:** automatic sign-out on close or refresh, unused server code, committed `.env` and database files.
 
**Kept:** sign up and sign in, create/edit/delete notes, tags, tag filtering, search, due-date colors.
 
## Stage 0: Setup
- [ ] Tag the current `V3` as `v1-original`.
- [ ] Run the app locally with `netlify dev`.
- [ ] Record what works and what is broken today.
- [ ] Set up a separate Supabase project (or at least test accounts) for development.
 
**Done when:** the current app runs locally.
 
## Stage 1: Security
- [ ] Check that Row Level Security is on for `Todos`.
- [ ] Add or fix policies so select, insert, update and delete require `auth.uid() = user_id`.
- [ ] Save the schema and policies as SQL files in the repo.
- [ ] Stop inserting titles, descriptions and tags as HTML. Use `textContent`, including in search highlighting.
- [ ] Keep line breaks with CSS (`white-space: pre-wrap`).
 
**Done when:** a second test account cannot read or change the first one's notes, and typed HTML shows as plain text.
 
## Stage 2: Reliability
- [ ] Clear the form only after a save succeeds.
- [ ] Show save, load, delete and sign-in errors on screen.
- [ ] Disable buttons while a request is running.
- [ ] Say which field is missing instead of doing nothing.
- [ ] Ask for confirmation before deleting.
- [ ] Remove the `beforeunload` sign-out. Decide whether a login should survive closing the tab (`localStorage`) or not (`sessionStorage`, current).
- [ ] After sign-up, show the signed-in view only if a session exists. Otherwise tell the user to confirm their email.
- [ ] Fix due dates being treated as UTC, which marks notes overdue too early in US time zones.
 
**Done when:** a save with the network off keeps the typed text and shows an error.
 
## Stage 3: Cleanup
- [ ] Delete `functions/` after checking that Netlify is not using it.
- [ ] Delete unused Supabase client files and keep one.
- [ ] Remove duplicate and unused code in `script.js` (such as the extra card-building code in the save handler).
- [ ] Split `script.js` into modules: auth, data, rendering, filters.
- [ ] Remove `.env` and `db/todos.db` from Git and check `.gitignore`.
- [ ] Remove unused packages and fix the scripts in `package.json`.
 
**Done when:** the app behaves the same with less code.
 
## Stage 4: Tests
- [ ] Test due-date logic, tag formatting, search and filtering.
- [ ] Test create, edit and delete, including failures.
- [ ] Run tests automatically with GitHub Actions.
 
**Done when:** tests pass on every push.
 
## Stage 5: Features and design
- [ ] Add a "done" checkbox (needs a new `completed` column).
- [ ] Add sorting by due date.
- [ ] Add a sign-in prompt to the logged-out screen.
- [ ] Add an empty state for users with no notes.
- [ ] Rename "Send" to "Add note", and show "Save changes" plus "Cancel" while editing.
- [ ] Stop the expand button covering text.
- [ ] Hide the empty footer on notes with no due date.
- [ ] Shrink the tag panel and make the layout work on phones.
 
**Done when:** every feature works on desktop and phone widths.
 
## Stage 6: Release
- [ ] Rewrite the README to match the real setup, with screenshots and run steps.
- [ ] Check the Netlify deploy preview.
- [ ] Merge into the branch Netlify deploys from, and make it easy to find from `main`.
- [ ] Test the live site with a test account.
 
**Done when:** the live site and README match.
