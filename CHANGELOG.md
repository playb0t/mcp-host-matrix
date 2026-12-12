# Changes

## 1.8.0

Two `IG06` examples use the official MCP SDK. [Ticket recovery](matrix/examples/ig06-ticket-recovery/README.md) checks a signed readback after a lost reply. [Closed ticket interval](matrix/examples/ig06-closed-interval/README.md) shows why a historical count depends on journal coverage even when the current ticket count is one.

The [regression guide](matrix/REGRESSION.md#integration-state-selectors) specifies the evidence needed to count committed effects over a closed interval.

## 1.7.0

The [disconnection page](disconnect/MATRIX.en.md#separate-bench-claude-code-21332-27-november-2026) adds 12 windows from a separate bench for Claude Code 2.1.332 on Windows. With RFC 8414 metadata, logout and Clear authentication revoked access and refresh tokens. In all six OpenID-only windows, the bench recorded no revocation request and the provider accepted the prior refresh token. The [bench notes](disconnect/bench/BENCH-claude-code-2.1.332-20261127.en.md) describe the fixture and its two separate controls. The README names the separate bench beside the R01 result.

The October counts of 12/12 disconnection base windows and 8/8 update cells remain unchanged.

## 1.6.0

[Regression selection](matrix/REGRESSION.md#integration-state-selectors) gains a seventh integration-state selector, `IG07`, for calls that share one session, client or connection. It asks whether progress, server requests and errors reach the call that caused them when two calls overlap. It also asks whether a fix that stops the mixing still allows the parallel and nested calls the contract promises.

The selector is a selection hint with no worked example. The six directions, subjects catalog, cases, receipts, coverage and the historical 12/12 and 8/8 counts remain unchanged. No new measurement is claimed.

## 1.5.0

[Regression selection](matrix/REGRESSION.md#integration-state-selectors) gains six integration-state selectors for changes that sit beside the six directions: retained state after a migration, the resource finally addressed, object ownership under a shared executor, error representations, cancellation and concurrent persistence. Each names what to keep separate, the smallest controls and its boundary. Four public pull requests are linked as worked examples; the sixth selector has none.

The selectors are selection hints. The six directions, subjects catalog, cases, receipts, coverage and the historical 12/12 and 8/8 counts remain unchanged. No new measurement, vendor acceptance, merge or release is claimed.

## 1.4.0

Four R03 companion records follow the original tool-set picker case across the remaining host subjects. [Cursor](work/toolset-ui-hosts/cursor.md) refreshed its open list; [Zed](work/toolset-ui-hosts/zed.md) retained stale rows until reopening. Both retained an explicit disabled tool after normal full restart. The Cursor restart observation retains native UIA; its final screenshot archive is unavailable.

[Claude Code](work/toolset-ui-hosts/claude-code.md) was measured after manual login: its open View tools list refreshed in two passes, with reopen and managed CLI restart observations. No individual availability selector was found in the inspected MCP screens, so the full choice/persistence chain remains not measured. [Cascade](work/toolset-ui-hosts/cascade.md) was obtained from the official Windsurf 2.3.15 archive, extracted and launched in an isolated profile. Application login did not complete, so the MCP cycle was not started and Cascade remains not measured. New per-case receipts bind reviewed deidentified excerpts; raw bench data stays private. No model turn, vendor submission or new product patch is claimed.

The six directions, subjects catalog, six legacy cases, existing VS Code case, their receipts and figure bytes remain unchanged. Historical 12/12 and 8/8 counts retain their original scope.

## 1.3.0

[Live tool-set picker refresh](work/vscode-toolset-ui/CASE.md) adds a version-bound case for the existing VS Code subject under R03: catalog and open-picker observations on 1.145.2, installed 1.146.0 selection persistence, and paired 1.148.0 self-host observations before and after a local patch. The README now links the case beside the original R03 schema result.

The original six R01-R06 cases and their receipts, the subjects catalog and the historical 12/12 and 8/8 counts remain unchanged. Ordinary user consent for a changed schema remains unmeasured.

New-case coverage labels omit a redundant subject prefix. Import regression fixtures account for existing receipt-bound cases, and Git preserves the exact reproducer bytes through a path-specific text attribute.

## 1.2.0

The [evidence grounds](grounds/README.md) reproduce the R01 revocation-window counts and the R04 bridge log sequence from the saved observations. The importer generates both reader statements from the computed results, and the validator checks the corresponding text on the grounds page. Window cohorts and event orders require a registered statement form for the case.

Producers can attach optional event evidence to a new observation. [Paired examples](examples/claims/README.md) show which claims the same recorded events support. The six published measurement rows retain their 25 October 2026 snapshot.

## 1.1.0

Portable work method (method/v1): four work profiles, public receipt links and a verifier with synthetic examples. Receipt-bound observations for new matrix cells (mcp-host-matrix-receipt/2, provenance, subjects catalog, coverage table rendered from RESULTS). The R01-R06 content and its six receipts remain the 25 October 2026 legacy snapshot, unchanged.

## 1.0.0

MCP host and bridge evidence across R01-R06, with documentation matrices, measured outcomes, controls and source fingerprints.
