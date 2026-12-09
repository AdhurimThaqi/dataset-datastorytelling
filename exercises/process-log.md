# Process log — Adhurim Thaqi (solo project)

Every week: what was easy, what was hard, what I'll do better next week, plus research (data, processing, sources).
I work alone, so every contribution below is mine. AI tools I used (Claude) are named where I used them.

## W38 · 17.09 — What are data visualisations?
- **Easy:** Understanding the core idea that a visualisation is a deliberate, lossy compression: someone decides what gets left out.
- **Hard:** The data-mapping homework. I chose the coffee-week dataset and used the "LLM route" the brief allows: Claude generated six mappings as SVGs (`solutions/W38_mapping/`). Two break conventions on purpose (time running right to left, a category mapped to size). I didn't draw my own on paper, so I missed the "every mark is a decision" experience.
- **Better next week:** Draw at least a few sketches myself before using AI.
- **Data / sources:** `exercises/W38_mapping/data/01_Coffee-Week.csv` · W38 script.

## W39 · 24.09 — Data exploration
- **Easy:** Loading the "Americans on AI" survey (7 waves, 12 subgroups, 6 questions) and getting first numbers: about 2 in 3 US adults are concerned about AI, and about 2 in 3 say it's coming anyway.
- **Hard:** The methodology. The first wave (12 Jun) is a pilot from a different panel (Prolific, no "No answer" option). The big drop in "excited" after it is mostly a method change, not a change of mood. I also had to learn that differences under the ±3–4 pt margin of error aren't real differences.
- **Better next week:** Read the method notes (`data.json`) *before* drawing conclusions.
- **Data / sources:** master CSV + `data.json` from the course Drive · course notebook · `solutions/W39_data/analysis.py` and `findings.md` (written with Claude, numbers checked against the CSV) · Pew Research 2025 and The Hill (7 Jul 2026) for context.
- **Repo:** set up the GitHub repo and Pages site; findings page `ai.html`.

## W40 · 01.10 — Research and requirements analysis
- **Easy:** Writing open "tell me about the last time…" questions; the funnel structure (broad → deep → success) made sense.
- **Hard:** Technical side: Windows "filename too long" errors in git (OneDrive path + long folder names) forced me to restructure the repo. Content side: defining one target group instead of "everyone".
- **Better next week:** Recruit interviewees earlier; plan the interviews instead of leaving them to the end.
- **Data / sources:** W40 script, Human-Centred Design script · interview guide in `exercises/W41_concept/user-survey.md`.

## W41 · 08.10 — Concept development (Milestone 1)
- **Easy:** The rebriefing: putting the task in my own words, client vs. end users, guard rails (neutral towards AI, honest with uncertainty).
- **Hard:** My concept and quotes were written before the real interviews existed; the Milestone 1 page still had placeholder quotes. Lesson: research first, concept second.
- **Better next week:** Do the real interviews and replace every placeholder.
- **Data / sources:** `exercises/W41_concept/` (rebriefing, user survey, concept v1, drafted with Claude) · Milestone 1 page `w41.html`.

## W42 · 15.10 + W43 · 22.10 — Prototyping (Milestone 2)
- **Easy:** Finding three directions that really start with a different first sketch: a phone screen (A, web), a room from above (B, exhibition), a dinner table (C, branched animatic).
- **Hard:**
  - I did it in the wrong order. I first made an AI-generated storyboard as a reference (`ai-reference/`), then redrew all three directions by hand (`photos/`). The W42 script says sketch first, AI second.
  - Not overstating the data: there is no crosstab between the two questions, so "two majorities" is fine, but "the worried are the ones who say inevitable" is not. "Under 35 are the *most* likely to think it can be shaped" turned out to be inside the margin of error against 35–49, so I changed it to "more likely than older adults".
  - In A, frames 3 and 6 still had the wrong content (frame 3 repeated the real/AI guess instead of the survey question; frame 6 said "Be more critical", which breaks my own neutrality rule). Corrected on paper.
