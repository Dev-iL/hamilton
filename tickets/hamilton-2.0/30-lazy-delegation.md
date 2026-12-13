Kind: shaped
Type: feature
Status: open
Depends on: 15, 16
Claimed by:

# Hand graphs to lazy Ray, Dask and Spark adapters

## Scope

Release work outside the prototype. Start only with the owner’s explicit go after the prototype. Keep integrations optional and preserve the switch-off reference. See the [maintainer’s answers](https://github.com/apache/hamilton/discussions/1645#discussioncomment-20349713) and [effort rules](README.md). The owner accepts contracts, approves upstream actions and merges. Use one PR into the fork’s `2.0` branch. Keep Ticket changes on `2.0-planning`.

## Definition of done

Use each real integration in local mode. Hand off a graph with a shared dependency. Trace unresolved handles through dependents to final resolution. Check ordering, context, failures during resolution, cancellation and cleanup against the declared contract and the corresponding 1.x behavior. Run the kit and document any backend limitation. A missing supported capability blocks parity.

Include reproducible evidence in the PR. Run the project checks specified in [Ticket 07](07-runtime-contracts-proven-by-a-walking-slice.md#rules-that-must-hold). Document every breaking change in `docs/migration-to-2.0.md` in the same PR.
