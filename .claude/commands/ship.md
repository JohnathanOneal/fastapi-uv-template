Review, commit, push, and open a PR for the current changes.

Follow every step in order. Fix any issues found before moving on to committing.

## Steps

1. **Branch guard** — Run `git branch --show-current`. If on `main` or `master`, ask the user to create a branch before continuing. Do not ship from main/master.
   - Branch names must use one of these prefixes: `feat/`, `bugfix/`, `hotfix/`, `chore/`, `release/`, `docs/`, `refactor/`, `test/`, `ci/`
   - If the work is based on a GitHub issue, include the issue number: e.g., `feat/42-health-check`
   - Ask the user which prefix fits and suggest a name based on the changes. Run `git checkout -b <name>`.

2. **Summarize changes** — Run `git status` and `git diff --stat` to get an overview. Present the user with a clear summary: which files were added, modified, or deleted, and a brief description of what changed in each. Wait for the user to confirm before continuing.

3. **Review changes** — Run `git diff` (staged and unstaged) to see the full diff. Review for:
   - Bugs or missing error handling
   - Leftover debug code, print statements, or commented-out code
   - Incomplete implementations or TODOs that should be resolved
   - Security issues or anything that looks wrong
   - Files that shouldn't be in version control
   Report what you find. If you're unsure whether something is intentional, ask the user before proceeding. Fix any issues before continuing.

4. **Check for secrets** — Look through ALL tracked and untracked files for anything that looks like secrets (`.env` files, API keys, credentials, tokens, private keys). Check file contents, not just filenames. If you find something suspicious but aren't sure, ask the user. If confirmed secrets are found, warn the user and stop.

5. **Lint and format** — Run `uv run ruff check --fix .` then `uv run ruff format .`.

6. **Run tests** — Run `uv run pytest tests/`. Fix any failures before continuing.

7. **Stage changes** — Run `git add -A`.

8. **Commit** — Write a clear commit message using conventional commits format (`feat:`, `fix:`, `chore:`, `refactor:`, etc.) based on what actually changed. Commit with `git commit -m "your message"`.

9. **Push** — Run `git push -u origin HEAD`.

10. **Open or update PR** — First check if a PR already exists for this branch with `gh pr view --json url 2>/dev/null`. If one exists, output the existing PR URL. If not, run `gh pr create --fill` and output the new PR URL.

11. **Confirm** — Run `gh pr status` to confirm checks are running.

12. **Reflect and update CLAUDE.md** — Review the work you just shipped and ask the user:
    - "Did this work reveal any new conventions, patterns, or gotchas that should be documented in `backend/CLAUDE.md`?"
    - If the user says yes or you noticed something yourself (e.g., a new testing pattern, a dependency quirk, an architectural decision), propose a specific edit to `backend/CLAUDE.md` and apply it after confirmation.
    - Keep updates concise — add to existing sections when possible rather than creating new ones.
    - If nothing new was learned, move on.

Do not skip any steps.