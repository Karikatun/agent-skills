# Review profiles

For FULL work when risk or controlling rules require distinct review. Bind reviews to exact requirements and evidence under [SKILL.md](../SKILL.md) and [evidence contracts](evidence-contracts.md).

| Profile depth | When | Required flow |
| --- | --- | --- |
| Focused self-review | Routine work, no material risk or independent rule | Owner verifies scope, final diff, acceptance and applicable checks. |
| Independent | Material bounded behavior risk or an explicit independent gate | Fresh competent read-only review covering the specified gate. |
| Independent specialist | Critical or HARDENED, including material security, shared contracts, concurrency, migration, persistence and high operational risk | Fresh qualified read-only review of each applicable gate. Use the applicable full security/privacy procedure for HARDENED and agent tooling. |

Choose relevant subjects among trust/auth/API, concurrency/async, persistence/migration, external I/O/failures, lifecycle/resources, types/contracts, UI/accessibility, operations/data preservation and skill/supply-chain/install/update. A control with a required independent review can never be closed by an implementation self-check. One qualified reviewer can cover multiple matching gates. Add another only for uncovered requirements, whole-scope integration risk or a controlling rule.

Read-only reviewers independently read original authority and receive the exact immutable snapshot, scope, acceptance, review rule/profiles and compact evidence pointers without prior conclusions. They report findings/compliance and do not write, fix, stage, integrate or delegate. Approve nothing outside their remit. A requested audit keeps its applicable reporting format.

Keep required pre-implementation checks and immutable candidate review before activation. A relevant write invalidates affected review, so follow [fix order](execution.md#fix-and-integration-order) and rerun affected validation and fresh review. Drift outside scope or in protected controls pauses the work. Check exact rule, stable ref, immutable digest, profile, round and distinct reviewer agent/session. Claim fresh/isolated context or host-enforced read-only only with runtime evidence. If an independent requirement cannot be met, record a blocked gate.

At most five completed whole-scope rounds per run. A clean fifth may finish; unresolved defects at that point block completion. This limit does not waive distinct required gates.
