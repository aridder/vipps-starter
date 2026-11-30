# Shared execution policy — version 1

This is the App-plattform policy for local verification, CI and publication.
It takes precedence over older instructions about test frequency and automatic
publication, including inherited starter instructions. Repository-specific
safety invariants, release approval rules and gate contents still apply.

- After a meaningful batch of edits, run the smallest reliable check that can
  catch the relevant regression. Reuse results only while their inputs remain
  unchanged. A focused test must actually exercise the changed behavior.
- Use the repository's documented commands. Full verification is appropriate
  for broad runtime, build/dependency, database, authentication/payment changes
  or insufficient targeted coverage. Do not run it routinely after every
  commit, push, documentation edit or review correction.
- Keep focused regression checks and review for security and data boundaries.
  Cost reduction changes frequency, not the meaning of a successful full gate.
- Default PR CI is lightweight. Heavy PR checks are explicit opt-in through
  `CI_AUTOMATIC=true`. Do not restore scheduled full app testing by default.
- Merge does not publish. Publication is explicitly requested and runs the
  complete local release profile on the exact revision to deploy. Do not
  dispatch another full CI run first. Preserve environment, identity,
  migration, health and rollback gates. Do not cancel an active publication
  just because another PR or publication starts.
- Report what ran, failed and was skipped. Local targeted checks, policy
  fingerprints and a light PR status do not establish full CI or deployment
  success. Only observed billing can establish the monetary saving.

This file is maintained in `aridder/app-plattform`, under
`templates/app-agent/docs/EXECUTION-POLICY.md`. Update it there and use
`scripts/execution-policy.mjs` for a reviewable policy-only synchronization.
Local commands and specialized release workflows belong to the product repo.