- **Interviews done:** three people (student 22, marketing assistant 29, retail worker 34). All three told a real-vs-fake story. The strongest new insight came from interview 2: comment sections don't tell you what "most people" think, and a representative survey does. That became my surprise criterion. Nobody aged 50+ yet.
- **Better next week:** Sketch before touching AI; add one 50+ interview; decide web vs. exhibition so the W44 implementation plan has a clear target.
- **Data / sources:** `exercises/W43_prototyping/` (directions, comparison, wireframes, AI draft of A with prompt + three checks, all with Claude) · hand sketches in `photos/` · interviews in `exercises/W40_interviews/interviews/`.

### W43 · 22.10 — in class with Gordan: going deeper (one aspect, one interaction, one test)
- **Easy:**
  - The Crazy 6's, drawn by hand (`photos/W43_crazy6.jpg`)
  - choosing box 1 "Guess" as the one moment to prototype
  - writing the prototype card: hypothesis, "we are wrong if", acceptance
- **Hard:**
  - Keeping it to *one* aspect (the 57) and *one* interaction (Real or AI?), instead of building the whole story.
  - Finding pictures that are the same scene, so the subject gives nothing away, and have a clear licence.
- **What happened:**
  - **v1:** built with Claude as one HTML file, with 4 pictures from Wikimedia Commons. Every number was checked against the CSV.
  - **Lecturer test (v1):** "It's good". He liked the time pressure and asked me to make it more obvious.
  - **v2:** a visible 5-second countdown.
  - **v3:** my own review found the end too cramped, so I added a funny clock bar, a 3-2-1 screen, and split the end into "Your result" → "The number".
- **Better next week:** test with people who don't know the project, not only the lecturer and me.
- **Data / sources:** `exercises/W43_prototyping/prototype/` (v1–v3, `prompts.md` with all prompts, `test.md`) · W43 slides (Gordan) · pictures from Wikimedia Commons (credits in the prototype).

## W44 · 29.10 — Feasibility analysis (remote, Gordan)
- **Easy:**
  - The test results were clear and mostly positive. Three testers tried v3: the timing works, it was fun and clear, all three still remembered the 57 after two minutes, and it felt like a fun game challenge, not a quiz.
  - The implementation plan was quick to write, because most parts already run separately (the v3 hook + the AI draft of the 6 steps).
- **Hard:**
  - The one problem from the test: after several plays it gets predictable, because it's always the same four pictures.
  - **The fix (v4):** a pool of 16 (8 real, 8 AI) with a random draw of 2 + 2 per round and no repeats until the pool is used up.
  - **Building the pool was harder than expected:**
    - The AI picture from v1–v3 has a deletion request on Commons.
    - One AI picture has a visible "ai" badge in the corner, which gives the answer away.
    - Some AI pictures look like illustrations.
    - All three kinds were left out. Licences were checked for each picture.
- **What I did:**
  - `W44_plan/`: concept refinement from the test, an implementation plan (architecture, components, risks, timeline to W51) and three design references (Which Face Is Real?, NYT "You Draw It", Pew Political Typology Quiz)
  - prototype v4, with prompt 5 added to `prompts.md`
  - the test results in `test.md`
  - the home page now links v4
  - `W44_plan/documentation/`: the two documents the W44 slides ask for (implementation plan, sprint plan) and a research appendix, as PDF
  - **Sprint 1 started early:** `W45_sprint1/v5.html` puts all six steps into one file (hook → 57 → your answer → you among 1,000 → the turn → the key message). Every number comes from `build.py`, and `check.py` finds 0 mismatches. Still open: a test on a real phone, with one tester.
- **Coaching (Gordan):** _feedback: ____________________
- **Still open from last week:**
  - web vs. exhibition (the plan assumes web, phone first)
  - one interview with someone 50+
- **Better next week:**
  - Merge the hook with steps 3–6 into one file.
  - Write the coaching feedback down right after the call.
