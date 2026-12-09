# Data Storytelling — *Worried, but it's coming anyway*

HSLU · I.BA_DAS Data Storytelling · autumn semester 2026 · solo project by Adhurim Thaqi
**Live site:** https://adhurimthaqi.github.io/dataset-datastorytelling/

| ▶ Play the game | 📺 Live room (projector) | 🖥 Slides |
|---|---|---|
| [v8.html](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W47_sprint3/v8.html) | [live.html?room=hslu](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W47_sprint3/live.html?room=hslu) | [slides.html](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/slides.html) · [PDF](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/Real-or-AI_final-presentation.pdf) · [PowerPoint](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/Real-or-AI_final-presentation.pptx) |

## What the app does
**"Real or AI?"** is a four-minute web game for your phone or laptop. It turns a real US survey about AI into something
you experience yourself:

1. **You get fooled first.** You look at photos of Swiss mountain valleys and short travel texts and decide: real or made by AI?
   Most people get some wrong, especially in hard mode.
2. **Then you see the number.** You guess how many Americans already see people around them struggle to tell real from fake.
   The answer is **57 in 100**.
3. **Then you compare yourself.** You answer the survey's own questions (how do you feel about AI, can it still be shaped?)
   and see how US adults answered.
4. **At the end** you get your score, badges, what you learned, and a link to **challenge a friend** on the same pictures.

For the presentation there is also a **live room**: the audience scans a QR code and everyone plays the same round on their
own phone. The projector shows who joined, a funny status line for what each player is doing ("Lena is squinting at a mountain"),
the **live leaderboard**, and at the end **"This room vs. America"**: the room's own answers next to the survey's.

The point: being fooled by AI isn't a personal weakness. Most Americans already see it around them, and the game lets you
feel that first and then shows you the number.

## The project
- **Data:** *Americans on AI* (Athena Insights, fieldwork by NORC), a survey of about 1,000–2,400 US adults every two weeks.
  We use the latest wave (10–14 Sep 2026, n = 1,083); the June pilot is excluded because it used a different method.
- **Client / audience for the final presentation:** Interactive Things (Zurich), who build the official platform for this data.
- **Target group:** students and young professionals (20–35) who use AI regularly but haven't made up their minds about it.
- **Key message:** *Most Americans are worried about AI, and most think it's coming anyway. Younger adults are more likely
  than older adults to think it can still be shaped.*
- **Why a game (from the interviews):** all three interviewees told a real-vs-fake story, so the hook is a shared experience.
  Nobody reads surveys; opinions come from Reddit, comments and polls. *"The challenge is knowing whether the people commenting
  represent the wider population or just a very vocal group."* (interview 2). A representative survey answers exactly that.

## How the game works (v8)
Works on a phone and a laptop, about 4 minutes. Normal play sends nothing anywhere: scores stay on your device. Only in a live
room are your player name and score sent to the room screen (the start screen says so).

### The 5 levels
| # | Level | What you do | What you learn |
|---|---|---|---|
| 1 | 🌄 **Real or AI?** | 6 pictures of Swiss mountain valleys: **real photo or AI?** 5 seconds each. The first 2 are easy (older AI); then 🧨 **hard mode**, ×1.5 points: new 2026 AI models against real photos that *look* fake. | Older AI pictures are "too perfect", but "too beautiful" is no proof; look at signs, repeating houses, staged mess. |
| 2 | ✍️ **Texts** | 2 short travel texts: **written by a person or by AI?** | AI text sounds like a brochure and has no names or details you could check. |
| 3 | 🎯 **The number** | Guess with a slider: how many of 100 Americans already see people struggling to tell real from fake? | **57 in 100** already see it, only 2 in 100 don't expect it. |
| 4 | ⚡ **True or false** | 3 quick claims about AI risks and families. Some use the real number, some a wrong one. 8 seconds each. | The real numbers, for example how many say AI is making families' job security worse. |
| 5 | 🫵 **Your turn** | Answer the survey's own two questions, then guess how America answered. | **2 in 3** are concerned; **2 in 3** say AI is coming anyway; younger adults (18–34) are more likely than 65+ to think it can still be shaped. |

