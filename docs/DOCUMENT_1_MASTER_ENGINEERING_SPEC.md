# Document 1 – Master Engineering & Architecture Spec
## God Answers: Pray Together

> **Refined version** — incorporates SaaS architecture best practices, content moderation,
> abuse prevention, realistic timelines, mobile-first UX patterns, and the Prayer Companion bot.

---

## 0. Founding Narrative & Positioning

**What does a 30-year solution architect in IT and a 26-year Bible teacher with a passion for prayer have in common?**

*God Answers: Pray Together*

I've spent three decades designing systems that connect people and data, and over two decades helping people connect with God through Scripture and prayer. This app is where those two worlds meet: a simple tool that lets anyone, anywhere, be heard, be prayed for, and see how God answers prayer — together with a real praying community.

This narrative is the spine of every product decision, every screen, and every piece of content.

---

## 1. Mission, Target Users & Core Promise

### Mission
1. Help everyday people who feel alone or stuck experience God's nearness through real answered prayer.
2. Give ordinary praying Christians a real ministry from their phone — three real people a day, lifted up in prayer.
3. Grow thousands of small, organic "prayer circles" that care for each other and for outsiders.

### Target Users (v1)
| Persona | Description | Primary need |
|---------|-------------|-------------|
| **Seekers / Strugglers** | People experiencing relational pain, anxiety, health crises, financial stress, faith doubts, loneliness | Feel heard; experience God answering |
| **Prayer Volunteers** | Christians who love to pray but lack a formal ministry role | A channel to serve meaningfully |
| **Micro-groups (Tribes)** | 3–10 friends, family, or online companions | Simple shared prayer + accountability |

### Core Promise
> *"You never pray alone. You see what God has done."*

### UX Philosophy
- **Mobile-first, always.** Every screen is designed for one-handed phone use first. Web is a companion, not the primary experience.
- One primary action per screen.
- Gentle, non-jargony language. No "Christianese" that alienates seekers.
- Warm color palette, soft animations, generous whitespace.
- Accessibility: large tap targets, high contrast text, screen reader support.
- Study and borrow the best viral features and onboarding flows from **Hallow**, **Pray.com**, **Echo Prayer**, and **Prayer Mate**.

---

## 2. Tech Stack & Non-Functional Constraints

| Layer | Technology | Why |
|-------|-----------|-----|
| **Mobile** | React Native + Expo (TypeScript) | Single codebase for iOS + Android + Expo Web. Expo EAS for builds. |
| **Backend** | Supabase (Auth, Postgres, Storage, RLS, Edge Functions, Cron) | Generous free tier, real-time subscriptions, built-in auth. |
| **Web** | Next.js on Vercel | Marketing site, public testimony pages, group invite pages, SEO. |
| **Notifications** | Expo Push Notifications + Supabase Edge Functions (scheduling) | Native push is the #1 retention driver for this app. |
| **Analytics** | PostHog (self-hosted or cloud) | Privacy-friendly, event tracking, funnels, retention cohorts. |
| **Content Moderation** | OpenAI Moderation API + manual review queue | Non-negotiable for a platform handling vulnerable people. |
| **AI Assistants** | Claude + Claude Code | Code generation, UX copy, localization stubs, script refinement. |
| **Localization** | react-i18next + expo-localization | Runtime language switching: EN, ES, KO, ZH, JA, VI. |

### Non-Functional Requirements
- **Cold start to first action < 30 seconds** (install → sign up → submit request OR pray for someone).
- **Offline resilience**: Queue prayer submissions and "I prayed" actions locally; sync when online. Many target users have unreliable connectivity.
- **Latency**: API responses < 500ms p95 for all core flows.
- **Privacy by design**: No emails or personal data exposed to volunteers by default. All volunteer-facing data is anonymized.

---

## 3. Data Model (Supabase / Postgres)

### 3.1 Core Tables

