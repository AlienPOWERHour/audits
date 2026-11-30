# Reproduce the isolated audit

Unzip the evidence bundle in a fresh directory. It contains the preserved relative audit/ paths. Use an existing compatible Node installation (this run used Node v22.23.1). No installer, server, credentials or production endpoint is required.

From the extracted bundle root:

```sh
node audit/gitcoin-expanded-d97f/expanded-tests.mjs
node audit/gitcoin-expanded-d97f/metrics-tests.mjs
node --experimental-vm-modules audit/gitcoin-post69-761c/verify-probe.mjs
node audit/gitcoin-post69-761c/source-probe.mjs
```

The first two commands run33 and9 named scenarios and write expanded-results.json/metrics-results.json. The latter two reproduce the earlier11 verifier and10 source cases against the earlier retained public snapshot. Prior results are included, not silently replaced. The genuine jose6.2.15 source retained for the verifier is included with its license and package metadata. Node's TypeScript and SQLite experimental warnings are expected on the recorded version.

PASS means the explicitly named assertion matched its expectation. Some assertions reproduce a defect; PASS is not product acceptance. Report details identify functions extracted, adapter boundaries and untested middleware. Fixtures disable/intercept network. A request intercepted by a local fake is not a remote request.

MANIFEST.json records SHA-256 for every bundled file except the manifest itself. SOURCE-IDENTITY.json refers to250 downloaded files; the ZIP deliberately includes only the source/doc files needed for these reproducers and review. Source-tree.json/commit metadata and HTTP capture receipts retain provenance. Private conversations, desktop screenshots, runtime continuity records and owner directives are excluded.
