---
name: ship-a-change
description: Take a feature request, bug or list of product findings from request to a verified, reviewable pull request - scope it, read the code, implement in small commits with tests, check it in the running app, and write the PR. Use when asked to implement, fix, build or ship a change in a codebase.
---

# Ship a change

A repeatable loop for turning a request into a pull request someone can review and merge with confidence.

## 1. Pin down the change

- Restate the request as the outcome the user wants, not the step they named ("clients can browse before giving their ID", not "move the CPF field").
- If the request is a list (for example the ranked fixes from a user journey simulation), split it into one change per item and decide which ones belong in the same PR. Small, related items can share a PR; anything touching money, auth, legal text or data migrations gets its own.
- If a requirement is ambiguous, pick the most likely reading, write it down in the PR description, and continue.

## 2. Read before writing

- Find the repo's own rules first: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, the test and lint commands in the package or build files.
- Locate every place the change touches: the screen or handler, its tests, shared state, API contracts, copy and translations, and anything that gates navigation to it.
- Look for an existing pattern that already does something similar, and follow it instead of inventing a new one.

## 3. Implement in small steps

- Work on a branch named for the outcome (`feat/browse-before-id`, `fix/date-format-ddmmyyyy`).
- Change one thing at a time and keep each commit buildable.
- Update or add tests next to the code you change: one test that would have failed before the change, plus the edge cases you thought about.
- Keep user-facing copy in the product's language and register; don't introduce internal jargon into the UI.
- Don't widen scope. Note unrelated problems you find and leave them for a follow-up.

## 4. Verify

- Run the type checker, linter and the tests for the area you changed. When something fails, re-run only what failed while you fix it; run the full suite once at the end.
- Run the app and walk the changed flow as a user would. Take a screenshot or short recording of the before and after when the change is visible.
- For server changes, exercise the endpoint with a real request, including one invalid input.

## 5. Open the pull request

Use the repo's PR template if it has one. Otherwise:

- **What changed and why**, in two or three sentences, linking the request or the finding it came from.
- **How it was verified**: commands run and their results, screenshots.
- **Risks and follow-ups**: what a reviewer should look at hardest, and what was deliberately left out.

Keep the PR small enough to review in one sitting. If it grew, split it.

## 6. Drive it to merge

Watch CI and review comments. Fix failures at their cause: never skip or delete a test to get a green check. Reply to each review comment with what changed, or why it didn't.
