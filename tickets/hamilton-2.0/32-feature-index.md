Kind: shaped
Type: feature
Status: open
Depends on: 19
Claimed by:

# Generate a machine-readable feature index and a searchable static site

## Why

A data scientist wants to find a feature before writing it again. An agent needs to identify the same definition and explain what data it needs. Both should be able to answer from a published snapshot of the team's Hamilton modules, without access to a running Hamilton project or the underlying data.

## Authority and intent

The owner requested discovery from definitions for both audiences. [The 2.0 outline](https://github.com/apache/hamilton/discussions/1645) separates possible providers and variants from the nodes a configured graph actually contains. Use [Ticket 19](19-catalog-and-requirements-queries.md) for resolved facts. Keep that contract intact. Dev-iL accepts publication policy and public format changes, approves external publication and merges the PR. The implementer can choose the rendering stack and file layout.

Follow [ADR 2612-01](https://github.com/Dev-iL/hamilton/blob/2.0-feature-index-adrs/writeups/adr/2612-01-feature-index-publication.md), [ADR 2612-02](https://github.com/Dev-iL/hamilton/blob/2.0-feature-index-adrs/writeups/adr/2612-02-feature-index-resolution.md), [ADR 2612-03](https://github.com/Dev-iL/hamilton/blob/2.0-feature-index-adrs/writeups/adr/2612-03-feature-index-filtering.md).

## Scope

Start with one configured graph over the user's modules. Generate a versioned machine-readable index from its catalog, then generate the site solely from that artifact. A single build needs no graph naming, variant list, source scan or tracking service.

Give the single graph a stable default key. Scope resolved node identities and links by graph key and resolved name from the start. Keep the snapshot revision separate. Record the source definition as provenance. One function may generate several outputs. Reserve separate meanings for “resolved in this graph” and “found in source”. Resolution says nothing about a successful run. Allow readers to request resolved entries alone. Tickets 33 and 34 must preserve this workflow and its links. Document how to build, inspect, regenerate and serve the result on a static host. Keep feature values, materialization, scheduling, point-in-time retrieval, cache invalidation and serving infrastructure outside this work. A file watcher and new MCP tools are unnecessary for this proof.

Publish all logical outputs in the selected graph by default, including untagged intermediates. Let publishers restrict entries by tag at build time. Apply that selection to the machine index and every site asset. Keep required input contracts accurate even when an upstream helper has no detail page. Describe any dependency references that remain visible.

Keep reader filters separate. Follow the [Airflow DAG list](https://github.com/apache/airflow/blob/9727a234a8/airflow-core/src/airflow/ui/src/pages/DagsList/DagTags.test.tsx) pattern of clickable tags and URL-backed filters. Use Hamilton’s `matches_query` semantics for both publication and browsing. Match all selected keys and any selected value within a key. Fuzzy text search narrows the matches. Tag comparisons stay exact.

## Rules that must hold

- Building a graph can run import and decorator code. Document the trust boundary. Never execute feature computations. Reading the index and rendering the site must work without importing the user's modules, installing their data stack or connecting to the tracking server.
- Identify the source snapshot and scope. Keep variants distinct. Never infer that a definition has data available. Keep input values, raw config snapshots and local absolute paths out of all published files. Render user text as data.
- Target the fork's `2.0` branch with one PR. Keep tickets on `2.0-planning`. Preserve both execution paths and the prototype switch. Document any breaking change in `docs/migration-to-2.0.md` in the same PR.

## Watch out for

Hamilton's tracking catalog selects the newest node by name within a project. Two configurations can give that name different inputs. Evaluate the UI's search and tag controls and the SDK's provenance helpers for reuse. Avoid coupling the index to tracking history or maintaining another parser for decorated functions.

## Definition of done

1. Provide a reproducible build over a nested example library. Include a parameterized feature, a helper and an output check. Keep external inputs and generated validation steps out of feature results. Build without tags and verify all logical outputs appear. Rebuild with a tag selection. Check that excluded helper documentation is absent from all assets and that required inputs remain correct.
2. Load the artifact in a clean process. Match each resolved feature's name, module, documentation, tags, type, contracts, source, dependencies and required inputs to independently expected fixture facts and Ticket 19. Show a useful failure for an unsupported format or a failed build. Regeneration after a rename leaves no stale entry.
3. Serve only the generated files. Provide fuzzy search over feature names and descriptions. In browser tests, find `user_30d_spend` with `user_30d_spnd` and with `purchses` when only its description contains “purchases”. Check that an exact name ranks above approximate matches and that tag filters still apply to fuzzy results. Open a shareable detail link and identify the feature's inputs and origin. Check that a reader and a browser reach the same definition and requirements. Distinguish an empty publication from a search with no matches.
4. Click a tag, combine it with a fuzzy query, reload the URL and verify the same results. Test two regions plus one owner against an independently expected list. Clear filters and recover exactly the published set, including untagged outputs in the default build. A curated build must never reveal excluded entries on reset.
5. Include automated tests for the machine reader and browser flow. Use sentinel values to check for leaks and a docstring containing HTML to check safe rendering. Report index size and build time on the thousand-node fixture. Include reproducible commands and results in the PR. Run `uv run prek run --all-files --hook-stage pre-merge-commit` and `uv run pytest tests/ --ignore tests/integrations` on Python 3.11 and the newest CI Python. Run the project's type checks where configured.
