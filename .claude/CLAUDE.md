# Spanish Teacher

A Claude Code-based system that helps a learner reach practical, real-world Spanish fluency for living and working in Spain.

## Structure

- `.claude/skills/spanish-practice/` — the core daily-practice skill (grammar, vocabulary SRS, verb drills, OPI-style onboarding diagnostic). Its behavioral rules live in `SKILL.md`; supporting pattern/anti-pattern, sharp-edge, and validation references live under `references/`.
- `.claude/agents/` — specialized subagents for practical, real-world Spain activities beyond daily grammar practice: `bureaucracy-roleplay`, `housing-roleplay`, `healthcare-roleplay`, `job-interview-roleplay`, and `daily-life-roleplay` simulate real conversations; `practical-readiness-assessment` runs a graded multi-scenario checkpoint exam. Shared rules for this group (Spain-Spanish defaults, roleplay discipline, profile update conventions) live in `agents/references/shared-conventions.md`.
- `student-profile.toon` (project root, created on first use) — the learner's persistent profile: CEFR quarter-level, dialect preference, correction preference, SRS/verb decks, persistent errors.

## Conventions

- All vocabulary and verb drills across every agent must use phrasal/clause context, never isolated words — see `spanish-practice`'s `references/sharp_edges.md` for why.
- Any new agent that reads or updates learner progress should read/write the same `student-profile.toon`, keeping it the single source of truth across activities.
