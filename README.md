# EvoOS — TI-84 Evo web edition

A browser recreation of the **TI-84 Evo** graphing calculator running a custom "desktop" OS. One
self-contained `index.html` — no build, no dependencies. Open it and use the device: tap the screen, or
drive it with the on-screen keypad (arrow pad to move, **enter** to open, number keys feed the calculator).

> This is a fan project and is **not** affiliated with Texas Instruments. The device shell, keypad layout and
> 320×240 screen are modelled on the real TI-84 Evo for looks; it does not run TI software or touch real hardware.

## Apps

- **Calculator** — full expression parser (`+ − × ÷ ^ %`, parentheses, `sin cos tan ln log √ π`, factorial,
  DEG/RAD). The physical keypad types into it too.
- **Grapher** — plots `y = f(x)` (e.g. `x^2`, `sin(x)*x`, `1/x`).
- **Evo AI** — a built-in assistant. When the page runs as a **Claude artifact** it answers for real using the
  viewer's own Claude account; anywhere else (e.g. GitHub Pages) it falls back to canned demo replies.
- **Snake** and **2048** — playable with the arrow pad, swipe, or arrow keys; high scores saved locally.
- **Notes** — saved in `localStorage`.
- **Settings** — body finish (Raspberry / Graphite / Teal / Blue / Snow), app accent colour, owner greeting.

## Run it

Just open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

### GitHub Pages

Enable Pages (Settings → Pages → Deploy from branch → `main` / root) and the device is live at your
`github.io` URL. The `.nojekyll` file keeps Pages from touching the single HTML file.

## Controls

| Input | Does |
|-------|------|
| Tap an app tile | Open it |
| Arrow pad / arrow keys | Move the home selection · steer Snake · slide 2048 |
| **enter** | Open the selected app · `=` in Calculator · start Snake |
| **on** / home icon | Back to the home screen |
| **math** / **Y=** / **prgm** / **mode** | Jump to Calculator / Grapher / Evo AI / Settings |
| Number & operator keys | Type into the Calculator |

## Licence

MIT — see [LICENSE](LICENSE).
