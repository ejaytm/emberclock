# iwol config for this repository

## Checks

The orchestrator runs these itself; sub-agents never do.

- **Full check:** `claude plugin validate . && claude plugin test .`
- **Finding every failure:** the full check stops at the first failing command; run `claude plugin validate .` and `claude plugin test .` each on its own to see every failure.
- **Local typecheck:** `npx -y -p typescript tsc -p .`, run locally only, once Claude Code has loaded the mod from this folder and written its type declarations to the git-ignored `.claude-plugin/types/`. It isn't part of the full check: CI has no way to lay those files, so `claude plugin validate` stands in there, reporting type errors as warnings.
- **Workflow lint:** after a change under `.github/`, run `actionlint` from the repository root with `shellcheck` on the PATH, as CI's `check` job does after the full check. Without shellcheck, actionlint skips the `run:` scripts without saying so. CI downloads the versions pinned in `ci.yml`'s `Lint the workflows` step; locally, `brew install actionlint shellcheck` installs the newest ones, which can report differently.
- **Format:** none
- **Format check:** none
- **Post-wave refresh:** none
- **Acceptance check:** none

The format and refresh lines run once after changes land, in the order listed, before the checks.

## Generated files

None.

## Local services

None.

## Files to leave alone

Always untracked here. Never stage them: none.

## Review

- **Reviewer:** the shared review workflow, called from `.github/workflows/code-review.yml`, posting as `iwol-reviewer[bot]` (GraphQL login `iwol-reviewer`).
- **Review workflow ref:** `v2`
- **Default reviewer:** `claude`
- **Claude defaults:** `opus` at `xhigh` on `sub`
- **Codex defaults:** can't be used here
- **Antigravity defaults:** can't be used here
- **Secrets passed:** `CLAUDE_CODE_OAUTH_TOKEN`
- **Approve:** yes
- **Picker job:** no
- **Resolved findings count as clean:** yes
- **Review rules:** none, read from the base branch.

## CI

- **Workflow:** `ci.yml`, gating job `check`, on every pull request and every push to `main`; a new push to a pull request cancels its older run, and `main` keeps every run. It runs the full check, then lints the workflow files with actionlint.
- **Runs on:** hosted. CI uses GitHub-hosted runners only, so a queued job is only waiting for GitHub.
- **Recovering a stuck run:** none documented.
- **Waiting for CI:** `/iwol:ship` waits for a pushed commit's run with its `scripts/wait-for-ci.sh` and the workflow file named above, for 20 minutes (the script's `--minutes`).

## Git and GitHub

- **Base branch:** `main`. The skills use it wherever they say `main`.
- **Worktrees:** `.claude/worktrees/`, which must be listed in the tracked `.gitignore` so fresh clones ignore it too.
- **Worktree setup:** none. `/iwol:implement` and `/iwol:beads-implement` follow it in each worktree they create. Clean-up needs no pointer: `/iwol:ship` removes a merged PR's worktree itself.
- **Merge method:** `squash`; GitHub deletes the branch on merge.
- **PR title format:** `conventional commit`. Keep `@word` out of PR titles: release-please links every `@word` in a title to that GitHub user's profile, which leaves a bogus link in the changelog.
- **Merge order:** none
- **Auto-merge:** never. The skills merge PRs themselves and never enable GitHub's auto-merge.

## Releases

- **Release PR branch:** `release-please--branches--main`
- **Release workflow:** `release.yml`
- **Deploy workflow:** `none`
- **Production version:** `none`
- **Migrations to check before a release:** `none`
- **Rollback:** `none`

## Unattended runs

Unattended runs: off

## Principles

- **Reader:** the repository's owner, a Claude Code plugin author: explain nothing beyond the plan's own terms.
