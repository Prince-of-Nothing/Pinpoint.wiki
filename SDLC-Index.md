> **Wiki page.** Source: [`docs/sdlc/README.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/sdlc/README.md). This is the canonical copy.

# SDLC Documentation — Pinpoint (OSM Map Parity Release)

This folder is the lifecycle documentation for the OpenStreetMap map-parity
release (web + Android + Rust desktop): interactive Slippy map, Nominatim
search, OSRM routing, Overpass POI browse, bookmarks, offline packs, and
the underlying Pinpoint consent-based location-sharing platform.

**Product references (OSM ecosystem):**
- OSM project home: https://wiki.openstreetmap.org/wiki/Main_Page
- Magic Earth (OSM-data consumer): https://wiki.openstreetmap.org/wiki/Magic_Earth
- Organic Maps (offline-first OSM client): https://organicmaps.app/

Pinpoint does **not** copy those products; it adopts the same OSM data
(ODbL), the same offline-first UX patterns, and the same usage policies.

## Index

| # | Document | Purpose |
|---|----------|---------|
| 00 | [00-overview.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-00-Overview) | Release scope, principles, how to read this set |
| 01 | [01-business-requirements.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-01-Business-Requirements) | BRD: problem, goals, stakeholders, KPIs |
| 02 | [02-scope-and-assumptions.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-02-Scope-And-Assumptions) | In/out scope, assumptions, constraints |
| 03 | [03-functional-requirements.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-03-Functional-Requirements) | FR-01… — verifiable functional requirements |
| 04 | [04-non-functional-requirements.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-04-Non-Functional-Requirements) | NFR-01… — performance, security, privacy, offline |
| 05 | [05-user-stories-and-use-cases.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-05-User-Stories-And-Use-Cases) | User stories, use cases, acceptance criteria |
| 06 | [06-technical-requirements.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-06-Technical-Requirements) | TRS per client (web / Android / Rust / backend) |
| 07 | [07-openstreetmap-integration.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-07-Openstreetmap-Integration) | Tiles, Nominatim, OSRM, Overpass, ODbL, policies |
| 08 | [08-architecture.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-08-Architecture) | C4, module boundaries, data flow, diagrams |
| 09 | [09-data-model-and-api.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-09-Data-Model-And-Api) | Entities, API contract, precision & freshness |
| 10 | [10-security-and-privacy.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-10-Security-And-Privacy) | Threat model, controls, privacy by design |
| 11 | [11-qa-and-verification.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-11-Qa-And-Verification) | Test levels, automatic QA pipelines, exit criteria |
| 12 | [12-deployment-and-operations.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-12-Deployment-And-Operations) | Environments, CI/CD, rollback, monitoring |
| 13 | [13-maintenance-and-sustainability.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-13-Maintenance-And-Sustainability) | Change, versioning, tech-debt, support |
| 14 | [14-risk-register-and-assumptions.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-14-Risk-Register-And-Assumptions) | Risks, issues, assumptions, dependencies |
| 15 | [15-traceability-matrix.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-15-Traceability-Matrix) | Requirement → design → code → evidence |
| 16 | [16-glossary-and-references.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-16-Glossary-And-References) | Glossary, OSM references, ADRs |
| 17 | [17-spiral-execution-plan.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/SDLC-17-Spiral-Execution-Plan) | Spiral model, turns S0–S6, four stages per turn, exit criteria, critical path |

## Conventions

- Requirement IDs: `FR-*` (functional), `NFR-*` (non-functional), `TR-*`
  (technical). Every FR/NFR/TR maps to at least one traceability row.
- Diagrams are Mermaid inside Markdown (never binary). See `docs/uml/`.
- Architecture-significant changes need an ADR (see `docs/adr/`).
- Security changes need a regression test **and** a fail-closed test.
- New dependencies update `THIRD\_PARTY\_NOTICES.md` in the same PR.

## How to use this set

1. Start at 00-overview, then 01 → 05 for *what* is built.
2. 06 → 09 for *how* it is built (including all OSM integration).
3. 10 → 12 for *how it stays safe and shipped*.
4. 13 → 16 for operations, risks, traceability and terms.
5. **17** for the execution model and spiral plan (S0–S6).

