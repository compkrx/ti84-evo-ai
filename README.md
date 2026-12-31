# Evo AI: an offline AI helper for the TI-84 Evo

`EVOAI.py` is a single Python program that runs **on the calculator itself**, in the TI-84 Evo's
Python App. It needs no internet (the calculator has none). Type a question at the `>` prompt and it answers.

> Fan project, not affiliated with Texas Instruments.

**Try it in your browser:** https://upwraps.pages.dev/ti84-evo-ai/ (also at https://upwraps.github.io/ti84-evo-ai/). The page runs this same `EVOAI.py` with [MicroPython](https://micropython.org) (MIT licence, files in `mp/`).

## What you can ask it

| Type this | You get |
|---|---|
| `2(3+4)^2`, `sqrt(50)`, `5!`, `ans*2` | The answer (implicit multiply, `^`, factorial, last answer) |
| `solve x^2-5x+6=0` | Every real `x` between -100 and 100 |
| `quad 1 -5 6` | Discriminant and both roots, complex ones too |
| `deriv x^3 at 2` | The slope at that point |
| `integ x^2 from 0 to 3` | The definite integral |
| `5 km to mi`, `98 f to c`, `3 cups in ml` | Unit conversions (length, mass, volume, time, speed, temperature) |
| `factor 84`, `prime 97`, `gcd 12 18`, `lcm 4 6` | Number facts |
| `mean 4 8 15 16`, `median ...`, `sd ...` | Statistics |
| `15% of 80` | Percentages |
| `quadratic formula`, `chain rule`, `soh cah toa`, `mitosis`, `photosynthesis`, ... | Short explanations of about 50 school topics |
| `study tips`, `joke`, `roll`, `flip`, `random 1 10`, `my name is ...` | Chat and fun |
| `help` / `bye` | The list above / quit |

Trig uses **radians** (Python ignores the calculator's MODE screen). Use `rad(30)` to convert degrees.

## Put it on your calculator

You need the calculator, a **USB-C data cable** (some cables only charge), and **Google Chrome** on a computer.

1. Download [`EVOAI.py`](EVOAI.py) (click it, then the download button). Keep the name `EVOAI.py`.
2. In Chrome, go to **https://connectevo.ti.com** and accept TI's notice.
3. Plug in the calculator and turn it on.
4. Click **CONNECT TO CALCULATOR**, pick your calculator in the pop-up, click **Connect**.
5. Click **SEND TO CALCULATOR** and choose `EVOAI.py`. The name on the calculator should say `EVOAI`.
6. On the calculator, press **apps**, open **Python App**, highlight **EVOAI**, and press **Run**.

If it shows up as `PYTHON01`, the file got renamed: rename it back to `EVOAI.py` and send it again.
No devices in the pop-up? Try another cable, or make sure you're using Chrome.

## Licence

MIT. See [LICENSE](LICENSE).
