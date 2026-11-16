> **Wiki page.** Source: [`docs/architecture/building-block-view.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/architecture/building-block-view.md). This is the canonical copy.

# 5. Building Block View

## 5.1 Whitebox Overall System

1. **User mobile apps:** Android and iPhone clients for profiles, statuses, map,
   location permissions, sharing controls, caches, chat, media, and notifications.
2. **Backend server and APIs:** authenticated entry point for mobile clients;
   validates requests, applies authorization, rate limits, and returns only data
   allowed by the viewer relationship.
3. **Identity service:** accounts, immutable user IDs, usernames, pseudonymous
   names, devices, sessions, recovery, and username cooldowns.
4. **Relationship service:** friends, consent, blocks, groups, membership, and
   profile visibility rules.
5. **Location service:** encrypted updates, expiry, coarse display, and access
   checks.
6. **Movement and discovery service:** opt-in trail storage, visited-region tiles,
   friend-mosaic composition, route/heading/speed analysis, uncertainty corridors,
   cache-area intersection, missing-person activation, recipient checks, and access
   logs.
7. **Content services:** caches, messaging, prompts, challenges, media, moderation,
   and reports.
8. **Optional services:** calls and future creative workloads isolated from private
   location data.
9. **Operations:** queues, notifications, audit events, monitoring, backups, and
   incident response.

See [Architecture Models](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Architecture-Models) for the high-level
technology/model choices underlying these building blocks, and
[Domain Data Model](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/domain-data-model.md) for the entity-level detail.

## 5.1a As built (September MVP)

The MVP is a modular monolith in `backend/`:

```mermaid
flowchart LR
    Browser["Web client<br/>backend/web (HTML/JS + Leaflet)"] -->|HTTPS JSON, Bearer JWT| API
    subgraph API["FastAPI application (backend/app)"]
        MW["core/middleware.py<br/>security headers, body limit"]
        ERR["core/errors.py<br/>Problem Details"]
        DEPS["api/deps.py<br/>token + session validation, RBAC, audited denials"]
        AUTH["api/auth.py<br/>register, login, refresh, sessions, password"]
        SOC["api/users.py, friendships.py, blocks.py<br/>profiles and relationships"]
        LOC["api/location_shares.py, locations.py<br/>directional consent, recipient view"]
        CHK["api/checkins.py"]
        ADM["api/admin.py"]
        SVC["services/<br/>passwords, tokens, sessions, ratelimit,<br/>audit, relationships, locations"]
    end
    API -->|SQLAlchemy, app_runtime role| PG[(PostgreSQL)]
    API -->|rate-limit counters| RD[(Redis)]
    Browser -->|tiles| OSM[OpenStreetMap tile server]
```

| Planned building block | MVP implementation |
|---|---|
| User mobile apps | Web client (`backend/web`); Flutter deferred ([ADR 0004](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/adr/web-client-for-mvp-demonstration.md)) |
| Backend server and APIs | `backend/app` (FastAPI) |
| Identity service | `api/auth.py`, `services/{passwords,tokens,sessions}.py`, `models/{user,auth_session}.py` |
| Relationship service | `api/{friendships,blocks,users}.py`, `services/relationships.py` |
| Location service | `api/{location_shares,locations}.py`, `services/locations.py` |
| Operations | `services/{audit,ratelimit}.py`, `api/admin.py`, `app/cli.py` |
| Movement/discovery, content, optional services | Deferred |

## 5.2 Level 2: Component Breakdown

### Location service and movement/discovery service

The most safety-critical building blocks. See:
- [Location Sharing Lifecycle](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Location-Sharing-Lifecycle)
- [Movement Trails and Search Corridors](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Movement-Trails-And-Search-Corridors)
- [Friend Mosaic Maps](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Friend-Mosaic-Maps)
- [Cache and Permission Model](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Cache-And-Permission-Model)

### Identity and relationship service

See [Actors and Accounts](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/actors-and-accounts.md) and
[Profile and Visibility Model](https://github.com/Prince-of-Nothing/Pinpoint/blob/main/docs/reference/profile-and-visibility-model.md).

### Content services (messaging, prompts, challenges)

See [Social and Community Features](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Social-And-Community-Features),
[Messaging and Group Lifecycle](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Messaging-And-Group-Lifecycle),
[Daily Prompts and Media](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Daily-Prompts-And-Media), and
[Friend Challenges and Group Prompts](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Friend-Challenges-And-Group-Prompts).

---
*Part of the [architecture documentation](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Index) (arc42 §5, C4 Levels 2–3:
Container/Component). Keep this in sync with the actual code structure — update it
in the same PR that changes module boundaries.*

