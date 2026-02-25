# 🎤 Beat Lab — Code Your Sound

> An interactive hip-hop beat maker that teaches real JavaScript through music production. Built for middle schoolers. Fully accessible.

![Beat Lab screenshot showing dark UI with code editor, beat visualizer, and XP progress bar](./screenshot.png)

---

## What It Is

Beat Lab is a single-file web app presented as a Black History Month coding demo for middle schoolers (ages 11–13). Students write real JavaScript to compose beats — every `drop("kick")` call produces a sound, every `for` loop builds a rhythm, every function becomes a reusable pattern.

The core premise: **music is a universal hook**. Beat Lab uses hip-hop production as the context for teaching the four foundational concepts of software engineering — and then connects those concepts directly to careers at Spotify, Apple Music, YouTube, and SoundCloud.

---

## What It Teaches

| Concept | Music Analogy |
|---|---|
| **Variables** | Naming your samples — change one variable, change the whole track |
| **Loops** | Repetition is the foundation of all music and all code |
| **Conditionals** | Kick on beat 1 & 3, snare on 2 & 4 — decisions create variation |
| **Functions** | Write a `verse()` once, call it anywhere — reusability at scale |
| **setTimeout** | Schedule a drop. How every countdown timer, popup, and delay works |
| **setInterval** | The heartbeat of live apps — TikTok view counts, clocks, sequencers |

---

## Features

### 🎛️ The Lab
Free-play JavaScript editor. Students write code, hit Run, and hear/see their beat instantly. The console shows `shout()` output. The beat visualizer renders each step as an emoji grid.

### 📚 Lessons
7 structured lessons (5 core + 2 async bonus), each with:
- Concept explanation with real-world analogies
- Syntax reference card
- Editable starter code
- Live beat output
- XP reward on run (+15) and completion (+50)

### 🏆 Challenges
4 open-ended coding challenges (Rookie → Rising → Pro → Legend) that load starter code into the Lab. Students modify and submit at their own pace.

### 💡 How It Works
About section connecting code concepts to careers, non-traditional paths in tech, and a curated list of free learning resources with direct links.

---

## XP & Badge System

Students earn XP through action:

| Action | XP |
|---|---|
| Run code in the Lab | +10 |
| Run a lesson | +15 |
| Complete a lesson | +50 |
| Start a challenge | +25 |

Badges unlock at 100 XP intervals: 🎤 → 🎧 → 🎛️ → 🔥 → 💎 → 👑

Progress persists across sessions via `localStorage`. A full reset is available through an accessible confirmation dialog.

---

## Available Sounds

```js
drop("kick")      // 🥁 The thump on the 1 and 3
drop("snare")     // 🪘 The crack on the 2 and 4
drop("hihat")     // 🎩 The tick between beats
drop("open_hat")  // 🎶 A longer, airy hi-hat
drop("clap")      // 👏 Layered hand clap
drop("snap")      // 🤌 Finger snap
drop("bass")      // 🎸 Deep bass note
drop("808")       // 💥 Booming sub bass
drop("scratch")   // 💿 Vinyl DJ scratch

shout("message")  // 📢 Prints to the output console
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Enter` | Run code |
| `Ctrl+M` | Mark lesson complete |
| `Ctrl+/` | Toggle line comment |
| `P` | Toggle beat playback |
| `Tab` | Indent in editor |
| `Shift+Tab` | Dedent in editor |
| `Escape` | Back to lesson list |
| `Backspace` | Back to lesson list (outside editor) |
| `Alt+→` | Next lesson |
| `←` / `→` | Navigate tabs (when tab is focused) |

---

## Accessibility

Beat Lab was built to be usable by everyone, including students who rely on keyboards or screen readers.

### Structure
- Semantic HTML: `<header>`, `<main>`, `<nav>`, `<section>`, `<h1>`–`<h4>`
- Skip-to-content link
- Proper heading hierarchy throughout

### Screen Reader Support
- Full WAI-ARIA tab pattern: `role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-selected`, `aria-controls`, roving `tabindex`
- `role="alert" aria-live="assertive"` on toast notifications
- `role="status" aria-live="polite"` on code output and beat visualizer
- `role="progressbar"` with `aria-valuenow` and `aria-valuetext` on XP bar
- `role="region"` on lesson detail
- Beat steps rendered as `<ol>` with `aria-label` per step ("Step 3: SNARE")
- All decorative emoji marked `aria-hidden="true"`
- Lesson title receives programmatic focus on load; focus returns to list on back navigation

