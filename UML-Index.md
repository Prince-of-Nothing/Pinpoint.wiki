> **Wiki page.** Source: [`docs/uml/README.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/uml/README.md). This is the canonical copy.

# UML Diagrams — GoLocate

This folder holds all modelled views of the system. Diagrams are written as **Mermaid** inside Markdown so they render natively on GitHub (no external tooling required) and live-review in PRs like code.

## Index

| File | Viewpoint | Contents |
|------|-----------|----------|
| [01-system-context.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-01-System-Context) | C4 Level 1 — Context | Users, external systems (OSM, FCM, SMTP), the four clients |
| [02-container-diagram.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-02-Container-Diagram) | C4 Level 2 — Containers | Compose services, ports, protocols, deployment modes |
| [03-component-diagram.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-03-Component-Diagram) | C4 Level 3 — Components | Backend internal packages & responsibilities |
| [04-class-diagram.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-04-Class-Diagram) | Static structure | Domain entities + store/handler relationships |
| [05-sequence-auth.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-05-Sequence-Auth) | Behaviour | Login → session cookie + CSRF flow |
| [06-sequence-location-share.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-06-Sequence-Location-Share) | Behaviour | Publish location → consent check → fan-out to viewers |
| [07-sequence-friendship.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-07-Sequence-Friendship) | Behaviour | Friend request / accept / reject lifecycle |
| [08-state-diagrams.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-08-State-Diagrams) | Lifecycle states | Share state machine, account state machine |
| [09-er-diagram.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-09-Er-Diagram) | Data model | Postgres schema (target, per T01/T02) with cardinalities |
| [10-deployment-diagram.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-10-Deployment-Diagram) | Deployment | Dev compose vs production topology |
| [11-use-case-diagram.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-11-Use-Case-Diagram) | Requirements | Actors ↔ use cases mapped to tasks Txx |
| [12-sequence-map-search.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-12-Sequence-Map-Search) | Behaviour | Search (Nominatim) → pick → save/route; POI browse (Overpass) · FR-07/08/10 |
| [13-sequence-routing-navigation.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-13-Sequence-Routing-Navigation) | Behaviour | OSRM route → turn-by-turn → `geo:` hand-off; RoutingEngine classes · FR-09/12 |
| [14-offline-and-bookmarks.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-14-Offline-And-Bookmarks) | Behaviour / states | Mobile offline packs; bookmark lifecycle + storage rules · FR-11/13 |
| [15-web-slippy-engine.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/UML-15-Web-Slippy-Engine) | Components / projection | Web Slippy engine: tile grid, overlays, Web Mercator math, input states · FR-06 |

## Conventions
- **Naming:** files numbered by viewpoint order; keep one diagram family per file.
- **Status markers:** 📋 draft · 🚧 under review · ✅ baseline (agreed). Baseline changes need a PR approved by at least two members.
- **Traceability:** every element that maps to a task or requirement carries its ID (`Txx`, `FR-x`) inside the diagram label or notes.
- **Tooling:** Mermaid ≥ v10 (GitHub's bundled renderer). For high-res exports use `mmdc` from `@mermaid-js/mermaid-cli`; add a CI job later if needed (tracked in PLANNED_TASKS backlog idea).

## Maintenance rule
When a task in [TASKS.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Tasks) is stamped ✅ Done and it changes architecture/data model, the same PR must update the affected diagram(s) here — otherwise the PR fails review (see CONTRIBUTING.md §Documentation sync).

