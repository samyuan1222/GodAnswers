# Document 2 – Launch & Viral Playbook
## God Answers: Pray Together

> **Refined version** — aligned social launch with realistic app readiness,
> added pre-launch warming phase, improved CTAs, and integrated Prayer Companion
> into marketing narrative.

---

## 0. Strategic Correction: Launch Timing

**Original plan issue**: The 15-day social calendar assumed a live app from Day 1.
In reality, your app won't be in app stores for weeks.

**Revised approach**: Split into 3 phases:
1. **Pre-Launch Warming (Weeks 1–4)**: Build audience and anticipation while app is being built
2. **Beta Launch (Week 5–6)**: TestFlight/internal testing with early community
3. **Public Launch Sprint (15 days)**: The original calendar, refined, timed to app store availability

---

## 1. Pre-Launch Phase: Build the Audience First (Weeks 1–4)

### 1.1 Platform Setup (Before Week 1)

| Task | Details |
|------|---------|
| Social handles | @GodAnswersPray on X, Instagram, TikTok, YouTube (or your preferred handle) |
| Marketing site | Vercel: `godanswers.app` — hero section, your story, email waitlist |
| Email list | Simple waitlist form: "Be the first to pray together" |
| Link tool | Linktree or equivalent with: waitlist, social profiles, "About the founder" |
| Analytics | UTM parameters on all links, PostHog on marketing site |

### 1.2 Waitlist Strategy

The waitlist is your most valuable pre-launch asset. Use it to:
- Build anticipation and FOMO
- Identify early tribe leaders
- Test messaging that resonates
- Have a launch-day audience ready

**Waitlist form fields:**
- Email
- First name
- "I'm most interested in:" (I need prayer / I want to pray for others / Both)
- "Would you lead a small prayer circle?" (Yes / Maybe / No)

### 1.3 Pre-Launch Content Calendar (2 posts/week)

**Week 1: Origin & Why**
- Post 1: Your founding story (short version): "Why a 30-year IT architect is building a prayer app"
- Post 2: The problem you're solving: "Millions pray alone. What if they didn't have to?"

**Week 2: Vision & Sneak Peeks**
- Post 3: The two-sided vision: "Some people need prayer. Others need a way to serve. We're connecting them."
- Post 4: First design mockup / wireframe screenshot: "Sneak peek at what we're building"

**Week 3: Personal & Relatable**
- Post 5: Your personal answered-prayer story (the one that sparked the app idea)
- Post 6: "What if you could see a timeline of every prayer God answered?" (vision cast)

**Week 4: Community Building**
- Post 7: "Looking for 100 founding prayer volunteers" — call for beta testers
- Post 8: "Building in public" dev update — screenshot of real app progress

### 1.4 Pre-Launch Email Sequence (automated after signup)

```
Email 1 (immediate): "Welcome — here's why I'm building this"
  - Your story, the mission, what to expect
  - "Reply and tell me: what would you pray about first?"

Email 2 (Day 3): "Meet the Prayer Companion"
  - Introduce the animated bot concept
  - "A gentle daily reminder that you're not alone"
  - Show concept art / animation preview

Email 3 (Day 7): "Two kinds of people need this app"
  - Seeker story + volunteer story
  - "Which one are you? (Reply and tell me)"

Email 4 (Day 14): "We're getting close — want early access?"
  - Beta signup link (TestFlight / Google Play internal testing)
  - "Help shape the app before anyone else sees it"
```

---

## 2. Beta Launch Phase (Week 5–6)

### 2.1 Beta Distribution
- **iOS**: TestFlight (up to 10,000 external testers)
- **Android**: Google Play internal testing track
- Share with waitlist "leaders" (those who said "Yes" to leading a circle)

### 2.2 Beta Feedback Loop
- In-app feedback button (simple form → Supabase)
- Weekly 15-min Zoom with 3–5 beta testers (rotate)
- Track: first action completion rate, Day-1 retention, reported bugs
- Prayer Companion asks beta users: "How's your experience? Tap to share feedback."

### 2.3 Beta Goals (before public launch)
- [ ] 50+ beta users have completed the full loop (request → prayer → answered)
- [ ] At least 5 real testimonies submitted
- [ ] At least 3 tribes created organically
- [ ] Critical bugs resolved
- [ ] App store screenshots and description ready
- [ ] At least 1 compelling user quote for social proof

---

## 3. Public Launch Sprint: 15-Day Social Calendar

> **Timing**: Start this when the app is live in App Store + Google Play.
> Each video: 30–60 seconds. Adapt tone to platform. Strong hook in first 3 seconds.

