# Main Branch Protection

## Applied policy

**Branch:** `main`  
**Protection status:** Enabled and verified  
**Applied:** 2026-12-28  
**Administrative account:** `KaiArsano`

| Setting | Verified value |
|---|---|
| Require a pull request before merging | Enabled |
| Required approving reviews | 0 (single-maintainer workflow; increase to 1 when an independent reviewer is available) |
| Dismiss stale reviews on new commits | Enabled |
| Require conversation resolution | Enabled |
| Require status checks before merging | Enabled |
| Required status check | `Documentation integrity` |
| Require branches to be up to date | Enabled |
| Enforce rules for administrators | Enabled |
| Allow force pushes | Disabled |
| Allow deletions | Disabled |
| Lock branch | Disabled |

The zero-approval setting keeps the pull-request requirement active without deadlocking a single-maintainer repository. A user cannot approve their own pull request. Increase the approval threshold when an independent reviewer is available.

## Verification record

GitHub accepted the update through the GitHub branch-protection API and the settings were read back through the GitHub integration.

The branch metadata subsequently reported:

- `protected: true`
- `protection.enabled: true`
- Required status context: `Documentation integrity`
- Required status check is bound to the GitHub Actions application (app ID 15368).

The Documentation integrity workflow passed on PR #1 on 2026-12-28. The rule requires the branch to be up to date before merging.

## Maintain the policy

Review the rule whenever the required CI check is renamed or additional workflows become merge-critical. Do not remove the pull-request or status-check requirement as a routine convenience.

GitHub's official guide: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule
