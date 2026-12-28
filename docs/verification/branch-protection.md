# Main Branch Protection

## Intended policy

The default branch is main. Routine development should happen on short-lived topic branches and reach main through pull requests.

Recommended classic branch-protection rule:

| Setting | Value |
|---|---|
| Branch name pattern | main |
| Require a pull request before merging | Enabled |
| Required approving reviews | 0 for the current single-maintainer workflow; increase to 1 when a second independent reviewer is available |
| Require conversation resolution | Enabled |
| Require status checks before merging | Enabled |
| Required status check | Documentation integrity |
| Require branches to be up to date | Enabled |
| Allow force pushes | Disabled |
| Allow deletions | Disabled |
| Do not allow bypassing the above settings | Enabled, so administrators also follow the PR path |

The repository currently has one uniquely named check, Documentation integrity. It passed on PR #1 on 2026-12-28. Select that exact check name in the protection-rule UI after it appears in the status-check list.

The zero-review default avoids deadlocking a single-maintainer repository: a user cannot approve their own pull request. Add a one-approval requirement once another independent reviewer is available. The PR requirement, required check, conversation resolution and administrator enforcement still keep changes on the reviewable PR path.

## Configure in GitHub

1. Open the repository and choose **Settings**.
2. Under **Code, planning, and automation**, open **Branches**.
3. Under **Branch protection rules**, choose **Add classic branch protection rule**.
4. Set **Branch name pattern** to main.
5. Enable the settings in the table above.
6. Save the rule.
7. Recheck the branch page and confirm main reports as protected; also verify a pull request cannot merge while the required check is failing.

GitHub's official guide: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule

## Initial audit record

**Audit date:** 2026-12-28  
**Observed state:** main was not protected (GitHub branch metadata reported protected=false and protection.enabled=false); no repository rulesets were listed.  
**Action:** protection policy documented here; the rule itself remains to be enabled in repository Settings.

After configuration, update this record with the applied rule, reviewer threshold, status-check name, date and a verification reference. Do not mark protection enabled until GitHub confirms it.
