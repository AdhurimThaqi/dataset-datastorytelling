# Final presentation · 17.12.2026 · Interactive Things

| File | What |
|---|---|
| `slides.html` | The deck in the browser. → / Space next, ← back, **F** fullscreen, **N** speaker notes. Slide 12 opens the live room. Print it (Ctrl+P) for one slide per page |
| `Real-or-AI_final-presentation.pptx` | The same 13 slides in PowerPoint, with speaker notes, fade transitions and build-in animations (they run by themselves) |
| `Real-or-AI_final-presentation.pdf` | Backup without animations |
| `rationale.html` / `rationale.pdf` | The short rationale (2 A4 pages) for the submission |
| `build_deck.py` | Fills my slide template with the content and exports the PDF: `python Final-presentation/build_deck.py path/to/template.pptx` (the template isn't in the repo) |
| `img/` | Phone screenshots of v8, the QR code for room HSLU, and the favicon (the ? logo on the cover and the last slide) |

The design comes from my own template (Syne + Outfit, cyan gradient). The numbers match what v8 shows,
and v8's numbers come from the official CSV (`check.py`: 149 checks, 0 mismatches).

**The plan:** present first (slides 1–11, about 6 minutes), then play together at the end (slide 12, about 4 minutes),
then questions on slide 13 with the top 10 on screen. The full run sheet and backup plan are in the main README.

**On the day:** open `slides.html` (or the PowerPoint) and, in a second tab, `live.html?room=hslu`. In the live tab press
**Clear room** and enter the host PIN so the board starts empty. After slide 11, switch to the live tab and press F. When most players have finished, press **R** for "This room vs. America".
Play one round in the room around 10.12 and on 16.12, because free Supabase projects pause after about a week without use.
