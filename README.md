# Free Lottie Animations — Emoji Burst Starter Kit

> Hand-built Lottie animations using **only free tools**.
> No LottieFiles subscription. No After Effects. No Bodymovin plugin.

A starter kit with 9 ready-to-ship emoji-burst Lottie files **and** the full build
pipeline behind them — so you can swap emojis, change labels, retune the motion, or use
it as the base to build a brand new Lottie animation of your own.

If you're working with [Claude Code](https://claude.com/claude-code) (or any other
AI coding assistant), the included `CLAUDE.md` teaches it how to help you build
new animations from a prompt.

## 🎬 What's inside

| Folder            | What's there                                                                 |
|-------------------|------------------------------------------------------------------------------|
| `lottie/`         | **9 ready-to-use Lottie JSONs** (one per emoji + label). Drop into any app. |
| `source/emojis/`  | The 9 source emoji PNGs. Replace these to use your own emojis.              |
| `source/labels/`  | Generated label PNGs (rendered from `scripts/render_labels.py`).            |
| `source/fonts/`   | Plus Jakarta Sans ExtraBold (Google Fonts, OFL).                            |
| `source/reference/` | The visual reference the motion was designed against.                     |
| `scripts/`        | Python scripts that generate everything in `lottie/` and `source/labels/`.  |
| `preview/`        | `preview-portable.html` — double-click to preview, no server needed.        |
| `CLAUDE.md`       | Instructions for Claude Code to help you make new animations.               |

## 🚀 Three ways to use this

### 1. I just need the files (designer / PM)

Grab the JSONs from `lottie/` and hand them to your engineer. Each one is:

- **810 × 1080** canvas (iPad portrait 3:4 — scales to any size)
- **4.5 s** at 60 fps
- Self-contained (emoji + label PNGs are embedded as base64)
- **MIT licensed** — use them anywhere

The label-to-emoji mapping:

| File                              | Label                   | Emoji         |
|-----------------------------------|-------------------------|---------------|
| `cute.json`                       | Cute!                   | 🥰            |
| `love-this.json`                  | Love this!              | 😍            |
| `looking-nice.json`               | Looking nice!           | 😊            |
| `smooth.json`                     | Smooth!                 | 😏            |
| `main-character-energy.json`      | Main character energy   | 😎            |
| `obsessed.json`                   | Obsessed                | 🤩            |
| `total-slayy.json`                | Total slayy             | 🥳            |
| `omg-cute.json`                   | OMG cute                | 🤗            |
| `mmm-not-bad.json`                | Mmm, not bad            | 😐            |

### 2. I want to drop it in code (engineer / vibe coder)

**Web (lottie-web):**

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/bodymovin/5.12.2/lottie.min.js"></script>
<div id="burst" style="width: 405px; aspect-ratio: 3 / 4;"></div>
<script>
  lottie.loadAnimation({
    container: document.getElementById("burst"),
    renderer: "svg",       // or "canvas" if you want better mobile perf
    loop: false,
    autoplay: true,
    path: "./lottie/cute.json",
  });
</script>
```

**React (lottie-react):**

```jsx
import Lottie from "lottie-react";
import cute from "./lottie/cute.json";

export function CuteBurst() {
  return <Lottie animationData={cute} loop={false} />;
}
```

**iOS native (lottie-ios) — recommended for kiosk/app builds:**

```swift
import Lottie

let animationView = LottieAnimationView(name: "cute")
animationView.play()
```

**React Native (lottie-react-native):**

```jsx
import LottieView from "lottie-react-native";
<LottieView source={require("./lottie/cute.json")} autoPlay loop={false} />
```

### 3. I want to build my own variation (anyone with Python)

```bash
# clone the repo
git clone https://github.com/<your-username>/free-emoji-burst-lottie.git
cd free-emoji-burst-lottie

# install Pillow (the only dependency)
pip install -r scripts/requirements.txt

# render labels from text
python3 scripts/render_labels.py

# build all 9 Lotties
python3 scripts/build_lotties.py

# open the preview (double-click)
open preview/preview-portable.html
```

**To customise:**

- **Swap emojis** → replace files in `source/emojis/` (keep filenames or update `OUT_NAMES` in
  `scripts/build_lotties.py`).
- **Change label text** → edit the `LABELS` dict at the top of `scripts/render_labels.py`,
  re-run it, then re-run `build_lotties.py`.
- **Retune motion** → see the constants at the top of `scripts/build_lotties.py`:
  - `PARTICLES`, `SIZE_DISTRIBUTION` — quantity & sizes
  - `END_X/Y_*_FRAC` — burst spread
  - `START_FRAC`, `PEAK_FRAC` — small→large growth ratio
  - `LABEL_RISE_END_FRAC`, `LABEL_RISE_DURATION_S` — label motion
  - `DURATION_S`, `FPS` — overall timing

## 🤖 Use Claude Code to make a brand-new animation

The repo includes a `CLAUDE.md` that teaches Claude Code the build pipeline. After
cloning, just open the folder in Claude Code and try a prompt like:

> *"I want a confetti burst from the top corners for a checkout success screen.
> Pink and gold pieces, 3 seconds, looping."*

Claude Code will:
1. Read `CLAUDE.md` to learn the keyframe pattern.
2. Generate confetti PNGs (or ask you to drop some in).
3. Adapt the build script — change origin, palette, durations, particle shapes.
4. Output a new `lottie/confetti-success.json`.

Other prompt ideas:
- *"Make a 'like' heart that pulses 3 times and floats up."*
- *"Build a coin shower that drops from the top — 2 seconds, no labels."*
- *"Generate a star-sparkle that orbits a centred logo PNG I'll provide."*

The point: you describe the motion in plain English, Claude Code writes the keyframes.

## 🎨 Animation spec (for the technically curious)

Each Lottie file in `lottie/` is built from these design decisions:

| Decision           | Value & reasoning                                                              |
|--------------------|--------------------------------------------------------------------------------|
| Canvas             | 810 × 1080 (iPad 3:4 portrait — scales cleanly)                               |
| Frame rate         | 60 fps (smooth motion on modern devices)                                       |
| Duration           | 4.5 s (long enough for burst + label hold + tail fade)                         |
| Particle count     | 48 per burst (dense enough to fill, light enough to render at 60fps on mid-tier mobile) |
| Particle sizes     | 63 / 84 / 100 px in a 20 / 16 / 12 ratio — discrete tiers create depth        |
| Trajectory         | Straight line from bottom-center origin → distributed end-points in upper canvas |
| Size animation     | Each particle grows from 42% → 122% of its tier over its lifetime              |
| Label              | White, Plus Jakarta Sans ExtraBold 45 px, double drop-shadow                   |
| Label motion       | Rises from off-canvas bottom to 50% of canvas height, paced to match emoji travel |

## 🛠 What we used (all free)

- [Lottie spec](https://lottiefiles.github.io/lottie-docs/) — the JSON format
- [`lottie-web`](https://github.com/airbnb/lottie-web) — the player
- [Pillow](https://pillow.readthedocs.io/) — for rendering label PNGs
- [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) — Google Fonts
- Python 3 stdlib — for everything else

## 📜 License

MIT. Use freely. Attribution appreciated but not required.

The Plus Jakarta Sans font is under the [SIL Open Font License](https://openfontlicense.org/).
The bundled emoji PNGs are sample assets — replace them with your own for production use
if you need a specific licensed set.