```sql
-- ============================================================
-- USERS
-- ============================================================
CREATE TABLE public.users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  auth_id       UUID UNIQUE NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name  TEXT NOT NULL,
  avatar_url    TEXT,
  role          TEXT NOT NULL DEFAULT 'both' CHECK (role IN ('seeker', 'volunteer', 'both')),
  preferred_language TEXT NOT NULL DEFAULT 'en' CHECK (preferred_language IN ('en','es','ko','zh','ja','vi')),
  onboarding_completed BOOLEAN DEFAULT FALSE,
  push_token    TEXT,               -- Expo push token
  timezone      TEXT DEFAULT 'UTC',
  created_at    TIMESTAMPTZ DEFAULT now(),
  updated_at    TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_users_auth_id ON public.users(auth_id);
CREATE INDEX idx_users_role ON public.users(role);

-- ============================================================
-- PRAYER REQUESTS
-- ============================================================
CREATE TABLE public.prayer_requests (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  text        TEXT NOT NULL,
  category    TEXT NOT NULL CHECK (category IN (
    'loneliness', 'marriage', 'health', 'finances', 'faith', 'family',
    'anxiety', 'grief', 'work', 'relationships', 'other'
  )),
  visibility  TEXT NOT NULL DEFAULT 'global' CHECK (visibility IN ('private', 'group', 'global')),
  group_id    UUID REFERENCES public.prayer_groups(id) ON DELETE SET NULL,
  anonymous   BOOLEAN DEFAULT FALSE,
  status      TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'answered', 'archived')),
  prayer_count INT DEFAULT 0,        -- denormalized counter for performance
  moderation_status TEXT DEFAULT 'pending' CHECK (moderation_status IN ('pending', 'approved', 'flagged', 'rejected')),
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_requests_status ON public.prayer_requests(status, moderation_status);
CREATE INDEX idx_requests_user ON public.prayer_requests(user_id);
CREATE INDEX idx_requests_category ON public.prayer_requests(category);
CREATE INDEX idx_requests_created ON public.prayer_requests(created_at DESC);
CREATE INDEX idx_requests_group ON public.prayer_requests(group_id) WHERE group_id IS NOT NULL;

-- ============================================================
-- PRAYER GROUPS (Tribes)
-- ============================================================
CREATE TABLE public.prayer_groups (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  created_by  UUID NOT NULL REFERENCES public.users(id),
  name        TEXT NOT NULL,
  description TEXT,
  type        TEXT NOT NULL DEFAULT 'tribe' CHECK (type IN ('tribe', 'public')),
  template    TEXT CHECK (template IN ('friends', 'family', 'online_circle', 'custom')),
  member_count INT DEFAULT 1,        -- denormalized
  max_members INT DEFAULT 10,
  invite_code TEXT UNIQUE,
  created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_groups_invite ON public.prayer_groups(invite_code);

-- ============================================================
-- GROUP MEMBERS
-- ============================================================
CREATE TABLE public.group_members (
  id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  group_id  UUID NOT NULL REFERENCES public.prayer_groups(id) ON DELETE CASCADE,
  user_id   UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  role      TEXT NOT NULL DEFAULT 'member' CHECK (role IN ('owner', 'admin', 'member')),
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(group_id, user_id)
);

CREATE INDEX idx_gm_group ON public.group_members(group_id);
CREATE INDEX idx_gm_user ON public.group_members(user_id);

-- ============================================================
-- PRAYER ACTIONS ("I prayed" + encouragements)
-- ============================================================
CREATE TABLE public.prayer_actions (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  request_id          UUID NOT NULL REFERENCES public.prayer_requests(id) ON DELETE CASCADE,
  user_id             UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  type                TEXT NOT NULL DEFAULT 'prayed' CHECK (type IN ('prayed', 'encouragement')),
  short_encouragement TEXT,           -- max 280 chars, moderated
  created_at          TIMESTAMPTZ DEFAULT now(),
  UNIQUE(request_id, user_id, type)   -- one "prayed" per user per request
);

CREATE INDEX idx_actions_request ON public.prayer_actions(request_id);
CREATE INDEX idx_actions_user ON public.prayer_actions(user_id);

-- ============================================================
-- TESTIMONIES
-- ============================================================
CREATE TABLE public.testimonies (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  request_id  UUID REFERENCES public.prayer_requests(id) ON DELETE SET NULL,
  user_id     UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  text        TEXT NOT NULL,
  language    TEXT NOT NULL DEFAULT 'en',
  visibility  TEXT NOT NULL DEFAULT 'global_anon' CHECK (visibility IN ('private', 'group', 'global_anon')),
  share_slug  TEXT UNIQUE,            -- for public Vercel page /t/[slug]
  media_url   TEXT,                   -- optional image/video in Supabase Storage
  moderation_status TEXT DEFAULT 'pending' CHECK (moderation_status IN ('pending', 'approved', 'flagged', 'rejected')),
  created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_testimonies_user ON public.testimonies(user_id);
CREATE INDEX idx_testimonies_visibility ON public.testimonies(visibility, moderation_status);
CREATE INDEX idx_testimonies_slug ON public.testimonies(share_slug) WHERE share_slug IS NOT NULL;

-- ============================================================
-- DEVOTIONAL ENTRIES
-- ============================================================
CREATE TABLE public.devotional_entries (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  language      TEXT NOT NULL DEFAULT 'en',
  type          TEXT NOT NULL CHECK (type IN ('morning', 'evening')),
  title         TEXT NOT NULL,
  scripture_ref TEXT NOT NULL,
  body          TEXT NOT NULL,
  scheduled_date DATE,               -- optional: tie to specific date
  created_at    TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_devos_lang_type ON public.devotional_entries(language, type);
CREATE INDEX idx_devos_date ON public.devotional_entries(scheduled_date) WHERE scheduled_date IS NOT NULL;

-- ============================================================
-- INVITE LINKS
-- ============================================================
CREATE TABLE public.invite_links (
  id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  group_id  UUID NOT NULL REFERENCES public.prayer_groups(id) ON DELETE CASCADE,
  slug      TEXT UNIQUE NOT NULL,
  uses      INT DEFAULT 0,
  max_uses  INT,                      -- NULL = unlimited
  expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- ============================================================
-- CONTENT MODERATION (CRITICAL — added in refined version)
-- ============================================================
CREATE TABLE public.moderation_queue (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  content_type  TEXT NOT NULL CHECK (content_type IN ('prayer_request', 'testimony', 'encouragement')),
  content_id    UUID NOT NULL,
  content_text  TEXT NOT NULL,
  auto_score    FLOAT,                -- AI moderation confidence score
  auto_result   TEXT CHECK (auto_result IN ('pass', 'flag', 'block')),
  manual_result TEXT CHECK (manual_result IN ('approved', 'rejected', 'escalated')),
  reviewer_id   UUID REFERENCES public.users(id),
  created_at    TIMESTAMPTZ DEFAULT now(),
  reviewed_at   TIMESTAMPTZ
);

CREATE INDEX idx_mod_pending ON public.moderation_queue(manual_result) WHERE manual_result IS NULL;

-- ============================================================
-- USER BLOCKS & REPORTS (CRITICAL — added in refined version)
-- ============================================================
CREATE TABLE public.user_reports (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reporter_id   UUID NOT NULL REFERENCES public.users(id),
  reported_user_id UUID REFERENCES public.users(id),
  content_type  TEXT CHECK (content_type IN ('prayer_request', 'testimony', 'encouragement', 'user')),
  content_id    UUID,
  reason        TEXT NOT NULL,
  status        TEXT DEFAULT 'open' CHECK (status IN ('open', 'reviewed', 'actioned', 'dismissed')),
  created_at    TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE public.user_blocks (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  blocker_id  UUID NOT NULL REFERENCES public.users(id),
  blocked_id  UUID NOT NULL REFERENCES public.users(id),
  created_at  TIMESTAMPTZ DEFAULT now(),
  UNIQUE(blocker_id, blocked_id)
);

-- ============================================================
-- ANALYTICS EVENTS (lightweight, before PostHog is wired)
-- ============================================================
CREATE TABLE public.analytics_events (
  id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id   UUID REFERENCES public.users(id),
  event     TEXT NOT NULL,            -- e.g., 'first_request', 'first_prayer', 'first_testimony'
  metadata  JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_events_user ON public.analytics_events(user_id);
CREATE INDEX idx_events_event ON public.analytics_events(event);

-- ============================================================
-- PRAYER COMPANION BOT MESSAGES (for the floating bot)
-- ============================================================
CREATE TABLE public.companion_messages (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  trigger     TEXT NOT NULL CHECK (trigger IN (
    'morning_prayer', 'evening_prayer', 'answered_reminder',
    'pray_for_others', 'weekly_verse', 'circle_meetup',
    'app_tutorial', 'welcome', 'milestone'
  )),
  language    TEXT NOT NULL DEFAULT 'en',
  message     TEXT NOT NULL,
  priority    INT DEFAULT 0,          -- higher = shown first
  active      BOOLEAN DEFAULT TRUE,
  created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_companion_trigger ON public.companion_messages(trigger, language, active);
```

