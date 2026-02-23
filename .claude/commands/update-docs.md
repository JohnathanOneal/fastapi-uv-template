Review recent work and update `backend/CLAUDE.md` with any new learnings.

## Steps

1. **Gather context** — Run `git log --oneline -20` to see recent commits. Run `git diff main..HEAD -- .` (or `git diff HEAD~5..HEAD -- .` if on main) to see recent changes.

2. **Read current CLAUDE.md** — Read `backend/CLAUDE.md` to understand what's already documented.

3. **Identify gaps** — Based on the recent work, look for:
   - New commands or workflows that aren't documented
   - Code style patterns or conventions that emerged (e.g., how tests are structured, how models are defined, naming conventions)
   - Dependencies or tools that were added and have usage notes
   - Architectural decisions or patterns (e.g., project structure, how modules interact)
   - Common pitfalls or gotchas discovered during development
   - Any changes that make existing CLAUDE.md content outdated or incorrect

4. **Propose updates** — Present the user with a summary of proposed changes:
   - New content to add (with suggested section)
   - Existing content to update or correct
   - Outdated content to remove
   Keep updates concise and actionable. Prefer adding bullets to existing sections over creating new sections.

5. **Apply changes** — After user confirmation, edit `backend/CLAUDE.md` with the approved updates.
