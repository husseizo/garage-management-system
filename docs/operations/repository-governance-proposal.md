# Repository governance: rulesets, CODEOWNERS and Actions hardening

- **Status:** **Partly applied.**
  - **Applied on 2026-11-26, with owner approval:** four rulesets, secret scanning and push
    protection (section 1).
  - **Still proposed:** expanded CODEOWNERS, Dependabot, SHA-pinned actions, the cleanup-step
    condition, the `production` environment and the other items marked proposed in sections 4, 7 and 8.
- **Date:** 2026-11-26; updated 2026-12-15 after the settings were read back
- **Repository:** `husseizo/garage-management-system`. It is **public** and owned by a personal
  account. `husseizo` is the only collaborator (admin) and the only active maintainer.
- **Payloads that were applied:** `docs/operations/rulesets/*.json` (sections 3 and 3.4).

## 1. Applied controls (read back on 2026-12-15)

| Ruleset ID | Name                                     | Target                              | State  | Bypass                                           |
| ---------- | ---------------------------------------- | ----------------------------------- | ------ | ------------------------------------------------ |
| `28157350` | develop: PR + required CI                | `refs/heads/develop`                | Active | None; GitHub reports "never", the admin included |
| `28157354` | main: PR + required CI                   | `refs/heads/main`                   | Active | None; GitHub reports "never", the admin included |
| `28157333` | tags: checkpoints are immutable          | `refs/tags/phase-*`, `refs/tags/v*` | Active | None; GitHub reports "never", the admin included |
| `28157339` | tags: only the admin creates checkpoints | `refs/tags/phase-*`, `refs/tags/v*` | Active | Repository admin role, for tag **creation** only |

| Control                             | State                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------- |
| Pull requests to `develop` / `main` | Required, with **0** mandatory approvals and no code-owner review      |
| Required CI checks                  | Three, each pinned to the GitHub Actions app, id **15368** (section 2) |
| Branch up to date before merging    | Required                                                               |
| Force pushes and branch deletion    | Blocked on `develop` and `main`                                        |
| Merge method                        | Merge commits only on `develop` and `main`                             |
| **Secret scanning**                 | **Enabled**; 0 alerts on 2026-12-15                                    |
| **Secret scanning push protection** | **Enabled**                                                            |

