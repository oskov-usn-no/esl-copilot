# ESL teacher copilot: recommendations

Date: 2026-12-04

Goal: a workspace where Claude is a copilot for a teacher teaching English to non-English speakers, at different levels and ages, online. It builds student profiles, follows students over time, and helps build material for each lesson.

## Recommendation

Build it as a **git repo of plain files plus a few skills**, the same pattern as agentic-workspace-memory. The teacher stays in charge and reviews every diff. Don't start with a database or an app.

### Repo layout

```
esl-workspace/
  AGENTS.md                  # teacher's style, methodology, tone, rules
  curriculum/
    cefr/                    # A1–C2 can-do descriptors, per skill (speaking, listening, reading, writing)
    age-bands/               # kids 6–9, 10–13, teens, adults: attention span, activity types, topics
    l1-notes/                # typical errors by first language (Spanish, Arabic, Mandarin, etc.)
  students/<id>/
    profile.md               # stable facts: age, L1, goals, level per skill, interests, constraints
    progress.md              # dated level estimates + error patterns, rewritten periodically
    sessions/2026-12-04.md   # one log per lesson: plan, what happened, errors, homework, teacher notes
  lessons/<id>/2026-12-11/   # generated materials: plan.md, worksheet, slides, quiz
  templates/                 # lesson plan, worksheet, session log, progress review
```

### Student profile and tracking

- **Separate facts from observations.** `profile.md` holds what the student or parent said. `progress.md` holds what the teacher saw. Never let the agent silently rewrite facts.
- **Track per skill, not one level.** A student can be B1 in speaking and A2 in writing. Use CEFR descriptors as the rubric.
- **Log error patterns with counts and dates**, for example "drops third-person -s, 5 of the last 6 lessons". This is the most useful longitudinal data. It drives what the next lesson targets.
- **Spaced review.** Keep a list of vocabulary and structures the student has met, with a last-seen date, so the agent can recycle them.
- **Teacher feeds it quickly.** After each lesson, 2–3 minutes of dictated notes (or a transcript, if recorded) go to a `/log-session` skill. It writes the session file and proposes updates to `progress.md`.

### Skills (the main interface)

| Skill | Does |
|---|---|
| `/new-student` | Intake interview, writes the profile, estimates a starting level |
| `/log-session` | Notes or transcript → session log, error patterns, homework status |
| `/plan-lesson <student>` | Reads the profile, the last 3–5 sessions and the progress file, then proposes a lesson with a warm-up, target language, a communicative task and review |
| `/make-materials` | Worksheet, reading text at the right level, quiz, role-play cards, slides |
| `/progress-review` | Monthly or termly summary, with a version for parents or the student |
| `/group-plan` | For mixed-level classes, with differentiated tasks |

### Material quality

- **Level control is the hard part.** Have the agent state the target CEFR level and the vocabulary list, and self-check generated texts against it. Add a small vocabulary profile checker script (word frequency lists) to flag words above level.
- **Age bands** change the activity type, topic, length and tone, not just the difficulty. Keep these as explicit files so behaviour is predictable.
- **Online delivery.** Plan for screen-share-friendly formats: slides, shared docs, breakout tasks, short interaction cycles of 5–7 minutes, and a camera-off-friendly option for shy students.
- **Use the student's interests.** The profile should hold 3–5 interests so materials feel personal.

### Things to decide early

1. **Privacy.** Data on minors means GDPR territory. Use pseudonymous IDs in the repo, keep the real-name mapping elsewhere, and keep the repo private. Check what the AI provider does with the data. Decide on consent, and don't store recordings unless necessary.
2. **Who uses it.** Teacher-only copilot (simpler, recommended) versus student-facing practice between lessons. The latter needs a real app and safety design, so do it as phase 2.
3. **Teaching method.** Put the teacher's actual approach in `AGENTS.md` (communicative, task-based, grammar-light or heavy). Without it, lessons come out as generic textbook ones.
4. **Output format.** Pick the formats actually used (Google Slides, PDF, Word, a shared page) so the skills produce them directly.
5. **Evaluation.** Have the teacher grade the first 20 generated lessons, and save the feedback as rules in `AGENTS.md`.

### Phasing

1. Profile, session log and lesson plan skills with 2–3 real students. This alone gives most of the value.
2. Material generation with level checking.
3. Progress reviews and parent reports.
4. Optional: a student-facing practice bot, a dashboard, or automatic transcript ingestion.

## Open questions

- Age range of students
- First languages (L1s)
- Group or 1:1
- Tools used for class (video, slides, shared docs)
