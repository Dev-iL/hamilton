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

# 2612-01. Publish feature definitions as a machine-readable index and a static site

**Status:** Accepted (2026-12, Dev-iL, [Hamilton 2.0 roadmap](https://github.com/apache/hamilton/discussions/1645))

## Context

A developer and an agent looking for an existing feature need the same answer about its origin and inputs. Handwritten documentation can drift from the code. A tracking catalog only covers graphs registered with the service. A team may want to publish a library before it runs any features.

## Decision

Build a versioned, machine-readable feature index from Hamilton definitions. One configured graph is sufficient. Use the compiled graph catalog and requirements queries as the authority for resolved outputs. Generate the searchable static site from the published index alone.

Keep the index about definitions. It neither computes nor stores feature values. A listed feature carries no promise of data availability, freshness or successful execution. Materialization, serving and point-in-time retrieval remain separate concerns.

## Consequences

Building a graph can execute module-level code. Publishers must trust the modules they load. Once published, the artifact supports readers and site generation without importing those modules, installing their dependencies or contacting a tracking server.

The publisher must identify the snapshot and its scope, omit raw configuration and input values, and regenerate after changes. A reader can compare the same feature in the artifact and the site. The index format must evolve compatibly. The graph catalog encoding, renderer and search library remain separate choices.

## Alternatives considered

- Generate HTML directly from Python. This suits a documentation site but forces machine consumers to import the project or scrape pages.
- Require the tracking UI and SDK. They can supply useful presentation components, but a live project and tracking history would burden a team publishing static documentation.
- Couple discovery to a materialized feature store. This would introduce storage, refresh and retrieval contracts before anyone could browse definitions.