**Evidence that the rules are enforced (PR #9, 2026-12-15):**

- behind `develop`: GitHub reported `BEHIND`;
- up to date with checks still running: `BLOCKED`;
- all three checks green: `CLEAN`, and it merged normally as `9b9fffc`.

No force push, branch deletion or tag change was attempted. Those rules are confirmed by reading the
configuration back, not by trying to break them.

**Parameter added by GitHub, behaviour not fully verified.** Both branch rulesets also contain
`require_extra_approval_for_unattributed_changes: true`.

- It was not in the submitted payload. GitHub added it when the rulesets were created.
- No documentation for it was found, so its exact effect is **not fully verified**.
- It did not block PR #9. That PR contained commit `0c4ffd7`, which GitHub links to **no** account,
  and it merged with 0 approvals. This is one observation, not proof of how the parameter works. It
  may behave differently if approvals are ever required, or for pull requests from bots such as
  Dependabot or from other accounts. Check this with the first such PR.
- It was left on, as the stricter default.

**Open observation on PR #7 (`develop` → `main`).** `main` has two old merge commits, `e37ab0e` and
`f7a1add`, that `develop` lacks. They change no files. GitHub still reports the PR as `CLEAN` rather
than `BEHIND`, and the reason is not known. If an update is ever needed, "Update branch" cannot push
to the protected `develop`; a small sync PR into `develop` would be required.

### 1.1 Historical context: settings before governance was applied

**These are not the current settings.** They were read on 2026-11-26, before the rulesets existed.

| Setting                                | Before (2026-11-26)                                                                        | Now                                                                                           |
| -------------------------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| Branch protection on `main`, `develop` | None (`GET …/branches/<b>/protection` → 404 "Branch not protected")                        | Rulesets above                                                                                |
| Rulesets                               | None (`GET …/rulesets` → `[]`)                                                             | Four, active                                                                                  |
| Secret scanning / push protection      | Disabled                                                                                   | **Enabled**                                                                                   |
| Tags                                   | `phase-1b-verified` (annotated), not protected                                             | Protected by the rulesets                                                                     |
| `.github/CODEOWNERS`                   | `* @husseizo` (one line)                                                                   | Unchanged                                                                                     |
| Dependabot security updates            | Disabled                                                                                   | Unchanged                                                                                     |
| Default workflow token                 | `read`; workflows cannot approve PRs (good)                                                | Not changed by this work                                                                      |
| Allowed actions                        | All; SHA pinning not required; actions referenced by tag (`@v4`)                           | Not changed by this work                                                                      |
| Merge methods allowed (repository)     | Merge commit, squash and rebase all enabled; auto-merge off; branches not deleted on merge | Repository setting unchanged; the rulesets allow only merge commits into `develop` and `main` |
| Environments                           | None                                                                                       | Not changed by this work                                                                      |

A read-only scan of the full git history on 2026-11-26 found **no** Neon passwords or credentialed
connection strings. `.env.example` is the only tracked env file.

**Why the rules were needed.** PR #12 was merged while its only PR run was testing a **stale merge
ref** (`cadc23d`, built on `develop` before #11). Nothing stopped it, because nothing was required
then. The post-merge run on `d4ad427` was green, so no harm was done. The "up to date" rule now
closes that gap.

## 2. Exact required status checks

Taken from the successful runs `45798150572` (push) and `45798161369` (pull request) on `d4ad427`.
All three are jobs of workflow `CI` (`.github/workflows/ci.yml`), reported by the **GitHub
Actions** app, `integration_id` **15368**:

| Check name (exact, including the middle dots) | Job key    |
| --------------------------------------------- | ---------- |
| `Typecheck · Lint · Unit/Integration · Build` | `quality`  |
| `Playwright`                                  | `e2e`      |
| `Database tests (Neon ci-testing)`            | `database` |

- The workflow runs on every `pull_request` to `main`, `develop` and `feature/**`, with **no path
  filters and no job-level `if:`**. So all three checks report on every PR, including docs-only PRs,
  and a required check can never be stuck as "expected".
- Pinning `integration_id: 15368` means only GitHub Actions can satisfy the check. A commit status
  with the same name posted through the API by any other app or token does not count.
- If a job is renamed in `ci.yml`, the ruleset must be updated in the same change, or every PR will
  wait for the old name.

## 3. Branch and tag rulesets (applied)

### 3.1 `develop` and `main`: `develop.json`, `main.json`

Both files are identical apart from the name and the ref. They are applied as rulesets `28157350`
and `28157354`. The live rulesets also contain the GitHub-added parameter described in section 1.

| Requirement                               | Rule in the payload                                                                           |
| ----------------------------------------- | --------------------------------------------------------------------------------------------- |
| Pull requests required (no direct pushes) | `pull_request`                                                                                |
| All three CI checks must pass             | `required_status_checks` with the three contexts above, each pinned to `integration_id` 15368 |
| Branch must be up to date before merging  | `strict_required_status_checks_policy: true`                                                  |
| Force pushes prohibited                   | `non_fast_forward`                                                                            |
| Branch deletion prohibited                | `deletion`                                                                                    |
| **No bypass of required checks**          | `bypass_actors: []` — the admin included                                                      |
| Merge method                              | `allowed_merge_methods: ["merge"]` (merge commits, as used so far)                            |
| Conversations resolved before merging     | `required_review_thread_resolution: true`                                                     |
| Approvals                                 | `required_approving_review_count: 0`; `require_code_owner_review: false` (section 5)          |

**What "up to date" does here.** A PR can only merge if its head already contains the current tip of
the target branch, and the checks passed on that head. After another PR merges, the next one must be
updated ("Update branch"), which starts a fresh CI run. That run tests the real combination, which
would have caught the PR #12 situation.

### 3.2 Tags `phase-*` and `v*`: `tags-immutable.json`, `tags-create.json`

Applied as rulesets `28157333` and `28157339`.

- **`tags-immutable.json`:** `deletion`, `update`, `non_fast_forward`, no bypass actors. A
  checkpoint such as `phase-1b-verified` can never be moved or deleted while the ruleset is active.
- **`tags-create.json`:** `creation`, with a bypass for the **Repository admin** role
  (`RepositoryRole` 5, `always`). Only the admin can create checkpoint and release tags. Automation
  with write access cannot.
- The two are separate so the admin bypass for creating tags does not also allow moving or deleting
  them.

### 3.3 Deliberately not used

| Rule                      | Why not                                                                                                                                               |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `update` on branches      | It blocks **every** ref update for non-bypass actors, including merging a PR. With no bypass actors, nothing could ever merge                         |
| `required_linear_history` | The project uses merge commits                                                                                                                        |
| `required_signatures`     | Commits made by GitHub's "Update branch" and merge buttons are signed by GitHub, but local commits are not signed yet. Revisit once signing is set up |

> **Correction to the first draft of this proposal.** It listed "Restrict updates" for `main`. For
> the reason above that rule would block merges, so it is dropped. The `pull_request` rule already
> blocks direct pushes.

### 3.4 Applied order, verification and recovery

The payloads were applied on 2026-11-26 in this order: tags, `develop`, `main`. **Do not submit them
again with `POST`:** that would create duplicate rulesets. To change a ruleset, update it by its ID,
after owner approval.

Read-only check of what is live:

```bash
gh api repos/husseizo/garage-management-system/rulesets
```

**Recovery (owner only).** The admin cannot bypass a branch ruleset, but can switch it off in
Settings → Rules → Rulesets, or through the API:

```bash
gh api -X PUT repos/husseizo/garage-management-system/rulesets/28157350 -f enforcement=disabled
```

Setting `enforcement` back to `active` restores it. This changes no code and no history. The command
has not been exercised, because testing it would mean switching protection off.

## 4. CODEOWNERS (proposed, not applied)

The current `.github/CODEOWNERS` is still the single line `* @husseizo`. Proposed content:

```text
# Default: everything needs the owner's review.
*                                   @husseizo

# Authentication and authorization
/src/server/auth/                   @husseizo
/src/proxy.ts                       @husseizo
/src/modules/staff/                 @husseizo
/src/app/(auth)/                    @husseizo
/src/server/rate-limit*.ts          @husseizo

# Database identity guards and Prisma
/src/server/db/                     @husseizo
/prisma.config.ts                   @husseizo
/prisma/                            @husseizo

# Test set-up that writes to a database (identity-checked)
/tests/integration/global-setup.ts  @husseizo
/tests/e2e/global-setup.ts          @husseizo
/tests/e2e/support/                 @husseizo
/vitest.config.ts                   @husseizo
/playwright.config.ts               @husseizo

# CI/CD and repository governance
/.github/                           @husseizo
/docs/operations/                   @husseizo
/docs/decisions/                    @husseizo

# Credential handling and security-sensitive scripts
/scripts/                           @husseizo
/.env.example                       @husseizo

# Supply chain
/package.json                       @husseizo
/package-lock.json                  @husseizo
```

- With one maintainer, every line names the same person. The value is that the sensitive paths are
  **declared**. A second reviewer can later be added to exactly those lines, and then
  `require_code_owner_review` can be switched on.
- The file is a code change, not a setting. It goes in its own small PR after approval.

## 5. Single maintainer: what is enforced and what is not

GitHub **does not let a PR's author approve it**. With one maintainer, any rule that needs an
approval or a code-owner review can only be met by bypassing it. So the applied choice is the first
one:

| Choice                                                                       | Effect                                                                                                                                                                         |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **0 required approvals, no code-owner requirement, no bypass** (**applied**) | Every merge needs a PR and three green checks on an up-to-date branch. Nobody, the admin included, can merge red or stale code, push directly, force-push or delete the branch |
| 1 approval + admin bypass "for pull requests only"                           | Earlier draft. Every merge becomes a bypass, so the bypass is routine and the log is noise. Not recommended until a second reviewer exists                                     |
| 1 approval, no bypass                                                        | Nothing could ever merge. Not workable                                                                                                                                         |

**Break-glass.** If CI itself is broken (for example Neon is down) and an urgent fix is needed, the
owner can set the `develop` ruleset to `disabled`, merge, and set it back to `active`. That is a
deliberate, visible settings change, unlike an ordinary merge, and it should be noted in the PR.

**What the rulesets protect against:**

- merging with failing, missing, cancelled or stale checks;
- direct pushes that skip CI;
- force pushes and branch deletion;
- moved or deleted checkpoint tags;
- automation, including AI-assisted sessions or a leaked write token, changing protected branches
  without passing CI.

**What they do not protect against:** anyone holding the owner's account or an admin-scoped token.
An admin can edit or disable rulesets. The account is the security boundary. Mitigations:

- hardware-key 2FA on the GitHub account;
- fine-grained tokens **without** the Administration permission for automation and AI-assisted
  sessions. The `gh` token on the maintainer's machine has admin rights today.
- a second reviewer, when one joins; then require one approval and code-owner review on `main`.

## 6. GitHub plan and account limitations

| Feature                                     | Available here?                                                                                                                                |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Rulesets and branch protection              | **Yes**: free for public repositories. **Applied**                                                                                             |
| Bypass actors                               | Repository roles, deploy keys and apps only. **No teams**, since this is a personal account, not an organization                               |
| Ruleset "Evaluate" (dry-run) mode           | **No**: GitHub Enterprise only. The earlier draft's "Evaluate first" step was replaced by reading the rulesets back and checking them on PR #9 |
| Merge queue                                 | **No**: organization-owned repositories only. The strict "up to date" rule is the substitute                                                   |
| Push rulesets (block changes to file paths) | Not relied on; they are not available to public personal repositories                                                                          |
| Secret scanning and push protection         | **Yes**: free for public repositories. **Enabled**                                                                                             |
| Environments with required reviewers        | **Yes** for public repositories. "Prevent self-review" cannot be met with a single reviewer, so it stays off                                   |
| Required approvals from a second person     | Not possible while there is one collaborator (section 5)                                                                                       |

Plan details were checked against GitHub's documented behaviour, not against the account's billing
page, which this session cannot read.

## 7. GitHub Actions and supply chain

Only item 3 is applied. Everything else here is **proposed** or describes current behaviour.

1. **Proposed: pin actions to commit SHAs** (`actions/checkout@<sha> # v4`). Dependabot `github-actions`
   updates keep them current. Then turn on "Require actions to be pinned to a full-length commit
   SHA" in the Actions settings.
2. **Proposed:** enable **Dependabot** for npm and github-actions, weekly. Security updates are reviewed like any
   other PR; they are never auto-merged.
3. **Applied 2026-11-26:** secret scanning and push protection are enabled.
4. **Proposed, fork PRs:** set "Require approval for all outside collaborators" before workflows run. Fork
   PRs never receive secrets, and their database job fails at "Require CI database secrets", by
   design. With the required checks, a fork PR therefore cannot be merged without the owner
   re-running it from a branch in this repository.
5. **Current practice, to keep:** `permissions: contents: read`. Never use `pull_request_target`.
6. **CI concurrency** (found 2026-11-26).
   - The database jobs share concurrency group `neon-ci-testing`. GitHub keeps only **one pending**
     job per group, so a third queued job **cancels** the waiting one (PR #11's job, re-run).
   - With required checks, a cancelled job shows as "not passed" and blocks the merge. That is the
     safe failure mode; the fix is a re-run.
   - **Proposed for later:** per-PR Neon child branches of `ci-testing` remove the queue.
7. **Proposed, cleanup step:** run `db:ci-cleanup` only if the identity step passed
   (`if: always() && steps.identity.outcome == 'success'`). Today it runs `always()` and relies on
   its own identity check to refuse, which it did in the negative test (run `45785429993`).
8. **Proposed repository setting:** enable "Automatically delete head branches" after merge.

## 8. Rollout (each remaining step needs separate owner approval)

1. **Done, 2026-11-26:** secret scanning and push protection enabled.
2. **Done, 2026-11-26:** tag rulesets, then `develop`, then `main`. PR #9 confirmed the required
   checks on 2026-12-15.
3. **Proposed:** a small PR with the expanded `CODEOWNERS`, the Dependabot config, SHA-pinned actions
   and the cleanup-condition fix.
4. **Proposed:** the environment `production`, with ADR 0018:
   - required reviewer `husseizo` (user id 87982395);
   - deployment refs limited to tags `v*`;
   - environment secrets only.
