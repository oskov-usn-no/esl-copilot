---
name: new-student
description: Create a student profile and starting progress file from an intake conversation. Use when the teacher adds a new student.
---

1. Pick the next pseudonymous id (`s-NNN`) by looking at `students/`.
2. Ask the teacher for what's missing: age, first language, goals, 3–5 interests, constraints, and any evidence of current level per skill.
3. Create `students/<id>/profile.md` and `progress.md` from `templates/`. Mark unknown fields as unknown, don't guess.
4. Estimate a starting CEFR level per skill only from evidence given, and say how confident it is.
