<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

# 2612-02. Keep source discovery separate from graph resolution

**Status:** Accepted (2026-12, Dev-iL, [Hamilton 2.0 roadmap](https://github.com/apache/hamilton/discussions/1645))

## Context

A team may publish one graph, compare production and research graphs, or search a module hierarchy for work that no published graph uses. A single Python function can generate several outputs. Two graphs can expose the same name with different input contracts.

## Decision

Keep the [single-graph publication](2612-01-feature-index-publication.md) usable on its own. Support two independent extensions. A publisher can combine named graphs, opt into discovery across selected modules, or do both. Neither extension changes the original build or invalidates existing links.

Identify a resolved output by graph and resolved name. Give the first graph a stable default identity without requiring the publisher to name it. Keep revision metadata separate from that identity. Give source definitions their own identities and associate them with outputs only when provenance supports the link.

Only a resolved output supplies graph requirements. Show where a definition resolves and let readers restrict results to resolved outputs. Report the scope and gaps of source discovery. Distinguish a skipped scan, an incomplete scan and a completed scan with no matches.

## Consequences

For example, research and production can both expose `spend` while requiring different inputs. Each result retains its own requirements. A source-only `lifetime_value` can appear with a link to its definition and no claimed graph requirements. If a later graph resolves it, the original source link still works.

Readers must handle one-to-many associations. A missing resolution says only that the published graphs provide no evidence for one. Dynamic Python limits what a scanner can establish. The extraction method and supported subset remain open.

## Alternatives considered

- Keep one site per graph. This works for small teams but makes readers choose a graph before searching across a library.
- Index only published graphs. This gives precise requirements but hides work outside selected configurations.
- Treat a source scan as a complete catalog. Decorators and configuration can change names and dependencies. Matching by name alone can attach the wrong requirements.
