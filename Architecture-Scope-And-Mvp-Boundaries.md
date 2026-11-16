> **Wiki page.** Source: [`docs/architecture/scope-and-mvp-boundaries.md`](https://github.com/Prince-of-Nothing/Pinpoint/blob/2f39d4fbbbbf93a110cca27db43b5299396b6b04/docs/architecture/scope-and-mvp-boundaries.md). This is the canonical copy.

# Scope and MVP Boundaries

## Essential

- Android and iPhone support.
- Trusted friend groups and duration-based or continuous live location sharing.
- OpenStreetMap-based map with freshness and accuracy indicators.
- Built-in routing or export to another installed maps app.
- Location caches with named-friend or area-based access, expiry, revocation, and
  reporting.
- Consent, stop-sharing, blocking, deletion, privacy, and abuse controls.

## Optional or later

- Direct messaging, voice calls, and video calls.
- Interest- and availability-based matching with random group chats.
- Creator-led groups with rules and moderation.
- Daily prompts, media sharing, ratings, discovery, and prompt suggestions.
- Coding challenges and other creative prompt activities.
- Private safety, ethics, or vulnerability reports with optional anonymity and
  status tracking.

Every optional feature gets its own permissions and moderation rules; joining a
group must never grant location access.

See [Social and Community Features](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Social-And-Community-Features)
and [Creative and Playful Features](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Creative-And-Playful-Features)
for detail on the optional/later feature set, and
[Roadmap and Open Decisions](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Explanation-Development-Roadmap-And-Evidence) for
sequencing.

---
*Referenced from [§1 Introduction and Goals](https://github.com/Prince-of-Nothing/Pinpoint/wiki/Architecture-Introduction-And-Goals).*

