# <img src="assets/icon.png" alt="karbh logo" width="45" height="45" align="absmiddle" /> karbh.

**Turn any video into live mathematical curves—right inside a graphing calculator.**

[![Live App](https://img.shields.io/badge/LIVE-karbh.pages.dev-d92626?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://karbh.pages.dev)
[![Dependencies](https://img.shields.io/badge/dependencies-0-18181b?style=for-the-badge)](index.html)
[![Single File](https://img.shields.io/badge/architecture-single_HTML_file-2563eb?style=for-the-badge)](index.html)
![GitHub last commit](https://img.shields.io/github/last-commit/louisthegreat938-developer/karbh.?style=for-the-badge&color=059669)
![GitHub repo size](https://img.shields.io/github/repo-size/louisthegreat938-developer/karbh.?style=for-the-badge&color=7c3aed)

---

## Why `karbh`

Say **"curve"** out loud with an Indian accent—*kar-bh*.

That's the whole origin story. After way too much time chasing short, clean, untaken `*.pages.dev` slugs that didn't sound like a random consonant mashup, `karbh` stuck. Five letters, easy to say, slightly personal, zero fluff.

I wanted a single file where I could drop a local video onto a coordinate plane, watch every frame decompose into contours and waves, and still type real math right next to it without pulling in React, bundler configs, or a backend.

---

## What it does

### 🎬 Video-to-Curve Engine
Everything runs client-side through HTML5 `<video>` and `<canvas>`—no uploads, no server processing.

- **4 tracing modes:** Hybrid (scanline waves + Sobel edges), Marching Squares isolines, Continuous Luminance Scanline Waves, and Color-Separated Isoline Curves.
- **Live frame controls:** Resolution (`80–360 px`), Sobel threshold (`τ`), contour levels (`Lc`), wave frequency (`ω`), stroke width (`w`), and video underlay opacity (`α`, `0–60%`).
- **Layer toggles:** Independently mute or show Sobel edges (`∇`), isolines (`L`), and scanline waves (`∿`).
- **Playback & sync:** Play/pause, loop, mute/unmute, frame scrubbing, synced audio, and live `t` / FPS / curve-count telemetry.
- **Exact Equations Feed:** Real-time sampled wave, contour, and parametric edge lines with one-click copy.
- **Noise control:** 3×3 Gaussian smoothing before gradient extraction so noisy frames stay readable.

### 🧮 Built-In Graphing Calculator
The **Expressions** tab doubles as a standalone parser and plotter:

- **Plot types:** Cartesian (`y = sin(x)`), implicit (`x^2/4 + y^2/9 = 1`), polar (`r = 2 + cos(5*θ)`), parametric (`(cos(t), sin(t))`), points (`(3, 2)`), inequalities (`y <= x^2`, `x^2 + y^2 < 9` with shaded fills and dashed strict boundaries), and constant evaluation.
- **Custom functions & sliders:** Define `f(x) = a*sin(x)`; free single-letter parameters automatically spawn animatable sliders with editable bounds.
- **Parser ergonomics:** Implicit multiplication, multi-letter splitting (`ax`), paired `|x|` bars, and live symbol replacement (`pi`, `theta`, `sqrt(`, `<=`, `>=`, `infinity`).
- **Pretty output:** Stacked fractions, superscripts, radical bars, row reordering, visibility toggles, inline error badges, and a collapsible virtual keypad.

### 📐 Viewport & Ergonomics
- **Canvas behavior:** HiDPI scaling, `ResizeObserver` layout sync, cursor-anchored pan/zoom, live `(x, y)` coordinate readout, and home-view reset.
- **Graph settings:** Toggle grid, minor gridlines, axes, and labels; set exact `x`/`y` bounds; switch between Radians and Degrees.
- **Drop-in UX:** Full-window drag-and-drop video loading, responsive drawer sidebar, and inline decode/render error badges.

<details>
<summary><b>📚 Expand built-in math functions & constants</b></summary>
<br>

- **Trig & inverse:** `sin`, `cos`, `tan`, `csc`, `sec`, `cot`, `asin`/`arcsin`, `acos`/`arccos`, `atan`/`arctan`
- **Hyperbolic:** `sinh`, `cosh`, `tanh`
- **Algebra & rounding:** `sqrt`, `cbrt`, `abs`, `floor`, `ceil`, `round`, `sign`, `mod`, `ln`, `log` (base 10 or `log(x, b)`), `exp`, `min`, `max`
- **Constants:** `π` (`pi`), `e`, `τ` (`tau`), `φ` (`phi`), `∞` (`infinity`)

</details>

---

## 🛠️ Architecture & Deploy

- **One file:** `index.html` holds the CSS, UI, parser, Sobel pass, marching squares tracer, and canvas renderer.
- **No build chain:** No `node_modules`, no bundler, no CLI required to run.
- **Hosting:** Connected directly to GitHub and deployed on **Cloudflare Pages** with build output set to `.`.

### Local use
Open `index.html` in a browser. That's the whole setup.

---

<details open>
<summary><b>⌨️ Shortcuts & Controls</b></summary>
<br>

| Action | Trigger |
|---|---|
| Load video | Drag & drop onto the stage or click **Load Video** |
| Play / pause | `Space` |
| Pan | Drag canvas |
| Zoom | Scroll wheel |
| New row | `Enter` in an expression input |
| Reset view | `⌂` |
| Settings | `⚙` |
| Keypad | `⌨ Keypad` |

</details>

---

## ⚖️ Tradeoffs

- **Main-thread math:** High resolutions (`360 px`) on heavy clips run inside JS on the main thread—drop `W_res` if frame times slip.
- **Codec support:** Depends on local browser decoders (H.264 `.mp4` and `.webm` are the safest bets).
- **Accuracy of curves:** It is based on approximation which makes it much more feasible to handle.

---

<p align="center">
  <a href="https://karbh.pages.dev"><b>Launch karbh</b></a> •
  <a href="https://github.com/louisthegreat938-developer/karbh./issues"><b>Report a Bug / Suggest a Feature</b></a> •
  <a href="https://github.com/louisthegreat938-developer/karbh./fork"><b>Fork Repo</b></a>
</p>
