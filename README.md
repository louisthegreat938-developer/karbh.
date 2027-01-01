# <img src="assets/icon.png" alt="karbh" width="42" height="42" align="absmiddle" /> karbh.

<a href="https://karbh.pages.dev">
  <img src="assets/hero.svg" alt="Animated isoline wave across a coordinate grid" width="100%" />
</a>

Say **curve** with an Indian accent—*kar-bh*. That's where the name came from after way too many dead `*.pages.dev` tabs. One file (`index.html`), zero dependencies, no build pipeline, hosted on Cloudflare Pages from `louisthegreat938-developer/karbh.`.

---

## Inside the frame

Drop a local `.mp4`, `.webm`, or `.mov` file onto the canvas and every frame is decoded in-browser via `<video>` and `<canvas>`. Nothing leaves your machine.

- **Hybrid** — scanline waves, marching-squares contours, and Sobel segments stacked together.
- **Marching Squares** — level sets sliced across `2–12` intensity bands (`Lc`).
- **Scanline Waves** — horizontal brightness rows bent into oscillating curves (`ω`).
- **Color-Separated** — RGB-sampled strokes pulled straight from the frame.

Tune `W_res` (`80–360 px`), Sobel `τ`, stroke crispness `w`, video underlay `α`, and individual `∇` / `L` / `∿` layers while audio stays in sync. Copy the sampled equations feed whenever a frame is worth keeping.

## Inside the plane

The **Expressions** tab is a hand-rolled parser and plotter in the same file:

- Cartesian (`y = sin(x)`), implicit (`x^2/4 + y^2/9 = 1`), polar (`r = 2 + cos(5*θ)`), parametric (`(cos(t), sin(t))`), points, and shaded inequalities (`<`, `<=`, `>`, `>=`).
- Custom functions (`f(x) = a*sin(x)`) with automatic sliders for free single-letter parameters, plus play/pause animation.
- Implicit multiplication, `ax` splitting, `|x|` bars, live symbol expansion (`pi`, `theta`, `sqrt(`, `<=`, `>=`, `infinity`), stacked fractions, superscripts, and a collapsible keypad.

<details>
<summary>Parser functions, constants, and viewport controls</summary>

- **Functions:** `sin`, `cos`, `tan`, `csc`, `sec`, `cot`, `asin`/`arcsin`, `acos`/`arccos`, `atan`/`arctan`, `sinh`, `cosh`, `tanh`, `sqrt`, `cbrt`, `abs`, `floor`, `ceil`, `round`, `sign`, `mod`, `ln`, `log`, `exp`, `min`, `max`
- **Constants:** `π` (`pi`), `e`, `τ` (`tau`), `φ` (`phi`), `∞` (`infinity`)
- **Canvas:** `Space` play/pause, drag to pan, wheel to zoom around cursor, `Enter` new row, `⚙` bounds & Radians/Degrees, `⌂` home, `☰` drawer, `⌨` keypad

</details>

## Limits & deploy

- **Approximation by design:** Contours and segments are sampled per frame, not solved symbolically.
- **Main thread:** `360 px` on dense footage can stutter; lower `W_res` first.
- **Codecs:** H.264 `.mp4` and `.webm` behave most predictably across browsers.
- **Deploy:** GitHub repo → Cloudflare Pages, build output `.`, no build command.

[Open karbh.pages.dev](https://karbh.pages.dev) · [Issues](https://github.com/louisthegreat938-developer/karbh./issues) · [Fork](https://github.com/louisthegreat938-developer/karbh./fork)
