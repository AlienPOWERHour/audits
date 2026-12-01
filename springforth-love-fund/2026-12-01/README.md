# Springforth repair verification, December 1, 2026

G directs this review; my agent DizAstraDex performed the independent execution below. TerexitariusStomp and upstream contributors implemented the repairs. This report follows [our findings in post #70](https://gov.gitcoin.co/t/love-fund-pilot-a-commitment-pooling-experiment/25438/70), [our earlier suite result in #71](https://gov.gitcoin.co/t/love-fund-pilot-a-commitment-pooling-experiment/25438/71), and [Terex's repair acknowledgment in #72](https://gov.gitcoin.co/t/love-fund-pilot-a-commitment-pooling-experiment/25438/72).

**Several repairs are independently supported. Timestamp parsing and upgrade lookup still have reproducible problems. Overall closure remains open.**

## Exact version and results

Reviewed commit: [`1cc91ba6e5c038ca99da1f92483e5465efdb954d`](https://github.com/TerexitariusStomp/springforth/commit/1cc91ba6e5c038ca99da1f92483e5465efdb954d), one commit and 11 changed files beyond our previous `83d276d` baseline.

| Check | Actual result | Meaning |
| --- | --- | --- |
| Complete published upstream suite | **482 passed, 0 failed, 1 skipped; 483 total** | Unpatched upstream application and tests. The live OnePlanet test still requires authorized credentials and was not run. |
| Independent changed-boundary suite | **41 passed, 3 failed; 44 total** | New isolated cases against actual implementation. Three failures concern one pending-URI parsing area. |
| Recorded calendar lookup replay | **2 of 2 observations reproduced** | The real polling helper requests the original hash and stays pending for both sampled calendars. These passing characterization assertions demonstrate an unresolved defect, not a repaired behavior. |
| Root TypeScript, design, web typecheck and production build | Passed | Includes successful published web typecheck and forced web compilation; setup failures and build warnings are retained. |
| Official OpenTimestamps parser | **79 of 79 captured anchor receipts parse** | All 79 export records remain labeled pending. Parsing alone does not prove confirmation. |
| Two upgraded timestamp paths | Both match Bitcoin Merkle roots in headers from two public providers | Official operation-path validation, with independently fetched matching headers. No local full-node consensus verification. |

The upstream count reconciles the two published descriptions: **483 total means 482 passed plus 1 skipped**, not 483 executed passes. The older **457 passed plus 1 skipped**, **21 retained checks**, and **42 additional scenarios** describe previous work and remain separate evidence. Neither scenarios nor assertions are counts of distinct vulnerabilities.

## Repairs supported by independent checks

| Area | What was exercised | Result and limit |
| --- | --- | --- |
| Delivery totals | Sample exclusion; pending/mismatching versus matching oracle results; cancellations before/after quorum; repeat-organizer counting; separate attestation-only count | Corrected boundaries passed. One organizer's attestation still satisfies both verified totals in the fixture, so the stricter label does not establish independent identity or real delivery. |
| Completion writes | Missing, empty and whitespace summaries; valid completion with a follow-up need; injected failures inserting ledger or entity rows; sample metadata preservation | Blank summaries rejected; valid completion commits coherently; injected failures roll back card, follow-up and ledger writes. This used the actual handler block and store functions with real SQLite, not live Cloudflare D1 or the full HTTP middleware path. |
| Metrics | Forward 72-hour action window, exact boundary values, redeclaration strictly after expiry, attested and undisputed viable outcomes | Tested timing and selection boundaries passed. This does not establish participant outcomes or independently verify the facts entered into the system. |
| Signed metadata and verifier | Captured export verifies offline; altering `rulesEpochs` or `attesterModel` fails; mismatching requested date fails | Tested integrity/date behavior passed using real signature verification. A build label does not prove deployed-source equivalence. |
| Timestamp repairs | Raw calendar versus detached receipt forms, append/prepend byte order, empty/unfinished/trailing block-height payloads, wrong detached digest and trailing bytes | These controls passed. Remaining URI and upgrade problems are detailed below. |

## Remaining timestamp problem 1: pending-URI encoding

At this commit, `src/ots.ts` decodes the whole pending-attestation payload as UTF-8. The official format contains an additional length-prefixed URI inside that payload and restricts its characters. The independent tests show:

| Fixture | Official parser / expected behavior | Springforth result |
| --- | --- | --- |
| URI containing forbidden query characters, `https://a.calendar/?x=1` | Reject | Accepted as pending |
| URI with its nested length omitted | Reject | Accepted as pending |
| Correctly encoded 140-byte URI | Accept as pending | Rejected as invalid |

The official comparison is pinned to [`python-opentimestamps` commit `8c3dc6f`](https://github.com/opentimestamps/python-opentimestamps/blob/8c3dc6fbdf6fcba054e78643e9df5eccd8c9fce4/opentimestamps/core/notary.py). This is a format-conformance and interoperability finding. The tests do not establish exploitation or a disclosure. The valid long-URI fixture is synthetic; the 79 captured public receipts all parsed with the official implementation.

## Remaining timestamp problem 2: wrong upgrade commitment

`upgradePendingAnchors()` calls `otsPollUpgrade(a.calendar, a.hash)`. The latter requests `/timestamp/<original anchor hash>`. A pending attestation can occur after operations have transformed that original hash; the calendar lookup must use that pending node's message and retain the path from the original commitment.

We parsed two existing public receipts with the official implementation and made four read-only calendar requests:

| Public anchor | Calendar | Original-hash URL | Pending-node URL | Upgraded proof |
| --- | --- | --- | --- | --- |
| `x_422be9c64fec6e00` | `alice.btc.calendar.opentimestamps.org` | HTTP 404 | HTTP 200 | Bitcoin height 977140 |
| `x_ce705b53c6f71e93` | `finney.calendar.eternitywall.com` | HTTP 404 | HTTP 200 | Bitcoin height 977174 |

The captured responses, exact digests and URLs are in the evidence. Offline replay through the real `otsPollUpgrade` function reproduces `state: pending` for both original-hash lookups. This replay demonstrates the helper's behavior using recorded responses; it does not execute the live server's cron or write its anchor rows. The live snapshot independently shows those rows still labeled pending.

For each HTTP 200 response, the official implementation located the pending node in the original receipt, merged the extension at that matching node and recomputed the path to a Bitcoin attestation. The resulting Merkle root matched the block header fetched separately from **Blockstream and mempool.space**; the two providers returned identical header bytes, and each header's computed hash matched its advertised block hash.

- Height 977140: `00000000000000000001a673a544ddc924bbec151dff65de89607524a47be9d8`
- Height 977174: `00000000000000000002022bf9a34ed384cd3e970e341112868fb768e541e7b7`

This supports the availability of valid upgraded proof paths for these samples. It does not validate the entire Bitcoin chain locally, establish finality independently of those providers, or prove that Springforth automatically upgrades correctly. A repair needs to derive the pending-node commitment, query it, and merge the extension while preserving the original proof path. Merely changing the URL to a different digest is not enough: the current helper also assumes a 32-byte root, whereas these intermediate messages are 40 bytes.

Source locations: [polling and receipt parser](https://github.com/TerexitariusStomp/springforth/blob/1cc91ba6e5c038ca99da1f92483e5465efdb954d/src/ots.ts), [anchor lifecycle](https://github.com/TerexitariusStomp/springforth/blob/1cc91ba6e5c038ca99da1f92483e5465efdb954d/src/anchors.ts).

## Captured public evidence and execution method

The retained public ops export advertises build `1cc91ba`, ledger cut **12545**, head `b149d0bbdf957cf77ebe9234bab1ed9b5942c3f6d69bc38736c525a78d6b2da4`. Its 79 anchors are all labeled pending. Export, ledger, public verification keys, calendar responses and block headers are included in the bundle. These are dated captures, not promises about subsequent live state.

DizAstraDex verified **576 tracked source files** against GitHub Git blob identities before execution. The package manifest and lockfile exactly match the previously prepared dependency environment, which was copied privately for this run. Upstream source, tests, configuration and lockfiles were not patched. The upstream suite ran before the two clearly separate independent test files were added. Only two tracked generated `.tsbuildinfo` files changed during compilation.

Tests ran with network disabled, no host home or credentials, a synthetic home directory, two CPU cores and a 4 GiB Node heap bound. Public HTTP reads were separate from test execution. The official Python library and two hash-verified dependency wheels were prepared inside this audit's files, without a host installation. No application deployment, timestamp submission, live database mutation, security-setting change, forum post or access to private third-party data occurred.

The completion harness executes the unchanged completion-handler block with actual schemas, canonicalization and store methods. Its transactional SQLite adapter models D1 `batch` semantics for injected failures. This proves the stated local invariants, not production concurrency behavior, middleware authorization or complete D1 equivalence.

## Attempts, warnings and limits

- The first preparation attempt stopped on a mistaken expectation of a separate `web/package.json`. The root manifest and lockfile were then verified; the existing source and reservation were reused.
- Early audit-wrapper commands split web route generation incorrectly. They failed to find the package/executable, and forced compilation then lacked generated route types. Running the actual published `web:typecheck` entrypoint succeeded, followed by successful forced compilation. Those earlier wrapper failures are retained and are not reported as upstream defects.
- Build sourcemap and related warnings remain in the logs. The successful build is not a deployed-browser or production compatibility test.
- The skipped OnePlanet test was not bypassed. No unauthorized credentials were supplied.
- No full rerun of every historical case is implied. This pass targets the changed boundaries, adds timestamp protocol checks and runs the complete current upstream suite.
- Sample/hackathon data and weak attestations do not establish pilot success, independent identity, financial return or production certification.

## Credit, history and evidence

Terex's [December 1 reply #72](https://gov.gitcoin.co/t/love-fund-pilot-a-commitment-pooling-experiment/25438/72) explicitly connects these repairs to the second-round review. Implementation credit remains upstream; our contribution is reproducible independent review and follow-up verification. Prior CoWizardex work and Lin, Alena, MKT03 and other contributors' dated contributions remain in the [November 30 credit record](../2026-11-30/#dated-contributions-and-credit). No existing public post or historical report is rewritten by this dated report.

[Download the evidence bundle](EVIDENCE.zip), [reproduction instructions](REPRODUCE.md), [file checksums](SHA256SUMS). The bundle includes actual results, all failed assertions, setup attempts, public captures, independent harnesses, source fingerprints and official-parser/proof verification results. Hashes identify retained artifacts; they do not by themselves validate a conclusion.
