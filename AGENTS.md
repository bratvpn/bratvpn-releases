# AGENTS.md

## Change Publication - ShipPR Required

- Never publish repository changes or release artifacts with an ad-hoc or
  manual `git push`. Every normal change that leaves the local workspace must
  use the `ship-pr` skill and its complete closed-loop workflow: isolated task
  branch, explicit diff, local checks, pull request, review and CI
  classification, merge, rollout observation, and health verification.
- This applies to feature branches and especially to direct updates of `main`,
  `master`, or `staging`. A deadline, convenience, release request, or request
  to "just push" is not an exception.
- The only exception is a critical incident where waiting for the PR workflow
  would materially prolong an active production outage, security compromise,
  or ongoing data loss. Before using the exception, state the incident and why
  the PR path is too slow, keep the emergency push minimal, verify recovery,
  and immediately create a reconciliation PR and incident record.
- A task-branch push performed by the `ship-pr` workflow is allowed and is not
  a manual push under this rule. Do not treat that branch push as completed
  delivery; ShipPR must continue through review, CI, merge, rollout, and health.
- Release tags and binary artifacts are covered by this rule. Publish them only
  as an explicitly authorized post-merge release step after the source commit
  has completed ShipPR and rollout verification; never use a tag or release
  asset to bypass review and CI.
- If the user authorizes only local edits, leave them local. When publication
  is authorized, invoke `ship-pr`; never substitute a push directive or direct
  remote update.