### 3.2 Row-Level Security (RLS) Policies

```sql
-- Enable RLS on all tables
ALTER TABLE public.users ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.prayer_requests ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.prayer_groups ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.group_members ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.prayer_actions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.testimonies ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.devotional_entries ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.user_reports ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.user_blocks ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.companion_messages ENABLE ROW LEVEL SECURITY;

-- USERS: read own profile, update own profile
CREATE POLICY "Users can read own profile"
  ON public.users FOR SELECT
  USING (auth.uid() = auth_id);

CREATE POLICY "Users can update own profile"
  ON public.users FOR UPDATE
  USING (auth.uid() = auth_id);

-- PRAYER REQUESTS: complex visibility rules
-- Users see: their own requests + global approved requests + group requests if member
CREATE POLICY "Users can read own requests"
  ON public.prayer_requests FOR SELECT
  USING (user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));

CREATE POLICY "Users can read global approved requests"
  ON public.prayer_requests FOR SELECT
  USING (
    visibility = 'global'
    AND moderation_status = 'approved'
    AND status = 'open'
    -- Exclude requests from users the viewer has blocked
    AND user_id NOT IN (
      SELECT blocked_id FROM public.user_blocks
      WHERE blocker_id = (SELECT id FROM public.users WHERE auth_id = auth.uid())
    )
  );

CREATE POLICY "Users can read group requests if member"
  ON public.prayer_requests FOR SELECT
  USING (
    visibility = 'group'
    AND moderation_status = 'approved'
    AND group_id IN (
      SELECT group_id FROM public.group_members
      WHERE user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid())
    )
  );

CREATE POLICY "Users can insert own requests"
  ON public.prayer_requests FOR INSERT
  WITH CHECK (user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));

CREATE POLICY "Users can update own requests"
  ON public.prayer_requests FOR UPDATE
  USING (user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));

-- PRAYER ACTIONS: users can insert their own, read actions on visible requests
CREATE POLICY "Users can insert prayer actions"
  ON public.prayer_actions FOR INSERT
  WITH CHECK (user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));

CREATE POLICY "Users can read prayer actions on own requests"
  ON public.prayer_actions FOR SELECT
  USING (
    request_id IN (
      SELECT id FROM public.prayer_requests
      WHERE user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid())
    )
  );

-- TESTIMONIES: similar to requests visibility
CREATE POLICY "Users can read global approved testimonies"
  ON public.testimonies FOR SELECT
  USING (visibility = 'global_anon' AND moderation_status = 'approved');

CREATE POLICY "Users can insert own testimonies"
  ON public.testimonies FOR INSERT
  WITH CHECK (user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));

-- DEVOTIONALS: everyone can read
CREATE POLICY "Anyone can read devotionals"
  ON public.devotional_entries FOR SELECT
  USING (true);

-- COMPANION MESSAGES: everyone can read active messages
CREATE POLICY "Anyone can read active companion messages"
  ON public.companion_messages FOR SELECT
  USING (active = true);

-- GROUP MEMBERS: members can see their group's membership
CREATE POLICY "Members can read group membership"
  ON public.group_members FOR SELECT
  USING (
    group_id IN (
      SELECT group_id FROM public.group_members
      WHERE user_id = (SELECT id FROM public.users WHERE auth_id = auth.uid())
    )
  );

-- USER BLOCKS: users manage their own blocks
CREATE POLICY "Users can manage own blocks"
  ON public.user_blocks FOR ALL
  USING (blocker_id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));

-- USER REPORTS: users can insert reports
CREATE POLICY "Users can submit reports"
  ON public.user_reports FOR INSERT
  WITH CHECK (reporter_id = (SELECT id FROM public.users WHERE auth_id = auth.uid()));
```

