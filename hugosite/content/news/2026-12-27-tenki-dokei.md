---
title: "天気時計 — a weather clock for a room in Japan, with the manners of a station platform"
date: 2026-12-27
draft: false
tags: ["magnet", "iot", "esp32", "cardputer", "espidforth", "weather", "japan", "earthquake"]
summary: "天気時計 (tenki-dokei) is a new Project MAG*Net reference design: a clock you can read from across the room that also shows the weather outside, what is coming, and official warnings for your town. When a warning is issued or an earthquake is reported, it chimes once or sounds an alarm. It runs on an M5Stack Cardputer-Adv with a second screen."
source_url: "https://github.com/IoTone/ProjectMagNET/tree/dev/reference-designs/MagNET_goggl1_CardputerADV"
hero_image: "/images/news/tenki-dokei.png"
repo_url: "https://github.com/IoTone/ProjectMagNET"
related_projects:
  - "project-magnet"
  - "espidforth"
---

A Japanese station platform tells you a lot without raising its voice. It shows the time, the next departure and a quiet ticker. When something needs your attention, a chime sounds once, the board changes color, and a plain sentence says what happened.

[**天気時計**](https://github.com/IoTone/ProjectMagNET/tree/dev/reference-designs/MagNET_goggl1_CardputerADV) (*tenki-dokei*, "weather clock") borrows those manners for a room at home. It is the newest reference design in [Project MAG\*Net](/projects/project-magnet/), on the `dev` branch.

## What it shows

The large screen is the platform board, readable from 3.5 meters. The Cardputer's own screen is the station office: closer, with more detail, and a keyboard.

- **The time**, large.
- **The weather now**, measured at the nearest Japan Meteorological Agency station, and the next 12 hours of forecast. Measurements and forecasts are labeled in different colors, so you always know which one you are reading.
- **Warnings and advisories** for your own municipality.
- **Earthquakes, tsunami warnings and Earthquake Early Warning.**

It works out roughly where it is from the network, or you can type in coordinates.

## Two sounds

There are only two, and they mean different things:

- **A chime**, four soft notes, once: *have a look.* It stays silent overnight, and chimes in the morning if the warning still stands.
- **An alarm**, repeating: *act now.* It ignores quiet hours.

A strong event takes over both screens, with a small clock left in the corner. Left alone for two minutes, the clock floats over a sky that follows the real sun, with rain, snow or stars behind it. At night it dims to amber on black with the phase of the moon.

## Please read this part

**This is a working prototype and not a certified warning receiver.** Earthquake Early Warning arrives over the internet on a best-effort basis and may be late or never come. The alerts have been tested only with simulated events: no real warning or strong earthquake has reached the device yet. Do not rely on it for safety.

It is for Japan only, and in Japanese only, for now.

## Settings are words

The clock runs [ESPIDFORTH](/news/2026-08-14-espidforth/), so its settings are words typed at a prompt:

```forth
ok> 23 7 quiet!        \ quiet hours, 23:00 to 07:00
ok> 1 face!            \ the Sky face
ok> 30 alert-sim       \ show me what a warning looks like
```

You can rehearse an earthquake, a tsunami warning or a thunderstorm without waiting for one. Simulated alerts are marked as tests on the screen.

## Build one

You need an M5Stack Cardputer-Adv and a 2.8-inch ILI9341 touch display. The [README](https://github.com/IoTone/ProjectMagNET/tree/dev/reference-designs/MagNET_goggl1_CardputerADV) has the wiring table. The clock installs beside your other apps under M5Launcher.

Weather, warning, earthquake and tsunami information comes from the Japan Meteorological Agency, with earthquake and tsunami reports relayed by P2PQuake and early warnings by Wolfx. Forecasts are from Open-Meteo.