- **Data / sources:**
  - `exercises/W44_plan/` and `exercises/W43_prototyping/prototype/v4.html` (built with Claude; the draw logic was tested with 2,000 simulated players, and all 16 picture links were checked)
  - Wikimedia Commons file pages for licences
  - design references: whichfaceisreal.com · NYT The Upshot (2015) · pewresearch.org

## W45 · 05.11 — Mentoring · input on interactivity and UX (Alain)
- **Mentoring feedback (v5):** good in general, only details:
  - remove the progress bar
  - give hints on how to tell that a picture is AI
  - make more links to other questions in the dataset
  - Real vs AI not only with pictures: also text or other content
  - sketch 1–2 more questions for next time
  - go through the PDF and see what can be added; captcha-style games, true/false or other mechanics that can be reused
- **What I did (v6, `exercises/W46_sprint2/`):**
  - removed the 6-step story bar
  - hints: a "What should I look for?" button during the guess, a "How to tell" line after each answer, a "How to spot AI" card on the result screen
  - a text round after the 4 pictures: 1 human + 1 AI travel text (pool of 4 + 4). The human texts come from Wikivoyage revisions saved before ChatGPT existed.
  - `check.py` still finds 0 mismatches
- **Easy:** _…_
- **Hard:** _…_
- **Still open:** sketch 1–2 more questions (captcha grid with the "community impact" items, true/false cards with risks / family impact) · find out which PDF was meant · test on a real phone · one tester
- **Better next week:** _…_
- **Data / sources:** `exercises/W46_sprint2/` · prompt 7 in `W43_prototyping/prototype/prompts.md` (built with Claude) · Wikivoyage "Verzasca Valley" rev. 4275033 and "Lauterbrunnen" rev. 4407914 (CC BY-SA 3.0)

## W46 · 12.11 — Mentoring 2 (Alain) · prototype v7
- **Feedback (lecturer):**
  - improve the UI: you always have to scroll and click "Next"; the sides are empty, so use them
  - gamification is liked, but it's only at the beginning: add more game features
  - when the data is shown, the user should learn something while playing, and maybe compete (leaderboard)
  - responsive, and it should look good
  - the pictures are too easy to tell apart: use better-quality AI pictures and real photos
- **What I did (v7, `exercises/W47_sprint3/`):**
  - a 3-column game layout (player card · stage · field notes and leaderboard), a top bar and a bottom sheet on the phone, light and dark mode
  - no scrolling during play: the answer slides over the picture and the game moves on by itself; swipe, arrow keys and Space
  - 7 levels with points, streaks, 8 badges and a rank title
  - the data as games: guess the number (the 57), more or fewer (5 community items), true or false (risks, families), predict America (concerned, "coming anyway"); every answer adds a clue or fact to the field notes
  - a leaderboard on the device and a "challenge a friend" link (same round, score to beat)
  - hard mode: 8 photoreal AI pictures generated in Figma AI of the same valleys, plus 9 real photos that look fake; all 35 pictures processed the same way, so the file gives nothing away
  - `check.py`: 149 checks, 0 mismatches
- **Easy:** _…_
- **Hard:** _…_
- **Still open:** test on a real phone · testers: is ~5 minutes too long, is hard mode too hard? · a shared online leaderboard would need a server
- **Better next week:** _…_
- **Data / sources:** `exercises/W47_sprint3/` · prompt 8 in `W43_prototyping/prototype/prompts.md` (built with Claude; AI pictures generated with gpt-image-2.5 and gemini-3.1-flash-image in Figma AI) · Wikimedia Commons file pages for licences

## W47 · 19.11 — Coaching · prototype v8
- **Feedback (coaching):**
  - give the user a moment to get ready before the content (onboarding or a timer)
  - too much text, too dense
  - make sure it fits the phone screen (game interface)
  - "more or fewer": unclear what "fewer" refers to
  - allow clicking as well as dragging
  - the prompts.md information doesn't need to be on the web page