### Day 1 – Origin Story Hook
**Hook**: "Why would a 30-year IT architect build a prayer app?"
**Script**:
- Brief background (architect + Bible teacher)
- "I've built systems my whole life, but nothing mattered like seeing people actually meet God in prayer."
- Introduce GodAnswers: "A place where you never pray alone — and you actually see prayers answered."
- Show Prayer Companion character briefly
**CTA**: "Comment 'PRAYER' or tap the link to try it — it's free."

### Day 2 – The Problem (Loneliness)
**Hook**: "If you ever prayed alone and wondered if anyone cares..."
**Script**:
- "Millions of people feel spiritually invisible."
- Quick app walkthrough: pain → request → real people praying → notification "Someone prayed for you"
- "You're not asking an algorithm. You're asking real people who love God."
**CTA**: "Download God Answers — send your first request in under a minute."

### Day 3 – Volunteer Ministry Angle
**Hook**: "You don't need a stage to have a ministry."
**Script**:
- Talk about Christians who want to help but lack a formal role
- Show "Pray for 3 people now" UX (screen recording)
- "Three real people a day. Quietly. From your phone. That's a ministry."
**CTA**: "If you love to pray, this was built for you. Link in bio."

### Day 4 – Live Walkthrough (Seeker Path)
**Hook**: "Watch how fast it is to ask for prayer."
**Script**:
- Screen recording: open app → "I need prayer" → type → submit
- Show the Prayer Companion appearing with encouragement
- Show notification: "Someone prayed for you"
**CTA**: "If you're going through something, try it now. It takes 30 seconds."

### Day 5 – Live Walkthrough (Volunteer Path)
**Hook**: "What does it look like to pray for strangers?"
**Script**:
- Screen recording of volunteer queue (blur personal details)
- Show the encouragement message feature
- Emphasize anonymity and safety
**CTA**: "Comment 'VOLUNTEER' to be part of this movement."

### Day 6 – First Real Testimony
**Hook**: "This happened in our first week."
**Script**:
- Read an anonymized real testimony from beta (with permission)
- Show the testimony card in the app
- "This is not theory. This is someone's real story."
**CTA**: "Join and start recording your own answered prayers."

### Day 7 – Your Personal Answered Prayer
**Hook**: "This one answered prayer changed how I see everything."
**Script**:
- Tell one real, specific story from your life (concise, concrete, emotional)
- "I want more people to have moments like this."
- "That's why I built God Answers."
**CTA**: "If you need a story like this, let us pray with you. Link in bio."

### Day 8 – Multi-Language Love
**Hook**: "Prayer shouldn't have a language barrier."
**Script**:
- Demo language switch (EN↔ES↔KO↔ZH↔JA↔VI)
- Show Prayer Companion speaking in different languages
- "Whether you pray in Spanish, Korean, Chinese, Japanese, Vietnamese, or English — this is your app."
**CTA**: "Tag a friend who would use this in another language."

### Day 9 – Meet the Prayer Companion
**Hook**: "Meet the little guide inside God Answers."
**Script**:
- Introduce the Prayer Companion character
- Show its behaviors: morning greeting, evening reminder, celebration after praying
- "It's like having a gentle friend who reminds you that God is near."
- "You can customize it, name it, or just let it do its thing."
**CTA**: "Download and meet your Prayer Companion today."

### Day 10 – Tribe / Circle Vision
**Hook**: "What if your group chat actually prayed?"
**Script**:
- Paint the picture: family or friend circle using God Answers as their prayer hub
- Show group creation and invite flow
- "Keep it small and real — 3 to 10 people. And bless outsiders too."
**CTA**: "Share this with your group chat and start a prayer circle today."

### Day 11 – "Three People a Day" Challenge
**Hook**: "A 7-day challenge for every Christian who loves to pray."
**Script**:
- Explain: "3 people a day. 3 minutes. For 7 days."
- "That's 21 real people you lifted up this week."
- Show the weekly summary card in the app
**CTA**: "Comment 'I'M IN' and download the app to start. Let's do this together."

### Day 12 – Behind the Build (Architect Angle)
**Hook**: "I built systems for banks and enterprises. Now I'm building this."
**Script**:
- Show dev environment briefly (no jargon, keep it human)
- "If I can build trading systems, I can build something to help people meet God."
- Mention building with AI assistance (Claude)
**CTA**: "If you're a techie who loves Jesus, share this. Maybe God is calling you to build too."

### Day 13 – FAQ & Trust Building
**Hook**: "Is this safe? Who reads my requests?"
**Script**:
- Address privacy concerns: anonymity, moderation, no data selling
- Explain volunteer guidelines
- "You're in control of what you share and who sees it."
- Show the block/report features
**CTA**: "If you were hesitant, I built this with you in mind. Try it risk-free."

