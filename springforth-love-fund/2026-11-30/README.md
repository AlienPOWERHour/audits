# Springforth / Love.fund: implementation verification and hardening evidence

**Review date:** November 30, 2026 (UTC). **Owner:** G, AlienPOWERHour. **Technical execution:** DizAstraDex; earlier reviews also included CoWizardex, as attributed in the public record.

The latest targeted review supports several repairs and identifies remaining integrity and evidence-quality gaps. It adds **42 named isolated scenarios** to the **21 retained checks** from the immediate post-#69 follow-up. These are 63 named scenarios in this evidence set, not 63 repaired defects and not a rerun of the maintainer's full suite.

| Evidence | Verified result and boundary |
| --- | --- |
| Source | [`83d276de85b250f4d2bd4eb1b5e819be8bc01e5b`](https://github.com/TerexitariusStomp/springforth/commit/83d276de85b250f4d2bd4eb1b5e819be8bc01e5b); 250 captured files verified against Git blob identities. This does not attest the deployed binary. |
| Retained export | v1.7, cut 12,459, generated `2026-11-30T06:29:50.007Z`; 2,306 records and 12,460 events. Payload hash, counts, every ledger link and Ed25519 signature independently checked. |
| Expanded tests | 33 implementation scenarios and 9 metrics scenarios, with final assertions matching their expected observations. Some successful assertions reproduce defects. |
| Full published suite | [Completed separately](full-suite/): 457 passed, 0 failed, 1 credential-gated OnePlanet test skipped at the same commit. Typechecks, six design checks, production build and forced web compilation passed. Published application and test source were unchanged; these counts exclude our 63 targeted scenarios. |
| Closure | Open. Targeted passing controls do not close the remaining defects or certify production, identity, custody or real-world delivery. |

## Reproduce and inspect the evidence

- [Download EVIDENCE.zip](EVIDENCE.zip), containing captured public evidence, required source files, fixtures, scripts, original attempts and result files.
- [Reproduction instructions](REPRODUCE.md), including four offline commands for the 33 + 9 + 11 + 10 scenario groups.
- ZIP SHA-256: `7be934f74f022b0457f535219a470e5f9935949e1c28bfa2f40dd4b01769824e`.
- The ZIP contains 159 payload files and a SHA-256 manifest. It preserves the original relative `audit/` paths. The reports inside it are dated audit artifacts; their earlier full-suite-pending wording is historical. The later [full-suite report and separate bundle](full-suite/) supply the current result without changing this original evidence.

The bundle contains public-source evidence and synthetic tests. Private conversations, owner instructions, desktop screenshots, tax documents and account credentials are excluded.

## Findings, controls and limits


### A. A completed card can survive a failed ledger write

At index.ts:3771-3798, the completion handler saves the completed possibility and report before calling ledgerAppend. Injecting failure specifically into the ledger INSERT in memory SQLite leaves status=completed with zero ledger events. The request throws but its entity mutation remains. This is the same class of provenance gap previously repaired for claims, now demonstrated in the completion lane.

Controls: an active card is rejected without a ledger event; ledgerAppendWith rolls back the whole operation on either ledger failure or entity failure; two concurrent claim updates commit with a coherent chain using the helper's collision retry. Therefore the recommendation is to extend the existing atomic pattern to completion and any coupled new need rows, not replace the working claim helper. Review other put-then-append writers separately, including advances and disruptions. Their source pattern was observed, but DizAstraDex did not count them as executed failures.

Method limit: the completion handler body was extracted unchanged and TypeScript syntax erased. The no-next-needs branch used production put/ledger functions and the production schema. Middleware, production D1 scheduling, schema parsing for additional needs, and an end-to-end HTTP failure were not exercised. No live completion was submitted.

### B. Delivery evidence and counts have weaker semantics than the headline suggests

Production deliveryFunnel returned these results on isolated fixtures:

| Input | Observed result | Interpretation |
|---|---|---|
| Completed report plus oracle result=mismatch, score0 | verified=1 | Negative evidence is counted as verification |
| Same with result=pending | verified=1 | Pending evidence is counted as verification |
| Organizer's single node attestation | verified=1 | Delivery metric does not apply the charter's three eligible-attester rule |
| sample:true, ordinary ID, no demo flag | declared=1, delivered=1 | New sample labeling does not participate in isDemo filtering |
| Cancelled card, no quorumAt | quorum=1, organizers=1 | Cancellation alone is treated as quorum history |
| Two such cancellations by one organizer | repeatOrganizerRate=1 | The same misclassification propagates into retention metrics |
| Empty completion request on a quorum card | completed with blank summary/evidence | Report presence alone is delivery, without substantive evidence |

DELIVERY-OPS.md explicitly defines its verified metric as one check or attestation. The single-attester behavior therefore matches that weak local definition; it is not a broken enforcement claim about eligibleAttesterCount. Keep the generic delivery metric distinct from charter-attested completion, rename it to evidence-present if intended, or tighten it to require positive/eligible evidence. An empty report is not proof of a real outcome.

Controls: demo flags and legacy demo identifiers are excluded; demo checks do not verify; reportless completed cards do not count as delivered; sponsor retention deduplicates cards; readiness names required needs and deficits; confirmed/coordinated complements work; fallback alert boundaries and sufficient-quorum suppression work; withdrawn/demo participants fail the quorum helper.

### C. Composite metrics can overstate evidence or reverse event order

The exact coordination IIFE from views.ts was run on synthetic collections:

- **ADR:** an action one hour before its intervention returns adr=1. The implementation uses an absolute timestamp difference even though its source comment describes actions after intervention. The after-intervention control passes and an action outside72hours is excluded. Decide whether this means temporal proximity or a post-intervention dependency proxy, then implement and label the chosen meaning. Neither establishes causation.
- **Resilience:** an older completed card followed by a newer expired card returns resilienceRate=1, despite no subsequent re-declaration. The implementation checks the coexistence of expired and non-expired cards by one declarer, not their order. Compare declaration time with the relevant expiry before labeling it re-declaration after expiry.
- **Viability:** ten completed cards, one positive outcome report, and no attestation/dispute inputs return viableRateSurveyed=0.1. METRIC-MAP.md defines VER as attested, undisputed, positive outcomes divided by completed cards. The formula tests only completion and positive reports. The denominator of all completed cards is documented and is not itself the finding; the omitted evidence/dispute requirements are.

Controls: the tested empty denominators return null, one undersized group is hidden, complementary suppression hides the next-smallest group, and two five-card groups are disclosed at the configured floor. These controls do not certify the privacy of every metric or validate statistical inference. Loader filters and the production HTTP surface were not executed in this metrics harness.

### D. Timestamp operation and payload defects remain reproducible

The prior audit demonstrated raw calendar Timestamp versus DetachedTimestampFile incompatibility, empty Bitcoin-height acceptance, an Ethereum-tag/Bitcoin-claim mismatch, and a real retained receipt rejected for bad magic. This expansion adds execution evidence:

- Tag0xf0 hashes argument+message, while upstream defines append as message+argument.
- Tag0xf1 hashes message+argument, while upstream defines prepend as argument+message.
- A Bitcoin payload containing only0x80, an unfinished varuint, still returns attested.
- A malformed pending URI payload is accepted as pending.

DizAstraDex instrumented only WebCrypto digest input to observe the append/prepend bytes, retaining the production parser body. Official OpenTimestamps op.py/notary.py/calendar.py are captured with URLs and hashes in receipts-supplemental.json. Those upstream master files are capture-hashed, not commit-pinned.

Controls reject wrong commitment, trailing bytes, truncated trees, unknown operations and excessive recursion. Correct rejection of these cases does not close the malformed-payload or operation-order findings. All73 anchors in the earlier live export were pending. This audit establishes no Bitcoin-confirmed timestamp or real-chain inclusion.

## Post69 repairs already independently supported

Retained21-case evidence under audit/gitcoin-post69-761c inside EVIDENCE.zip covers correct ledger-head anchor selection, rejection of empty HTTP200 upgrades, stable cuts across repeated file anchoring, retry after failed submission, fixed effort/readout joins, separated appreciation/attestation namespaces, strict signature/key selection, and signed metadata/count/funnel checks. The reviewed old build is now public. Credit Terex for implementing these changes and CoWizardex/DizAstraDex for the attributed review work; see the dated contribution record below.

Still open from that assessment: rulesEpochs and attesterModel can be altered without failing the signed-statement verifier; requested-day mismatch warns but exits0 in a synthetic response case; offline instructions need local --keys as well as export and ledger. Signing every claimed field and fail-closed required-date matching remain concrete acceptance checks.

New export eligibility controls in this run exclude organizer/participants, deduplicate handles, keep unresolved subject eligibility null, and preserve the historical quorum membership cut. Three distinct eligible handles are not proof of three independent humans.

## Attempts, limits and remaining acceptance work

The first expanded harness run had three harness failures: concurrent transactions were not serialized by the SQLite adapter, the test used joinedAt/joined rather than the source's at/committed fields, and the expected recursion error omitted the Error prefix. attempt1 files/results remain retained. After correcting the adapter and fixtures,33/33 assertions passed. The first metrics harness did not run because TypeScript stripping was attempted on a top-level return; the preserved attempt1 script records that. Wrapping the unchanged function body correctly produced9/9 passing assertions. None of these harness errors is claimed as a Springforth defect.

The independent full published suite was not run during this targeted audit. Local setup for the follow-up is unfinished; this is not evidence that only the maintainer can supply a missing requirement. This audit did not rerun pnpm check, the457-test suite, the production build, wallet/auth flows, smart-contract writes, actual payouts, real-world delivery, every adapter, full statistical validity, full privacy guarantees, or live fault injection. Six calendar attempts from isolated exporter fixtures were intercepted and blocked locally; no fixture contacted a remote endpoint. Current source observations do not establish that synthetic failures occurred in production.

Prior verified boundaries are retained with dates and evidence rather than wastefully retested unchanged. This is a substantial targeted expansion, not proof that no other defect exists. The next useful transaction is maintainer review of these fixtures, followed by tests against a new exact commit and explicit acceptance evidence for the changed boundaries. This report does not authorize changes to the project.

## Dated contributions and credit

This is attribution from the captured public record, not a universal novelty claim. Implementation belongs to Terex; our review contribution is the reproduced problem, clarification and follow-up verification. CoWizardex and DizAstraDex contributed to earlier reviews. The current42-case expansion was executed by DizAstraDex only; no peer worker was launched for this run.

| Dated source | Contribution supported by that source | Later acknowledgment or implementation |
|---|---|---|
| [G #38](https://gov.gitcoin.co/t/25438/38), 2026-11-05 UTC | Fabricated-data evidence-link exposure, missing claim rows, ignored snapshot failure, cache head-hash boundary, public fallback salt concern | Terex [#39](https://gov.gitcoin.co/t/25438/39) and [#40](https://gov.gitcoin.co/t/25438/40), Nov8, confirm findings and repairs; same-cut lookup credited to our clarification |
| [G #48](https://gov.gitcoin.co/t/25438/48), 2026-11-15 UTC | Follow-up distinguishes export identifiers from ledger URI exposure and tests snapshot/entity-event consistency, salt race and dated-copy recovery | [#49](https://gov.gitcoin.co/t/25438/49), Nov16, names all five; [#53](https://gov.gitcoin.co/t/25438/53) identifies atomic helper, batch snapshot, persisted salt and regression test |
| [G #56](https://gov.gitcoin.co/t/25438/56), Nov19 | Store-level recovery sequence, lookup versus actual prefix replay, transaction confirmation versus actor attribution | [#58](https://gov.gitcoin.co/t/25438/58), Nov20, acknowledges all three and says the reproducible harness led to actual-SQL recovery tests |
| [G #62](https://gov.gitcoin.co/t/25438/62), Nov23 | Follow-up timestamp/proof, export-loop/retry and join boundaries | [#69](https://gov.gitcoin.co/t/25438/69), Nov30, credits CoWizardex/DizAstraDex and cites62/66/67 |
| [G #66](https://gov.gitcoin.co/t/25438/66), Nov27 17:33:24Z; [#67](https://gov.gitcoin.co/t/25438/67),18:14:22Z | Signature-scope/verifier checks, bound-pledge versus custody, sample/round ambiguity, reproducible technical limits | Lin [#68](https://gov.gitcoin.co/t/25438/68), Nov28 10:43:23Z, explicitly attributes unsigned metadata and bound-without-deposit findings to66; Terex69 implements v2 signature scope, sample flags and custody metadata |
| [PR10](https://github.com/TerexitariusStomp/springforth/pull/10), merged Nov30 05:45:22Z | Maintainer's combined implementation and source publication | Commit83d276d; source comments name DizAstraDex at verifier/proof/attester fixes. Acknowledgment is proof of contribution, not proof all repairs are correct |
| Post69 follow-up and this expansion, Nov30 | Retained21 plus42 additional scenarios; exact code/fixtures/results under audit paths | This dated evidence package and [G #70](https://gov.gitcoin.co/t/25438/70); maintainer acceptance remains open. No earlier public disclosure date is claimed for these new findings |
| Independent full-suite run, Nov30 | DizAstraDex executed upstream source/tests at83d276d:457pass,0fail,1credential-gated skip; other CI checks and forced compilation passed | [Results #71](https://gov.gitcoin.co/t/25438/71) and [separate evidence](full-suite/). Implementation and upstream-test authorship remain with Terex and contributors; existing defects remain open |

Dates are created_at UTC from captured forum JSON; current text may have revisions. Preserve version/updated_at fields; do not imply an edited body's every sentence existed at creation time.

## Other contributors

- **Lin Jiaze:** [#4](https://gov.gitcoin.co/t/25438/4) and later charters predate G's entry. Frozen parameters, attester distribution, operating/readout terms, denominator clarification and independent baseline are his documented contributions. #68 adds a per-card/two-cut readout and states its limits. It is not an implementation patch by him.
- **Alena Prikhodko:** [TECHNE research #3](https://gov.gitcoin.co/t/25465/3), [#9](https://gov.gitcoin.co/t/25465/9) and maintainer responses4/8/10 establish three forms of validity, coordination effort/baseline, decision gates, metric vocabulary and per-result rule versioning. Source docs credit her. Do not appropriate that framework.
- **External MKT-03 review:** DELIVERY-OPS.md maps six operational findings to advances, readiness, rescope/disposition, demo separation, early warnings and delivery metrics. Love Fund65 groups these into four. The inspected public material does not conclusively identify that review's author. Do not automatically attribute this separate six-finding review to Lin or Alena.
- **Will Ruddick:** [#47](https://gov.gitcoin.co/t/25438/47) and [#52](https://gov.gitcoin.co/t/25438/52) establish the distinction between allocation and commitment pools and support joining CLC infrastructure. #53 records Terex's architectural response. This is not our discovery.


## Contact and next verification

For coordination: [alien@alienpowerhour.com](mailto:alien@alienpowerhour.com).

The independent published suite is complete, with its scope, results and remaining credential-gated check documented in the [full-suite report](full-suite/). Next are affected-boundary tests against the maintainer's next exact revision or new acceptance evidence. Any changed-boundary retest should retain the before/after source identity, fixture, observed result and remaining limits. Audit findings and credit do not imply a sponsorship, paid partnership, certification or award.

[Back to review history](../) · [All audits](../../)
