# What can we safely roll back?

A payment has already been recorded. A conflicting webhook arrives. I’d stop the rollout, keep the record and reconcile that payment before anyone tries it again.

Here’s how I’d review two independent C# labs with a team. Both use synthetic data. The release decisions below are proposals. My [work at SEP](https://pouriajamali.site/work/payments-modernisation/?area=payments#delivery) is a separate account of my delivery responsibilities.

## Payments · One €12.50 capture survives the rollback

[Case 20](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/blob/3e33a91172abc3b2fd25872970855dc38e7f484f/fixtures/expected/20-post-cutover-conflict.json) starts with two matching events for pay-A. The lab records one capture and switches the default writer. A later conflict puts pay-A into review. Switching back leaves the capture in place. A duplicate delivery still leaves **one** effect.

| Decision | Check I’d ask for | Who takes it next |
| --- | --- | --- |
| Hold the switch | [Case 02](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/blob/3e33a91172abc3b2fd25872970855dc38e7f484f/fixtures/expected/02-action-mismatch.json) parses both events. One says capture and the other says authorization. Expect one review item and zero effects. | The integration engineer checks the mapping. QA replays the pair in both orders. |
| Revert the default for new operations | Verify that existing operations keep their assigned writer. A duplicate delivery for pay-A after rollback leaves one €12.50 effect. Read-only replay produces zero effects. | The release owner changes the default. Operations reconciles pay-A against the provider before any manual correction. |
| Resume consideration | No pending pairs, reviews or rejected deliveries. The [lab gate](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/blob/3e33a91172abc3b2fd25872970855dc38e7f484f/src/WebhookLab/Lab.cs#L188-L200) also needs one equivalent capture. | I’d require representative traffic and a tested recovery path before a live rollout. A single passing pair is too little. |

The cost of waiting is a delayed capture. The cost of blindly retrying is a possible second charge. [Writer selection](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/blob/3e33a91172abc3b2fd25872970855dc38e7f484f/src/WebhookLab/Lab.cs#L139-L156) · [Fixture checks](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/blob/3e33a91172abc3b2fd25872970855dc38e7f484f/tests/WebhookLab.Checks/Program.cs#L12-L38)

## Trading · A receipt for three lots with five reserved

The first request reserves three lots. A second reserves two. The first caller retries. Returning five as the first answer would rewrite history. Restoring the old state would lose the second reservation.

I’d accept **three on the original receipt and five in current state**. The [regression test](https://github.com/pouriajamali/trading-execution-lab/blob/0b977653955d58fd0f1e63ad5e8e841c0c931849/ExecutionLab.Tests/DurabilityTests.cs#L45-L57) also checks sequence 4 and four pending audit entries. If replay advances either count, I’d block the release and have the persistence owner trace the [receipt lookup and transaction](https://github.com/pouriajamali/trading-execution-lab/blob/0b977653955d58fd0f1e63ad5e8e841c0c931849/ExecutionLab.Persistence/DurableGate.cs#L59-L81) before QA reruns the retry.

The test covers local persistence. A broker’s actual open orders still need independent reconciliation.

## Reproduce the payment decision

From the [webhook lab revision](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/tree/3e33a91172abc3b2fd25872970855dc38e7f484f), run with the .NET 10 SDK.

```sh
dotnet run --project tests/WebhookLab.Checks -- fixtures
dotnet run --project src/WebhookLab -- run fixtures/cases/20-post-cutover-conflict.json
```

Look for a review item and one retained effect. Rolling back the software cannot settle the disputed payment.
