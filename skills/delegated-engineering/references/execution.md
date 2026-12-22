# Execution, validation and release

For FULL mutation, validation, integration or release. Apply [core invariants](../SKILL.md) and [scoped evidence](evidence-contracts.md#evidence-levels-and-coverage).

## Mutation lifecycle and WIP

The assigned owner, including the primary where allowed, makes scoped edits and runs focused checks. Separate validators prove their assigned gates and do not fix. Bind exact intended scope, relevant dirty/WIP and applicable controls before writing, then independently verify actual writes, affected scope and controls. For a primary-owned edit, verify with actual state/checks apart from the intended change or edit transcript. Recheck relevant WIP before work and at completion. Overlapping WIP needs a targeted immutable baseline and three-way or semantic preservation. Replacing exact WIP requires explicit authority. If safe comparison is unavailable, pause. Do not stage for checkpoints, snapshots, WIP preservation, handoffs or review setup.

## Checks and first diagnostics

Use the existing runner and capture its command/result once with bounded, sanitized diagnostics. Preserve the exact failure for the owner of the next step. No separate agent, collector, helper project or duplicate run to retrieve output already available. If a necessary diagnostic is missing, obtain it safely and state the evidence gap if it remains unresolved.

## Fix and integration order

Confirm the review finding and scope under applicable authority, make its scoped fix, rerun affected validation, then obtain fresh review where required. Reuse unaffected evidence only under the [evidence contract](evidence-contracts.md#efficient-evidence-reuse). A worker cannot self-close required review.

Integrate only with compatible scopes/contracts and explicit integration authority, using an authorized owner for assigned conflicts, staging, commits and checks. Local project rules can authorize verified task-only staging or commit. Only the authorized integration/release role may change index/refs for that transition. Verify exact baseline, index, refs and results for applicable upcoming actions.

## Release boundary

Explicit release authority, separately delegated release responsibility and original runbooks independently read by their respective owners are prerequisites. Bind and verify each authorized transition before a dependent step. Preserve runbook sequencing and stopping conditions. Push, exact remote SHA/CI, merge, artifact publication, deploy and live verification each need their own evidence and applicable authority. Local validation does not verify any remote or live transition.
