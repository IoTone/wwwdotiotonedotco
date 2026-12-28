---
title: "ESPIDFORTH — change what an ESP32 does while it is running, without reflashing it"
date: 2026-08-14
draft: false
tags: ["release", "forth", "esp32", "esp-idf", "riscv", "iot", "embedded", "magnet", "openwr"]
summary: "ESPIDFORTH puts a small, live programming language inside ESP32 firmware. You flash the board once, then change its behavior by typing at a prompt or sending it a few lines of text, and a bad change rolls itself back. It fits in 178 KB of flash, runs natively on ESP-IDF with no Arduino layer, and already runs our weather goggles, a camera remote, an e-paper reader and a swarm of sensor nodes."
source_url: "https://github.com/IoTone/ESPIDFORTH"
hero_image: "/images/news/espidforth.png"
repo_url: "https://github.com/IoTone/ESPIDFORTH"
related_projects:
  - "espidforth"
  - "project-magnet"
  - "openwr"
---

*Updated December 27, 2026: rewritten to explain why the project exists and what it is used for, and to cover v0.5.0 and the devices now built on it.*

Every firmware project has a part you can only get right by watching it run: how long to wait between photos, how warm is too warm, where the clock goes on a heads-up display. In a normal ESP32 project, each guess costs an edit, a rebuild, a flash and a reboot, and the board forgets everything it was doing. If the board is up a tree, on a wall or on your face, it has to come down first.

