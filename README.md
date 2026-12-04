# ESL copilot

A workspace where Claude acts as a copilot for a teacher teaching English to non-English speakers, at different levels and ages, in online classes. It keeps a profile for each student, follows them over time, and helps plan lessons and build the materials for each one. The teacher stays in charge.

## How it works

Everything is plain files in this git repo. Claude reads and writes them; the teacher reviews the changes.

```
students/<id>/
  profile.md          stable facts: age, first language, goals, interests, constraints
  progress.md         CEFR level per skill over time, error patterns, vocabulary met
  sessions/           one log per lesson
  reviews/            periodic progress reviews
lessons/<id>/<date>/  the lesson plan and its materials
curriculum/           CEFR levels, age bands, first-language notes
templates/            starting points for the files above
.claude/skills/       the commands below
AGENTS.md             rules and the teacher's teaching method
docs/                 background and design reasoning
```

### The loop

1. `/new-student`: intake conversation creates the profile and a starting level per skill.
2. `/plan-lesson`: reads the profile, progress and recent sessions, and proposes the next lesson plan. `/group-plan` does the same for mixed-level or mixed-age groups.
3. `/make-materials`: writes the worksheet, text, quiz, role-play cards or slides outline the plan calls for, at the right level and age.
4. Teach the lesson.
5. `/log-session`: the teacher's notes or a transcript become a session log, and Claude proposes updates to `progress.md` (error counts, new language, level changes).
6. `/progress-review`: monthly or termly summary, with a plain-language version for the student or parents.

Then back to step 2, now with one more lesson of evidence.

## Why it works

- **Memory lives in files, not in the chat.** Claude doesn't remember earlier conversations, but it re-reads the profile, progress and recent sessions every time. A student followed for a year gets the same quality of context as one seen yesterday.
- **Each lesson is built from evidence.** Error patterns are logged with counts and dates, and vocabulary with a last-seen date. Plans target what the student actually struggles with and recycle what is due for review, instead of following a generic syllabus.
- **Facts and observations are kept apart.** `profile.md` holds what the student or parents said; `progress.md` and the session logs hold what the teacher observed. Claude proposes changes to progress and doesn't rewrite facts silently, so the record stays trustworthy.
- **Level is per skill.** A student can be B1 in speaking and A2 in writing. CEFR gives a shared scale, and every generated text states its target level so it can be checked.
- **Age and level are explicit files.** Age bands change the activity type, length and tone, not just the difficulty. Because they are written down, the behaviour is predictable and the teacher can edit it.
- **The teacher decides.** Skills end with a proposal and a question. The teaching method is written in `AGENTS.md`, and corrections the teacher gives can be saved there as rules, so the copilot adapts to the teacher over time.
- **Plain files and git.** Every change is a diff that can be reviewed, reverted or searched. No database or app to maintain, and nothing is locked in.

## Privacy

Student data, especially for minors, falls under GDPR. Student ids are pseudonymous (`s-001`). Keep surnames, contact details and the mapping from ids to real people outside this repo, keep the repo private, and check what the AI provider does with the data.

## Status

Scaffold only. Still to do:
- The teacher writes their teaching method in `AGENTS.md`.
- Add first-language notes in `curriculum/l1-notes/` once the students' languages are known.
- Try it with 2–3 real students and save the teacher's feedback as rules in `AGENTS.md`.

More background in [docs/recommendations.md](docs/recommendations.md).
