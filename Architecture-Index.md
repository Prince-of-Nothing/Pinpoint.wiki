> **Wiki page.** Source: [`docs/architecture/README.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/architecture/README.md). This is the canonical copy.

# Architecture Documentation

This directory contains the **arc42-structured** architecture documentation for **Pinpoint**. Each file corresponds to a standard arc42 section. Diagrams follow the C4 model and are stored in [`diagrams/`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Index).

## arc42 Sections

| Section | File |
|---------|------|
| 1. Introduction and Goals | [introduction-and-goals.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Introduction-And-Goals) |
| — Scope and MVP Boundaries | [scope-and-mvp-boundaries.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Scope-And-Mvp-Boundaries) |
| 2. Constraints | [constraints.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Constraints) |
| 3. Context and Scope | [context-and-scope.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Context-And-Scope) |
| 4. Solution Strategy | [solution-strategy.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Solution-Strategy) |
| — Architecture Models | [architecture-models.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Architecture-Models) |
| 5. Building Block View | [building-block-view.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Building-Block-View) |
| 6. Runtime View | [runtime-view.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Runtime-View) |
| 7. Deployment View | [deployment-view.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Deployment-View) |
| 8. Crosscutting Concepts | [crosscutting-concepts.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Crosscutting-Concepts) |
| 9. Architecture Decisions | [architecture-decisions-link.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Architecture-Decisions-Link) (index into [ADRs](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/adr/README.md)) |
| 10. Quality Requirements | [quality-requirements.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Quality-Requirements) |
| 11. Risks and Technical Debt | [risks-and-technical-debt.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Risks-And-Technical-Debt) |
| 12. Glossary | [glossary.md](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Glossary) |

## Deep-dive Documents

These documents provide detailed coverage of specific topics and are referenced from the main arc42 sections:

| Document | Topic |
|---|---|
| [Privacy & Data Handling](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Privacy-And-Data-Handling) | Standalone privacy reference — referenced from §8 |
| [Security Architecture and Data Protection](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Security-Architecture-And-Data-Protection) | Data classification, security boundaries, encryption, authorization control sequence |
| [Security Threats and Controls](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Security-Threats-And-Controls) | Threat-first view across location, identity, social/content, sponsorship, infrastructure |
| [Incident Response Plan](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Incident-Response-Plan) | Severity levels, response stages, evidence handling |
| [Location Sharing Lifecycle](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Location-Sharing-Lifecycle) | Core MVP consent/sharing/expiry flow |
| [Movement Trails and Search Corridors](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Movement-Trails-And-Search-Corridors) | Deferred: opt-in trails, missing-person search workflow |
| [Friend Mosaic Maps](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Friend-Mosaic-Maps) | Deferred: collaborative visited-region maps |
| [Cache and Permission Model](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Cache-And-Permission-Model) | Location-bound content and location-locked/public caches |
| [Messaging and Group Lifecycle](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Messaging-And-Group-Lifecycle) | Deferred: direct messaging, groups, in-chat challenges |

## Related Documentation

- Full documentation structure: [docs/README.md](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/README.md)
- Product scope, requirements, data model, API contract: [docs/reference/](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/README.md)
- Deferred-feature rationale: [docs/explanation/](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Index)
- Architectural decisions: [docs/adr/](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/adr/README.md)

