# CLAUDE.md — Project Instructions for Claude Code
# God Answers: Pray Together

## Project Overview
A mobile-first prayer app connecting people who need prayer with volunteer prayer warriors.
Built with React Native + Expo (TypeScript), Supabase backend, Next.js/Vercel for web pages.

## Tech Stack (do not deviate)
- **Mobile**: React Native + Expo SDK 52+ (TypeScript strict mode)
- **Routing**: Expo Router (file-based routing)
- **Backend**: Supabase (Auth, Postgres, Storage, RLS, Edge Functions)
- **Web pages**: Next.js on Vercel (marketing site, testimony pages, invite pages only)
- **Localization**: react-i18next + expo-localization
- **Notifications**: expo-notifications + Supabase webhooks
- **Animations**: lottie-react-native (for Prayer Companion bot)
- **State**: React Context + custom hooks (no Redux, no Zustand, no MobX)
- **Styling**: StyleSheet.create (React Native default) — no Tailwind, no styled-components

## Coding Standards

### TypeScript
- Strict mode enabled (`"strict": true` in tsconfig)
- No `any` types — use proper typing or `unknown` with type guards
- All components are functional (no class components)
- Export types/interfaces from the file where they're defined

### File & Naming Conventions
- Components: PascalCase files (`PrayerCard.tsx`)
- Hooks: camelCase with `use` prefix (`usePrayerRequests.ts`)
- Utils/lib: camelCase (`supabase.ts`, `moderation.ts`)
- i18n keys: dot-separated lowercase (`home.needPrayer`, `request.category.health`)
- Database columns: snake_case (Postgres convention)

### Component Patterns
- One component per file (exception: small subcomponents used only by parent)
- Props interfaces named `{ComponentName}Props`
- Destructure props in function signature
- Use early returns for loading/error states

### Strings & Localization
- **ZERO hardcoded user-facing strings** — every visible string must use `t('key')`
- English is the source of truth (`i18n/en.json`)
- When adding a new screen, add all string keys to en.json first

### Supabase Patterns
- All queries go through `lib/supabase.ts` client
- Use RLS policies for authorization — never filter by user_id in application code alone
- Handle errors explicitly: `const { data, error } = await supabase...`
- Always check `error` before using `data`

## File Structure
```
god-answers-app/
├── app/                    # Expo Router
│   ├── (auth)/             # Auth screens
│   ├── (tabs)/             # Main tab navigator
│   ├── request/            # Prayer request flows
│   ├── testimony/          # Testimony flows
│   ├── group/              # Tribe/group flows
│   └── _layout.tsx         # Root layout
├── components/             # Reusable components
│   ├── PrayerCompanion/    # Floating bot
│   └── ui/                 # Shared primitives (Button, Card, Input, Badge)
├── lib/                    # Utilities & clients
├── contexts/               # React contexts (Auth, Language, Companion)
├── hooks/                  # Custom hooks
├── i18n/                   # Translation files
├── constants/              # App constants (colors, categories, config)
└── assets/                 # Images, fonts, Lottie animations
```

## Non-Goals (do NOT build these)
- No direct messaging / chat between users
- No church dashboards or org admin panels
- No billing / payment processing (until explicitly requested)
- No AI-generated prayers (keep it human)
- No video/audio content
- No complex matching algorithms
- No gamification / leaderboards
- No social login beyond Google + Apple (no Facebook, no Twitter)

## Content Safety Rules
- All user-generated content (requests, testimonies, encouragements) must go through moderation
- Self-harm / suicidal keywords must trigger crisis resource display (988 Lifeline)
- Never expose email addresses or auth IDs to other users
- Volunteer-facing data is always anonymized unless the user opts to show their first name
- Rate limits: 5 requests/day, 20 encouragements/day, 10 reports/day

## Testing Approach
- After each feature, test the full user journey end-to-end
- Verify on both iOS simulator and Android emulator
- Test offline scenarios for queued actions
- Test with non-English language selected

## Git Conventions
- Commit after each working feature
- Commit messages: imperative mood, concise ("Add prayer request form", "Fix volunteer queue fetch")
- Branch: `claude/brainstorm-praytogether-app-x7GvP`

## Key Docs
- `docs/DOCUMENT_1_MASTER_ENGINEERING_SPEC.md` — Full engineering spec, data model, screen flows
- `docs/DOCUMENT_2_LAUNCH_VIRAL_PLAYBOOK.md` — Launch strategy, social calendar, metrics
- `docs/ARCHITECTURE_DECISIONS.md` — ADRs for all major technical tradeoffs
- `docs/PROJECT_GUIDE.md` — Concise north-star product guide

## Working With the Founder
- The founder is a non-coder (30-year IT solution architect, not a developer)
- Give exact file paths and full code blocks
- Pause after each major step and explain how to test
- When presenting options, explain tradeoffs briefly and recommend one
- Expect console errors to be pasted back for debugging
