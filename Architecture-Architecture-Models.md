> **Wiki page.** Source: [`docs/architecture/architecture-models.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/architecture/architecture-models.md). This is the canonical copy.

# Architecture Models

- **Maps:** OpenStreetMap with attribution and a suitable tile provider.
- **Routing:** licensed in-app routing plus external map deep links or coordinate
  export.
- **Mobile:** shared cross-platform code where practical, with native Android and
  iPhone background-location handling.
- **Backend:** accounts, relationships, consent, encrypted location data, caches,
  chats, groups, media, moderation, and expiry jobs.
- **Feature boundaries:** location, social, creative, and experimental features use
  separate permissions, data retention, and abuse controls.
- **AI:** not required for the foundation. Future recommendations or moderation
  assistance must be optional, reviewable, and never treated as proof of safety.

---
*Referenced from [§4 Solution Strategy](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Solution-Strategy) and
[§5 Building Block View](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Building-Block-View).*

