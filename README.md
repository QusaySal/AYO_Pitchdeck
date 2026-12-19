# AYO Pitch Deck

Live, self-contained HTML pitch deck for AYO. Open `index.html` in a browser.

- `←` / `→` / Space: step through slides
- `1` `2` `3`: 30-second, 2-minute or full deck
- `F`: fullscreen, `T`: rehearsal timer, `H`: all shortcuts

## PDF

The last slide has a **Download PDF** button that serves `AYO_Pitch_Deck.pdf`.
After you edit `index.html`, rebuild the PDF so the two match:

```
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf="%CD%\AYO_Pitch_Deck.pdf" "file:///%CD:\=/%/index.html"
```
