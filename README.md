# Home Wall Dashboard

A living, **Bayer-dithered pixel-art wall dashboard** designed for an always-on Windows tablet.

## Live URL

Once GitHub Pages builds, open:
**https://di-7.github.io/home-wall-dashboard/**

## Features

- **Real-time 320×188 pixel-art lakeside world** using 4×4 ordered Bayer dithering with drifting clouds, bobbing rowboat, rising chimney smoke, shimmering water reflections, gliding birds, fireflies, stars/shooting stars, falling rain with splash ripples, and subtle lightning during thunderstorms.
- **Strictly live-driven:** Automatically transitions between **Morning mist**, **Sunny day**, **Sunset glow**, **Clear night**, and **Heavy rain** using your real local clock, today's actual sunrise/sunset times, and live **Open-Meteo** weather (no API key required, refreshes every 15 minutes, caches offline in `localStorage`).
- **24-hour live temperature scrubber:** Plots real hourly temperatures with striped bars for rainy forecast hours; drag to preview any hour and it auto-returns to live after 5 seconds.
- **Chunky bitmap clock:** Drawn pixel-by-pixel with rolling minute transitions and deep shadows for wall legibility.
- **Adaptive width layout:** Scene + Calendar/To-Do side by side on landscape tablets and wide displays; wide Scene + 2-column side-by-side Calendar & To-Do on medium widths.
- **Tap & Speak voice mic (bottom center):** Uses the browser Web Speech API (native in Edge/Chrome on Windows) — no typing needed:
  - *"Buy milk and eggs"* → adds a to-do task
  - *"Add family dinner on December 25 at 7 pm"* → schedules a **calendar event**, marks that date in a specialized highlight color, and displays it inline when clicked (plus automatically lights up a **TODAY** event banner on the live dashboard when that date arrives!)
  - *"Clear done"* → removes completed tasks
  - *"What's the weather?"* → reads live temp, sky condition, and rain chance
  - *"Refresh weather"* → forces a weather refresh
- **Click the city name** in the top-left sky to search cities or **Auto-Detect** (GPS with automatic network fallback). Click the **temperature** to toggle `°C` / `°F`.
- **Interactive water & cabin:** Tap the lake to ripple the water, or tap the cabin for a puff of chimney smoke.

## Windows Tablet Wall-Mount Tips

1. Open `https://di-7.github.io/home-wall-dashboard/` in **Microsoft Edge** or **Chrome** (HTTPS lets the browser remember microphone permissions permanently).
2. Press `F11` (or launch Edge with `--kiosk https://di-7.github.io/home-wall-dashboard/`) for full-screen wall mode.
3. In Windows Power settings, set **Screen turn off / Sleep** to **Never** while plugged in.
4. If your tablet supports a battery charge limit (e.g., 80%), turn it on for long-term wall mounting.
