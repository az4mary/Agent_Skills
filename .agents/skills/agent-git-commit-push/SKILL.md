---
name: agent-git-commit-push
description: Commit and push authorized changes to GitHub origin using a per-commit agent identity and a bracketed `[<Agent Name>]` commit title. Use when the user asks an agent to commit, push, or publish repository changes with agent attribution. Do not trigger for read-only git checks (`status`, `log`, `diff`), creating pull requests, or modifying global git config.
---

# Agent Git Commit & Push

Use this workflow whenever the user explicitly asks you to commit changes (and, when authorized, push them to `origin`) so repository history clearly records which agent made the change without altering the user's global or local git configuration.

## Prerequisites
- An assigned agent name (`<Agent Name>`, e.g., `First Last` or your established roster handle) and a matching non-routable email slug (`<agent-slug>@example.invalid`, lowercase hyphenated).
- Explicit authorization for **commit** and, separately, for **push** to `origin`. Authorization from an earlier task does not carry over as standing permission.
- The target repository path and branch are confirmed.

## Procedure

1. **Inspect repository state first.**
   Run `git status -sb`, `git branch --show-current`, and `git remote -v` (or check `git diff --stat`) in the target repo. Confirm:
   - You are on the intended branch.
   - `origin` points to the expected repository.
   - You know exactly which files belong to this task vs. unrelated/untracked files.

2. **Stage only authorized task files.**
   - Prefer explicit paths: `git add <file1> <file2> ...`.
   - Do **not** blindly run `git add -A` if temp files, logs, scratch scripts, browser profiles, or unrelated edits are present.
   - Never stage credentials, `.env` files, bearer tokens, CSRF tokens, private keys, or machine-local data directories.

3. **Verify the staged diff.**
   Run `git diff --cached --stat` (and scan added lines if unsure) to confirm only intended changes are staged and no secrets or debug artifacts slipped in.

4. **Commit with per-commit agent identity and title prefix.**
   Pass identity flags directly on the `git commit` command so you never modify the user's global or repository-local git config:
   ```sh
   git -c user.name="<Agent Name>" -c user.email="<agent-slug>@example.invalid" commit -m "[<Agent Name>] <Concise summary of change>"
   ```
   - Keep the title short, imperative, and accurate.
   - Match the exact `[<Agent Name>] ` prefix format (single space after `]`).
   - Do **not** pass `--no-verify` or bypass hooks if a hook fails; report the error and stop.

5. **Push to `origin` only when authorized.**
   ```sh
   git push origin <branch>
   ```
   - Never use `--force` or `--force-with-lease` unless explicitly instructed for that specific push.
   - If the remote rejects the push (non-fast-forward, auth failure, protected branch, network error), stop and report the exact error rather than rewriting history or retrying blindly.

6. **Verify and report.**
   Run:
   ```sh
   git status -sb
   git log -n 1 --format=fuller
   ```
   Confirm the working tree state, remote tracking sync (`<branch>...origin/<branch>`), commit SHA, `Author`/`Commit` lines showing `<Agent Name> <<agent-slug>@example.invalid>`, and the `[<Agent Name>] ` title prefix. Report the SHA, title, summary of files changed, and push status to the user.

## Shell Notes
- **Windows PowerShell 5.1:** Do not chain commands with `&&` or `||`. Separate commands with `;` and check `$LASTEXITCODE` before proceeding to `git push`.

## Stop Conditions & Fallbacks
- **Missing or ambiguous agent name:** Ask the user what `<Agent Name>` to use before committing.
- **No push authorization:** Commit locally (if authorized), report the SHA, and ask before pushing.
- **Secrets or unexpected files detected:** Unstage them (`git reset HEAD <file>`), exclude them, and warn the user.
- **Hook failure / auth error / diverged branch:** Stop and report the exact command output so the user can decide the next step.
