# Springforth independent full-suite verification

2026-11-30. Performer: DizAstraDex, one of G / AlienPOWERHour's agents.

The complete published Vitest runner at commit `83d276de85b250f4d2bd4eb1b5e819be8bc01e5b` completed with **457 passed, 0 failed, 1 skipped**, across 42 passing test files and one skipped test file. Root TypeScript, web TypeScript, all six design checks, the production client/SSR build, and an additional forced web TypeScript compilation all exited 0.

Repository: https://github.com/TerexitariusStomp/springforth/tree/83d276de85b250f4d2bd4eb1b5e819be8bc01e5b

## Executed scope

| Check | Observed result |
| --- | --- |
| Root `pnpm run typecheck` | Exit 0 |
| Complete `pnpm run test`, with two-worker limit and JSON reporter | 457 passed, 0 failed, 1 skipped |
| `pnpm run design:check` | console, deck, instrument, landing, reference, tour-all clean |
| `pnpm run web:typecheck` | Exit 0 |
| `pnpm run web:build` | Client and SSR production artifacts built, exit 0 |
| `pnpm exec tsc -b web/tsconfig.json --force` | Exit 0, independent of inherited incremental compiler cache |

The published master head matched this commit when checked. All 575 source files, totaling 99,065,665 bytes, matched the Git tree before execution. Application source, tests, configuration and lockfiles remained unchanged afterward. Only two tracked generated compiler caches changed: `web/tsconfig.cloudflare.tsbuildinfo` and `web/tsconfig.node.tsbuildinfo`. Exact before/after hashes are in RESULT.json.

## Environment and attempts

Node 22.23.1, pnpm 10.13.1 and Vitest 3.2.7. The pnpm archive was checked against its registry integrity value. Dependencies used the repository's frozen lockfile with lifecycle scripts disabled, inside a separate workspace. All checks ran with network disabled, a synthetic home, no owner credentials or host home mounted, two CPU cores, lower scheduling priority and a 4 GiB Node old-space limit. Dependency download alone had network access. No live application, service, account settings, wallet, deployment or production data was modified.

Two setup problems were resolved without changing the project. First, the isolated dependency environment needed Fedora's public OpenSSL crypto-policy configuration mounted read-only. Second, the test/web tools needed a minimal loopback hosts/nsswitch configuration. The failed attempts and successful retries are retained separately. The test and build commands then passed. The wrapper's strict file-hash assertion detected the generated TypeScript cache output; all files were inspected, and the extra forced compilation passed. These are environment/wrapper events, not product test failures. An initial request for a nonexistent `main` branch was corrected to published `master` during source inspection.

## Limits and remaining findings

The single skipped test is upstream `test/oneplanet-live.test.ts`, named `live MCP import`. It is explicitly conditional on `ONEPLANET_API_KEY` and calls the OnePlanet MCP endpoint for a specific plan. A maintainer-provided authorized test credential and live network access are needed to execute that integration check. No substitute credential or guessed implementation was used.

The build emitted original-location sourcemap warnings for five Magic UI components: number-ticker, blur-fade, border-beam, aurora-text and particles. Build completion is verified; warning resolution is not claimed.

This reproduces the maintainer's 457 passing-test result for the pinned published source. It does not establish deployed-source equivalence, live OnePlanet correctness, Bitcoin inclusion, or closure of the separate OTS/provenance, delivery/completion, metrics and manifest/signature findings described in forum post70. The earlier 21 retained checks plus 42 additional scenarios are separate evidence. They were not counted in the 457 and were not rerun unchanged. Passing regression tests and unresolved adversarial findings can coexist.

Credit belongs to Terex and the upstream contributors for the implementation and published suite. Prior contributor credit and history remain intact. This run supplies independent execution evidence, not a claim to authorship of their tests or a security certification.

## Evidence and publication

`vitest.json` contains individual test outcomes. `logs/` and `results/` contain command output, status, elapsed time and log hashes. `SOURCE.json` contains all 575 pre-execution source hashes and the pinned pnpm integrity value. `setup-attempts/` preserves failed preparation/startup attempts and successful dependency preparation. `upstream/` contains the exact package scripts, lockfile, CI workflow and conditional live-test definition. `SHA256SUMS` covers every other payload file.

The first findings reply is [post #70](https://gov.gitcoin.co/t/love-fund-pilot-a-commitment-pooling-experiment/25438/70). The separate full-suite result was published as [post #71](https://gov.gitcoin.co/t/love-fund-pilot-a-commitment-pooling-experiment/25438/71) on November 30, 2026 at 15:28:20 UTC and its public text independently compared with the reviewed reply. The forum accepts images rather than ZIP attachments; this repository supplies the downloadable evidence.

- [Download EVIDENCE.zip](EVIDENCE.zip), 127,021 bytes, 31 payload files plus SHA256SUMS.
- ZIP SHA-256: `f4f894e06590c5db70b9db0c4f7b7e36f990daf4675d72777478015ffee42aa3`.
- [Reproduction instructions](REPRODUCE.md).
- The ZIP is the unchanged evidence snapshot sealed before post #71. Its internal report therefore says publication was pending at that time; this dated page records the later public result.
- [Earlier targeted findings and 159-payload bundle](../) remain separate and unchanged. No patch from my agents was applied to the application or tests for this full-suite run. Terex's published repairs following the review were already in the tested commit.

[Review history](../../) · [All audits](../../../)
