# Omantel Telecom Interactive Simulator

A premium internal-training web app for visualizing how a telecom network
connection travels from the exchange to the customer's computer — built with
React, Vite, Tailwind CSS, Framer Motion, and Lucide icons.

## What's inside

- **Hero + Network Simulator** — press *Start Simulation* to watch a glowing
  signal travel through Exchange → Cabinet → DP → BSW → Wall Socket → Router →
  Computer, with each node lighting up and popping up an explanation. Includes
  Play / Pause / Restart and x1 / x2 speed controls.
- **Interactive Telecom Laboratory** (tabs):
  1. **Copper vs Fiber** — animated side-by-side signal comparison with live
     metric bars (speed, distance, bandwidth, signal quality, noise,
     maintenance).
  2. **RJ45 Trainer** — clickable 8-pin RJ45 connector with T568A / T568B
     switching, wire colors, and TX/RX signal roles.
  3. **Cable Distance** — a 100m–1000m slider showing how copper degrades
     over distance while fiber stays stable, visualized with animated gauges.
  4. **Build the Network** — a drag-and-drop (and tap-to-place) game to
     assemble the network path in the correct order, with hints and a
     success animation.
- **Telecom Certification Quiz** — 10 questions across 6 categories
  (Internet Journey, Copper vs Fiber, RJ45, Network Order, Distance, Internet
  Evolution), with a progress bar, live score, per-question timer, and an
  animated certificate screen at the end.

## Getting started

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (usually `http://localhost:5173`).

To build for production:

```bash
npm run build
npm run preview
```

## Project structure

```
src/
  App.jsx                     # Layout: hero, simulator, lab tabs, quiz
  index.css                   # Tailwind + glassmorphism/utility styles
  data/telecomData.js         # Network nodes, RJ45 pinouts, quiz bank
  components/
    NetworkSimulator.jsx      # Animated signal-path simulator
    Quiz.jsx                  # Quiz engine
    Certificate.jsx           # End-of-quiz certificate
    tabs/
      CopperVsFiber.jsx
      RJ45Trainer.jsx
      CableDistance.jsx
      BuildNetwork.jsx
```

## Notes

- Colors, spacing, and animation tokens live in `tailwind.config.js` and
  `src/index.css` — the red accent (`#e30613`) and dark background
  (`#0f172a`) are defined there.
- `prefers-reduced-motion` is respected globally.
