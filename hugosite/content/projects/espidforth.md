---
title: "ESPIDFORTH"
date: 2026-08-14
draft: false
status: "active"
language: "C++"
license: "Apache-2.0"
github_url: "https://github.com/IoTone/ESPIDFORTH"
weight: 14
featured: false
hero_visual: "/images/news/espidforth.png"
pill: "Live-programmable ESP32"
related_news: "/news/2026-08-14-espidforth/"
related_projects:
  - "project-magnet"
  - "openwr"
  - "poplog"
summary: "A small, live programming language inside ESP32 firmware. Flash once, then change what the board does at a prompt or over the air, with automatic rollback when a change is bad. Native ESP-IDF, no Arduino layer, 178 KB."
tags: ["forth", "esp32", "esp-idf", "riscv", "iot", "embedded", "platformio"]
---

## What it is

A Forth interpreter that runs natively on **ESP-IDF**, on the ESP32, S3, C3 and C6. You flash the board once, then change its behavior by typing at an `ok>` prompt or sending it a few lines of text. The board keeps running.

```forth
ok> : hot?  temp? 280 > ;
ok> : tick  hot? fan! ;
ok> : hot?  temp? 260 > ;     \ tick now uses the new limit
```

## Why it exists

The hardest numbers in a firmware project (intervals, thresholds, screen layouts) are the ones you only discover by watching the device run where it lives. Reflashing for each guess is slow, and impossible if you can't reach the device.

So we split the firmware in two. **Mechanism goes in C**: drivers, timing, radio. **Decisions go in Forth**, where they can change at any time. A C function becomes a Forth word with a few lines of wrapper.

## What makes it practical

- **Small.** 178 KB of flash and about 67 KB of static RAM for the C3 release build.
- **No garbage collector,** so no surprise pauses.
- **All-or-nothing updates.** `forth_eval_rollback()` applies a block of code and removes every definition it made if any line fails.
- **A component, not an application.** Drop one folder into an ESP-IDF project and run the prompt over USB, Bluetooth or a socket.

## What it is used for

| Use | Example |
|---|---|
| Learning what a sensor really does | A [trail camera](https://iotone.github.io/ESPIDFORTH/trailcam.html) whose motion trigger was redesigned while it ran |
| Displays you must wear to judge | The goggl1 ski-goggle display in [OpenWR](/projects/openwr/) |
| Sending new roles to small nodes | Signed Forth bundles in [Project MAG\*Net](/projects/project-magnet/)'s Hive AI |
| One console for people and programs | LightScopeXR, where AR glasses drive a camera with the words a person would type |
| Finished devices | [天気時計](/news/2026-12-27-tenki-dokei/), a weather clock, and the [SubverseReader](/news/2026-12-27-openwr-december/) e-paper pass |

## Limits

Whole numbers only, few ready-made drivers, and a syntax that takes a few days to feel normal. The current engine implements about 90 core words. The full **ESP32forth 7.0.8.0** by Brad Nelson is kept in the repository and is meant to replace it once its Arduino dependencies are removed.

## Status

Active, at **v0.5.0**. All four chips build, and the C3 and S3 have been tested on hardware. Since September the engine's limits can be set from the build, so it can shrink to fit a board with no spare memory.

Read [the full story](/news/2026-08-14-espidforth/), work through the [ten tutorials](https://iotone.github.io/ESPIDFORTH/tutorials.html), or get the source on [github.com/IoTone/ESPIDFORTH](https://github.com/IoTone/ESPIDFORTH).
