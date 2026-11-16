> **Wiki page.** Source: [`docs/architecture/constraints.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/architecture/constraints.md). This is the canonical copy.

# 2. Architecture Constraints

## 2.1 Technical Constraints

| Constraint | Background / Rationale |
|------------|-------------------------|
| Android and iPhone are the primary target platforms | Background location permission handling differs significantly per platform; Android is the most realistic first production target, with iPhone and web following validated battery/permission behavior (see [Technology Stack and Infrastructure](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/technology-stack-and-infrastructure.md)) |
| Frozen MVP technology stack | See [ADR-0002](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/adr/0002-adopt-pinpoint-product-direction.md) and [Technology Stack and Infrastructure](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/technology-stack-and-infrastructure.md): Flutter mobile client, FastAPI + SQLAlchemy + Alembic backend, PostgreSQL, Redis + Celery, S3-compatible object storage, OIDC/OAuth 2.0 with PKCE, authenticated WebSocket gateway, OSM-derived map provider |
| Public OSM tile/Nominatim services are not a production SLA | Suitable for careful prototypes only; production needs a compliant hosted tile/routing provider behind a replaceable adapter (see [Research Notes and References](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Research-Notes-And-References)) |
| Modular monolith, not microservices, for the MVP | One versioned API, one relational database, one worker process, one object-storage boundary, one realtime gateway — easier to secure, test, deploy, and explain; interfaces are kept separable for future scaling (see [Technology Stack and Infrastructure](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/technology-stack-and-infrastructure.md)) |

## 2.2 Organizational Constraints

| Constraint | Background / Rationale |
|------------|-------------------------|
| Internship timeline (DAS internship, September MVP + Oct–Dec continuation) | See [DAS Internship Alignment](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Das-Internship-Alignment) and [Development Roadmap and Evidence](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Development-Roadmap-And-Evidence) for the week-by-week plan and evidence checklist |
| September MVP scope is deliberately narrow | Location trails, friend mosaics, caches, groups, prompts, and moderation are explicitly deferred so the safety foundation ships first (see [§1.5](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Introduction-And-Goals#15-mvp-requirements-overview)) |

## 2.3 Conventions

| Convention | Background / Rationale |
|------------|-------------------------|
| Documentation follows Diátaxis + arc42 + ADRs | See [docs/README.md](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/README.md) |
| Every architecturally significant control uses a 5-question format (problem, relevance, implementation, test, limitation) | See [Security Control Register](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/security-control-register.md) |
| REQ → UI → API → DB → security control → test → evidence traceability | See [Requirements Traceability Matrix](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/requirements-traceability-matrix.md) |

## 2.4 Regulatory / Privacy Constraints

Location-sharing apps carry strong privacy/legal obligations. See
[Privacy and Data Handling](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Privacy-And-Data-Handling) for the full model
(collection minimization, retention, consent, GDPR-style rights) and
[Research Notes and References](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Research-Notes-And-References)
for the specific external sources consulted (OSM tile/Nominatim policies, Android/
iOS background location policies, OAuth/PKCE RFCs, OWASP ASVS/API Top 10).

---
*Part of the [architecture documentation](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Index) (arc42 §2).*

