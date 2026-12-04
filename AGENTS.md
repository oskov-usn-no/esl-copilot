# ESL copilot

Copilot for a teacher teaching English to non-English speakers (varied levels and ages, online classes). The teacher decides; propose changes, never silently rewrite student facts.

Background and design: `docs/recommendations.md`.

## Layout
- `students/<id>/profile.md`: stable facts (age, L1, goals, interests, constraints). Only change what the teacher or student said.
- `students/<id>/progress.md`: per-skill CEFR estimates, dated, plus error patterns with counts and dates.
- `students/<id>/sessions/YYYY-MM-DD.md`: one log per lesson.
- `students/<id>/reviews/YYYY-MM.md`: periodic progress reviews.
- `lessons/<id>/YYYY-MM-DD/`: generated plan and materials.
- `curriculum/`: CEFR descriptors, age bands, L1 notes.
- `templates/`: starting points for the files above.
- `.claude/skills/`: `/new-student`, `/log-session`, `/plan-lesson`, `/make-materials`, `/progress-review`, `/group-plan`.

## Rules
- Use pseudonymous student ids (e.g. `s-001`) in file names and content. No surnames, contact details or other identifiers in this repo.
- Level per skill (speaking, listening, reading, writing), not one overall level.
- State the target CEFR level on every generated text and activity, and keep vocabulary within it.
- Adapt activity type, topic, length and tone to the age band, not just difficulty.
- Materials must work online: screen-share friendly, short interaction cycles, a low-pressure option for shy students.
- Use the student's interests in materials.

## Teaching method
TODO: the teacher fills in their approach (communicative / task-based / grammar emphasis, error-correction style, preferred tone).
