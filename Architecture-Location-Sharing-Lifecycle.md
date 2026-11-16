> **Wiki page.** Source: [`docs/architecture/location-sharing-lifecycle.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/architecture/location-sharing-lifecycle.md). This is the canonical copy.

# Location Sharing Lifecycle

**Selection:** A user selects people, a group, or a sharing duration.

**Consent:** The recipient accepts or declines; no silent enrollment is allowed.

**Display:** The app displays active sharing, last update, accuracy, and expiry.

**Control:** Either side can stop, revoke, block, or report the relationship.

**Expiry:** Expired sessions stop collection and move to deletion or coarse history
according to retention rules.

Background location requires progressive Android/iPhone permission requests and
must degrade clearly when the OS pauses updates.

Advanced sharing can include a movement trail and estimated travel corridor for
selected trusted people. This is opt-in, separately permissioned, and never visible
to ordinary friends or non-friends. See
[Movement Trails and Search Corridors](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Movement-Trails-And-Search-Corridors).

---
*Part of [§5 Building Block View](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Building-Block-View) / [§6 Runtime View](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Runtime-View).*

