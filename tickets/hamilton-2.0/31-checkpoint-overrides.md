Kind: shaped
Type: docs
Status: open
Depends on: 07, 11, 14
Claimed by:

# Specify checkpoint reuse through explicit overrides

## Scope

Survey only. See the [maintainer’s answers](https://github.com/apache/hamilton/discussions/1645#discussioncomment-20349713) and [effort rules](README.md). The owner accepts contracts, approves upstream actions and merges. Use one PR into the fork’s `2.0` branch. Keep Ticket changes on `2.0-planning`.

## Definition of done

Survey issue #940 and the current stores. Trace a two-run example that saves selected outputs by run and node, then explicitly restores them as overrides without fingerprint lookup. Show the upstream cut and an unaffected branch. Specify missing or incompatible outputs, conflicting overrides, mapped identity, storage lifetime and the risk of replaying writes. Exclude crash recovery and automatic replay.

Deliver a cited comparison and recommendation in `writeups/surveys/`. Record the owner’s decisions in `writeups/adr/` before closing. No runtime changes in this survey.

Include reproducible evidence in the PR. Run the project checks specified in [Ticket 07](07-runtime-contracts-proven-by-a-walking-slice.md#rules-that-must-hold). Document every breaking change in `docs/migration-to-2.0.md` in the same PR.
