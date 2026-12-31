![Pouria Jamali — trading systems and financial backends](assets/profile-banner.svg)

# Pouria Jamali

[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

**Senior C#/.NET Engineer | Trading Systems & Financial Backend**

At HMH, I design [risk controls for futures execution in C#](https://pouriajamali.site/work/tt-execution/?area=trading#restart-decision). At SEP, I owned the payments back-office application architecture and [led delivery for three developers](https://pouriajamali.site/work/payments-modernisation/?area=payments#delivery), including code reviews and releases.

I’m also a PhD student in Mathematical Engineering, Statistics and Operations Research (IMEIO) at Universidad Politécnica de Madrid (UPM). I plan to study distributed financial systems with Dr. Irina Arévalo.

[Payments portfolio](https://pouriajamali.site/?area=payments) · [Trading portfolio](https://pouriajamali.site/?area=trading) · [Resumes & Contact](https://pouriajamali.site/resumes/) · [LinkedIn](https://www.linkedin.com/in/pouria-jamali-a6a04138/)

## Two decisions you can replay

### Payments · Was €12.50 captured?

Both webhooks parse. One says `capture` and the other says `authorization`. The JSON report puts `pay-A` in review for `action-mismatch` and records **zero captures**.

[Run the C# example](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/tree/0cb7daa9d800d9e8b153400e45a66bc7df21ee3c#quickstart) · [Download source](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/archive/0cb7daa9d800d9e8b153400e45a66bc7df21ee3c.zip) · [Read *Both webhooks parsed. Was the payment captured?*](https://dev.to/pouria_jamali/both-webhooks-parsed-was-the-payment-captured-10k2)

### Markets · When can the book quote again?

Update 103 arrives after 101. In the CSV, follow the four empty quote fields until a valid snapshot restores the book.

```text
101  bid 100 / ask 102
103  gap → quotes withheld
104  valid snapshot → bid 98 / ask 103
```

[Run the C++20 example](https://github.com/pouriajamali/cpp-order-book-replay/tree/f57fac77c7f6ca721be975e01995e01deecfa24f#quickstart) · [Download source](https://github.com/pouriajamali/cpp-order-book-replay/archive/f57fac77c7f6ca721be975e01995e01deecfa24f.zip) · [Read *Stop Quoting After a Sequence Gap in C++20*](https://pouriajamali.hashnode.dev/stop-quoting-after-a-sequence-gap-in-c-20)

Both examples run locally on synthetic inputs. Open either quickstart for the commands and expected output. Exit code 0 means the replay completed, even when the payment needs review or quotes are unavailable.

<sub>[Pouria Jamali](https://github.com/pouriajamali) · [Commands and expected results (JSON)](https://github.com/pouriajamali/pouriajamali/blob/v1.0.0/examples.json) · [Profile guide v1.0.0](https://github.com/pouriajamali/pouriajamali/releases/tag/v1.0.0)</sub>

**[My release review · What can we safely roll back?](https://github.com/pouriajamali/pouriajamali/blob/main/RELEASE-REVIEW.md)** A €12.50 capture survives a rollback. An order retry returns an old receipt. I explain what I’d stop and what I’d ask the team to verify in two synthetic labs.

**[Offline card acceptance](https://github.com/pouriajamali/offline-card-acceptance-lab/releases/tag/v1.0.0)** · Four tills share a €1,000 limit. When only eight of ten payments get an approval, how many new €25 purchases can the store accept during a second outage?

## C# / .NET and C++20 · Start with two failures

**[C# · Retry an order reservation](https://github.com/pouriajamali/trading-execution-lab/blob/0b977653955d58fd0f1e63ad5e8e841c0c931849/ExecutionLab.Tests/DurabilityTests.cs#L45-L57)** — A retry returns the original 3-lot receipt. The current reservation stays at 5.

**[C++20 · Stop quoting after a missing update](https://github.com/pouriajamali/cpp-order-book-replay/blob/f19b63ed481de566afd5ec0c1e5c488d9abfbbe1/src/main.cpp)** — Sequence 103 arrives after 101. Quotes stay blank until a complete snapshot restores the book. [Run the example](https://github.com/pouriajamali/cpp-order-book-replay#quickstart).

### More code and tests

The examples above and below use synthetic data. The source links point to the reviewed revisions.

| Decision | Implementation | Check |
| --- | --- | --- |
| What survives an interrupted payment posting? | [C# · Ledger](https://github.com/pouriajamali/financial-reconciliation-ledger/blob/c815b3fe6ddb7d4a9f3a8bf9452e76775f6927f8/src/Ledger/Store.cs) | [Journal recovery tests](https://github.com/pouriajamali/financial-reconciliation-ledger/blob/c815b3fe6ddb7d4a9f3a8bf9452e76775f6927f8/tests/Ledger.Tests/Program.cs) |
| What does a FIX session resend after a gap? | [C# · QuickFIX/n](https://github.com/pouriajamali/fix-session-recovery-harness/blob/89e32d95a8c35dc4c508abbaba1f27b72b502ce2/src/SessionHarness/Scenarios.cs) | [Loopback scenarios](https://github.com/pouriajamali/fix-session-recovery-harness/blob/89e32d95a8c35dc4c508abbaba1f27b72b502ce2/tests/SessionHarness.Tests/Program.cs) |
| Can a late confirmation move €42 again? | [C# · SEPA Instant](https://github.com/pouriajamali/sepa-instant-late-confirmation-lab/blob/51def8237e2439ef0af39147c59dcc2d19e88eb6/src/SepaInstantLab/Replay.cs) | [Stop and replay](https://github.com/pouriajamali/sepa-instant-late-confirmation-lab/blob/51def8237e2439ef0af39147c59dcc2d19e88eb6/tests/SepaInstantLab.Tests/UpgradeTests.cs) |
| When is an order book usable after a gap? | [C++20 · Book Replay](https://github.com/pouriajamali/book-replay-lab/blob/7909d6ddf46e5631a0a6c586c47ab994d7b57132/book.hpp) | [Python implementation](https://github.com/pouriajamali/book-replay-lab/blob/7909d6ddf46e5631a0a6c586c47ab994d7b57132/book_replay.py) |
| Is a payment authorised or captured? | [C# · Webhooks](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/blob/3e33a91172abc3b2fd25872970855dc38e7f484f/src/WebhookLab/Lab.cs) | [Migration checks](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/blob/3e33a91172abc3b2fd25872970855dc38e7f484f/tests/WebhookLab.Checks/Program.cs) |

<sub>Execution, Ledger and FIX implement the business rules in C#. Python handles packaging, CI and verification. The separate [book-replay-lab](https://github.com/pouriajamali/book-replay-lab) has both C++ and Python implementations.</sub>

## What did a one-line payment alert leave out?

A €340 transfer came up for review in my .NET 10 lab. The alert mentioned a recent credential reset. Had the sender paid this person before?

They had. My alert left that out.

Across six synthetic transfers, the alerts showed 5 of 10 relevant facts.

I kept the review rule and changed the alert to list every signal. It now showed all 10 facts. The same four transfers stayed in review.

I’d test the full list with analysts first, especially on noisier cases.

[Compare how many facts each alert showed](https://pouriajamali.site/writing/payment-alert/) · [Watch the 20-second video on LinkedIn](https://www.linkedin.com/posts/pouria-jamali-a6a04138_did-i-need-ai-or-just-a-better-payment-alert-ugcPost-7539685910423035905-0wXK/) · [Replay the original comparison in Payment Risk Explanation Eval (H02)](https://github.com/pouriajamali/payment-risk-explanation-eval/tree/v0.2.0) · [Inspect the six cases](https://github.com/pouriajamali/payment-risk-explanation-eval/tree/v0.2.0/fixtures/holdout)

<sub>The v0.2.0 demo preserves the original comparison. I tested the full list separately.</sub>

<details>
<summary><strong>More labs and technical writing</strong> · FIX, ledger recovery, SEPA and webhook migration</summary>

**Trading / execution:** [C# execution and tests](https://github.com/pouriajamali/trading-execution-lab#start-with-the-implementation) → [FIX recovery](https://github.com/pouriajamali/fix-session-recovery-harness). Start with a committed request whose reply is lost: recover its original result without counting the same exposure twice, then inspect the session boundary. [Read about C++20 book recovery](https://pouriajamali.hashnode.dev/stop-quoting-after-a-sequence-gap-in-c-20).

**Financial backend:** [Reconciliation ledger](https://github.com/pouriajamali/financial-reconciliation-ledger) → [Contract evolution](https://github.com/pouriajamali/contract-evolution-lab). Start with the [Ledger decision and interruption tests](https://github.com/pouriajamali/financial-reconciliation-ledger/blob/v0.1.0-preview.3/docs/CASE-STUDY.md): see what happens when the process is interrupted just before or after commit, then review version compatibility.

**Payments reliability (.NET 10):** [SEPA Instant late confirmation](https://github.com/pouriajamali/sepa-instant-late-confirmation-lab/releases/tag/v1.1.0) replays a late confirmation after restart without a second account movement. [Webhook contract migration](https://github.com/pouriajamali/payment-webhook-contract-migration-lab/releases/tag/v1.1.0) holds the rollout when two valid payloads disagree on authorization versus capture. Rollback keeps existing operation assignments. [Read the webhook case](https://dev.to/pouria_jamali/both-webhooks-parsed-was-the-payment-captured-10k2).

</details>

## Four illustrated examples

Start with the decision and its test evidence below each illustration, then open the repository for the implementation. Each illustration follows a documented synthetic scenario.

### [Trading Execution Lab](https://github.com/pouriajamali/trading-execution-lab)

<a href="https://github.com/pouriajamali/trading-execution-lab"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/showcase/execution-mobile.png"><source media="(max-width: 600px)" srcset="assets/showcase/execution-mobile.gif"><source media="(prefers-reduced-motion: reduce)" srcset="assets/showcase/execution.png"><img src="assets/showcase/execution.gif" width="1000" alt="Trading Execution Lab: Reserve: 9 / 10; Retry: still 9; Next 2: denied"></picture></a>

C# application and tests; Python verification tools. With 7 of 10 lots in use, reserve 2: exposure becomes 9. If the reply is lost, retrying the same request must leave it at 9. The receipt and audit fact commit with the state; the receipt stays separate from the latest state.

For a focused code review, follow `DurableGate.Apply` and `ReopenAndRetryPreservesOriginalReceiptWithoutNewEffects`. Check the harder case too: a later reservation commits before the old request is retried. Does the retry recover the old receipt without rolling back current state? `HistoricalRetryDoesNotRollbackLaterCommittedState` checks that boundary.

[Try the browser demo](https://pouriajamali.site/demo/operator-panel/) · [Preview][execution-release] · [Architecture case study](https://pouriajamali.site/work/execution-lab/)

### [Service Reliability Lab](https://github.com/pouriajamali/service-reliability-lab)

<a href="https://github.com/pouriajamali/service-reliability-lab"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/showcase/reliability-mobile.png"><source media="(max-width: 600px)" srcset="assets/showcase/reliability-mobile.gif"><source media="(prefers-reduced-motion: reduce)" srcset="assets/showcase/reliability.png"><img src="assets/showcase/reliability.gif" width="1000" alt="Service Reliability Lab: Dependency fails; Retry budget; Circuit opens"></picture></a>

C# policy, executable checks and recorded traces. Follow bounded retries, cancellation and the single recovery probe.

[Try the browser demo](https://pouriajamali.site/demo/service-reliability/) · [Preview][reliability-release] · [Decision & tests][reliability-design]

### [Contract Evolution Lab](https://github.com/pouriajamali/contract-evolution-lab)

<a href="https://github.com/pouriajamali/contract-evolution-lab"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/showcase/contracts-mobile.png"><source media="(max-width: 600px)" srcset="assets/showcase/contracts-mobile.gif"><source media="(prefers-reduced-motion: reduce)" srcset="assets/showcase/contracts.png"><img src="assets/showcase/contracts.gif" width="1000" alt="Contract Evolution Lab: Binary parses; Policy denies; No action"></picture></a>

C# producer/consumer applications; Python orchestration. Review semantic compatibility and PostgreSQL expand/backfill/contract boundaries.

[Preview][contracts-release] · [Decision & tests][contracts-design]

### [C++20 / Python Book Replay](https://github.com/pouriajamali/book-replay-lab)

<a href="https://github.com/pouriajamali/book-replay-lab"><picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/showcase/replay-mobile.png"><source media="(max-width: 600px)" srcset="assets/showcase/replay-mobile.gif"><source media="(prefers-reduced-motion: reduce)" srcset="assets/showcase/replay.png"><img src="assets/showcase/replay.gif" width="1000" alt="C++20 / Python Book Replay: Gap at 13; ready = 0; Snapshot 20"></picture></a>

Independent C++ and Python implementations. Inspect expected states, sequence gaps and explicit snapshot recovery.

[Preview][replay-release] · [Decision & tests][replay-design]

<sub>The diagrams illustrate behaviour; the linked source, tests and release notes carry the evidence. All fourteen projects remain in the catalogue below.</sub>

## Try the operator panel

Reserve an order, retry the same request, then inspect the exposure limit. The browser example uses synthetic data and needs no installation or account.

<a href="https://pouriajamali.site/demo/operator-panel/"><img src="https://pouriajamali.site/assets/operator-panel-demo.gif" width="480" alt="Synthetic operator-panel demo: reserve, replay without double-counting, then reject an order over the limit"></a>

The project catalogue below can be reviewed directly on GitHub. Each repository keeps its code, tests, design decisions and preview downloads together.

<details>
<summary>Original 14 public labs</summary>

## Trading & connectivity

| Project | What to inspect | Code / preview |
| --- | --- | --- |
| Trading Execution Lab | Retry-safe exposure reservations, SQLite receipts/outbox and a JWT operator API. | [Code](https://github.com/pouriajamali/trading-execution-lab) · [Preview][execution-release] |
| FIX Session Recovery | QuickFIX/n sequence gaps, duplicates, stored resends and controlled restart. | [Code](https://github.com/pouriajamali/fix-session-recovery-harness) · [Preview][fix-release] |
| Price-Time Matching | Two C# implementations checked against an independent Python model. | [Code](https://github.com/pouriajamali/price-time-matching-core) · [Preview][matching-release] |
| C++20 / Python Book Replay | Gap/snapshot recovery and fixed-capacity depth checked against a reference. | [Code](https://github.com/pouriajamali/book-replay-lab) · [Preview][replay-release] |
| Tail-Latency Evidence | Open-loop accounting; inspect the M1 witness boundary and documented standalone-oracle limits. | [Code](https://github.com/pouriajamali/tail-latency-evidence-bench) · [Preview][latency-release] |

## Financial backend & distributed systems

| Project | What to inspect | Code / preview |
| --- | --- | --- |
| Service Reliability | Bounded retries, cancellation, circuit recovery and ActivitySource/Meter instrumentation. | [Code](https://github.com/pouriajamali/service-reliability-lab) · [Preview][reliability-release] |
| Contract Evolution | gRPC/Protobuf semantic compatibility and PostgreSQL expand/backfill/contract. | [Code](https://github.com/pouriajamali/contract-evolution-lab) · [Preview][contracts-release] |
| Fenced Shard Ownership | etcd ownership plus PostgreSQL sink fencing and durable operation identities. | [Code](https://github.com/pouriajamali/fenced-shard-ownership-lab) · [Preview][ownership-release] |
| Financial Reconciliation | Balanced integer posts, exact retry receipts and named-snapshot reconciliation. | [Code](https://github.com/pouriajamali/financial-reconciliation-ledger) · [Preview][ledger-release] |
| Point-in-Time Reference | Effective-time history and committed knowledge revisions for late corrections. | [Code](https://github.com/pouriajamali/point-in-time-reference-lab) · [Preview][reference-release] |
| Market Data Integrity | Exact-scaled OHLC CSV validation, quarantine reports and a 60-second recording. | [Code](https://github.com/pouriajamali/market-data-integrity-lab) · [Preview][integrity-release] |
| Data Admission | Explicit coverage/freshness checks and separate owner decisions before offline admission. | [Code](https://github.com/pouriajamali/data-admission-gate) · [Preview][admission-release] |

## Developer & recovery tools

| Project | What to inspect | Code / preview |
| --- | --- | --- |
| SQLite Recovery Drill | Read-only trial copies checked against explicit application invariants. | [Code](https://github.com/pouriajamali/sqlite-recovery-drill) · [Preview][recovery-release] |
| .NET Release Doctor | Static runtime/RID/entry metadata and file-inventory checks without running the target. | [Code](https://github.com/pouriajamali/dotnet-release-doctor) · [Preview][doctor-release] |

</details>

## Research and evidence tools

| Project | What to try |
| --- | --- |
| [Portfolio Evidence Eval](https://github.com/pouriajamali/portfolio-evidence-eval) | Score evidence citations, consistency and uncertainty separately across 12 synthetic cases. [Run the Python quickstart](https://github.com/pouriajamali/portfolio-evidence-eval#quickstart-from-source). |
| [TimeLeak](https://github.com/pouriajamali/point-in-time-reference-lab) | Replay the same effective date at two knowledge cutoffs and see when a late correction becomes visible. [Run the offline example](https://github.com/pouriajamali/point-in-time-reference-lab#quick-start-timeleak-110-offline). |
| [Proof Scope Gallery](https://github.com/pouriajamali/proof-scope-gallery) | Verify a receipt whose signature passes while its request binding fails. [Try the receipt example](https://github.com/pouriajamali/proof-scope-gallery#try-it-signature-pass-request-binding-fail). |

## Professional experience

**Trading systems:** [Futures execution and risk controls](https://pouriajamali.site/work/tt-execution/) · [C++/Python simulation contribution](https://pouriajamali.site/work/cpp-python-simulation/)

**Financial backend:** [SEP back-office modernisation](https://pouriajamali.site/work/payments-modernisation/) · [Payment switch](https://pouriajamali.site/work/payment-switch/)

**Payment devices:** [PC–POS and device protocols](https://pouriajamali.site/work/c-pos-protocols/)

The public labs are independent synthetic/offline samples. Runtime requirements, attribution and the scope of each result are documented with the implementation. They are separate from employer systems.

<!-- evidence-release-links:begin -->
[execution-release]: https://github.com/pouriajamali/trading-execution-lab/releases/tag/v0.6.0-preview.1
[execution-case]: https://github.com/pouriajamali/trading-execution-lab/blob/v0.6.0-preview.1/docs/CASE-STUDY.md
[execution-design]: https://github.com/pouriajamali/trading-execution-lab/blob/v0.6.0-preview.1/docs/decisions/0002-transactional-control-plane.md
[reliability-release]: https://github.com/pouriajamali/service-reliability-lab/releases/tag/v0.1.4-preview.1
[reliability-case]: https://github.com/pouriajamali/service-reliability-lab/blob/v0.1.4-preview.1/README.md
[reliability-design]: https://github.com/pouriajamali/service-reliability-lab/blob/v0.1.4-preview.1/docs/DESIGN.md
[integrity-release]: https://github.com/pouriajamali/market-data-integrity-lab/releases/tag/v0.6.0-preview.1
[integrity-case]: https://github.com/pouriajamali/market-data-integrity-lab/blob/v0.6.0-preview.1/docs/CASE-STUDY.md
[integrity-design]: https://github.com/pouriajamali/market-data-integrity-lab/blob/v0.6.0-preview.1/README.md
[replay-release]: https://github.com/pouriajamali/book-replay-lab/releases/tag/v1.2.1-preview.1
[replay-case]: https://github.com/pouriajamali/book-replay-lab/blob/v1.2.1-preview.1/README.md
[replay-design]: https://github.com/pouriajamali/book-replay-lab/blob/v1.2.1-preview.1/FLAT_DEPTH.md
[contracts-release]: https://github.com/pouriajamali/contract-evolution-lab/releases/tag/v0.1.0-preview.2
[contracts-case]: https://github.com/pouriajamali/contract-evolution-lab/blob/v0.1.0-preview.2/README.md
[contracts-design]: https://github.com/pouriajamali/contract-evolution-lab/blob/v0.1.0-preview.2/docs/ADR.md
[ownership-release]: https://github.com/pouriajamali/fenced-shard-ownership-lab/releases/tag/v0.1.0-preview.8
[ownership-case]: https://github.com/pouriajamali/fenced-shard-ownership-lab/blob/v0.1.0-preview.8/README.md
[ownership-design]: https://github.com/pouriajamali/fenced-shard-ownership-lab/blob/v0.1.0-preview.8/docs/ADR-001.md
[matching-release]: https://github.com/pouriajamali/price-time-matching-core/releases/tag/v0.1.0-preview.2
[matching-case]: https://github.com/pouriajamali/price-time-matching-core/blob/v0.1.0-preview.2/README.md
[matching-design]: https://github.com/pouriajamali/price-time-matching-core/blob/v0.1.0-preview.2/docs/ADR.md
[reference-release]: https://github.com/pouriajamali/point-in-time-reference-lab/releases/tag/v0.1.0-preview.4
[reference-case]: https://github.com/pouriajamali/point-in-time-reference-lab/blob/v0.1.0-preview.4/README.md
[reference-design]: https://github.com/pouriajamali/point-in-time-reference-lab/blob/v0.1.0-preview.4/docs/ADR.md
[fix-release]: https://github.com/pouriajamali/fix-session-recovery-harness/releases/tag/v0.1.0-preview.6
[fix-case]: https://github.com/pouriajamali/fix-session-recovery-harness/blob/v0.1.0-preview.6/README.md
[fix-design]: https://github.com/pouriajamali/fix-session-recovery-harness/blob/v0.1.0-preview.6/docs/CASE-STUDY.md
[ledger-release]: https://github.com/pouriajamali/financial-reconciliation-ledger/releases/tag/v0.1.0-preview.3
[ledger-case]: https://github.com/pouriajamali/financial-reconciliation-ledger/blob/v0.1.0-preview.3/README.md
[ledger-design]: https://github.com/pouriajamali/financial-reconciliation-ledger/blob/v0.1.0-preview.3/docs/CASE-STUDY.md
[latency-release]: https://github.com/pouriajamali/tail-latency-evidence-bench/releases/tag/v0.1.0-preview.2
[latency-case]: https://github.com/pouriajamali/tail-latency-evidence-bench/blob/v0.1.0-preview.2/README.md
[latency-design]: https://github.com/pouriajamali/tail-latency-evidence-bench/blob/v0.1.0-preview.2/docs/ADR.md
[recovery-release]: https://github.com/pouriajamali/sqlite-recovery-drill/releases/tag/v0.1.0-preview.2
[recovery-case]: https://github.com/pouriajamali/sqlite-recovery-drill/blob/v0.1.0-preview.2/README.md
[recovery-design]: https://github.com/pouriajamali/sqlite-recovery-drill/blob/v0.1.0-preview.2/docs/CASE-STUDY.md
[doctor-release]: https://github.com/pouriajamali/dotnet-release-doctor/releases/tag/v0.1.0-preview.2
[doctor-case]: https://github.com/pouriajamali/dotnet-release-doctor/blob/v0.1.0-preview.2/README.md
[doctor-design]: https://github.com/pouriajamali/dotnet-release-doctor/blob/v0.1.0-preview.2/docs/CASE-STUDY.md
[admission-release]: https://github.com/pouriajamali/data-admission-gate/releases/tag/v0.1.0-preview.3
[admission-case]: https://github.com/pouriajamali/data-admission-gate/blob/v0.1.0-preview.3/README.md
[admission-design]: https://github.com/pouriajamali/data-admission-gate/blob/v0.1.0-preview.3/docs/COMPARISON.md
<!-- evidence-release-links:end -->

GitHub Actions is disabled. Workflow links describe earlier runs or configuration. Use the local checks above for this revision.