[**ESPIDFORTH**](https://github.com/IoTone/ESPIDFORTH) removes that cycle. It is a Forth interpreter that runs natively on **ESP-IDF**, Espressif's own framework, on the ESP32, S3, C3 and C6. You flash the board once. After that you change what it does by typing a line of text.

## Two minutes with a fan controller

Suppose your C code gives Forth two words: `temp?` reads a sensor in tenths of a degree, and `fan!` switches a fan. The rest is typed at the prompt, on the running board:

```forth
ok> variable limit  280 limit !
ok> : hot?  temp? limit @ > ;
ok> : tick  hot? fan! ;
```

A colon starts a new word and a semicolon ends it. `hot?` asks whether the temperature is over the limit, and `tick` sets the fan to match. The firmware calls `tick` on a timer.

On the wall, the fan chatters on and off around 28 degrees. It needs a second, lower threshold for switching off:

```forth
ok> variable low  240 low !
ok> variable fan
ok> : hot?  temp? fan @ if low @ else limit @ then >  dup fan ! ;
```

That is the whole fix. `tick` was not retyped, but it uses the new `hot?` from its next call. Nothing was rebuilt, and the board never stopped.

## Mechanism in C, decisions in Forth

The design we keep coming back to splits the firmware in two:

| Layer | What goes there | How often it changes |
|---|---|---|
| **C** | Drivers, timing, radio, anything that must be fast | Once, then flashed |
| **Forth** | Thresholds, intervals, layouts, sequences, what to do when something goes wrong | Whenever you learn something |

Connecting them takes a few lines. This gives Forth a word that waits:

```c
/* ( n -- )  wait n milliseconds */
static void w_ms(void) {
    intptr_t n = forth_pop();
    if (n > 0) vTaskDelay(pdMS_TO_TICKS(n));
}

forth_register_word("ms", w_ms);
```

Any ESP-IDF call can be wrapped the same way. You keep the full vendor SDK and its drivers, and add a prompt on top.

## Why Forth, on a chip that can run Python

- **It is small.** The release build for the C3 is **178 KB** of flash and about 67 KB of static RAM. A standard MicroPython build is roughly 1.5 MB. That leaves space for your application on the cheapest parts.
- **It does not pause.** There is no garbage collector, so nothing stops your loop at a moment you did not choose.
- **A bad change can be undone.** This is the feature we would miss most, and it has its own section below.
- **You can read all of it.** The parser, compiler and interpreter are one C++ file.
- **It is a component.** Copy one folder into an existing ESP-IDF project, supply two functions for reading and writing characters, and the prompt can run over USB, Bluetooth or a network socket.

## Safe to send to a device you can't reach

A prompt is useful on the bench. In the field you want to send a change to a device and know it cannot leave the device half-updated.

`forth_eval_rollback()` does that. It takes a block of Forth, applies it line by line, and if any line fails it removes every definition the block made and tells you which line broke:

```c
char failing[128];
int rc = forth_eval_rollback(bundle, len, failing, sizeof failing);
/* 0: all of it took effect.  1: none of it did; see `failing`. */
```

It works because a new definition shadows the old one and never overwrites it, so undoing a change means forgetting the newest entries. There is one limit to plan for: it restores definitions, not the values a bundle has already stored in existing variables.

## What it is for

**Finding out what a sensor really does.** Our [trail camera example](https://iotone.github.io/ESPIDFORTH/trailcam.html) detects motion by watching JPEG sizes, since a busier picture compresses to a bigger file. The first version used a fixed threshold. On real hardware, the sensor's exposure drifted and it fired on 10 frames out of 10 with nothing moving. The replacement, a baseline that follows the scene, was designed at the prompt with the camera still pointed at the wall. It then gave no false triggers in 40 frames. The camera was never reflashed.

**Interfaces you have to wear to judge.** The [goggl1 ski-goggle display](https://github.com/IoTone/OpenWR/tree/dev/projects/prototypes/esp32c3_beetle_goggl1) draws its weather screens in Forth. Moving an icon is a line of typing with the goggles on.

**Sending new jobs to small devices.** In Project MAG\*Net's [Hive AI](https://github.com/IoTone/ProjectMagNET/tree/main/reference-designs/MagNET_M5DialFiddlerCrab), a sensor node joins a group, asks for a role, and receives it as signed Forth, usually under 2 KB. A node can change jobs without a firmware image.

**One console for people and programs.** [LightScopeXR](https://github.com/IoTone/OpenWR/tree/dev/projects/apps/LightScopeXR) puts a Sony camera's controls on AR glasses. The glasses send the pocket controller the same words a person types at the prompt: `shoot`, `56 f!`, `100 iso!`. The command language and the debugging console are one thing.

**Test fixtures and teaching.** Test steps sent as text can change between product revisions without touching the fixture. And a language whose whole implementation fits in one file is a good one to learn from.

## Already running on

- **[天気時計](/news/2026-12-27-tenki-dokei/)**, a weather and earthquake clock for a room in Japan
- **[SubverseReader and Spyglass](/news/2026-12-27-openwr-december/)**, OpenWR's e-paper pass and its clear clip-on display
- **LightScopeXR** and **goggl1**, above
- **Hanasu**, a chat mesh over Thread with no router and no internet
- The **Hive AI** nodes: 17 reference designs and about 170 hardware words between them

These projects shaped the engine. Rollback exists because roles arrive over the air, and the lock that lets several tasks share the engine exists because a console, an installer and a timer all needed it at once.

## When not to use it

- **You need floating point.** ESPIDFORTH has whole numbers only. We work in tenths or thousandths.
- **You want ready-made drivers.** MicroPython and Arduino have a large library of them. Here you wrap the ESP-IDF driver yourself.
- **Your team won't learn it.** Forth puts the operator last (`2 3 +`), and that takes a few days to feel normal.
- **You need a complete Forth today.** The engine is our own small implementation of about 90 core words. The full ESP32forth 7.0.8.0 by Brad Nelson is kept in the repository and is meant to replace it once its Arduino dependencies are removed. Until then, [the original](https://esp32forth.appspot.com/) is the more complete choice on Arduino.

## Where it came from

ESPIDFORTH began inside the [Project MAG\*Net](/projects/project-magnet/) Hive AI prototype. In August 2026 we moved it to its own repository with its history intact, so that every project could share one versioned engine and stop drifting apart on private copies.

All four chips build. The C3 and S3 have been tested on hardware:

| Chip | Notes |
|---|---|
| ESP32-S3 | Uses PSRAM for a 512 KB dictionary |
| ESP32-C3 | RISC-V, console over USB |
| ESP32-C6 | RISC-V |
| ESP32 | The original Xtensa part |

## Try it

You need PlatformIO and a board.

```sh
git clone https://github.com/IoTone/ESPIDFORTH
cd ESPIDFORTH
pio run -e esp32c3 -t upload -t monitor     # or esp32s3, esp32c6, esp32
```

At the `ok>` prompt, type `words` to see the vocabulary, `chip-info` to see what you are running on, and `test` to run the built-in tests on the board.

The [ten tutorials](https://iotone.github.io/ESPIDFORTH/tutorials.html) start at `2 3 + .` and end with a rollback, and the [documentation site](https://iotone.github.io/ESPIDFORTH/) has a fuller comparison with C and MicroPython. ESPIDFORTH is under the Apache License 2.0.
