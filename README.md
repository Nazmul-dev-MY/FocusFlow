# FocusFlow

A sleek, minimalist **Pomodoro timer**, **persistent task manager**, and **ambient sound synthesizer** built in a single self-contained `index.html` file with zero external dependencies. Designed to be hosted effortlessly on **GitHub Pages**.

## Features

- **Dark / Light Mode** — Smooth CSS variable transitions with automatic preference persistence.
- **Circular SVG Pomodoro Timer** — Switch between **Focus (25 min)**, **Short Break (5 min)**, and **Long Break (15 min)** modes with Start/Pause, Reset, and Skip controls.
- **Keyboard Shortcuts** — Press `Space` to start/pause and `R` to reset.
- **Persistent Task List** — Saved in `localStorage`. Add tasks, click a row to highlight it as your active task, mark items complete, delete tasks, or clear completed items.
- **Daily Session Counter** — Automatically tracks completed Focus sessions today and resets each day.
- **Built-in Ambient Sound Synthesizer** — Powered by the Web Audio API (zero audio files required). Toggle **Soft Rain** (filtered noise) and **Warm Drone** (detuned harmonic oscillators), adjust volume, and hear a gentle chime when a session ends.
- **Responsive Design** — Clean centered card layout that works smoothly on desktop and mobile.

## Quick Start (GitHub Pages)

1. Push `index.html` and `README.md` to a new GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` / `/ (root)`, and click **Save**.
4. Open your live GitHub Pages URL!

## License

MIT