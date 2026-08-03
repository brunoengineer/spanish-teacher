# Spanish Teacher

A [Claude Code](https://claude.com/claude-code) project that turns Claude into a practical Spanish coach for someone learning the language to actually **live and work in Spain** — not just pass a grammar quiz.

It's built as a set of Claude Code **skills** and **subagents** that share one persistent learner profile, so daily grammar drills, real-world roleplay, and checkpoint exams all build on the same picture of what you know and where you struggle.

---

## Table of contents

- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Project structure](#project-structure)
- [The core skill: `spanish-practice`](#the-core-skill-spanish-practice)
- [The scenario agents](#the-scenario-agents)
- [The assessment agent](#the-assessment-agent)
- [The student profile](#the-student-profile)
- [Design conventions](#design-conventions)

---

## How it works

There are two kinds of building blocks here, and they're intentionally different:

| | **Skill** (`.claude/skills/`) | **Agents** (`.claude/agents/`) |
|---|---|---|
| Purpose | The daily habit — grammar, vocabulary, verbs | Practicing Spanish *in* a real situation |
| Format | One skill, several internal modes | One file per persona/scenario |
| Feel | Tutor: corrects you as you go | In-character NPC: stays in role, debriefs after |
| Session length | ~15 minutes, tightly partitioned | As long as the scenario needs |

Both read and write the same `student-profile.toon` file, so a mistake caught during a landlord roleplay shows up in tomorrow's SRS warm-up, and vice versa.

## Quick start

Open this project in Claude Code and either:

- Say what you want in plain language — *"let's do today's Spanish practice"*, *"simulate a TIE appointment"*, *"test if I'm ready to live in Spain"* — and Claude routes to the right skill/agent.
- Invoke one directly by name via the `Skill` or `Agent` tool: `spanish-practice`, `bureaucracy-roleplay`, `housing-roleplay`, `healthcare-roleplay`, `job-interview-roleplay`, `daily-life-roleplay`, `practical-readiness-assessment`.

No setup required — the first session onboards you (dialect, goals, proficiency diagnostic) and creates `student-profile.toon` automatically.

## Project structure

```text
spanish-teacher/
├── README.md
├── student-profile.toon              ← created on first session; the single source of truth
└── .claude/
    ├── CLAUDE.md                     ← project-level orientation for Claude
    ├── skills/
    │   └── spanish-practice/
    │       ├── SKILL.md              ← identity, principles, the 15-minute session structure
    │       └── references/
    │           ├── patterns.md       ← patterns & anti-patterns for building drills/sessions
    │           ├── sharp_edges.md    ← known failure modes and how to avoid them
    │           └── validations.md    ← strict rules for validating sessions/profile state
    └── agents/
        ├── references/
        │   └── shared-conventions.md ← rules shared by every scenario/assessment agent below
        ├── bureaucracy-roleplay.md
        ├── housing-roleplay.md
        ├── healthcare-roleplay.md
        ├── job-interview-roleplay.md
        ├── daily-life-roleplay.md
        └── practical-readiness-assessment.md
```

## The core skill: `spanish-practice`

The daily driver. A structured 15-minute session, strictly partitioned:

| Segment | Time | What happens |
|---|---|---|
| SRS warm-up | 2 min | Spaced-repetition review of due phrasal items |
| Receptive Micro-Input | 3 min | A short leveled text/dialogue + comprehension questions |
| Core production | 6 min | Active, spontaneous debate/negotiation — no fill-in-the-blank |
| Correction | 2 min | Recasting or halting drill, depending on your `correctionPreference` |
| Profile sync | 2 min | Save progress to `student-profile.toon` |

Plus an on-demand **Oxford 31-transformation verb routine** (all AR/ER/IR model-verb groups across 12 tense/mood stages) you can invoke separately from the daily timer.

Two rules shape everything it does:

- **Phrasal-only vocabulary.** Nothing is ever taught, drilled, or tested as an isolated word — always a full idiomatic chunk or clause (*dar por sentado*, not *asumir*).
- **Preference-branched correction.** First-time minor errors get an inline recast (correct model, no interruption); only repeat offenses or an explicit preference trigger a full halting correction drill.

See [`SKILL.md`](.claude/skills/spanish-practice/SKILL.md) for the full principle list, and `references/sharp_edges.md` for the specific failure modes it's guarded against (dialect drift, premature language switching, false pronunciation claims, etc.).

## The scenario agents

Each agent plays a real-world counterpart, stays fully in character during the scene, then switches to a structured debrief ("Coach Mode") once you exit. All of them default to **Peninsular/Castilian Spanish** — `vosotros`, Spain-specific vocabulary and institutions — regardless of the dialect you practice day-to-day in `spanish-practice`, since the whole point is surviving real interactions in Spain.

| Agent | Plays | Covers |
|---|---|---|
| `bureaucracy-roleplay` | Funcionario/a | TIE/NIE at extranjería, empadronamiento, Seguridad Social afiliación, a basic Hacienda trámite |
| `housing-roleplay` | Casero/a, tradesperson, neighbor | Apartment viewings, reporting repairs, reading a rental contract clause-by-clause, a comunidad de vecinos meeting |
| `healthcare-roleplay` | Receptionist, médico/a, farmacéutico/a | Booking a cita, describing symptoms, pharmacy conversations, urgencias |
| `job-interview-roleplay` | Entrevistador/a, jefe/a, compañero/a | Job interviews, formal emails, office small talk, asking for time off, reading a nómina |
| `daily-life-roleplay` | Vendor, bank clerk, neighbor, etc. | Mercado, banking, phone/internet contracts, returns, Correos, casual small talk |

Every scenario ends the same way: correct terminology you should retain, register slips, 2-3 new phrasal items logged to your SRS deck, and an honest read on whether that would've gone fine with a real Spaniard.

## The assessment agent

`practical-readiness-assessment` is the exam, not a lesson. It runs 2-4 back-to-back scenarios pulled from the domains above with **no coaching between them** — the point is to feel what it's like without a safety net. Only afterward do you get a rubric-scored report (comprehension, register, accuracy, task success — each as Emerging / Developing / Ready / Native-like) and a plain verdict: could you actually handle this alone in Spain right now?

Results are logged to your profile without touching the numbers `spanish-practice` owns (`cefrLevel`, `masteryPercent`), so a rough exam day doesn't distort your day-to-day tracked progress.

## The student profile

Everything persists in a single `student-profile.toon` file (created on first use) — proficiency, preferences, and both SRS decks:

```toon
onboardingComplete: true
targetLanguage: "Spanish"
dialectPreference: "Mexican"
nativeLanguage: "English"
cefrLevel: "C1.25"
masteryPercent: 62
correctionPreference: "recasting"
interests: ["cooking", "history", "soccer"]
learningGoals: ["speak with in-laws", "watch news without subtitles"]
persistentErrors: ["si + condicional (should be si + imperfect subjunctive)"]
lessonsCompleted: 24
lastLessonTopic: "Subjuntivo e Impersonales"
lastLessonDate: "2026-07-26T15:00:00Z"
verbGroupStage: "AR-4"
verbTenseStage: "Present Subjunctive"

srsDeck[1]{item,translation,register,easiness,interval,repetitions,encounterCount,nextReviewDate}:
dar por sentado,to take for granted,neutral,2.5,3,2,4,2026-07-29

verbMasteryDeck[1]{group,modelVerb,tense,easiness,interval,repetitions,nextReviewDate}:
AR-4,avergonzar,Pretérito,2.5,1,1,2026-07-27
```

Note that `dialectPreference` governs the *daily* `spanish-practice` sessions only — the scenario agents intentionally override it to Peninsular Spanish, since that's the dialect that actually matters at a Spanish ventanilla.

## Design conventions

- **Phrasal, never single-word.** Applies everywhere — SRS cards, verb drills, and vocabulary surfaced from roleplay debriefs.
- **One profile, many writers.** Any new skill or agent should read and update `student-profile.toon` rather than inventing separate state, so progress stays coherent across activities.
- **Stay in character, debrief separately.** Roleplay agents don't teach mid-scene; grammar explanation happens only in Coach Mode after the scenario ends.
- **Text-only honesty.** No agent ever claims to have heard or judged spoken pronunciation — everything here is a text medium.

---

## Credits

The initial `spanish-practice` skill docs (identity, principles, patterns, sharp edges, and validations) that this project was built on came from [davidgolding/agent-skills — spanish-practice](https://www.skills.sh/davidgolding/agent-skills/spanish-practice).
