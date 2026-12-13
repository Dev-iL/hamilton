Kind: shaped
Type: feature
Status: open
Depends on: 15, 16
Claimed by:

# Preserve multiprocessing on the new runtime

## Scope

Release work outside the prototype. Start only with the owner’s explicit go after the prototype. Keep integrations optional and preserve the switch-off reference. See the [maintainer’s answers](https://github.com/apache/hamilton/discussions/1645#discussioncomment-20349713) and [effort rules](README.md). The owner accepts contracts, approves upstream actions and merges. Use one PR into the fork’s `2.0` branch. Keep Ticket changes on `2.0-planning`.

## Definition of done

Run the installed multiprocessing backend under spawn against the conformance kit. Compare with 1.x on supported workloads. Test serialized subgraphs, one initialization per worker, indexed results, a non-serializable callable diagnostic, cancellation and teardown after failure.

Benchmark comparable CPU and serialization-heavy graphs on processes and free-threaded threads. Record GIL state, worker counts, versions, ranges, noise and common library compatibility. Keep process support unless evidence and owner review justify a separate deprecation with migration guidance. Retain serialization regardless.

Include reproducible evidence in the PR. Run the project checks specified in [Ticket 07](07-runtime-contracts-proven-by-a-walking-slice.md#rules-that-must-hold). Document every breaking change in `docs/migration-to-2.0.md` in the same PR.
