Kind: shaped
Type: feature
Status: open
Depends on: 15, 16
Claimed by:

# Run mapped blocks through Ray and Dask task executors

## Scope

Release work outside the prototype. Start only with the owner’s explicit go after the prototype. Keep integrations optional and preserve the switch-off reference. See the [maintainer’s answers](https://github.com/apache/hamilton/discussions/1645#discussioncomment-20349713) and [effort rules](README.md). The owner accepts contracts, approves upstream actions and merges. Use one PR into the fork’s `2.0` branch. Keep Ticket changes on `2.0-planning`.

## Definition of done

Exercise RayTaskExecutor and DaskExecutor with real local workers behind optional integrations. Run the installed kit for each. Submit a static subgraph and a bounded map block. Count submissions to catch per-node dispatch. Verify worker reuse or one task per item, context, events, ordered results, failure propagation, cancellation and cleanup against the inline reference. Compare supported behavior with 1.x.

Include reproducible evidence in the PR. Run the project checks specified in [Ticket 07](07-runtime-contracts-proven-by-a-walking-slice.md#rules-that-must-hold). Document every breaking change in `docs/migration-to-2.0.md` in the same PR.