- **What I did (v8, `exercises/W47_sprint3/v8.html`, 26.11):**
  - 7 → 5 levels: warm-up and hard mode are one picture level that gets harder (2 easy, then 4 hard at ×1.5); "more or fewer" is removed; 8 pictures and texts instead of 10, about 4 minutes
  - the AI / REAL / Hint buttons work on tap and click (in v7 they had no click handler)
  - the challenge link carries the points per level: head-to-head at the end, a reply link back, friends' scores on the device leaderboard (🔗), the phone's share sheet. Still no server
  - `check.py`: 149 checks, 0 mismatches
  - level screens cut to three short lines (story bridge, what you do, how to answer); AI-text credit now says "written by Claude", no prompts.md on the page
  - countdown fix: hidden for 2 s while you read, then 3-2-1 (before, the old "1" showed first); helper texts removed around the game (intro boxes, privacy line, keyboard line, points notes, challenge explanations); the survey question, source and margin of error stay
  - 🔄 Refresh button on the leaderboard; it also updates by itself when another tab saves a score
  - after a second review (ChatGPT) and my own call: no side pillars any more, only a minimal top bar and one drawer (You · Notes · Board) that opens on click, tap or key and closes with ✕, outside click or Esc; three soft sounds, no toggle
  - tested on my phone: "The number" needed scrolling. Now every playing screen fits at real phone heights (4 sizes measured); on result screens Next stays pinned at the bottom
  - live audience round for the final presentation: `live.html?room=…` on the projector (QR code + live room leaderboard); everyone who scans plays the same round, and name + score go to a small Supabase table (add and read only). Tested with 3 phones
  - one icon family (Lucide outline, `icons.json`) instead of emoji, in the game and on the homepage; icon-only buttons have tooltips and labels; right/wrong never by colour alone
  - start screen polished: a clearer sentence, a tidy 4-picture preview, a labelled name field joined with the dice button, a play icon on Start; no progress or badges before you start
  - true or false: the explanation stays 9 s (tap to pause, Next to go on); alt texts for all 35 pictures (`alt.json`, never the answer); the end screen starts with the key message and three big numbers
  - final presentation drafted in `Final-presentation/` on my own slide template: 13 slides as HTML, PowerPoint and PDF, with speaker notes and animations; every number taken from v8
- **Final feedback (03.12):** positive. One change: "Challenge a friend" was hard to notice (at the very end, same colour as the other boxes). Done: the card moved right under the final score, with its own teal-to-violet colour, an icon and gradient buttons. Phone test the same day: the card was hidden in room mode, so it now shows there too; the final score comes first and the survey message after; a "Tap to skip" hint shows after each answer. Also added: a Clear button for the device leaderboard and a PIN-protected "Clear room" button on the live page, to start the presentation with an empty board. Presentation reordered: the talk first, the live game at the end (slide 12), then questions with the leaderboard on screen. README rewritten: what the app does, all latest changes, the presentation plan with timings and a backup plan. Live room upgraded: a Kahoot-style lobby (names pop in), a status line per player for the level they're on, a trophy pop for a new leader, and "This room vs. America" (R) comparing the room's answers with the survey. Rationale written (`Final-presentation/rationale.pdf`, 2 pages). In a room, the game's Board tab now shows the room leaderboard (switch to "This phone").
- **W51 requirements (09.12):** the deck follows the four parts from the W51 script: what I learnt (3 interviews, quote), the problem in one sentence, the solution (survey question and wave named, each decision tied to the problem, live demo), the test (6–8 testers including the lecturers, one unexpected behaviour: replaying until they knew every picture). It opens with a question and ends on the conclusion instead of "questions". 14 slides, about 10:30 with the game
- **ILIAS upload (09.12):** `ILIAS-upload/`: Presentation.pdf, Project.pdf (146-word description), 5 screens at 1920×1080 and 1080×1920, a 28-second portrait MP4, User-survey.pdf built from the interview files, Documentation.pdf from this log plus the presentation notes (`Final-presentation/build_upload.py`)
- **Still open:** rehearse the talk with a timer and the live room
- **Data / sources:** `exercises/W47_sprint3/` (built with Claude)
