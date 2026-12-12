# `IG06` ticket recovery

Alex Gercog · MCP Host Matrix 1.8.0

The ticket service commits a creation, then drops its HTTP reply. The writer gets an MCP tool error. A second client receives the original operation ID and title and opens a separate stdio connection. Its read-only tool asks for a signed observation with a fresh challenge. A separate SQLite connection checks the result against the store.

| Official MCP SDK | Checks passed | Observation | Authorized retry |
| --- | ---: | --- | --- |
| Client and server `2.4.0`, stdio, MCP `2026-07-28` | 13 | `confirmed`, one ticket at readback | Returned the same ID |

The reader's write attempt failed. The verifier rejected a proof for another operation, a changed ticket, a different key, incomplete context, a mismatched reader or challenge, and a signed count of two. An unavailable observation returned `unknown`.

A count of one describes the tickets visible at that read. A second creation followed by a deletion could leave the same count. Establishing how many creations committed requires a history that covers the interval.

## Reproduce

Extract `IG06-TICKET-RECOVERY.zip` and run these commands at its root with Node 24.x (24.20.0 or later), npm and a new output path.

```sh
npm ci --ignore-scripts
node run.mjs --mode mcp --out ig06-readback
```

The included Windows run used Node `24.20.0`. Inside the archive, `evidence/final/mcp.json` records the expected context, public key, proof, checks and service events. Each run creates a fresh local store, keys, identifiers and challenge. Compare outcomes and ticket counts across runs. See [the observation format](FORMAT.md) for the trust assumptions.