### Day 14 – Call for Tribe Leaders
**Hook**: "I'm looking for 100 people to lead the first prayer circles."
**Script**:
- Describe what a "tribe leader" does (start a small group, check in occasionally)
- "You don't need to be a pastor. You just need to care."
- Mention exclusive features coming for leaders
**CTA**: "Comment 'LEADER' and download the app. I'll connect with you personally."

### Day 15 – Vision & Grand Invitation
**Hook**: "Imagine millions of answered-prayer stories in one place."
**Script**:
- Cast 3–5 year vision: global map of prayer, testimonies in many languages
- "It starts with a small, faithful community — that's us, right now."
- "I'm just a solution architect and Bible teacher saying yes with what I can build. You can say yes with what you can pray."
- Show Prayer Companion celebrating
**CTA**: "Start with one request or one person you pray for today. Download God Answers."

---

## 4. Comment Automation & Response Scripts

### 4.1 Keyword Triggers

| Comment keyword | Auto-reply (DM or comment) |
|----------------|---------------------------|
| PRAYER | "Thank you for reaching out 🙏 Here's the link to submit your first prayer request: [link]. You'll have real people praying for you within hours." |
| VOLUNTEER | "We'd love to have you! Here's how to get started: [link]. You can pray for 3 people in just 3 minutes." |
| LEADER | "Thank you for stepping up! Download the app here: [link]. I'll be sharing exclusive updates for circle leaders." |
| I'M IN | "Let's go! Download here: [link] and start your 7-day prayer challenge today." |

### 4.2 Manual Response Guidelines
- Reply to every comment within 2 hours during launch sprint
- Personal, warm tone — never corporate
- If someone shares a need publicly → DM them the app link with care
- Never pressure anyone; always respect where they are spiritually

---

## 5. Metrics to Track During Launch

### 5.1 Funnel Metrics

```
Social impressions
  → Link clicks (CTR target: 3-5%)
    → Landing page visits
      → App store visits (target: 40% of landing page)
        → Installs (target: 30% of app store visits)
          → Sign-ups (target: 70% of installs)
            → First action within 24h (target: 50% of sign-ups)
              → Day-7 return (target: 30%)
```

### 5.2 Key Health Metrics

| Metric | Target (Launch Month) | Why It Matters |
|--------|----------------------|---------------|
| Daily installs | 20–50/day | Growth signal |
| First action rate | >50% within 24h | Onboarding quality |
| Day-1 retention | >40% | First experience quality |
| Day-7 retention | >25% | Habit formation |
| Requests submitted/day | 30+ | Supply for volunteers |
| Prayers completed/day | 50+ | Demand side healthy |
| Testimonies/week | 5+ | The "magic moment" content |
| Tribes created/week | 3+ | Organic community forming |
| Prayer Companion engagement | >60% interact | Bot is helpful, not annoying |

### 5.3 Anti-Metrics (Watch for Danger)

| Red Flag | What It Means | Action |
|----------|--------------|--------|
| <10% first-action rate | Onboarding is broken | A/B test onboarding flow |
| Day-7 retention <15% | No habit forming | Improve notifications + companion nudges |
| >20% of requests flagged | Moderation too aggressive or attracting spam | Tune auto-mod thresholds |
| Volunteer queue empty | Not enough requests | Boost seeker acquisition |
| Requests > 3 days without prayer | Volunteer shortage | Boost volunteer acquisition |

---

## 6. Viral Mechanics Embedded in the Product

### 6.1 Organic Sharing Loops

```
Loop 1: TESTIMONY SHARING
User submits testimony → generates shareable link (godanswers.app/t/[slug])
→ Beautiful Open Graph card on social media
→ Viewer sees story + CTA "Get prayer" or "Pray for others"
→ New install

Loop 2: TRIBE INVITES
User creates prayer circle → gets unique invite link
→ Shares with friends/family via text, WhatsApp, social
→ Friend opens link → sees group description + "Join in the app"
→ New install + immediate group membership

Loop 3: PRAYER MILESTONE SHARING
After praying for 10/50/100 people → celebration screen
→ "Share your milestone" generates social card
→ "I've prayed for 50 real people this month on God Answers"
→ Viewers inspired to volunteer

Loop 4: ANSWERED PRAYER COUNTER
Weekly "What God Did" community digest → shareable
→ "This week: 47 prayers answered, 312 people prayed for"
→ Social proof drives curiosity + installs
```

### 6.2 Prayer Companion as Viral Character

The Prayer Companion itself can become a recognizable brand character:
- Shareable sticker packs (iMessage, WhatsApp)
- "My Prayer Companion reminded me to pray this morning" → social post template
- Seasonal companion appearances (Christmas dove, Easter sunrise, etc.)
- User-submitted companion names trending on social