### How you play
- **Answer:** tap or click **AI** or **REAL**, swipe (left = AI, right = real), or press **←** / **→** on a keyboard.
- **Level screens:** each level starts with a short screen (what you do, how to answer). It stays for 2 seconds so you can read it,
  then counts down 3-2-1. **I'm ready** skips it.
- **No "Next" button and no scrolling:** after each answer the result slides over the picture (right or wrong, who made it,
  *how to tell*, the photographer and licence), and a timer bar runs before the game moves on by itself.
  A small **"Tap to skip"** hint with a tapping hand sits above the bar (*"Click or press Space to skip"* on a laptop).
  **Pause** keeps the result open; then **Next →** goes on.
- **Fits a phone:** every playing screen fits without scrolling at real phone heights (checked at 375×553, 390×664, 393×740,
  412×780, i.e. with the browser bars). On *The number*, the dots and your guess sit side by side and the exact survey question
  opens with a tap. The two result screens can be longer than a phone, but **Next** stays pinned at the bottom.
- **Hint:** 💡 shows what to look at (never the answer) and costs 40 points.
- **True or false:** after each answer the real number stays up for 9 seconds (tap to pause, **Next ▶** to go on).
- **Screen readers:** every picture has a scene description (`alt.json`) that never gives away the answer.

### The game layer
- **Points:** for being right, a speed bonus, a streak bonus (🔥 in a row), and for guesses close to the real number.
- **7 badges:** Eagle eye, Lightning, On fire, Bullseye, Fact-checker, Mind reader, No hints.
- **Rank:** from *Doom-scroller* to *AI whisperer*.
- **Field notes:** every answer adds a clue (how to spot AI) or a fact (a survey number) to your notebook, so you learn
  while you play.
