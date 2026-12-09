# Final presentation · 17.12.2026 · Interactive Things

| File | What |
|---|---|
| `slides.html` | The deck in the browser. → / Space next, ← back, **F** fullscreen, **N** speaker notes. Slide 10 opens the live room. Print it (Ctrl+P) for one slide per page |
| `Real-or-AI_final-presentation.pptx` | The same 14 slides in PowerPoint, with speaker notes, fade transitions and build-in animations (they run by themselves) |
| `Real-or-AI_final-presentation.pdf` | Backup without animations |
| `rationale.html` / `rationale.pdf` | The short rationale (2 A4 pages) for the submission |
| `build_deck.py` | Fills my slide template with the content and exports the PDF: `python Final-presentation/build_deck.py path/to/template.pptx` (the template isn't in the repo) |
| `build_upload.py` | Writes `project-sheet.html`, `user-survey.html` and `documentation.html` for the ILIAS upload (printed to `Project.pdf`, `User-survey.pdf` and `Documentation.pdf` in `ILIAS-upload/`) |
| `img/` | Phone screenshots of v8, the QR code for room HSLU, and the favicon (the ? logo on the cover and the last slide) |

The design comes from my own template (Syne + Outfit, cyan gradient). The numbers match what v8 shows,
and v8's numbers come from the official CSV (`check.py`: 149 checks, 0 mismatches).

**The plan (W51 structure, max. 12 min):** 1 what I learnt (interviews) → 2 the problem in one sentence → 3 the solution: data,
decisions and the live demo (slide 10, about 4 minutes) → 4 the test (6–8 testers, one surprise) → end on the conclusion, one clear point.
About 6:30 of talk plus 4:00 of play. The full run sheet and backup plan are in the main README.

**On the day:** open `slides.html` (or the PowerPoint) and, in a second tab, `live.html?room=hslu`. In the live tab press
**Clear room** and enter the host PIN so the board starts empty. On slide 10, switch to the live tab and press F; afterwards come back for the test and the conclusion. When most players have finished, press **R** for "This room vs. America".
Play one round in the room around 10.12 and on 16.12, because free Supabase projects pause after about a week without use.
