# AGENTS.md

## Change Publication - ShipPR Required

- Never publish repository changes or release artifacts with an ad-hoc or
  manual `git push`. Every normal change that leaves the local workspace must
  use the complete ShipPR closed-loop workflow. Invoke the installed `ship-pr`
  skill when available.
- If that skill is unavailable, its absence is not permission to push. Run the
  equivalent flow: isolated task branch, explicit diff and local checks, pull
  request, at least nine minutes of review/CI observation after the latest
  head, classification and resolution of every actionable finding, clean
  merge, rollout observation, and health verification. If the full flow cannot
  be completed, leave the changes local and stop.
- This applies to feature branches and especially to direct updates of `main`,
  `master`, or `staging`. A deadline, convenience, release request, or request
  to "just push" is not an exception.
- The only exception is a critical incident where waiting for the PR workflow
  would materially prolong an active production outage, security compromise,
  or ongoing data loss. Before using the exception, state the incident and why
  the PR path is too slow, keep the emergency push minimal, verify recovery,
  and immediately create a reconciliation PR and incident record.
- A task-branch push performed by the installed skill or the equivalent
  fallback ShipPR flow is allowed and is not
  a manual push under this rule. Do not treat that branch push as completed
  delivery; ShipPR must continue through review, CI, merge, rollout, and health.
- Release tags and binary artifacts are covered by this rule. Publish them only
  as an explicitly authorized post-merge release step after the source commit
  has completed ShipPR and rollout verification; never use a tag or release
  asset to bypass review and CI.
- If the user authorizes only local edits, leave them local. When publication
  is authorized, invoke the ShipPR flow; never substitute a push directive or direct
  remote update.
