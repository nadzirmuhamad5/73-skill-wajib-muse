---
name: gsap
description: Animate HTML/DOM elements with GSAP timelines — for HyperFrames video work, web UI motion, and any place where Remotion's frame-based animation is not the right tool.
---

# GSAP Animation

GSAP (GreenSock Animation Platform) is a JavaScript animation library for
animating DOM elements, SVG, and canvas with timelines, eases, and staggers.
Use it when the animation target is HTML/DOM — HyperFrames compositions,
landing pages, and web UI — not inside Remotion compositions, where
`interpolate()` and `spring()` are the frame-accurate tools.

## Install

```bash
npm install gsap
```

Or via CDN in an HTML file:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
```

## Core API

```js
import { gsap } from "gsap";

// Animate to a state
gsap.to(".title", { opacity: 1, y: 0, duration: 0.6, ease: "power3.out" });

// Animate from a state
gsap.from(".card", { opacity: 0, y: 40, duration: 0.5 });

// Explicit from-to
gsap.fromTo(".word", { opacity: 0, scale: 1.35 }, { opacity: 1, scale: 1, duration: 0.3 });

// Timeline — sequenced, the main tool for video-style motion
const tl = gsap.timeline({ defaults: { ease: "power3.out" } });
tl.from(".hook", { opacity: 0, y: 30, duration: 0.4 })
  .from(".sub", { opacity: 0, y: 20, duration: 0.4 }, "-=0.2")
  .to(".hook", { scale: 1.05, duration: 0.3 }, "+=0.5");

// Stagger — one line animates many items in sequence
gsap.from(".word", { opacity: 0, y: 20, stagger: 0.06, duration: 0.35 });
```

## Eases that matter for video

- `power3.out` — standard entrance (fast start, soft landing).
- `back.out(1.7)` — punch-in with a slight overshoot, good for hook words.
- `elastic.out(1, 0.5)` — bouncy, use sparingly.
- `none` — linear, for scrubs and progress bars.

## Rules

- Keep durations short for Shorts-style content: entrances 0.3–0.6s, holds
  0.5–1s.
- Prefer `from()` for entrances so the final state is the natural CSS state.
- For per-word kinetic text, split the text into `<span class="word">` and
  use `stagger`.
- In HyperFrames, drive the timeline by time (seconds), not scroll.
- Do not use GSAP inside a Remotion `<Composition>` — Remotion renders
  frame-by-frame and GSAP's time-based engine fights it. Use GSAP for the
  HTML shell around a Remotion render, or for HyperFrames output.
