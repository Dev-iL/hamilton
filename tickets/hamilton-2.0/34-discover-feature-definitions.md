Kind: shaped
Type: feature
Status: open
Depends on: 32
Claimed by:

# Discover feature definitions beyond published graphs

## Why

A researcher wants to find existing code before implementing a feature. A definition may exist in a module even when no published graph selects it.

## Authority and intent

Dev-iL requested the hybrid feature index in the [2.0 roadmap](https://github.com/apache/hamilton/discussions/1645). Preserve [Ticket 32](32-feature-index.md) as the complete small-team workflow. Dev-iL accepts publication policy and public format changes, approves external publication and merges. The implementer chooses the internal layout.

Follow [ADR 2612-02](https://github.com/Dev-iL/hamilton/blob/2.0-feature-index-adrs/writeups/adr/2612-02-feature-index-resolution.md), [ADR 2612-03](https://github.com/Dev-iL/hamilton/blob/2.0-feature-index-adrs/writeups/adr/2612-03-feature-index-filtering.md).

## Scope

Offer opt-in discovery across an explicitly selected module hierarchy alongside a single graph or a combined publication. Document the supported subset of definitions and how authors identify publishable candidates. Keep the default build unchanged. Respect publication filters for source entries too. If a required tag cannot be established, omit that candidate from a curated publication and report the coverage gap without exposing excluded content. Give source definitions their own identity and link to resolved outputs only where provenance supports the association. Keep declared metadata separate from graph facts.

## Rules that must hold

- Extend the machine-readable index first. Generate the static site from it alone. Preserve fuzzy name and description search, tag filters and existing single-graph links. Support reading old artifacts. Diagnose unsupported versions clearly.
- Reading and rendering require no user imports or tracking server. Never compute features or publish values, raw configuration or absolute local paths. Escape user text. Keep materialization out of scope.
- Use one PR into the fork’s `2.0` branch. Keep tickets on `2.0-planning`. Preserve the prototype switch and both execution paths. Document any breaking change in `docs/migration-to-2.0.md` in the same PR.

## Watch out for

Python decorators, aliases and factories can obscure names or generate many outputs. A scan cannot prove absence. Report unsupported or skipped modules and incomplete coverage. Never execute untrusted code as a fallback. Explain any trusted imports. Do not infer an output name or requirements from a matching function name.

## Definition of done

1. Extend the Ticket 32 example with a discoverable definition absent from the published graph, an unrelated same-name function, a parameterized producer and an unsupported dynamic case. Document what the scan can establish. Report gaps in both artifact and site. Distinguish an unscanned hierarchy from a completed scan with no matches.
2. Find the source-only definition by misspelled name and description. Show its module, source and “No resolution in published graphs”. Expose no inferred requirements or execution claim. A resolved-only query returns exactly the original results. Show how to restrict search to resolved entries.
3. Publish a graph that resolves the definition. Preserve its source link, associate the right outputs and verify each requirement against Ticket 19. Test one-to-many provenance and same-name collisions. Removing a resolution leaves the discoverable definition intact. Disabling discovery restores the original build.
4. Run these checks with one graph. When combined publications are available, cover resolution in just one of two graphs and ensure the other graph gains no requirements.

Provide reproducible build instructions and automated reader and browser tests in the PR. Run `uv run prek run --all-files --hook-stage pre-merge-commit`, `uv run pytest tests/ --ignore tests/integrations` on Python 3.11 and the newest CI Python, and the project type checks where configured.