---

## 4. Prayer Companion Bot (Floating Animated Guide)

### 4.1 Concept
A small, friendly animated character that appears as a **floating action bubble** in the bottom-right corner of the app. Think Duolingo's owl, but gentler — a soft glowing figure (dove? candle? gentle abstract form) with speech bubbles.

### 4.2 Behavior Triggers

| Trigger | When | Example Message |
|---------|------|----------------|
| `welcome` | First app open after sign-up | "Welcome! I'm here to walk with you. Tap me anytime for help." |
| `morning_prayer` | 7–9 AM user's local time | "Good morning! Want to start your day lifting someone up in prayer?" |
| `evening_prayer` | 7–9 PM user's local time | "Before you rest tonight, take a moment to talk to God about your day." |
| `answered_reminder` | 3 days after a request was prayed for | "How's that prayer request going? If God answered, share it — it encourages everyone!" |
| `pray_for_others` | User hasn't opened volunteer queue in 2+ days | "3 people are waiting for prayer today. Want to be the one who shows up?" |
| `weekly_verse` | Sunday morning | "This week's verse: 'Cast all your anxiety on Him because He cares for you.' — 1 Peter 5:7" |
| `circle_meetup` | Before a scheduled group prayer time | "Your prayer circle meets in 30 minutes! Tap to join." |
| `app_tutorial` | User seems stuck (no action for 30s on a new screen) | "Need help? Tap here and I'll walk you through it." |
| `milestone` | After first prayer, first testimony, etc. | "You just prayed for your first person! That matters more than you know." |

### 4.3 Technical Implementation

```
Component: <PrayerCompanion />
├── Appears as Lottie/Rive animated character (floating bubble)
├── Position: bottom-right, above tab bar
├── States: idle (gentle breathing), talking (speech bubble), celebrating (sparkle)
├── Message source: companion_messages table (fetched by trigger + language)
├── Display logic (client-side):
│   ├── Check user's local time for morning/evening triggers
│   ├── Check last_action timestamps for nudge triggers
│   ├── Max 3 messages per day (anti-annoyance)
│   ├── User can dismiss or snooze ("Remind me later" / "Got it")
│   └── User can disable in Settings
├── Animation library: lottie-react-native or react-native-reanimated
└── Speech bubble: simple overlay with rounded corners + pointer
```

### 4.4 Design Principles for the Companion
- **Never pushy.** It suggests, never demands. Dismissable with one tap.
- **Contextually aware.** Shows relevant messages based on time, user behavior, and screen.
- **Celebrates milestones.** Makes the user feel good about participating.
- **Localized.** All messages pulled from `companion_messages` table by language.
- **Customizable.** Users can name it, choose appearance (dove / candle / angel), and set quiet hours.
- **Phase 1**: Static speech bubbles with preset messages.
- **Phase 2**: AI-powered contextual messages using Claude API (optional).

---

## 5. Mobile-First Onboarding Flow

### Critical: The First 60 Seconds

Study Hallow, Pray.com, Echo Prayer, and Prayer Mate. Borrow these patterns:

```
Screen 1: SPLASH (2s)
  - Warm gradient background
  - App logo + "God Answers: Pray Together"
  - Prayer Companion character animates in gently

Screen 2: VALUE PROPOSITION (swipeable, 3 panels)
  Panel A: "You're not alone" — illustration of connected people
  Panel B: "Real people pray for you" — illustration of notification "Someone prayed for you"
  Panel C: "See God answer" — illustration of answered prayer timeline

Screen 3: LANGUAGE SELECTION
  - "What language feels like home?"
  - 6 language buttons with native script: English, Español, 한국어, 中文, 日本語, Tiếng Việt
  - Prayer Companion says: "You can change this anytime!"

Screen 4: IDENTITY (soft, not pushy)
  - "What brings you here today?"
  - Three large illustrated cards:
    ○ "I need prayer" → sets role: seeker
    ○ "I want to pray for others" → sets role: volunteer
    ○ "Both!" → sets role: both
  - This determines initial home screen layout

Screen 5: SIGN UP (minimal friction)
  - Email + password (primary)
  - "Continue with Google" / "Continue with Apple" (secondary)
  - "Sign up takes 10 seconds" — social proof text
  - Skip option that allows limited browsing (view testimonies only)

Screen 6: FIRST ACTION (immediate engagement)
  - If seeker: "What's on your heart right now?" → mini request form
  - If volunteer: "Pray for your first person" → one prayer card
  - If both: choice of either
  - Prayer Companion celebrates: "You just took your first step!"
```

### Key Onboarding Metrics to Track
- Screen-to-screen drop-off rate
- Time from install to first action (target: < 90 seconds)
- Role selection distribution
- Language selection distribution

---

## 6. Core Screens & Flows (MVP)

### 6.1 Home Screen

```
┌─────────────────────────────────┐
│  Good morning, Sam              │
│  ─────────────────────────────  │
│                                 │
│  ┌─────────────┐ ┌───────────┐ │
│  │  🙏 I Need  │ │ ❤️ Pray   │ │
│  │   Prayer    │ │ for Others│ │
│  └─────────────┘ └───────────┘ │
│                                 │
│  ── This Week ──────────────── │
│  │ 12 prayers lifted           │ │
│  │ 3 prayers answered ✨       │ │
│  └─────────────────────────────│ │
│                                 │
│  ── Answered Prayers ───────── │
│  │ "God provided the job I..." │ │
│  │ "My mom's test came back..."│ │
│  └─────────────────────────────│ │
│                                 │
│  ── Daily Devotional ───────── │
│  │ Morning: "Be still and..."  │ │
│  └─────────────────────────────│ │
│                                 │
│               [🕊️ Companion]    │
│                                 │
│  [Home] [Pray] [Groups] [Profile]│
└─────────────────────────────────┘
```

### 6.2 Submit Prayer Request Flow

```
Screen: "What's on your heart?"

┌─────────────────────────────────┐
│  ← Back                        │
│                                 │
│  What's going on?               │
│  ┌─────────────────────────────┐│
│  │ [Multi-line text area]      ││
│  │                             ││
│  │                             ││
│  └─────────────────────────────┘│
│                                 │
│  Category:                      │
│  [Loneliness] [Health] [Family] │
│  [Marriage] [Finances] [Faith]  │
│  [Anxiety] [Grief] [Work]      │
│  [Relationships] [Other]        │
│                                 │
│  Who can see this?              │
│  ○ Just me  ○ My tribe  ● Everyone│
│                                 │
│  □ Keep me anonymous            │
│                                 │
│  [ Submit Prayer Request ]      │
└─────────────────────────────────┘

→ On submit:
  1. Auto-moderate text (AI check)
  2. Insert into prayer_requests (moderation_status: pending → auto-approved if clean)
  3. Show guided prayer screen:
     "Let's pray together right now..."
     [Gentle script that helps them talk to God about what they just shared]
  4. Prayer Companion: "Your request is out there. People are praying."
```

### 6.3 Volunteer "Pray for 3" Queue

```
Screen: "Pray for Others"

┌─────────────────────────────────┐
│  ← Back          3 of 3 left   │
│                                 │
│  ┌─────────────────────────────┐│
│  │ 🏥 Health                   ││
│  │                             ││
│  │ "Please pray for my mom.   ││
│  │  She's going through chemo  ││
│  │  and is scared..."          ││
│  │                             ││
│  │ Posted 2 hours ago          ││
│  │ 7 people have prayed        ││
│  │                             ││
│  │ ┌────────────────────────┐  ││
│  │ │ Send encouragement...  │  ││
│  │ └────────────────────────┘  ││
│  │                             ││
│  │ [ I Prayed 🙏 ]  [ Skip → ]││
│  └─────────────────────────────┘│
│                                 │
│  Prayer Companion:              │
│  "Take a moment. Even a short  │
│   prayer matters."              │
└─────────────────────────────────┘

→ On "I Prayed":
  1. Insert prayer_action
  2. Increment prayer_requests.prayer_count
  3. Send push notification to requester: "Someone just prayed for you 🙏"
  4. If encouragement text provided: moderate, then deliver
  5. Advance to next card (or celebration screen if all 3 done)

→ Celebration Screen (after 3):
  "You just prayed for 3 people today!"
  "That's [X] people total this week."
  [Share this moment] [Back to Home]
  Prayer Companion: "You showed up for someone today. God sees that."
```

