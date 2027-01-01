# karbh.

**Convert any video into live mathematical curves—straight in your browser.**

[**Try karbh live → karbh.pages.dev**](https://karbh.pages.dev)

---

## Why `karbh`?

Say **"curve"** out loud with an Indian accent—*kar-bh*. 

That's the whole origin story. After spending way too long hunting for a short, clean, untaken `*.pages.dev` slug that didn't sound like a random consonant mashup, `karbh` just clicked. It’s five letters, easy to pronounce, a little personal, and tells you exactly what the app does without trying too hard.

I built this because I wanted a fast, zero-bloat way to drop a local video onto a coordinate plane and watch every frame turn into live math—while still having a real graphing calculator right next to it to plot equations, mess with sliders, and inspect curves.

---

## What it does

### Video-to-Curve Engine
Drop any local `.mp4`, `.webm`, or `.mov` file into the app. It processes frames locally using an HTML5 `<video>` element and `<canvas>`—nothing is uploaded to a server.

Four tracing modes are built in:
1. **Hybrid Scanline Waves + Sobel Edges** — layers luminance-modulated waves, marching-squares contours, and Sobel gradient edge segments together.
2. **Marching Squares Isolines** — extracts clean contour lines at customizable intensity levels.
3. **Continuous Luminance Scanline Waves** — turns brightness across horizontal rows into smooth sinusoidal curves.
4. **Color-Separated Isoline Curves** — samples actual RGB values from the frame to colorize the traced curves.

You can tweak everything live while the video plays (with synced audio):
* Analysis resolution (`80 px` to `360 px`)
* Sobel edge threshold (`τ`)
* Contour levels (`Lc`)
* Wave frequency (`ω`)
* Curve crispness / line width (`w`)
* Video underlay opacity (`α`, from `0%` to `60%`)
* Individual layer toggles for Sobel edges, isolines, and scanline waves
* Live **Exact Equations Feed** showing sampled parametric, contour, and wave equations per frame—with one-click copy

### Built-In Graphing Calculator
Alongside the video engine, the **Expressions** tab works as a standalone, zero-dependency graphing calculator:
* **Cartesian:** `y = sin(x)`, `x^2 + 3x - 2`
* **Implicit:** `x^2/4 + y^2/9 = 1`, `x^2 + y^2 = 16`
* **Polar:** `r = 2 + cos(5*θ)`
* **Parametric & Points:** `(cos(t), sin(t))`, `(3, 2)`
* **Inequalities:** `y <= x^2`, `x^2 + y^2 < 9` with dashed/solid boundaries and shaded regions
* **Custom Functions & Sliders:** Define `f(x) = a*sin(x)` and any free single-letter variable automatically gets an interactive, animatable slider with editable bounds
* **Auto-formatting:** Type `pi`, `theta`, `sqrt(`, `<=`, `>=`, `alpha`, `omega`, or `infinity` and they convert to proper math symbols as you type, rendered with stacked fractions and superscripts
* **On-screen virtual keypad**, Radians/Degrees toggle, pan & zoom around the cursor, and customizable grid settings

---

## How it's built

* **Single-file architecture:** Everything—HTML, CSS, custom math tokenizer/parser/evaluator, Sobel edge detector, marching squares tracer, and UI—lives inside one `index.html` file.
* **Zero build step:** No Node.js, no npm packages, no bundler, no Wrangler CLI, no backend.
* **Deployment:** Hosted on **Cloudflare Pages** directly from this GitHub repository (`.`), so editing `index.html` and committing auto-deploys straight to [`karbh.pages.dev`](https://karbh.pages.dev).
* **Privacy:** All video decoding and frame analysis happen 100% client-side inside your browser.

---

## Running it yourself

If you want to tweak or fork it:

1. Download or clone `index.html`.
2. Double-click it to open in any modern browser. That's it.

Or deploy your own copy on Cloudflare Pages by connecting a fork of this repo with no build command and `.` as the build output directory.

---

## Controls & shortcuts

| Control | Action |
|---|---|
| **Drag & drop** | Load any local video file onto the canvas |
| **`Space`** | Play / pause video |
| **Scroll wheel** | Zoom in / out centered on cursor |
| **Click & drag** | Pan the coordinate plane |
| **`Enter`** (in expression input) | Add a new expression row |
| **⌂ button** | Reset to the home viewport |

---

## Notes & limitations

* Heavy video files at the highest analysis resolution (`360 px`) will push your CPU harder since every frame runs Sobel + marching squares in JavaScript on the main thread. If playback feels sluggish, dial **W_res** down a notch.
* Browser video decoding depends on the codecs your browser supports—standard H.264 `.mp4` and `.webm` work most reliably.
* Built and maintained by hand, kept intentionally minimal.

---

Live at [**karbh.pages.dev**](https://karbh.pages.dev)
