# Architecture Decision Records (ADRs)
## God Answers: Pray Together

Key tradeoffs analyzed with recommendations for the founder.

---

## ADR-001: Expo Router vs React Navigation

**Decision**: Use **Expo Router** (file-based routing)

| Factor | Expo Router | React Navigation |
|--------|------------|-----------------|
| Learning curve | Lower (file = route) | Higher (imperative config) |
| Deep linking | Built-in, automatic | Manual configuration |
| Web support | First-class | Requires extra setup |
| Community | Growing fast, Expo's direction | Mature, larger ecosystem |
| Trade-off | Less flexible for edge cases | More control, more boilerplate |

**Why Expo Router wins here**: Deep linking is critical for testimony sharing and group invites. File-based routing means less config for a non-coder. Expo is betting their future on it.

---

## ADR-002: Supabase vs Firebase

**Decision**: Use **Supabase**

| Factor | Supabase | Firebase |
|--------|----------|---------|
| Database | Postgres (SQL, powerful) | Firestore (NoSQL, denormalized) |
| Auth | Built-in, simple | Built-in, mature |
| RLS | Native Postgres RLS | Security Rules (different syntax) |
| Real-time | Built-in | Built-in |
| Pricing | Generous free tier, predictable | Can spike unexpectedly |
| Edge Functions | Deno-based | Cloud Functions (Node) |
| Vendor lock-in | Low (standard Postgres) | High (proprietary) |

**Why Supabase wins here**: Prayer request visibility rules (private/group/global) map perfectly to Postgres RLS policies. SQL is more powerful for the analytics queries you'll need. Lower vendor lock-in means you can migrate if needed. The founder's IT background will appreciate standard SQL.

---

## ADR-003: Content Moderation Approach

**Decision**: OpenAI Moderation API (Layer 1) + Community Reports (Layer 2) + Manual Review (Layer 3)

**Alternatives considered**:
1. **Manual-only**: Not scalable. Even 100 requests/day would overwhelm one person.
2. **AI-only**: Too many edge cases with prayer content (mentions of illness, distress, etc. would false-positive).
3. **Third-party service (Hive, Amazon Rekognition)**: Overkill and expensive for text-only v1.

**Why this hybrid approach**: OpenAI Moderation API is free and catches obvious abuse. Community reporting catches context-dependent issues. Manual review handles edge cases. This scales from 10 to 10,000 users without changing architecture.

**Critical note**: Prayer content is inherently sensitive. "Please pray for my cancer" should NOT be flagged. The moderation thresholds must be tuned specifically for prayer/faith context. Plan to spend time calibrating.

---

## ADR-004: Notification Architecture

**Decision**: Expo Push Notifications + Supabase Database Webhooks

**Why not FCM/APNs directly?** Expo's push service abstracts both platforms with a single API. For a non-coder, managing FCM tokens and APNs certificates is unnecessary complexity.

**Flow**:
```
Database event (e.g., new prayer_action)
  → Supabase Database Webhook
  → Supabase Edge Function
  → Expo Push API (sends to both iOS + Android)
  → User's device
```

**Phase 2 upgrade path**: If you outgrow Expo Push (>10K concurrent users), migrate to OneSignal or direct FCM/APNs.

---

## ADR-005: Offline Strategy

**Decision**: Optimistic UI with local queue + background sync

**Why this matters**: Target users include people in developing countries, on limited data plans, or in low-connectivity situations. A prayer app that fails when you have no signal fails at the worst possible moment.

**Implementation**:
- Use `@react-native-async-storage/async-storage` for local queue
- Use `@react-native-community/netinfo` for connectivity detection
- Queue: prayer submissions, "I prayed" actions, encouragements
- On reconnect: flush queue to Supabase in order
- UI shows: "Saved — will sync when online" badge

---

## ADR-006: Prayer Companion Implementation

**Decision**: Lottie animations + client-side trigger logic + server-side message content

**Alternatives considered**:
1. **Rive animations**: More interactive but smaller community, harder to find assets
2. **React Native Reanimated only**: Lighter but less expressive for character animation
3. **Full AI chatbot**: Impressive but massive scope creep and theological risk

**Why Lottie + static triggers**: Lottie is battle-tested in React Native, has a huge free asset library (LottieFiles), and Claude can help customize animations. Server-side messages mean you can update what the companion says without an app update. Client-side triggers keep it responsive without server round-trips.

**Phase 2 path**: Add Claude API for contextual, AI-generated encouragement messages (with theological review guardrails).

---

## ADR-007: Monetization Timing

**Decision**: Launch 100% free. Do not build subscription infrastructure until retention signals are proven.

**Signals required before building payments**:
- DAU > 500
- Day-7 retention > 30%
- Organic testimony sharing happening (>10/week)
- Users asking "is there a premium version?"

**Why wait**: RevenueCat integration, subscription UI, paywall logic, and entitlement management is 2–3 weeks of work. That time is better spent on retention and growth features in the early months. A prayer app with paywalls too early will feel exploitative and damage trust.

**When ready**: Use RevenueCat (manages both App Store + Google Play subscriptions with one SDK).

---

## ADR-008: State Management

**Decision**: React Context + custom hooks (no Redux, no Zustand)

**Why**: The app's state is relatively simple:
- Auth state (one context)
- Language state (one context)
- Prayer Companion state (one context)
- Everything else is server state fetched via Supabase

For server state caching, consider `@tanstack/react-query` with Supabase — it handles caching, refetching, and optimistic updates elegantly. But start with simple `useEffect` + `useState` and add React Query when complexity warrants it.

---

## ADR-009: Multi-Language Devotional Content

**Decision**: Human-reviewed AI-generated content, stored per-language in database

**Process**:
1. Claude drafts devotionals in English
2. Claude translates to target languages
3. Founder + native speaker reviewers verify theological accuracy and cultural sensitivity
4. Approved content inserted into `devotional_entries` table

**Why not real-time AI translation?** Devotional content is theologically sensitive. A mistranslation of Scripture could cause real harm. Pre-reviewed content is safer and faster to serve.

---

## ADR-010: No Chat/Messaging (v1)

**Decision**: Do not build direct messaging between users in v1.

**Why**: Chat between strangers in a context where people share vulnerability is a massive abuse vector. It requires:
- Real-time infrastructure (Supabase Realtime could work, but adds complexity)
- Moderation of private messages (legal and ethical minefield)
- Blocking, reporting, and potentially mandatory reporting for minors
- Significant increase in moderation workload

**Alternative**: The encouragement message feature on prayer cards provides lightweight, one-directional, moderated communication. This gives the emotional connection without the risk.

**Phase 3+ consideration**: If community demand is high, consider moderated group chat within Tribes (not 1:1 DMs).

---

## ADR-011: App vs Web Priority

**Decision**: Mobile-first. Web is a companion, not a replacement.

**What "mobile-first" means in practice**:
- All designs start as mobile wireframes
- Web (Expo Web) gets the same React Native components, responsive but not redesigned
- Vercel/Next.js is ONLY for: marketing site, testimony public pages, group invite pages
- The "real app" lives on phones

**Why**: Prayer is an intimate, personal act. People pray from bed, from their car, from a hospital waiting room — not from a desktop browser. Mobile notifications are the primary engagement driver. The web is for discovery and sharing, not daily use.