### 6.4 My Requests & Answered Flow

```
Screen: "My Requests"
- List of user's requests with status chips (Open / Answered)
- Each shows: category, snippet, prayer count, time ago

→ Tap request → Detail screen:
  - Full text
  - "X people prayed for you"
  - List of encouragement messages received
  - Action buttons:
    [ Still Waiting ] [ God Answered! ]

→ If "God Answered!":
  - Testimony form: "Tell us what happened" (text)
  - Visibility: My tribe only / Share with everyone (anonymized)
  - Optional: attach photo
  - Submit → insert into testimonies + update request status
  - Prayer Companion: "This story is going to encourage someone!"
```

### 6.5 Testimony Feed

```
Screen: "What God Has Done"

┌─────────────────────────────────┐
│  What God Has Done       Filter │
│                                 │
│  ┌─────────────────────────────┐│
│  │ ✨ Health                   ││
│  │ "After 6 months of chemo,  ││
│  │  my mom is cancer-free..."  ││
│  │                             ││
│  │ 23 people prayed · 3 days  ││
│  │              [ Share 🔗 ]   ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │ ✨ Finances                 ││
│  │ "I was about to lose my    ││
│  │  apartment. Someone gave..."││
│  │                             ││
│  │ 15 people prayed · 1 week  ││
│  │              [ Share 🔗 ]   ││
│  └─────────────────────────────┘│
│                                 │
│  [Load more...]                 │
└─────────────────────────────────┘

→ Share button generates a link: godanswers.app/t/[slug]
  - Hosted on Vercel (Next.js)
  - Beautiful card with testimony + CTA to install app
```

### 6.6 Tribes (Small Prayer Groups)

```
Screen: "Prayer Circles"
- List of user's groups
- [ + Create a Circle ] button

→ Create:
  - Name, description
  - Template: Friends / Family / Online Circle / Custom
  - Auto-generates invite code + shareable link

→ Inside a group:
  - Members tab (with role badges)
  - Group requests (from members only)
  - [ Adopt 3 Outside Requests ] — pulls global requests into group focus
  - Group stats: total prayers, answered count
  - Upcoming meetup scheduling (Phase 2)
```

---

## 7. Content Moderation System (CRITICAL)

This section was missing from the original spec. **Non-negotiable for launch.**

### 7.1 Three-Layer Moderation

```
Layer 1: AUTO-MODERATION (real-time)
├── On every prayer_request, testimony, and encouragement submission
├── Send text to OpenAI Moderation API (or similar)
├── If score < 0.3 → auto-approve (moderation_status = 'approved')
├── If score 0.3–0.7 → flag for manual review (moderation_status = 'flagged')
├── If score > 0.7 → auto-reject with gentle message (moderation_status = 'rejected')
└── Categories checked: hate, self-harm, sexual, violence, harassment

Layer 2: COMMUNITY REPORTING
├── Any user can report content (flag icon on every card)
├── Inserts into user_reports
├── 3+ reports on same content → auto-hide pending review
└── Users can block other users (content from blocked users hidden)

Layer 3: MANUAL REVIEW (you + trusted volunteers)
├── Admin dashboard (Phase 2: web-based)
├── Phase 1: Supabase dashboard + SQL queries
├── Review flagged items, take action
└── Patterns to watch: repeated flagging, mass submissions, suspicious accounts
```

### 7.2 Rate Limiting

| Action | Limit | Window |
|--------|-------|--------|
| Submit prayer request | 5 | per day |
| Send encouragement | 20 | per day |
| Report content | 10 | per day |
| Sign up attempts | 3 | per hour per IP |

Implement via Supabase Edge Functions with simple counter logic.

### 7.3 Sensitive Content Guidelines
- Self-harm / suicidal ideation: Auto-flag + show crisis resource (988 Lifeline, etc.) immediately in the UI.
- Illegal content: Auto-reject + log for review.
- Spam / promotional: Auto-reject.

---

## 8. Notification Strategy

### 8.1 Push Notification Types

| Notification | Trigger | Priority | Frequency Cap |
|-------------|---------|----------|---------------|
| "Someone prayed for you" | prayer_action insert | High | Max 10/day |
| "Morning prayer time" | Cron: 7 AM local | Medium | 1/day |
| "Pray for 3 people?" | Cron: custom time | Medium | 1/day |
| "How's your request going?" | 3 days after request | Low | 1/request |
| "New testimony in your circle" | testimony insert in group | Medium | Max 3/day |
| "Someone joined your circle" | group_member insert | Low | Unlimited |
| "Weekly answered prayer summary" | Cron: Sunday 10 AM | Low | 1/week |

### 8.2 Implementation

