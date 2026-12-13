# Maintainer answers and Ticket coverage

[Original questions](https://github.com/apache/hamilton/discussions/1645#discussioncomment-19689919) · [Maintainer answers](https://github.com/apache/hamilton/discussions/1645#discussioncomment-20349713) · [Contributor perspective](https://github.com/apache/hamilton/discussions/1645#discussioncomment-19978739)

| Question | Decision and coverage |
| --- | --- |
| Q1–2 | Release ready work without a level barrier. Paths are the selected graph and prerequisites. The coordinator decides order. Reserve skipped for conditional work (06, 07, 10, 26). |
| Q3–4 | Omitted outputs select all sinks (10, 19). Asterisks flag capabilities missing from 1.x. |
| Q5–6 | Defer automatic validation until annotation metadata survives compilation (08, 09). Put explicit checks on outputs and input edges with separate plan steps (14, 19). |
| Q7 | Check both declared output consistency and requested output reachability (18, 19). |
| Q8 | Verified hits prune before planning in 2.0 (07, 14). |
| Q9 | Persist selected results by run and node for explicit overrides (31). |
| Q10–11 | Permit multi-node tasks without a grouping option. Compose graphs first. Use ordered passes for materialization and later transforms (07, 09, 14). |
| Q12 | Driver settings shape the graph. Requested outputs, inputs, overrides and cache facts shape the plan. The backend and extensions run it (07). |
| Q13 | Keep multiprocessing until evidence supports deprecation (28). Serialization remains essential. |
| Q14 | Deliver task submission and whole-graph lazy delegation (07, 15, 29, 30). |
| Q15 | Leave code generation outside 2.0. The catalog (19) supports a later driver script. |

## Design proposals to test against the contracts

- Items 1–2 and 7 cover runners (07, 10, 12, 13), bounded item streaming (11) and later event and value streams. Nested mapping remains a separate proof.
- Items 3–4 cover composition and passes (09). Keep child runs as an escape hatch with linked IDs (07).
- Items 5–6 cover checks (14), specs, callable objects and configured classes (08, 09, 18, 19). Whether functions share a resource API with classes remains open.
- Item 8 informs the extension review (07, 25). Preserve explicit behavior contracts and optional integrations.

The contributor also suggests topological depth for diagnostics and Windows conformance and benchmark runs (15, 19). These are proposals. Where the replies differ on pruning and delegated scheduling, the release targets follow the maintainer. The kit must expose what the remote scheduler controls.
