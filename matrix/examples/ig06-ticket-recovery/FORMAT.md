# `IG06` ticket observation profile

A compact JWS signed with `Ed25519` attests one observation by the service that owns the ticket store. The service enforces read and write capabilities separately. The verifier obtains its public `Ed25519` JWK pin from fixture provisioning.

The protected header contains exactly `alg` (`EdDSA`), `typ` (`matrix-ig06-ticket-effect+jws`) and `kid` (`fixture-ed25519`). Compact JWS segments use unpadded `Base64url`, with UTF-8 JSON for header and payload. [JWS](https://www.rfc-editor.org/rfc/rfc7515) · [EdDSA for JOSE](https://www.rfc-editor.org/rfc/rfc8037)

The verifier supplies exactly eight expected context fields from provisioning, the assignment and its fresh challenge.

| Field | Context |
| --- | --- |
| `schema` | `matrix-ig06/ticket-effect/1` |
| `iss` | `matrix-ig06-ticket-service` |
| `aud` | Designated reader ID |
| `resource` | `support/tickets` |
| `run_id` | Provisioned fixture ID |
| `operation_id` | Assigned original operation ID |
| `request_sha256` | SHA-256 of the UTF-8 compact JSON array `[resource, title]` with these exact fixture strings |
| `challenge` | Fresh UUID generated for the observation |

For the fixture profile, a compact JWS is limited to 8192 characters. The run, operation and challenge are lowercase UUID version 4 strings. Reader IDs are 1 to 64 ASCII alphanumeric, underscore or hyphen characters and start with an alphanumeric character. The request digest is 64 lowercase hexadecimal characters. The revision is a positive safe integer. A ticket ID starts with the literal prefix `T-` followed by a positive decimal sequence without leading zeros.

The payload contains the eight context fields and three result fields, `revision`, `count` and `ticket_ids`. Revision is the fixture store high-water mark. A confirmed result requires a trusted signature, exact context match and one ticket ID whose sequence is positive and at or below the observed revision. Invalid evidence and incomplete expected context yield `rejected`. An absent observation with complete context yields `unknown`.

The signed count is scoped to the assigned operation at that read. The runner independently opens the same SQLite store read-only to check it. The service retains custody of both its store and its signing key. This worked case measures a local fixture and a tested retry. Claims about deployment, operator isolation and general exactly-once execution require separate evidence.

Existing standards supply the signing primitive. This profile contributes the fixture contract, a snapshot verifier and falsifiable controls for handing off one uncertain ticket effect.
