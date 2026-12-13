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

# 2612-03. Separate publication scope from feature search

**Status:** Accepted (2026-12, Dev-iL, [Hamilton 2.0 roadmap](https://github.com/apache/hamilton/discussions/1645))

## Context

Small teams should be able to browse an existing graph without annotating every feature. Other teams want to publish a curated subset. A browser filter alone leaves excluded data available in the downloaded files.

## Decision

Publish all logical outputs in the selected graph by default, including untagged intermediates. External inputs and generated validation steps do not become feature results. Allow publishers to narrow the set by tag before writing the [index and site](2612-01-feature-index-publication.md). Apply the same selection to opt-in source discovery. Omit a candidate if a required tag cannot be established.

Within that published set, support fuzzy search over names and descriptions, exact tag filters and shareable filter URLs. Follow Hamilton’s tag query semantics. Match every selected key and any selected value within a key. Clearing filters restores only the published set.

## Consequences

A reader selecting owner `ml` and regions `EU` and `US` sees features owned by `ml` in either region. A misspelled description term can narrow these results without relaxing the tag conditions.

A curated build must exclude omitted entries and their documentation from all generated assets. Preserve accurate input requirements and document any dependency references that remain visible. Publishers still control access to the files they serve.

## Alternatives considered

- Require a feature tag before the first build. Existing untagged libraries would appear empty.
- Hide entries only in the browser. Machine readers would see a different collection and excluded metadata would still ship.
- Match any selected tag across all keys. Selecting a region could then admit features owned by a different team.