```
Phase 1:
- expo-notifications for local scheduling (morning/evening reminders)
- Supabase Database Webhooks → Edge Function → Expo Push API
  for event-driven notifications ("someone prayed for you")

Phase 2:
- Supabase pg_cron for scheduled notifications
- User preference screen for notification controls
- Smart timing based on user's timezone and activity patterns
```

### 8.3 Anti-Spam Rules
- User can mute all notifications
- User can mute per-type
- Quiet hours: 10 PM – 7 AM local time (default, customizable)
- If user hasn't opened app in 14 days, reduce to 1 notification/week max

---

## 9. Localization Architecture

### 9.1 UI Localization

```
/i18n/
  ├── en.json    (English — source of truth)
  ├── es.json    (Spanish)
  ├── ko.json    (Korean)
  ├── zh.json    (Chinese Simplified)
  ├── ja.json    (Japanese)
  └── vi.json    (Vietnamese)
```

- Library: `react-i18next` + `expo-localization`
- All UI strings are translation keys — zero hardcoded strings.
- On launch: read `users.preferred_language` from Supabase; fallback to device locale; fallback to English.

### 9.2 Content Localization

| Content Type | Strategy |
|-------------|----------|
| Devotionals | Stored per-language in DB. Fallback to English. |
| Testimonies | Stored in author's language. Show language indicator. v2: AI translation. |
| Companion messages | Stored per-language in DB. Fallback to English. |
| Push notifications | Templates per language in Edge Functions. |

---

## 10. Offline & Poor-Connectivity Strategy

Many target users (global, vulnerable) have unreliable internet.

```
Offline-capable actions (queued locally, synced when online):
├── Submit prayer request → saved to AsyncStorage, synced on reconnect
├── "I prayed" action → saved locally, synced on reconnect
├── Encouragement message → saved locally, synced on reconnect
└── Read cached devotional → last 7 days cached locally

Online-required actions:
├── Sign up / sign in
├── Browse volunteer queue (needs fresh data)
├── View testimony feed (needs fresh data, but show cached if offline)
└── Group management
```

Library: `@react-native-async-storage/async-storage` for queue, with a sync service that runs on `NetInfo` connectivity change.

---

## 11. Revised Phased Build Plan

> **Key change from original**: More realistic timelines. The original 21-day MVP was too aggressive.
> This plan assumes ~4-6 hours/day of focused work with Claude Code assistance.

### Phase 1: Foundation + Core MVP (Weeks 1–5)

**Week 1–2: Environment, Auth & Scaffold**
- [ ] Initialize Expo (TypeScript) project with file structure
- [ ] Configure Supabase project (tables, RLS, auth)
- [ ] Implement auth (email + Google + Apple sign-in)
- [ ] Build onboarding flow (6 screens described above)
- [ ] Set up i18n infrastructure (English only, keys in place)
- [ ] Build navigation shell (tab navigator + stack navigators)
- [ ] Prayer Companion component (static, basic triggers)
- **Test**: Can sign up, see home screen, companion appears

**Week 3: Prayer Request + Volunteer Queue**
- [ ] "I Need Prayer" flow (form, categories, visibility, submit)
- [ ] Auto-moderation integration (OpenAI Moderation API)
- [ ] Guided prayer screen (post-submission)
- [ ] "Pray for 3" volunteer queue (fetch, display, "I prayed", encouragement)
- [ ] Basic push notification: "Someone prayed for you"
- **Test**: Full seeker → volunteer loop works end-to-end

**Week 4: My Requests + Testimonies**
- [ ] "My Requests" screen with status management
- [ ] "God Answered!" → testimony submission flow
- [ ] Testimony feed (global, anonymized)
- [ ] Share testimony link generation (slug)
- [ ] Content reporting (flag button on all cards)
- **Test**: Complete lifecycle: request → prayer → answered → testimony

**Week 5: Polish + Internal Testing**
- [ ] Home screen with real data (prayer counts, weekly stats, recent testimonies)
- [ ] Basic settings screen (profile, language, notifications)
- [ ] User blocking
- [ ] Rate limiting on submissions
- [ ] Bug fixes, UI polish, performance testing
- **Deliverable**: Working internal MVP for video demo and early testers

### Phase 2: Localization + Tribes + Habits (Weeks 6–9)

**Week 6–7: Localization**
- [ ] Complete i18n for all 6 languages (Claude drafts, you review)
- [ ] Language selector on onboarding + settings
- [ ] Localized devotionals (2–3 per language)
- [ ] Localized companion messages
- [ ] Prayer Companion morning/evening triggers with timezone awareness

**Week 8: Tribes**
- [ ] Create group, invite code, join group
- [ ] Group prayer requests view
- [ ] "Adopt 3 outside requests" into group
- [ ] Group member management

**Week 9: Habit Engine + Notifications**
- [ ] Daily "Pray for 3" reminder (configurable time)
- [ ] "Week in review" summary card
- [ ] Notification preferences screen
- [ ] Quiet hours implementation
- **Deliverable**: Feature-complete beta for external testers

