# PROJECT GUIDE — God Answers: Pray Together
> The concise north-star document. Reference this at the start of every build session.

---

## Vision

**God Answers: Pray Together** exists for two purposes:

1. **Connect seekers to God through answered prayer.** Millions of people feel spiritually alone — stuck in anxiety, health crises, relational pain, or financial stress. They need to know that God hears them and that real people care. This app lets anyone, anywhere, share what's on their heart and receive prayer from real volunteers within hours. Over time, they see a tangible record of how God answered — building faith through evidence, not theory.

2. **Give everyday Christians a real ministry channel.** Millions of believers love God and love to pray, but have no formal ministry role. This app puts a meaningful ministry in their pocket: three real people a day, lifted up in prayer, from their phone. No stage required. No seminary degree needed. Just a willing heart.

As these two groups intersect, a third emerges: **small organic prayer circles** (Tribes) — 3 to 10 friends, family members, or online companions who share life, pray for each other, and extend compassion to outsiders.

---

## Core Promise

> *"You never pray alone. You see what God has done."*

---

## Target Users (v1)

| Persona | Who they are | What they need |
|---------|-------------|---------------|
| **Seekers** | People experiencing loneliness, anxiety, health issues, financial stress, grief, relational pain, faith doubts | To feel heard; to experience God answering prayer |
| **Volunteers** | Christians who love to pray but lack a ministry outlet | A meaningful daily rhythm of intercession for real people |
| **Tribes** | Small groups of 3–10 (friends, family, online circles) | A simple shared space to pray and see answers together |

---

## Core v1 Features (in priority order)

1. **"I Need Prayer" flow** — Submit a request with category, visibility, and anonymity controls
2. **"Pray for 3 People" volunteer queue** — Swipeable cards with "I Prayed" + optional encouragement
3. **"Someone prayed for you" notifications** — The emotional hook that keeps seekers coming back
4. **Answered prayer + testimony flow** — Mark requests as answered, share the story
5. **Testimony feed** — Global anonymized feed of what God has done
6. **Prayer Companion bot** — Floating animated guide with contextual nudges (morning prayer, evening prayer, reminders, tutorials, milestones)
7. **Tribes (small groups)** — Create, invite, share group requests, adopt outside requests
8. **Morning/evening devotionals** — Short scripture + reflection, leads into intercession
9. **Localization** — Runtime language switching: EN, ES, KO, ZH, JA, VI
10. **Content moderation** — AI auto-check + community reports + manual review

---

## UX Philosophy

- **Mobile-first, always.** Design for one-handed phone use. Web is a companion for sharing/discovery.
- **One primary action per screen.** Never overwhelm.
- **Gentle, warm, inviting.** No religious jargon. A seeker who's never been to church should feel welcome.
- **The Prayer Companion** is a friendly presence, not a nag. Dismissable, customizable, celebrates milestones.
- **Speed to first action < 60 seconds.** Install → sign up → submit request OR pray for someone.
- **Study Hallow, Pray.com, Echo Prayer, Prayer Mate** for best-in-class onboarding and engagement patterns.

---

## Tech Stack (one-liner)

React Native + Expo (TypeScript) | Supabase (Auth, Postgres, RLS, Edge Functions) | Next.js on Vercel (web pages) | expo-notifications | react-i18next | lottie-react-native

---

## Build Phases

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| **Phase 1** | Weeks 1–5 | Working MVP: auth, requests, volunteer queue, testimonies, basic companion |
| **Phase 2** | Weeks 6–9 | Localization (6 languages), tribes, habit engine, notifications |
| **Phase 3** | Weeks 10–14 | Viral mechanics: testimony sharing pages, deep links, invite flows, analytics |
| **Phase 4** | Weeks 15–20 | App store launch, social campaign, moderation dashboard, polish |
| **Phase 5** | Week 20+ | Monetization (only after retention signals proven) |

---

## Non-Goals (v1)

- No church dashboards
- No billing/payments
- No AI-generated prayers
- No video/audio content
- No user-to-user chat/messaging
- No gamification/leaderboards
- No complex matching algorithms

---

## The Founder

**Background**: 30-year IT solution architect + 26-year Bible teacher. Non-coder with deep systems thinking. Building with Claude Code assistance.

**The story**: *"I've built systems my whole life, but nothing mattered like seeing people actually meet God in prayer. This app is where my two worlds meet."*

This narrative drives the product, the marketing, and the community.

---

## Quick Reference: Key Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Claude Code project instructions (auto-read every session) |
| `docs/DOCUMENT_1_MASTER_ENGINEERING_SPEC.md` | Full engineering spec, data model, screens |
| `docs/DOCUMENT_2_LAUNCH_VIRAL_PLAYBOOK.md` | Launch strategy, social calendar |
| `docs/ARCHITECTURE_DECISIONS.md` | Technical tradeoff decisions |
| `docs/PROJECT_GUIDE.md` | This file — the north star |
