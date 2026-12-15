# Study Sprint

A tiny spaced-repetition quiz app for exam revision.

**Live app: https://notk3lv1n27.github.io/AMC_DIA_Sem2/**

Five questions, about two minutes. Every answer is saved in your browser, so progress builds up across short sessions instead of one long cram.

## Features

- **Quick 5** — picks the questions you are weakest on first.
- **Courses on/off** — use the switch in the top-right of a subject card. A course that is off is greyed out, its Quick 5 and Challenge buttons are disabled, and it is left out of mixed sprints. Progress for it is kept. If every course is off, the mixed sprint button is disabled too.
- **Archive subjects** — finished courses can be archived with the Archive button under a card's Challenge button. Archived subjects move to an Archived section at the bottom of the home screen and are excluded from sprints, mixed sets and Profile until you unarchive them. Answers are kept.
- **Question types** — multiple choice, true/false, and fill-in-the-blank (type the missing word; case and extra spaces don't matter).
- **Challenge · 10** — 10 random questions from one subject, with question order fully shuffled on every run. Answer choices are always shuffled too. FIN1033 challenges always include one question from each lecturer-highlighted exam topic, then fill the rest at random.
- **Exam tips** — paper structure and what to prepare for each section.
- **Hints** — a nudge for theory questions and the formula for calculations, without giving the answer away.
- **Profile** — XP, streak, mastery per switched-on subject and a study-habits radar chart (coverage, mastery, accuracy, revisiting, recency, streak).
- **Dark mode** — saved with your progress.
- **Add questions** — paste JSON from any LLM using the built-in prompt.
- **Backup & restore** — download one JSON file with your added questions, XP, streak and answer history, then restore it any time (Profile → Backup & restore).
- **Sound** — small reward tones, with a bigger one every 5 correct answers or a 5-day streak.

## Subjects

| Code | Subject | Questions |
|---|---|---|
| ACC2023 | Financial Accounting I | 54 |
| ACC2033 | Accountant in Business | 52 |
| AIS2043 | Computer Application in Accounting | 23 |
| FIN1033 | Business Finance | 84 |
| MPU2222 | Interpersonal Communication Skills | 82 |
| STA2023 | Statistics | 70 |

## How it works

- Single `index.html` file: no build step, no dependencies, no tracking.
- Progress lives in `localStorage` under `studySprint.v1` (XP, streak, per-question history, sound and theme settings).
- A question is identified by a hash of its subject and text. Changing a question's wording or subject creates a new ID, so its saved history starts over — add new questions instead of editing old ones.
- `Reset progress` clears XP and answer history but keeps imported questions.

## Run locally

Open `index.html` in any modern browser. Some browsers block `localStorage` for `file://` pages; the app warns you when saving is unavailable. Opening it from a local web server avoids that.

## Add your own questions

Use **＋ Add questions** in the app. It shows the JSON format and a prompt you can paste into any LLM. Each question needs `subject`, `question`, `answer` and `explanation`; multiple-choice questions also need 4 `choices`. Set `type` to `"tf"` for true/false or `"blank"` for fill-in-the-blank (question contains `_____`, no choices needed). `chapter`, `hint` and `formula` are optional. Imported questions are stored locally in the same browser.

## Deploy

Push `index.html` to a repository and enable GitHub Pages on the `main` branch. That is exactly how the live app above is hosted.

## Licence

Personal study project. Questions are written from the course's own lecture slides.