### Phase 3: Viral Mechanics + Web (Weeks 10–14)

- [ ] Vercel/Next.js: testimony public pages (`/t/[slug]`)
- [ ] Vercel/Next.js: group invite pages
- [ ] Deep linking (app opens to correct screen from web links)
- [ ] Marketing landing page (your story, app screenshots, CTAs)
- [ ] "Share testimony" social cards (Open Graph images)
- [ ] Tribe templates (Friends, Family, Online Circle)
- [ ] Group stats dashboard
- [ ] PostHog analytics integration
- **Deliverable**: App ready for public launch

### Phase 4: Growth + Refinement (Weeks 15–20)

- [ ] App Store + Google Play submission
- [ ] Social launch campaign (Document 2)
- [ ] Onboarding A/B testing
- [ ] Performance optimization
- [ ] Accessibility audit
- [ ] Crisis resource integration (self-harm detection → helpline info)
- [ ] Admin moderation dashboard (web)

### Phase 5: Monetization (Week 20+ / only after retention signals)

> **Do not build monetization until you see**: DAU > 500, Day-7 retention > 30%, organic sharing happening.

- [ ] Free tier (generous, forever)
- [ ] God Answers Plus (individuals, $4.99–7.99/mo)
- [ ] Together Plus (tribes, $9–19/mo per group)
- [ ] RevenueCat integration for in-app subscriptions

---

## 12. File Structure (React Native + Expo)

```
god-answers-app/
├── app/                          # Expo Router (file-based routing)
│   ├── (auth)/                   # Auth group
│   │   ├── login.tsx
│   │   ├── signup.tsx
│   │   └── onboarding.tsx
│   ├── (tabs)/                   # Main tab navigator
│   │   ├── index.tsx             # Home
│   │   ├── pray.tsx              # Volunteer queue
│   │   ├── groups.tsx            # Tribes
│   │   └── profile.tsx           # Settings & profile
│   ├── request/
│   │   ├── new.tsx               # Submit prayer request
│   │   ├── [id].tsx              # Request detail
│   │   └── guided-prayer.tsx     # Post-submission guided prayer
│   ├── testimony/
│   │   ├── feed.tsx              # Testimony feed
│   │   └── new.tsx               # Submit testimony
│   ├── group/
│   │   ├── [id].tsx              # Group detail
│   │   ├── create.tsx            # Create group
│   │   └── join.tsx              # Join via invite
│   └── _layout.tsx               # Root layout
├── components/
│   ├── PrayerCompanion/          # Floating bot
│   │   ├── PrayerCompanion.tsx
│   │   ├── CompanionBubble.tsx
│   │   └── animations/           # Lottie/Rive files
│   ├── PrayerCard.tsx
│   ├── TestimonyCard.tsx
│   ├── CategoryChips.tsx
│   ├── LanguageSelector.tsx
│   ├── GuidedPrayer.tsx
│   └── ui/                       # Shared UI primitives
│       ├── Button.tsx
│       ├── Card.tsx
│       ├── Input.tsx
│       └── Badge.tsx
├── lib/
│   ├── supabase.ts               # Supabase client init
│   ├── moderation.ts             # Content moderation helpers
│   ├── notifications.ts          # Push notification helpers
│   └── offline-queue.ts          # Offline action queue
├── contexts/
│   ├── AuthContext.tsx
│   ├── LanguageContext.tsx
│   └── CompanionContext.tsx       # Prayer Companion state
├── hooks/
│   ├── usePrayerRequests.ts
│   ├── useTestimonies.ts
│   ├── useGroups.ts
│   └── useCompanion.ts
├── i18n/
│   ├── index.ts                  # i18n initialization
│   ├── en.json
│   ├── es.json
│   ├── ko.json
│   ├── zh.json
│   ├── ja.json
│   └── vi.json
├── constants/
│   ├── categories.ts
│   ├── colors.ts
│   └── config.ts
├── assets/
│   ├── animations/               # Lottie files for companion
│   ├── images/
│   └── fonts/
├── app.json
├── package.json
└── tsconfig.json
```

---

## 13. Work Style Agreement

1. **Small, safe increments.** One feature at a time.
2. **After each feature**, Claude provides:
   - Which files to create/edit
   - Exact commands to run
   - How to verify success
3. **Console errors** → paste back to Claude for debugging.
4. **Decisions** → Claude explains tradeoffs, recommends one option, you choose.
5. **Testing** → After each flow, test the complete user journey, not just the screen.
6. **Git** → Commit after each working feature. Never lose progress.

---

## 14. Non-Goals for v1

- No church dashboards or organizational admin panels
- No billing / payment processing
- No AI-generated prayers (keep it human and authentic)
- No video/audio content (text-first for simplicity and bandwidth)
- No complex matching algorithms (simple random queue for volunteers)
- No chat/messaging between users (prevents abuse vectors, keeps focus on prayer)
- No gamification / leaderboards (prayer is not a competition)
