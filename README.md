# AutoAnatomy

An interactive web app for learning how cars work and exploring every major system and part across different vehicle architectures.

## Live Site

Hosted via GitHub Pages at: `https://neil79-spec.github.io/autoanatomy/`

## Features

- **Interactive Cutaway Explorer** — Switch between four vehicle architectures (*2022 Honda Civic*, *2024 Tesla Model 3*, *2023 Toyota Prius*, and *2024 Porsche 911*), filter by 8 automotive systems, adjust body-shell opacity (`Solid` → `Cutaway` → `X-Ray`), and click any of 32 parts.
- **3 Learning Depths** — Toggle every part explanation between **Beginner**, **Enthusiast**, and **Mechanic**, with car-specific notes, warning signs, lifespan, cost estimates, and connected parts.
- **Animated Simulators** — Interactive 4-stroke engine cycle (Canvas) and ICE vs. Hybrid vs. EV energy flow diagram (including regenerative braking).
- **Side-by-Side Comparisons** — Compare powertrains, transmissions, drivetrains, and brake systems.
- **Diagnostic Lab** — 8 real-world fault scenarios with clues, hints, and explanations linked straight to the cutaway.
- **Knowledge Quiz & Instant Search** — Filterable quiz and fuzzy search by part name, system, or symptom.
- **Local Progress Tracking** — Saves mastered parts, solved cases, and theme preference in `localStorage`.

## Run Locally

Open `index.html` directly in any modern browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://127.0.0.1:8000`.

## Built By

Published by [@neil79-spec](https://github.com/neil79-spec).
