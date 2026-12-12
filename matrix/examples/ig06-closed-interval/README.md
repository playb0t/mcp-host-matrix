# `IG06` closed ticket interval

Alex Gercog · MCP Host Matrix 1.8.0

A service commits a ticket and drops the HTTP reply. In each run, a second client finds one visible ticket for the assigned operation. How many creations committed in the fixture's ticket table before the window closed?

| Scenario | Committed creations in the store | Snapshot count | Official MCP SDK verdict for exactly one creation |
| --- | ---: | ---: | --- |
| `single`. Complete journal after the lost reply | 1 | 1 | `confirmed` |
| `deleted-duplicate`. Another creation under a different operation ID, later deleted | 2 | 1 | `rejected` (`create-count`) |
| `journal-gap`. One entry withheld from the reader | 1 | 1 | `unknown` (`journal-gap`) |
| `rolled-back`. Extra creation rolled back before commit | 1 | 1 | `confirmed` |

The store column comes from a separate read by the test runner. The receiver only sees the delivered evidence. A missing entry leaves the historical count open even when the runner can check the answer.

SQLite records each mutation and its journal event in the same transaction. Closing the window blocks later changes to tickets. A read-only witness reads the closure, ordered journal and ticket revision in one transaction and signs the range and journal digest. The service signs the challenged ticket snapshot separately. Both roles run on one host. The result depends on complete capture inside this fixture's closed window.

## Reproduce

Extract `IG06-CLOSED-INTERVAL.zip` and run these commands at its root with Node 24.x (24.20.0 or later), npm and a new output path.

```sh
npm ci --ignore-scripts
node run.mjs --mode mcp --out ig06-window
```

The included Windows run passed 28 named checks across four cases using Node `24.20.0` and the official MCP SDK client and server `2.4.0` over stdio with MCP `2026-07-28`. Each `evidence/final/mcp-<scenario>.json` inside the archive includes the proof, provisioned public keys, store readback and verdict. Keys and identifiers change on each run. Compare the verdicts and counts above. See [the journal format](FORMAT.md) for the checks and limits.