- **Leaderboard:** the top 10 on the device, good for passing one phone around in class. **Clear** (tap twice: the first tap
  turns it red, *"Tap again to clear"*) empties it on that device. **In a live room** the Board tab shows the **room's
  leaderboard** instead (the same as the projector, updated every 5 seconds while it's open, you marked), with a switch to
  **This phone**. Only the host can clear a room, on the projector page.
- **Challenge a friend:** the link gives them the same pictures and questions, with your score to beat and a live race bar.
  At the end they see **who won, level by level**, and can send a **reply link** back (rematch on the same pictures).
  Scores that reach you by link go on your leaderboard, marked 🔗. On a phone, **Share** opens the share sheet (WhatsApp,
  Messages …); **Copy link** works everywhere. There's no server: the link itself carries the name and the points.
  The card sits right under your final score, in the game's teal and violet, and it also shows after a live-room round.

### The screens
- **Start screen:** the title, one sentence (*"First, spot the AI fakes among real photos and texts of Swiss valleys. Then guess what US
  adults think about AI and see how your guesses compare."*), a preview of four pictures, your player name (with a dice button for
  a random name) and **Start the game**. Opened from a challenge link, a yellow banner says who challenges you and the score to beat.
- **While you play, only the challenge:** a minimal top bar (level, points, **☰ Progress**). No side panels.
- **☰ Progress** opens one drawer with three tabs: **You** (score, streak, levels, badges), **Notes**, **Board** (leaderboard).
  It opens only on a click, tap or key: a side drawer on a laptop, a bottom sheet on a phone. It closes with ✕, a click outside or Esc.
- **End screen, top to bottom:** your **final score** and rank → **badges** → your **place in the room** (live room only) →
  **Challenge a friend** → the survey's **key message** with three big numbers → **you vs. US adults** → **what you learned** →
  Leaderboard / Play again → sources and all numbers.
- Light and dark mode follow the device setting. Sound: three soft cues only (right, wrong, the end), no toggle.
- **One icon family:** [Lucide](https://lucide.dev) outline icons (ISC licence), 16–20 px, inlined from `icons.json`, so the page works offline.
  No emoji in the interface. Icon-only buttons have a tooltip and a screen-reader label. Right/wrong is shown by an icon and a word
  as well as colour, and badges say *Locked* or *Earned*. The homepage uses the same icons.

### The pictures and texts
- **35 pictures** of the same kind of scene (Swiss river valleys), so the subject gives nothing away:
  - 16 from the earlier versions (the warm-up)
  - 8 photoreal AI pictures generated for this prototype in Figma AI (gpt-image-2.5, gemini-3.1-flash-image)
  - 2 AI pictures from Wikimedia Commons
  - 9 real photos from Commons that look "too good"
- **Every picture is cropped, resized and compressed the same way** and renamed `p01…p35`, so the file name or quality
  can't give away the answer.
- New pictures every round until you've seen them all.
- **Texts:** the human texts are word for word from Wikivoyage versions saved *before* ChatGPT existed. The AI texts were
  written by Claude.

### Honesty rules built in
- **Every survey number comes from the official CSV.** `check.py` compares the page with the data (149 checks, 0 mismatches).
- **Not a real difference:** two numbers within the margin of error are called "too close to call", not a difference.
- **True or false:** after the answer, the real number is always shown.
- **Not Swiss opinions:** these are US adults (latest wave, 10–14 Sep 2026, n = 1,083), and the game says so.

## The live room: "scan the QR code and let's play together"
- **Projector:** `live.html?room=hslu` shows a big QR code, the **live top 10** (best round per name, updates every 3 s) and the
  number of players. **F** = fullscreen. Any room code works (`?room=it-final`); type a new one in the Room field.
- **Who joined, and what they're doing:** like a Kahoot lobby, each name pops in when the player taps Start. Under the
  leaderboard, **Now playing** shows one chip per player with a short line for their level and a small moving icon:
  *"is squinting at a mountain"*, *"is reading a travel brochure"*, *"is counting 100 dots"*, *"is fact-checking"*,
  *"is having a deep moment"* (a few versions each, so it doesn't repeat; "is cooking" is in there too). When someone
  finishes, their chip turns into a leaderboard row. A new leader gets a short trophy pop and *"Tom takes the lead!"* at the top.
- **This room vs. America:** **Results** (or **R**) opens the finale: the winner, then four cards. How many fakes the room spotted
  (next to the 57 in 100 Americans who see people struggle), the room's average guess vs. the real 57, how many in the room are
  concerned vs. 69 in 100 US adults, and how many think people like them can shape AI vs. 27 (US 18–34) and 17 (all US adults).
  It says how many players the room had and that a room is not a representative survey. The US numbers come from the same CSV as the game.
- **Phones:** the QR code opens `v8.html?room=hslu`. The round comes from the room code, so **everyone plays the same pictures,
  texts and claims**. At the end each phone shows *"You're #3 of 18 in the room"* (with *Try again* if the connection fails;
  the score stays on the phone).
- **Rude name?** Click it on the projector to hide it there ("Show hidden" brings it back).
- **Clear room:** the button next to fullscreen asks for the **host PIN** and deletes every score in that room, so you start
  with an empty board. The PIN is not in this repo; ask Adhurim.
- **QR codes for slides:** `exercises/W47_sprint3/qr/slide-hslu.png`, or just the code `qr/qr-hslu.png` / `.svg`;
  for another room run `python make_qr.py <room>`.

How it works: a small Supabase project (`real-or-ai-live`, region Zurich) with two tables. `room_scores` holds the room code,
player name, score, "x of 8 spotted", and for the room results the player's guess (0–100) and their two survey answers (as codes).
`room_progress` holds one tiny row when a player joins and when each level starts (room, a random player id, name, level). The page uses the public publishable key (`room.json`). Row-level security allows
**adding and reading only** on both tables, and the database rejects impossible values (score 0–5000, guess 0–100, names up to 18 characters).
If the progress notes fail, the game just goes on.
Deleting is only possible through the database function `clear_room(room, pin)` (it empties both tables for that room), which checks the host PIN (only its SHA-256
hash is stored, in a schema the public API can't reach) and waits 1 second after a wrong PIN. The GitHub repo does **not** need
to be connected to Supabase.

**Keep it awake:** free Supabase projects pause after about 7 days without traffic (a warning came on 03.12). One round in a room
(`v8.html?room=hslu`) resets the clock; normal play doesn't touch the database. If it does pause, press *Restore* in the Supabase
dashboard (a few minutes; data is kept for 90 days).

## Final presentation · 17.12.2026 · Interactive Things
Everything is in **`Final-presentation/`**, built on my own slide template (`Adhurim Thaqi — School Template.pptx`, Syne + Outfit):
- **`slides.html`**: [open it](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/slides.html). Arrow keys or Space,
  **F** fullscreen, **N** speaker notes; slide 12 has a button to the live room. Each slide builds in, and the chart bars grow.
- **`Real-or-AI_final-presentation.pptx`**: the same 14 slides with speaker notes, fade transitions and build-in animations
  (they run by themselves, no extra clicks). The fonts are embedded.
- **`Real-or-AI_final-presentation.pdf`**: backup without animations.
- **`rationale.pdf`** (and `rationale.html`): the short rationale, 2 A4 pages: [open it](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/rationale.pdf).
- Rebuild the PowerPoint and PDF with `python Final-presentation/build_deck.py path/to/template.pptx` (needs PowerPoint for the PDF).

### The plan: the W51 structure, max. 12 minutes
The [W51 script](https://visualcontext.net/_data/HSLU/Data%20Storytelling/W51_Skript.html) asks for four parts: what you learnt,
the problem in one sentence, the solution with a live demo, and the test. Open with something curious and end on one clear point,
not on "any questions?". The live game is the demo in part 3; questions come during the game and after the last slide.

| # | Part | Slide | Time | What to say |
|---|---|---|---|---|
| 1 | Opening | Cover: *Real or AI?* | 0:20 | Start with a question: "Who saw a video this year and wasn't sure if it was real?" Then P3's line: *"I thought I would be able to recognise something fake more easily."* |
| 2 | 1 · What I learnt | *They ask the comments, not surveys* | 0:50 | 3 interviews (22, 29, 52); all had a real-or-fake story; none reads surveys; all go to comments or forums. Quote from P3. |
| 3 | 2 · Problem | One sentence | 0:20 | *Young adults who use AI need to know what most people really think about it, because today their picture comes from comments and forums.* |
| 4 | 3 · Solution | *57 in 100 already see it* | 0:40 | Name the survey question and the wave (10–14 Sep 2026, n = 1,083); the June pilot is left out. |
| 5 | | Key message | 0:30 | 69 concerned, 68 say it's coming anyway, 17 think it can be shaped. |
| 6 | | By age | 0:30 | 18–34: 27 in 100; 65+: 8; checked against the margin of error. |
| 7 | | *Play first, then see the data* | 0:30 | The 5 levels. |
| 8 | | *Each choice answers the problem* | 0:40 | Game, not chart → nobody reads surveys; real survey → not the loud few; every number checked → trust. |
| 9 | | What it looks like | 0:20 | Fooled by a real photo; your guess against the real 57. |
| 10 | | **Live demo: Scan and play** | ~4:00 | Switch to the live room, everyone plays; take questions while the scores come in. Press **R**: "This room vs. America". |
| 11 | 4 · Test | *6–8 testers, one surprise* | 0:40 | Including the lecturers. Worked: the 57 stuck after 2 minutes. Didn't: 4 pictures got predictable. Surprise: testers replayed it until they knew every picture → now 35. |
| 12 | | What testing changed | 0:30 | The changes from mentoring, coaching and the phone test. |
| 13 | Close | Conclusion | 0:20 | One point: *being fooled by AI isn't a personal weakness. Most Americans already see it around them.* Then stop. |
| 14 | | References | — | Appendix, only if asked. |

About 6:30 of talk, about 4:00 of playing: 10:30, so there is a minute of buffer inside the 12.

**Before the day**
- [ ] Play one round in the room (`v8.html?room=hslu`) around **10.12** and again on **16.12**, so Supabase stays awake.
- [ ] Rehearse once with a timer, the projector page and a phone; check the QR code scans from the back of the room.
- [ ] Record a backup screen video of the demo on the laptop.
- [x] Write the short rationale (max. 2 pages): [`Final-presentation/rationale.pdf`](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/rationale.pdf)
- [x] ILIAS upload folder complete in [`ILIAS-upload/`](ILIAS-upload/): upload it as it is.

**On the day**
1. Open `slides.html` (or the PowerPoint) and, in a second tab, `live.html?room=hslu`.
2. In the live tab press **Clear room** and enter the host PIN, so the board is empty. Check the dot says *Live*.
3. Give the talk (slides 1–9).
4. Slide 10: switch to the live tab, press **F**. Names pop in as people join; give about four minutes and answer questions while they play.
5. When most have finished, press **R**: "This room vs. America". Congratulate the winner, then go back for the test (slides 11–12) and end on the conclusion.

### ILIAS upload (deadline Fri 18.12.2026, 12:00)
Built with `python Final-presentation/build_upload.py` (HTML sources `project-sheet.html`, `user-survey.html` and `documentation.html`, printed to A4 PDF).

```
ILIAS-upload/
├─ Real-or-AI/PROJECT/
│  ├─ Presentation.pdf        the 14 slides
│  ├─ Project.pdf             picture, name, title, description (146 words), short rationale, prototype link
│  ├─ Prototype-link.txt      game, live room, site, source
│  ├─ IMAGES/                 5 screens, each at 1920×1080 (desktop) and 1080×1920 (portrait)
│  └─ VIDEO/Real-or-AI_30s.mp4  28 s, 1080×1920, H.264, 2.7 MB
└─ Adhurim-Thaqi/
   ├─ User-survey.pdf         whom and why, the guide, all answers, surprises, consequences
   └─ Documentation.pdf       the web documentation (process log W38–W51) as a PDF, presentation notes in the last entry
```

**If something goes wrong**
- **Wi-Fi or QR code fails:** read out the short link from the projector page, or play one round yourself on your phone with
  screen mirroring.
- **Live board says "Reconnecting…":** the project may be paused; restore it in the Supabase dashboard, or skip the room and let people
  play the normal game (`v8.html`) on their own phones.
- **No laptop / browser problem:** the PDF has every slide.

## Where we are
*Last updated 03.12.2026: final feedback was positive. The one requested change (make "Challenge a friend" easy to find) is done
and tested on a phone. The live room now has a lobby, status lines and "This room vs. America". Slides and the rationale are ready;
the talk ends with the live game. Still open: rehearse.*

| Week | Milestone | Status |
|---|---|---|
| W41 · 08.10 | User research, rebriefing, concept | ✅ [Milestone 1 page](https://adhurimthaqi.github.io/dataset-datastorytelling/w41.html) |
| W43 · 22.10 | At least three designs, sketched by hand; first prototype of the hook (v1–v3) | ✅ [Milestone 2 page](https://adhurimthaqi.github.io/dataset-datastorytelling/w43.html) |
| W44 · 29.10 | Implementation plan, sprint plan, design references; test results (3 testers); v4 with a random picture pool | ✅ [Plan (PDF)](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W44_plan/documentation/01_implementation-plan.pdf) · [v4](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W43_prototyping/prototype/v4.html) |
| W45 · 05.11 | Sprint 1: all six steps in one file (v5); mentoring (Alain) → v6 with AI hints and a text round | ✅ [v5](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W45_sprint1/v5.html) · [v6](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W46_sprint2/v6.html) |
| W46 · 12.11 | Mentoring 2 (Alain) → v7: the full game (game layout, 7 levels, harder AI pictures, the data as games, leaderboard and challenge link) | ✅ [v7](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W47_sprint3/v7.html) |
| W47 · 19.11 | Coaching → v8: 5 levels instead of 7 ("more or fewer" removed, one picture level that gets harder), tap/click on the answer buttons, challenge link with a head-to-head and reply | ✅ [v8](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W47_sprint3/v8.html) |
| W48 · 26.11 | Phone test (every screen fits), fewer helper texts, one icon family, live audience room with QR code | ✅ [live room](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W47_sprint3/live.html?room=hslu) |
| W49 · 03.12 | Final feedback (positive): "Challenge a friend" moved under the score with its own colour, also shown in rooms; end screen starts with the score; "Tap to skip" hint; clear buttons for both leaderboards; live room with lobby, status lines and "This room vs. America"; rationale written | ✅ [rationale](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/rationale.pdf) |
| W51 · 17.12 | Interactive prototype + short rationale (max. 2 pages), presented to Interactive Things | 🟡 ready: [slides](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/slides.html) · [rationale](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/rationale.pdf); rehearse |

### Feedback and what we changed
| Feedback | What we did |
|---|---|
| Add a timer or onboarding so players can prepare | Each level starts with a short screen (2 s to read, then 3-2-1); the result after each answer has a timer bar and a "Tap to skip" hint |
| Too dense, too much text | Helper texts removed around the game; level screens cut to three short lines |
| Make it fit on a phone | Every playing screen fits at four real phone heights; result screens keep **Next** pinned at the bottom |
| "More or fewer": unclear which number is fewer | Level removed (7 → 5 levels) |
| Add clicking, not only dragging | Tap or click AI / REAL, plus swipe and arrow keys |
| prompts.md doesn't need to be on the web page | Removed from the game; the prompts are in the research appendix PDF |
| Final feedback (03.12): "Challenge a friend" is hard to find | Moved right under the final score, teal-to-violet card with an icon and gradient buttons; also shown in a live room |

**W43 lesson (Gordan Savičić):** a prototype tests *one* aspect of the data with *one* interaction. Build it as one HTML file
with an LLM: interaction first, one change per prompt, save versions (`v1.html`, `v2.html` …), and check every number
against the source. Then watch a stranger use it for three minutes and ask "What did you take away?".

## How it's built
- **One HTML file** with no framework. It's generated: `template.html` + the survey CSV + `pool.json` + `alt.json` + `icons.json` + `room.json` → `build.py` → `v8.html`
  (and `live_template.html` → `live.html`, the projector page; QR codes with the vendored `vendor/qrcode.js`, MIT).
- **Rebuild:** run `python exercises/W47_sprint3/build.py`, then check it with `python exercises/W47_sprint3/check.py`.
- **Pictures:** `prepare_images.py` downloads and prepares them.
- **Review shortcuts:** `?step=pics`, `?step=text`, `?step=boss`, `?step=tf`, `?step=end` … jump to a level; `?theme=dark` and `?limit=8`
  (seconds per picture) also work. Shortcuts never save a score or send one to a room.
- **More detail:** `exercises/W47_sprint3/README.md`; all prompts in `exercises/W43_prototyping/prototype/prompts.md`.
- **Earlier versions:**
  - v1–v4: the hook only
  - v5: the six-step story
  - v6: hints and the text round
  - v7: the full game with 7 levels (tested at the 19.11 coaching)

## Background
Alternatives sketched for Milestone 2: **B "Stand where you feel"** (exhibition: visitors stand on a floor scale and a crowd of
dots forms around them) and **C "Dinner table"** (branched animatic: age groups talk at a table, the viewer picks a seat).

## The site
| Page | What |
|---|---|
| [Home](https://adhurimthaqi.github.io/dataset-datastorytelling/) | Links to everything |
| [Americans on AI](https://adhurimthaqi.github.io/dataset-datastorytelling/ai.html) | The data findings: headline numbers, trend, "find your group" |
| [Milestone 1](https://adhurimthaqi.github.io/dataset-datastorytelling/w41.html) | Rebriefing, user survey, concept |
| [Milestone 2](https://adhurimthaqi.github.io/dataset-datastorytelling/w43.html) | Hand sketches, directions, wireframes, comparison, AI draft |
| [Prototype v8](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W47_sprint3/v8.html) | The game: Real or AI?, then the survey data as games (5 levels, about 4 minutes) |
| [Live room](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises/W47_sprint3/live.html?room=hslu) | The projector page: QR code and live leaderboard |
| [Slide presentation](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/slides.html) | The final presentation (17.12): slides in the browser, plus [PDF](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/Real-or-AI_final-presentation.pdf) and [PowerPoint](https://adhurimthaqi.github.io/dataset-datastorytelling/Final-presentation/Real-or-AI_final-presentation.pptx) |
| [Exercises & process](https://adhurimthaqi.github.io/dataset-datastorytelling/exercises.html) | Process log, W38–W40 exercises, file list |
| [Practice report](https://adhurimthaqi.github.io/dataset-datastorytelling/output/report.html) | Warm-up with four public datasets |

## The repo
| Folder / file | What |
|---|---|
| `exercises/` | The coursework: `W38_mapping`, `W39_data` (survey CSV, `data.json`, notebook), `W40_interviews` (3 interviews, criteria), `W41_concept`, `W43_prototyping` (directions, hand-sketch photos, AI draft, prototypes v1–v4, `prompts.md`), `W44_plan` (implementation and sprint plan), `W45_sprint1` (v5), `W46_sprint2` (v6), `W47_sprint3` (v7, v8, live room), `process-log.md` |
| `Final-presentation/` | The final slides (HTML, PowerPoint, PDF), the rationale (HTML, PDF), `build_deck.py` and the slide images |
| `solutions/` | Worked versions of W38–W41 (mappings, analysis, findings with sources) |
| `ai.html`, `w41.html`, `w43.html`, `exercises.html`, `index.html` | The site pages (rebuilt by the `build_page.py` scripts) |
| `explore.py`, `data/`, `output/` | The warm-up practice (see below) |

**Rules we keep:** every number comes from the official dataset; differences smaller than the margin of error are not called
differences; "not sure" / "no answer" stay visible; neutral towards AI. **AI use** (Claude) is named in the process log
and on the pages wherever it was used.

**Sources:** Athena Insights / NORC, *Americans on AI* (americanson.ai) · course material by Alain Leclerc von Bonin,
Gordan Savičić and Fiona Zellweger (HSLU) · the four W38 datasets and the course notebook are course material.

---

## Practice: four public datasets (warm-up)
Inspect → clean → find the story → visualise, on four real, public datasets.

### Run it

```bash
pip install -r requirements.txt
python explore.py            # all 4 datasets
python explore.py titanic    # just one: gapminder | co2 | titanic | weather
```

The terminal prints each step (size, missing values, key numbers).
Charts land in `output/` — open **`output/report.html`** in a browser to see them all.
Every chart has a camera icon (top-right) → export PNG for storyboards / animatics.

### The datasets

| File | What | Rows | Story angle | Source |
|---|---|---|---|---|
| `gapminder.csv` | Life expectancy, GDP, population per country, 1952–2007 (5-yr steps) | 1,704 | Animated: "the world got healthier" | Gapminder via [plotly/datasets](https://github.com/plotly/datasets) |
| `co2-emissions.csv` | CO2 per country & fuel, 1950–2024 (trimmed to 16 columns) | 18,984 | Ethics/framing: total vs per person, produced vs consumed (Switzerland!) | [Our World in Data](https://github.com/owid/co2-data) |
| `titanic.csv` | 891 passengers: class, sex, age, fare, survived | 891 | Branching animatic: each attribute = a decision node | [datasciencedojo/datasets](https://github.com/datasciencedojo/datasets) |
| `seattle-weather.csv` | Daily temp, rain, wind, weather type, 2012–2015 | 1,461 | Cleaning & smoothing noisy time series | [vega-datasets](https://github.com/vega/vega-datasets) |

### Things to try
- Change a chart title in `explore.py` — notice how the title alone changes the story.
- In the CO2 chart, toggle **Total / Per person**: who's the "worst" emitter flips.
- Swap `"Switzerland"` for another country in `co2()`.
- Titanic: add `AgeGroup` to the sunburst `path=[...]` for a deeper branch.
