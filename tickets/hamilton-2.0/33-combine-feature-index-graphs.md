Kind: shaped
Type: feature
Status: open
Depends on: 32
Claimed by:

# Search several named graphs in one feature index

## Why

A team wants to compare production and research features without visiting separate sites. A name alone cannot tell a reader which inputs are required.

## Authority and intent

Dev-iL requested the hybrid feature index in the [2.0 roadmap](https://github.com/apache/hamilton/discussions/1645). Preserve [Ticket 32](32-feature-index.md) as the complete small-team workflow. Dev-iL accepts publication policy and public format changes, approves external publication and merges. The implementer chooses the internal layout.

Follow [ADR 2612-02](https://github.com/Dev-iL/hamilton/blob/2.0-feature-index-adrs/writeups/adr/2612-02-feature-index-resolution.md), [ADR 2612-03](https://github.com/Dev-iL/hamilton/blob/2.0-feature-index-adrs/writeups/adr/2612-03-feature-index-filtering.md).

## Scope

Combine explicitly selected catalogs under unique, stable graph keys. Keep the original graph key when extending a publication. Record each source revision. Show graph labels in search and detail views and support filtering by graph. Do not enumerate configurations or require source scanning.

## Rules that must hold

- Extend the machine-readable index first. Generate the static site from it alone. Preserve fuzzy name and description search, tag filters and existing single-graph links. Support reading old artifacts. Diagnose unsupported versions clearly.
- Reading and rendering require no user imports or tracking server. Never compute features or publish values, raw configuration or absolute local paths. Escape user text. Keep materialization out of scope.
- Use one PR into the fork’s `2.0` branch. Keep tickets on `2.0-planning`. Preserve the prototype switch and both execution paths. Document any breaking change in `docs/migration-to-2.0.md` in the same PR.

## Watch out for

The tracking catalog keeps the newest entry per name. That would silently discard a variant here. Graph keys must survive reordering and must not expose raw configuration.

## Definition of done

1. Publish the Ticket 32 example alone, then add a research graph. Use the same resolved name with different required inputs and a research-only feature. Verify both sets of requirements against Ticket 19 in the reader and browser. Search by misspelled description and narrow by graph and tag.
2. Open an original link and run the original single-graph reader query after combining and reordering graphs. Verify the same result. Read the original artifact with the new tooling. Diagnose duplicate graph keys and incompatible artifacts without publishing a partial replacement.
3. Remove the research graph and rebuild. Its results disappear. The original build command, links and requirements still work. No source scan is necessary.

Provide reproducible build instructions and automated reader and browser tests in the PR. Run `uv run prek run --all-files --hook-stage pre-merge-commit`, `uv run pytest tests/ --ignore tests/integrations` on Python 3.11 and the newest CI Python, and the project type checks where configured.
