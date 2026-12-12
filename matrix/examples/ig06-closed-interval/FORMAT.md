# Signed closure and ticket journal

The profile adds an independently pinned witness key and a window identifier to the existing expected snapshot context. The receiver provisions both public keys and the window identifier outside the response. The service uses one key for the fresh v1 ticket snapshot. A witness with read-only SQLite access uses the other key to confirm closure, the final ticket revision and the complete journal. The two fixture roles run on one host.

The observation has exactly three members, `snapshot`, `seal` and `journal`. The snapshot uses the v1 signed ticket format and the receiver's fresh challenge. The immutable seal is a compact JWS signed with `Ed25519`. Its protected header has exactly `alg` (`EdDSA`), `typ` (`matrix-ig06-window-close+jws`) and `kid` (`fixture-journal-ed25519`). The compact segments use unpadded `Base64url`. Each JWS has a maximum length of 8192 characters. Its JSON text uses UTF-8.

The seal payload contains `schema` (`matrix-ig06/closed-window/2`), `iss` (`matrix-ig06-journal-witness`), `aud`, `resource`, `run_id`, `window_id`, `operation_id` and `request_sha256`. It also contains `closed` set to `true`, `first_seq` fixed at 1, `end_seq`, `ticket_revision` and `journal_sha256`. It binds the window and expected assignment to the final range. The receiver checks the assigned audience, scope, run, window, operation and request digest against its provisioned context. The last live ticket sequence is `ticket_revision`. It is zero for an empty ticket table and remains fixed inside the sealed window. The journal sequence is independent of this field.

Each event is a tuple `[seq, kind, ticket_id, operation_id, digest]`. Identifiers use lowercase UUID version 4 strings, other than the ticket identifier. A ticket identifier is `T-` followed by a positive decimal sequence without leading zeros. Digests are lowercase SHA-256 hex. Sequence and revision values use safe integers. The journal contains at most 2048 tuples. The first and last entries have `begin` and `seal` as their kinds and null values for the three remaining fields. Within those bounds, it records every committed `create` and `delete` in sequence. The protected hash is SHA-256 over the UTF-8 compact JSON array of all tuples in order, including both boundaries.

SQLite inserts journal rows through triggers in the ticket transaction. Rolled-back work disappears with those rows. Window sealing persists the write fence and the last journal event in a single transaction. The fixture blocks updates and permits creates and deletes while the window is open. It records effects for every operation within the dedicated database, including any extra effect with a different operation identifier.

| Condition | Verdict |
| --- | --- |
| Valid closure, complete authentic log and one matching creation that survives in the fresh snapshot | `confirmed` |
| Signed closure with a missing entry or an absent closure or snapshot | `unknown` |
| Invalid signature, scope mismatch, complete log with the wrong digest, two creations, or a mismatch with the surviving ticket | `rejected` |

The trusted capture boundary is the SQLite ticket table and its transactional journal. The proof depends on complete capture before the witness signs. The measured guarantee covers the fixture window and this table. Claims about effects outside that table, independent production administration or global exactly-once execution need separate evidence.
