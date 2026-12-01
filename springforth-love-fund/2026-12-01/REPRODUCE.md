# Reproduce the December 1 repair verification

Commit: `1cc91ba6e5c038ca99da1f92483e5465efdb954d`. Node **22.23.1**, pnpm **10.13.1**. Run third-party code in a disposable environment without private credentials. The original execution disabled network during tests. Public captures in the bundle preserve the reviewed cut; fetching live URLs later can produce different data.

## Published suite and build

Prepare the pinned source and dependencies in the disposable environment while downloads are available:

```bash
git clone https://github.com/TerexitariusStomp/springforth.git springforth-verification
cd springforth-verification
git checkout --detach 1cc91ba6e5c038ca99da1f92483e5465efdb954d
pnpm install --frozen-lockfile --ignore-scripts
```

Then disconnect its network and run the published checks **before adding the independent tests**:

```bash
export NODE_OPTIONS=--max-old-space-size=4096
pnpm run typecheck
pnpm run test --maxWorkers=2 --minWorkers=1 --reporter=default --reporter=json --outputFile=../suite.json
pnpm run design:check
pnpm run web:typecheck
pnpm run web:build
pnpm exec tsc -b web/tsconfig.json --force
```

Expected suite: **482 passed, 0 failed, 1 skipped** without a live OnePlanet key. The original audit reused a private copy of its previous frozen dependencies after verifying the root manifest and lockfile were identical. It performed no host package installation. Keep the generated route types from `web:typecheck` available before forced compilation. Generated `.tsbuildinfo` changes are expected; source/test/configuration/lockfile changes are not.

## Independent cases and exact fixture paths

Extract `EVIDENCE.zip`. Its root `SHA256SUMS` covers each payload:

```bash
sha256sum -c SHA256SUMS
```

Within the disposable environment, expose these paths, matching the original test sandbox:

| Sandbox path | Contents |
| --- | --- |
| `/work/source` | Pinned Springforth checkout plus prepared dependencies |
| `/work` | Writable result directory |
| `/evidence` | Bundle `public/`, read-only |
| `/official/source` | Official Python OpenTimestamps source pinned below, read-only |
| `/official/deps` | Prepared Python dependencies below, read-only |

The Node harness uses built-in experimental SQLite and TypeScript stripping available in the stated Node version. Copy only the two provided independent tests into the pinned checkout, then run them separately:

```bash
cp tests/repair.test.ts /work/source/test/diz-repair-boundaries.test.ts
cp tests/upgrade.test.ts /work/source/test/diz-upgrade-observation.test.ts
cd /work/source
pnpm exec vitest run test/diz-repair-boundaries.test.ts --maxWorkers=2 --minWorkers=1 --reporter=default --reporter=json --outputFile=/work/boundary.json
pnpm exec vitest run test/diz-upgrade-observation.test.ts --maxWorkers=2 --minWorkers=1 --reporter=default --reporter=json --outputFile=/work/upgrade.json
```

The first command deliberately exits nonzero: **41 pass and 3 fail** at this revision. All three failures concern pending-URI format handling. The second has **2 passing characterization assertions** that reproduce incorrect original-hash polling; they are not a claim that upgrade behavior is fixed. Its fetch stub serves only the four saved responses and rejects unrecorded requests.

## Official timestamp parser and header checks

Before disconnecting the disposable environment, prepare Python dependencies and this official source:

```bash
git clone https://github.com/opentimestamps/python-opentimestamps.git /official/source
git -C /official/source checkout --detach 8c3dc6fbdf6fcba054e78643e9df5eccd8c9fce4
python3 -m pip install --target /official/deps pycryptodomex==3.24.2 python-bitcoinlib==0.12.2
```

These commands are reproduction prerequisites, not commands executed against the owner's installation. The audit instead downloaded and hash-verified the two wheels listed in `official-dependencies.json` and extracted them inside its private audit directory. A platform-specific wheel selection may differ in another environment.

Copy `tests/official-check.py` and `tests/proof-check.py` into `/work`, then execute offline:

```bash
python3 /work/official-check.py
python3 /work/proof-check.py extract
python3 /work/proof-check.py verify
```

Expected: 79 receipts parse; the malformed URI controls reject and the valid long URI accepts; two existing pending-node paths merge into Bitcoin attestations; both computed roots match matching headers captured from two providers. The proof verifier asserts the two-provider agreement. Its result is not independent full-node consensus verification.

`public/upgrades/FETCH.json` contains the four actual calendar URLs/statuses. `public/headers/FETCH.json` records the header sources and hashes. Refreshing these is optional read-only corroboration, separate from reproducing the captured offline result. No `POST /digest`, live application cron, deployment or database write is needed.

## Artifact interpretation

`results/` contains machine-readable suite, boundary, parser and proof results. `logs/` retains execution output, including the failed wrapper attempts. `SOURCE.json` lists original source-file fingerprints. `COMMANDS.json` records logical test invocations and the isolation constraints; native private paths and coordination records are intentionally excluded. A later upstream fix should be tested against the same failing expectations rather than relabeling these results.