---

## 7. Post-Launch Content Strategy (After Day 15)

### 7.1 Ongoing Content Mix (3–4 posts/week)

| Content Type | Frequency | Example |
|-------------|-----------|---------|
| User testimonies (anonymized) | 2x/week | "This happened this week..." |
| Volunteer spotlights | 1x/week | "This person prayed for 30 people last week" |
| Your founder updates | 1x/week | "Here's what we're building next" |
| Prayer Companion moments | 1x/week | Cute/funny companion screenshots |
| Community milestones | As they happen | "1,000 prayers answered!" |

### 7.2 User-Generated Content Flywheel

```
Encourage users to share:
- Screenshots of "Someone prayed for you" notifications
- Their testimony links
- Prayer Companion interactions
- Tribe milestones ("Our family circle's 10th answered prayer!")

Repost and celebrate UGC → validates early adopters → attracts new users
```

---

## 8. Landing Page Structure (Vercel)

```
godanswers.app
├── Hero
│   ├── "You never pray alone."
│   ├── App mockup (phone frame with home screen)
│   ├── Prayer Companion character floating beside it
│   └── Two CTAs: "I Need Prayer" | "I Want to Pray for Others"
│
├── The Story
│   ├── Your photo + brief founding narrative
│   ├── "30 years building systems. 26 years teaching the Bible."
│   └── "This app is where those worlds meet."
│
├── How It Works (3 steps)
│   ├── 1. "Share what's on your heart" (screenshot)
│   ├── 2. "Real people pray for you" (screenshot)
│   └── 3. "See God answer" (screenshot)
│
├── Testimonies Carousel
│   ├── Real answered-prayer stories (from beta)
│   └── Each links to full /t/[slug] page
│
├── "Start a Prayer Circle"
│   ├── Explain tribes concept
│   └── CTA: "Invite your friends"
│
├── Download
│   ├── App Store badge
│   ├── Google Play badge
│   └── QR code
│
└── Footer
    ├── Privacy Policy
    ├── Terms of Service
    ├── Contact
    └── Social links
```

---

## 9. Integration: How Claude & Claude Code Plug Into This

| Use Case | Tool | Details |
|----------|------|---------|
| Generate app code | Claude Code | Screens, components, Supabase queries — following Document 1 |
| Refine social scripts | Claude | Polish Day 1–15 scripts for each platform's tone |
| Generate subtitles & hashtags | Claude | Per-video, per-platform optimized |
| Draft landing page copy | Claude | Hero text, section copy, CTA variations |
| Localize marketing content | Claude | Translate social scripts + landing page to 6 languages |
| A/B test copy | Claude | Generate 3 variants of key CTAs for testing |
| Draft email sequences | Claude | Waitlist emails, onboarding drip, re-engagement |
| Moderate content | Claude + OpenAI | Review flagged content, draft response templates |
| Analyze metrics | Claude | "Here are my Day-7 numbers — what should I change?" |

---

## 10. Budget Considerations (Bootstrapped Launch)

| Item | Cost | Notes |
|------|------|-------|
| Supabase | Free tier → $25/mo | Free for MVP; upgrade when >50K DB rows |
| Vercel | Free tier → $20/mo | Free for marketing site; upgrade for analytics |
| Expo EAS | Free tier → $99/yr | Free for development builds; paid for production |
| Apple Developer | $99/yr | Required for App Store |
| Google Play Developer | $25 one-time | Required for Play Store |
| PostHog | Free tier | Up to 1M events/mo |
| OpenAI Moderation | ~Free | Moderation endpoint is free; flag-check only |
| Domain (godanswers.app) | ~$15/yr | Or similar |
| Claude Pro | $20/mo | For script writing, content, brainstorming |
| Claude Code | Usage-based | For app development |
| **Total Year 1 (bootstrap)** | **~$300–600** | Before any paid marketing |

---

## Appendix: Platform-Specific Posting Guidelines

### X (Twitter)
- Hook in first line, thread format for longer stories
- Use relevant hashtags: #PrayerWorks #GodAnswers #PrayTogether
- Pin your best-performing post weekly
- Engage with prayer/faith communities

### Instagram
- Reels (30–60s) for all Day 1–15 content
- Stories for behind-the-scenes and polls
- Carousel posts for "How it works" explainers
- Warm, soft aesthetic matching app design

### TikTok
- Raw, authentic feel — less polished than IG
- Trending sounds where appropriate (faith-friendly)
- Duet/stitch strategy with faith creators
- "3 people a day" challenge format

### YouTube Shorts
- Repurpose TikTok/Reels content
- Longer companion videos (3–5 min) for origin story and walkthroughs
- SEO: "prayer app", "answered prayer", "prayer community"
