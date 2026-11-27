<!-- Copyright (C) 2026 AHMADALIPARR -->
<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# Reentry Evidence Brain

A browser-based semantic digital twin of the supplied public-policy claim ontology. It is a graph of recorded statements, sources, assessment questions, and evidence annotations, not a simulation of a person's mind or a verdict on their record.

## Run

Open `index.html` in a modern browser. No build step or account is needed. Three.js 0.169.0 is loaded from jsDelivr; a WebGL-capable browser and internet connection enable the 3D renderer. If the module or WebGL cannot load, the same graph appears in an interactive 2D canvas.

- Search the claim corpus by words, IDs, metrics or evidence notes.
- Filter by year or assessment status. Select any node or relationship in the inspector.
- Drag to orbit, scroll or pinch to zoom (3D only). Neighborhood mode restricts the graph to a two-hop local view.
- Follow source links to inspect the original records. No queries are transmitted to an AI service.

## Data lineage

`reentry_claims.owl` and `reentry_claims.ttl` are the unchanged input files. `build.py` parses both and asserts identical triples, derives instance nodes and ontology-defined relationships, and embeds the JSON in the generated `index.html`. Classes, schema declarations and literal values are not rendered as separate visual nodes; literal values appear in the inspector. The SHA-256 of the OWL source is shown in the footer. The 50 nodes and 62 links are a projection of 217 RDF triples, including eight claims and five source documents. The visual brain is a metaphor, not anatomical data.

## Rebuild

`index.html` and `graph.json` are the built output, generated from `reentry_claims.owl` and `reentry_claims.ttl`. The build tooling is kept outside this repository; the SHA-256 of the OWL source shown in the footer pins the input the output was built from.

## Files

| File | Purpose |
|---|---|
| index.html | Standalone frontend with embedded corpus |
| template.html | Editable HTML, CSS and JavaScript |
| graph.json | Generated graph projection |
| reentry_claims.owl | Original RDF/XML ontology |
| reentry_claims.ttl | Original Turtle ontology |

## Verification and scope

RDF graph equality (OWL and Turtle parse to identical triple sets), all eight claim provenance edges, 50 nodes, 62 edges and 217 triples were verified by running the build against the source files; the generated `index.html` and `graph.json` are byte-identical to the build output. The inline script parses cleanly and the 2D fallback is present. The 3D runtime is implemented but has not been exercised in a browser here, and the Playwright browser smoke tests were not run in this build.

The supplied corpus is not exhaustive. External source URLs and underlying factual assertions have not been independently rechecked in this build. Assessments are imported research annotations; no OWL reasoner, SHACL validator, or ASP inference engine is active. Retrieval is lexical, not natural-language generation, and there is no live web ingestion. Apply the same evidence standard to any political actor and preserve distinctions between claims, proposals, program designs and observed outcomes.
