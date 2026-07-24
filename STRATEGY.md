# AuraHealth — Strategic Overview

## 1. Competitive UX Strategy

Calm and Headspace win on ambient calm but treat the user as a passive listener. Noom wins on behavior change but feels like homework. Oura and MyFitnessPal win on data density but bury the user in numbers with no narrative. AuraHealth's opening is to fuse the *ambient, tactile* feel of Calm with the *behavioral engineering* of Noom and the *quantified precision* of Oura — without inheriting any one of their weaknesses.

### A. Predictive AI Coaching
Instead of a static chatbot, AuraHealth's assistant ("Aura") watches three passive signals: journaling cadence, breathing-session frequency, and self-reported mood tags. When cadence drops or mood tags trend negative for 3+ consecutive check-ins, Aura proactively opens the sidebar with a single low-pressure nudge ("It's been a few days — want a 4-minute reset?") rather than a paragraph. Nudges are rate-limited (max one per 12h) so they read as care, not notifications spam.

### B. Behavioral Psychology & Habit Loops (BJ Fogg B=MAP)
Every habit surface in the app (breathing, journaling, meals) is designed around Motivation × Ability × Prompt:
- **Ability**: sessions are deliberately tiny by default (one breath cycle, one sentence journal, one swipe on a recipe) — friction is removed, not motivation manufactured.
- **Prompt**: contextual, not generic push notifications — e.g. the BreathingRing surfaces itself right after a high-severity MannequinTriage tap, when motivation is naturally highest.
- **Celebration**: micro-animations (the glow pulse, the ash dissolve) act as the "shine" Fogg prescribes immediately after the tiny behavior, wiring in the habit loop without gamification gimmicks like streak-shaming.

### C. Clinical Safety & Cognitive Load — "Soft-Step" Triage
Health apps that show raw severity scores or diagnostic language create anxiety and liability. AuraHealth's MannequinTriage uses a *soft-step* visual hierarchy: color intensity and gauge motion communicate urgency gradually (calm emerald → amber → red) rather than a single alarming number appearing at once. Above a configurable severity threshold, the UI defers entirely to human judgment ("This sounds like it needs a clinician — here's how to reach one") instead of offering a diagnosis. The same principle backs the server-side `MEDICAL_KILLSWITCH`: a single admin-controlled flag that instantly replaces all dynamic AI output with a vetted, static safety disclaimer, so there is always a hard clinical-safety override that does not depend on model behavior.

---

## 2. Monorepo Directory Tree

```
aurahealth/
├── docker-compose.yml
├── STRATEGY.md
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── main.py
│       ├── config.py
│       ├── database.py
│       ├── security.py
│       ├── models/
│       │   └── models.py
│       └── routers/
│           └── chat.py
└── frontend/
    ├── package.json
    ├── next.config.js
    ├── tailwind.config.ts
    ├── public/
    │   ├── manifest.json
    │   └── sw.js
    └── src/
        ├── app/
        │   ├── layout.tsx
        │   └── page.tsx
        ├── lib/
        │   └── useSSE.ts
        └── components/
            ├── AuraSidebar.tsx
            ├── BreathingRing.tsx
            ├── BurnCanvas.tsx
            ├── MacroRings.tsx
            ├── RecipeSwipe.tsx
            └── MannequinTriage.tsx
```
