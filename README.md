# Unit B1 — Personal Progression (Hub)

A single self-contained HTML page that ties your whole B1 toolkit together: why the unit exists, every deliverable and why it matters, a live arcade linking out to your six practice tools, the AC1–AC5 grading criteria explorer, the Northern Ireland local scene, and a searchable glossary. Neo-brutalist paper theme, chiptune audio synthesised live via the Web Audio API — no external audio files, works offline once loaded.

**Live site:** https://jamesbell2021.github.io/unit-b1-hub/

## What's on the page

- **01 Why** — the honest pitch for why the unit matters, with the same "two years to Gamescom" and "45 seconds" hooks as the standalone version.
- **02 What you're making** — twelve expandable deliverable cards. Six of them now carry a **"▶ Practice in…"** button straight through to the matching standalone tool.
- **03 Your toolkit ("the arcade")** — six practice tools as arcade-cabinet cards, each linking out to its own live GitHub Pages app:

  | Tool | Covers | Live at |
  |---|---|---|
  | 🕹️ Press Start Britain | AC1 | [press-start-britain](https://jamesbell2021.github.io/press-start-britain/) |
  | 💰 RESPAWN | AC1 · AC2 | [bmet-respawn](https://jamesbell2021.github.io/bmet-respawn/) |
  | 🎬 Breaking In | AC2 · AC3 | [bmet-breaking-in](https://jamesbell2021.github.io/bmet-breaking-in/) |
  | 📄 The CV | AC3 | [bmet-the-cv](https://jamesbell2021.github.io/bmet-the-cv/) |
  | 🎙️ Interview Techniques | AC5 | [bmet-interview-techniques](https://jamesbell2021.github.io/bmet-interview-techniques/) |
  | 🗺️ The Roadmap | AC2 | [bmet-five-year-plan](https://jamesbell2021.github.io/bmet-five-year-plan/) |
  | 🎮 Indie Game (Unit B2) | B2.1–B2.5 | [unit-b1-hub/b2](https://jamesbell2021.github.io/unit-b1-hub/b2/) |
  | 🎓 UCAS Decoded | AC1 | [unit-b1-hub/ucas](https://jamesbell2021.github.io/unit-b1-hub/ucas/) |
  | ✉️ Make Your Case | AC3 · AC5 | [unit-b1-hub/statements](https://jamesbell2021.github.io/unit-b1-hub/statements/) |
  | 🪑 Hot Seat | AC5 · AC4 | [unit-b1-hub/interview](https://jamesbell2021.github.io/unit-b1-hub/interview/) |

  **Note:** UCAS Decoded and Make Your Case live *inside this repo* at `ucas/` and `statements/`, not in their own repositories, so their toolkit links are relative paths (`./ucas/`, `./statements/`) rather than absolute URLs. If it is ever moved to a standalone repo, update that `url` value in `TOOLS` to match the others.

- **04 The five criteria** — all five ACs with a Pass/Merit/Distinction toggle showing the same evidence graded at three levels.
- **05 The local scene** — nine Northern Ireland studios, two local (non-games) entrepreneurs included specifically as a traceable alternative to "I admire Elon Musk," and four funding/support bodies, tied to an explicit AC1 task.
- **06 Glossary** — around 70 searchable, filterable terms.

## Indie Game: Unit B2 guide (`b2/`)

Live at https://jamesbell2021.github.io/unit-b1-hub/b2/ and linked from the hub's title screen and as the first toolkit card. The guide for **B2 Creative Industry Response** ("Indie Game", issued 1 December 2026, deadline 18 May 2027, resubmission 31 May 2027). Nine sections:

1. **The brief**: client, dates, platform (Google Play or Steam), what is handed in (game, games design document, portfolio of evidence), rules (platform, no AI, referencing, every criterion needs a Pass, on time), audience, where to start looking, and the brief's next steps.
2. **The plan**: the indie pipeline as a timeline. The brief fixes the issue date, weekly development log/testing/feedback, the deadline and resubmission; the months between are labelled as a suggested pace.
3. **Play like a designer**: the market research method for the opening weeks (store page, first five minutes, core loop, reviews, steal/avoid), the "what without why" rule, and sources (Steam, SteamDB, itch.io, Google Play, the Forged in Formation store page, the book).
4. **Play log**: one entry per game with live checks (vague-word detector, "says why", reviews read, dated source, ratings), stats against the target, a sortable comparison table, and export to Markdown, CSV and JSON backup/restore.
5. **Find your gap**: pulls every steal/avoid/review note from the log, then patterns, audience, gap statement, pitch, pillars and a scope check; builds an initial intentions outline to copy or download.
6. **Making it**: twelve stages from initial intentions to store page, final pitch and working safely, each with portfolio evidence, criteria, the matching chapter of *Hold the Line: The Making of Forged in Formation* (gamesdevni.site/book/) and its Word templates (gamesdevni.site/book/templates/).
7. **The criteria**: B2.1 to B2.5 with each AC's guidance from the brief (what it means, how to show it, evidence could include) and a U/Pass/Merit/Distinction toggle showing the official Pearson grading criteria as printed in the brief, each followed by a plain-English example.
8. **Evidence**: 24-item checklist mapped to the criteria.
9. **Glossary**: 38 terms.

The assignment brief itself is in the folder as `Unit_B2_Creative_Industry_Response_Assignment_Brief.pptx`, with download buttons on section 01 (The brief) and section 07 (The criteria). To update it, replace that file with the same name.

### Every session page and the tutor area

- **00 Every session** (first page of the B2 guide): the college-only rule, what to work on now (`CONFIG.now` in the script; change it as the unit moves on), how to run a session, a "Today's target" session log students export for their development log, and the daily professional practice score table (five areas, 0 to 2 each).
- **This week** (on the Every session page): a dated checklist driven by `CONFIG.weeks` in the script (`from`/`to` dates, a title and tasks). The current week shows as a tickable list and the next week as a preview; add a new entry for each week as checkpoints are set. Two market research weeks (7 and 14 December 2026) are filled in.
- **Worked example** (top of 04 Play log): the same game logged as a weak entry and a strong entry, with the checks each would get.
- **Tutor area** (`b2/tutor/`, linked from the guide's footer): password-protected page for scoring each student's professional practice out of 10 per session (time keeping, working independently, working sensibly, meeting own deadlines, professionalism), with running averages, per-student history, CSV exports and JSON backup/restore.
  - The class list and all scores are stored **only in the tutor's browser** (`localStorage` key `b2-pp-gradebook-v1`). Nothing about students is in this repository or sent anywhere. Use the same computer and browser, and back up weekly from "Backup and export".
  - The password is checked against a salted SHA-256 hash, so it is not written in the page, but a short numeric password on a public static page is a deterrent, not real security. The protection that matters is that the data never leaves the tutor's browser.
  - To change the password: compute `sha256("b2pp-belfastmet:" + newPassword)` and replace `PASS_HASH` in `b2/tutor/index.html`.

Everything students enter is saved in their browser's localStorage only (`b2-playlog-v1`, `b2-gap-v1`, `b2-evidence-v1`).

**To change:** the `CONFIG` object at the top of the script holds the dates, the targets (10 games, 3 genres) and the course rules. `PHASES` is the timeline, `STAGES` the making-it stages and book links, `ACS` the criteria, `EVL` the checklist.

## UCAS Decoded (`ucas/`)

Covers the *College and UCAS research* deliverable for AC1. Seven sections: what UCAS is and isn't, an interactive route decider (UCAS vs direct application), the six application steps, the 2027 entry timeline, a BTEC-grade-to-tariff-points calculator, the B1 research task with a weak-vs-strong worked example, and a 20-term glossary.

The teaching point students most often get wrong: **not every course goes through UCAS.** The app uses their own course code (`P00175-AE`) to show that a Belfast Met code is not a UCAS code, and that they already made a direct application without ever touching UCAS.

**Accuracy:** dates, the £34.50 application fee and the tariff values were taken from [ucas.com](https://www.ucas.com/applying/applying-to-university/dates-and-deadlines-for-uni-applications) in October 2026 and change between cycles. Before reusing in a later year, check the equal consideration deadline, the fee, and the `GRADES` array in `ucas/index.html`.

## Make Your Case (`statements/`)

Covers the *personal statement and cover letter* deliverable (AC3, AC5) and supports the real application (AC4). Seven sections: the three documents people confuse (UCAS statement, CV profile, cover letter) with a sorting quiz; the three-question UCAS format; cover letter structure; a weak-vs-strong openings quiz; a builder with live mechanical checks (cliché detector, named recipient, evidence, character counts for UCAS); a real application; and a glossary. Work is kept in the browser's localStorage only; nothing is uploaded.

**Section 06 is configurable.** The `PLAYTEST` object at the top of the script in `statements/index.html` holds the real application (currently playtester recruitment for *Forged in Formation*, addressed to James Bell at 3BL). Edit the recipient, how to submit, and what it counts towards, or swap the whole application.

**Accuracy:** the UCAS format (three questions, 350-character minimum per answer, 4,000 total) was checked against [Queen's University Belfast](https://hecate.qub.ac.uk/home/student-blog/applying/ucas-personal-statement.html) and ucas.com in October 2026. Check ucas.com before reuse in a later cycle.

## Hot Seat (`interview/`)

The interview skills session for the recorded mock interview deliverable (AC5, AC4). Eight sections: the three things every question is really asking; preparation checklist, STAR method and a five-story builder (saved locally, printable); what to wear, including online interviews; 20 common questions with weak and stronger answers, filterable by type; a timed two-minute practice drill for pairs; on the day, including nerves and questions to ask; the imaginary role (Anchorlight Games, Junior Game Developer trainee); and a glossary. The role is set in the `ROLE` object at the top of the script.

**Panel pack (`interview/panel.html`)** is for the interview panel: the course lead as chair plus two student panellists. It is not linked from the student navigation. It covers roles, the 10-minute interview (15-minute slot) running order, ground rules for student panellists, four core questions with listen-for notes and probes, eight spare questions, a 1–4 rubric across six criteria (total out of 24, with a guide to how totals read against AC5), and a scoring form that saves each candidate in that browser, prints a feedback sheet per candidate, prints blank scoring sheets, and exports all scores as CSV. Use the same laptop for the whole session.

**Interview reports (`interview/report.html`)** is password-protected (password: `interview`). It is a light gate to keep students out, not real security. The panel agrees one result per student and fills in one form: student name and email, Strong or Work on ticks across 26 interview skills in five groups, an overall level, best moment, top target and comments. It builds a report that can be saved, emailed to the student (opens the email program with the report filled in), copied, printed to PDF or downloaded, and exports all reports as CSV. Reports are saved only in that browser. To change the password, run `hashPw("new")` in the browser console on that page and paste the result into `PW_HASH`.

**Presentation reports (`presentation/report.html`)** is password-protected with the same password (`interview`). It is for marking the 10-minute final presentations (showreel on the website and the Unreal 3D environment), weighted towards communication. It has 29 Strong or Work on ticks in six groups (delivery, structure and timing, explaining choices, showreel and website, Unreal environment, questions), an indicative level from Pass to Distinction standard, a built-in 10-minute timer that records the time taken, and a "marked X of 16" counter. Reports build, save, email, copy, print to PDF, download, and export as CSV, exactly like the interview reports, and are saved only in that browser.

## The Roadmap's link back here

[bmet-five-year-plan](https://jamesbell2021.github.io/bmet-five-year-plan/) has a small "← Unit B1 hub" button in its top-left corner pointing at `../unit-b1-hub/`. That now resolves correctly, since this repo and that one are both top-level GitHub Pages projects under the same account.

## If a tool moves or gets renamed

The six toolkit links (`TOOLS`, near the top of the `<script>` block) and the deliverable "Practice in…" links (`tools:` arrays inside `DLV`) are plain URLs — search for either and update the `url` values.

## Running it

No build step, no dependencies beyond three Google Fonts.

- **Online:** use the GitHub Pages link above.
- **Offline:** download `index.html` and open it in any browser.

## A note on the source file

Fixed the same paste-encoding issue as the rest of this toolkit. This file also carried six emoji icons for the toolkit cards; five decoded back to their exact original codepoints from the surviving bytes (🕹️ joystick, 💰 money bag, 🎬 clapper board, 🎙️ microphone, 🗺️ world map). The sixth, for "The CV," lost every distinguishing byte and was chosen from context as 📄 (page) — worth a quick check.

---

🤖 Built with [Claude Code](https://claude.com/claude-code)
