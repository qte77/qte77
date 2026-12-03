# Estate standards

The target state for repo governance and CI across the qte77 estate: what every repo should look like, not
which repos are there yet. The code-quality baseline (lint, types, scanners) is tracked separately in
[#164](https://github.com/qte77/qte77/issues/164). Proposed in [#222](https://github.com/qte77/qte77/issues/222).

## Actions policy

- Allowed actions: "Allow actions created by GitHub", "Allow actions by Marketplace verified creators", and the
  owner's own actions and reusable workflows (`qte77/*`) under "Allow or block specified actions and reusable
  workflows". GitHub's docs do not say whose allow-list governs the actions inside a called reusable workflow, so
  as a practice a caller lists those actions too.
- Every `uses:` reference is pinned to a full 40-character commit SHA, with a comment naming the version of that
  commit (`@<sha>  # v4.39.3`). The comment must match the commit; a tag name from another release line, or a
  bundle tag in place of a version, does not count. A `ref:` input that checks out another repo is pinned the
  same way.
- "Allow GitHub Actions to create and approve pull requests" is on only in repos where a workflow opens PRs.

Settings names as on GitHub's
[Actions settings page](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository).

## Dependabot

- Version updates are grouped with `groups` rules per ecosystem, so matching dependencies share one PR;
  a dependency no rule matches still gets its own PR.
- No `cooldown` key unless a repo needs a longer wait. GitHub then applies its default cooldown of 3 days to
  version updates; security updates are not delayed
  ([options reference](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference)).
- Dependabot keeps the pins under `.github/workflows/` current. Pins in files kept elsewhere, such as templates
  copied into new repos, and `ref:` inputs are bumped by hand.

## Required checks and rulesets

- CodeFactor is a required check on every repo; CodeQL is required on repos with code. Rulesets have no bypass
  actors.
- A check goes into a ruleset only once it reports on the repo's recent PRs (CodeFactor has to be enabled for the
  repo first). A required check that never reports blocks merge and auto-merge for good, and with no bypass there
  is no way past it. Details and recovery:
  [ci-status-checks.md](https://github.com/qte77/claude-code-plugins/blob/main/.claude/rules/ci-status-checks.md)
  (added in [claude-code-plugins#287](https://github.com/qte77/claude-code-plugins/pull/287)).

## Signed commits

Every commit is signed, human, agent and bot alike ([gpg-signing.md](gpg-signing.md)). A workflow that commits
does so through the GitHub API (for example the GraphQL `createCommitOnBranch` mutation) instead of `git push`
from the runner. API commits have shown as Verified in this estate, but GitHub documents automatic signing only
for commits made in the web interface, so confirm the result shows as Verified before relying on it.

## Permissions and secrets

- `permissions:` is set per job, with only the scopes that job uses.
- Deployment secrets live in environments whose deployment branches are limited to the default branch, not in
  repository secrets.

## Review and merge

- One PR per repo per topic, squash-merged.
- Every check is read before merge, not only the required ones; a failing or missing check is never merged past.
- Review effort matches what the diff can break, as set out in
  [review-tiers.md](https://github.com/qte77/claude-code-plugins/blob/main/.claude/rules/review-tiers.md).
  Changes to hooks, permissions, rulesets, workflow triggers, tokens or secrets get the strongest review.
- Merges are pinned to the reviewed head commit, so nothing unreviewed lands.

## Open decisions (owner)

Both come from running the estate with a single maintainer.

1. **Required review for `.github/workflows/` changes.** A required human review cannot be given when the only
   maintainer opened the PR. Options: rely on the tier-3 review above as the second reviewer, or add a second
   account or app whose approval satisfies the rule.
2. **`require_extra_approval_for_unattributed_changes`.** With this ruleset setting on and one maintainer, a PR
   with agent co-authored commits was observed to wait for an approval nobody can give
   ([office-forge-orchestrator#43](https://github.com/qte77/office-forge-orchestrator/issues/43)). That is the
   estate's observation, not GitHub's definition of the setting. The standard has
   to say either that the setting is off estate-wide, or which second reviewer satisfies it. Tied to decision 1.

Recommended default for both, pending the owner's decision: the setting is off and the tier-3 review stands in
for the second reviewer until a second account or app exists.
