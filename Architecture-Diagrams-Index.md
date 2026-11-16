> **Wiki page.** Source: [`docs/architecture/diagrams/README.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/architecture/diagrams/README.md). This is the canonical copy.

# Architecture Diagrams

Diagrams here follow the **C4 model** levels plus UML class/sequence views.
All are written as text (Mermaid) so they are diffable and reviewable in pull
requests, and never silently drift out of sync with the code.

## C4 Model Levels

| Level | File | Purpose | Status |
|-------|------|---------|--------|
| 1. Context | [`context-diagram.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Context-Diagram) | System + external actors/systems ([§3](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Context-And-Scope)) | Implemented |
| 2. Container | [`container-diagram.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Container-Diagram) | Deployable/runnable units ([§5](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Building-Block-View)) | Implemented |
| 3. Component | [`component-backend-api.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Component-Backend-Api) | Internals of the API service ([§5.2](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Building-Block-View)) | Implemented (matches `backend/app/`) |
| Deployment | [`deployment-diagram.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Deployment-Diagram) | Physical/infra topology ([§7](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Deployment-View)) | Implemented |

## UML Views

| View | File | Purpose |
|------|------|---------|
| Class diagram — domain | [`class-domain-model.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Class-Domain-Model) | Persistent entities, columns, constraints (`backend/app/models/`) |
| Class diagram — security | [`class-security-components.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Class-Security-Components) | Service-layer facades, policies, repositories (patterns applied) |
| Sequence — login | [`sequence-login.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Sequence-Login) | Rate limit → lockout/anti-enumeration → session + JWT issuance |
| Sequence — authorized read | [`sequence-authorized-location-read.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Sequence-Authorized-Location-Read) | The 9-step complete-mediation control sequence |
| Sequence — consent lifecycle | [`sequence-friendship-consent.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Diagrams-Sequence-Friendship-Consent) | Friendship → consent → read → revoke → block |

Runtime scenarios in prose live in [§6 Runtime View](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Runtime-View);
the pattern catalogue that names each component is
[Design Patterns and Principles](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/design-patterns.md).

## Getting Started

Use the example below as a starting template for a new *context* diagram:

```mermaid
C4Context
    title System Context diagram for LocationSharingApp

    Person(user, "User", "A person sharing their location with friends")
    System(app, "LocationSharingApp", "Lets users share real-time location with friends")
    System_Ext(push, "Push Notification Service", "Delivers alerts to mobile devices")
    System_Ext(maps, "Map Provider", "Renders maps and geocoding")

    Rel(user, app, "Shares location, views friends' locations")
    Rel(app, push, "Sends notifications via")
    Rel(app, maps, "Requests map tiles / geocoding from")
```

## Adding Diagrams

- Keep this README's table up to date with the files that actually exist.
- A diagram that describes code must change in the **same PR** as the code
  (docs-as-code rule in [`CONTRIBUTING.md`](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Contributing-Details)).
- Use Mermaid for sequence/structure diagrams; PlantUML only when Mermaid
  cannot express the view.
- Keep diagram titles descriptive and reference them from the architecture
  documents they illustrate.

**Tips:**
- Use Mermaid for sequence diagrams and simple structure diagrams
- Use PlantUML for complex component diagrams if needed
- Keep diagram titles descriptive
- Reference diagrams from the main architecture documents