### Forms & Controls
- `<label>` elements for all inputs
- `aria-describedby` connecting editors to keyboard hint text
- `aria-busy` on run buttons during code execution
- `aria-pressed` on play/stop toggle buttons
- `aria-disabled` on Mark Complete before lesson is run
- All interactive cards have `tabindex="0"`, `role="button"`, and `onkeydown` Enter/Space handlers

### Visual
- All text meets WCAG AA contrast (4.5:1 minimum); `--muted` color is `#8888bb` (5.1:1+)
- `:focus-visible` gold ring on all interactive elements (keyboard only, not mouse)
- `prefers-reduced-motion` disables all animations
- `forced-colors` (Windows High Contrast Mode) supported
- Print stylesheet included

### Accessible Confirm Dialog
The progress reset uses a custom focus-trapped dialog (`role="dialog"`, `aria-modal="true"`) instead of `window.confirm()`, with full keyboard support including Escape to cancel.

---

## Free Learning Resources

Links included in the app's About section:

- [freeCodeCamp.org](https://www.freecodecamp.org) — Structured full curriculum
- [The Odin Project](https://www.theodinproject.com) — Full-stack learning path
- [Khan Academy](https://www.khanacademy.org/computing/computer-programming) — Great for absolute beginners
- [CS50](https://cs50.harvard.edu/x) — Harvard's free intro to computer science
- [Hour of Code](https://code.org/en-US/hour-of-code) — Perfect first step, 1 hour
- [Snap!](https://snap.berkeley.edu) — Visual/block coding from UC Berkeley

---

## Technical Details

### Architecture
Everything is a single HTML file (`index.html`) — no build step, no dependencies, no framework. JavaScript is organized into self-contained IIFE modules:

```
SOUNDS      — Sound registry (emoji, color, label per sound)
Progress    — localStorage persistence with versioned key
Audio       — Web Audio API synthesis (oscillator-based)
Sandbox     — User code runner with async timer tracking
Sequencer   — Beat playback for lab + lesson contexts
XP          — XP tracking and badge progression
UI          — Tab switching, toast, keyboard shortcuts
Lab         — Free-play editor logic
Lessons     — 7 lesson definitions + lifecycle
Challenges  — 4 challenge definitions
main.js     — Global bindings, restore/reset on load
```

### Audio
Sounds are synthesized via the **Web Audio API** — no audio files. Each sound type uses a different oscillator waveform and envelope:

```
kick      → sine wave, pitch sweep 150→60 Hz, 0.3s
snare     → noise burst, 0.1s decay
hihat     → high-freq noise, 0.05s decay
808       → sine sweep 80→40 Hz, 0.6s sustain
bass      → triangle wave, 100 Hz, 0.4s
...
```

### Sandbox
User code runs in a controlled scope via `new Function()`. The sandbox intercepts `drop()`, `shout()`, `setTimeout`, and `setInterval`:

- Timer delays are capped at 3000ms
- `setInterval` callbacks are capped at 8 ticks
- A 4500ms hard timeout fires `onDone()` if timers never resolve
- All pending timers are tracked in a `Set` and cleared on navigation

### Persistence
```js
localStorage key: 'beatlab_v1'
Shape: { xp: number, lessons: number[], challenges: number[] }
```

Graceful fallback if `localStorage` is blocked (private browsing, iframe restrictions).

---

## Running It

No build step needed:

```bash
# Option 1: just open it
open index.html

# Option 2: serve locally (avoids some browser restrictions)
npx serve .
# or
python3 -m http.server
```

Works in any modern browser. No external dependencies at runtime (fonts load from Google Fonts; app functions fully without them).

---

## Context

Built as a Black History Month presentation for a middle school audience — specifically to show students who might not see themselves represented in tech that:

1. The skills behind their favorite music apps are learnable
2. There is no single path into tech (no degree required)
3. They can start building real things today, with free tools

The XP system, badge progression, and hip-hop aesthetic are intentional — engagement is accessibility too.
