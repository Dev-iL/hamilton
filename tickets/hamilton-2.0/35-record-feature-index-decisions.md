Kind: shaped
Type: docs
Status: open
Depends on:
Claimed by: Dev-iL (Codex), 2026-12-13

# Record the Hamilton 2.0 feature-index decisions

## Why

Tickets 32–34 share decisions about publication, graph resolution, and filtering. Contributors need one durable record of those decisions before implementation starts.

## Authority and intent

Dev-iL approved the single-graph starting point, the optional extensions for named graphs and source discovery, and publication of all logical outputs by default. The [Hamilton 2.0 roadmap](https://github.com/apache/hamilton/discussions/1645) describes the resulting scope. This ticket records the agreed direction. Dev-iL owns acceptance and merges the pull request.

## Scope

Deliver ADRs 2612-01 through 2612-03 in `writeups/adr/` and list them in its index. Explain the machine-readable artifact and generated static site, the distinction between source discovery and graph resolution, and publication versus browsing filters. Keep implementation in Tickets 32–34 and the resolved graph catalog contract in Ticket 19.

## Rules that must hold

- Start the numbered topic branch from the fork's `2.0` tip and target `2.0` with one pull request.
- Keep ticket changes on `2.0-planning`. Keep runtime and public API changes outside this documentation ticket.

## Watch out for

- A source-only result has no graph requirements. Finding a definition or resolving an output says nothing about feature values being available.
- State on 2026-12-13: Dev-iL approved the ADR handoff. The existing ADR commit is on `2.0-feature-index-adrs`. The numbered branch `2.0-ticket-35` and its pull request are the remaining handoff.

- State on 2026-12-13: The three ADRs and index are on [`2.0-ticket-35`](https://github.com/Dev-iL/hamilton/tree/2.0-ticket-35), commit `e5f3117b`, based on the fork's `2.0`. Tickets 32–34 point to that branch. The PR handoff is pending.

- State on 2026-12-13: [Fork PR #14](https://github.com/Dev-iL/hamilton/pull/14) proposes all three ADRs and their index from `2.0-ticket-35` at `e5f3117b`. Markdown hooks, ADR structure and links, and whitespace checks passed. The PR targets `2.0` and contains only ADR files. CI and Dev-iL's review and landing are pending. Once the PR lands, close this ticket and point Tickets 32–34 to the ADRs on `2.0`.

## Definition of done

- The three ADRs follow the repository's decision record format and describe the rationale, consequences, and alternatives. The index and related Tickets 32–34 link to them.
- The ADR branch contains only documentation, with no files under `tickets/`. Markdown hooks, whitespace checks, and ADR link checks pass.
- The ticket records the pull request, current validation, and what awaits the owner.
