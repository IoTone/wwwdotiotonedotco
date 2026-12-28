---
title: "modularry"
date: 2026-11-13
draft: false
status: "experiment"
language: "Pop-11"
spicemine_url: "https://spicemine.iotj.cc/ui/iotone-oss/modularry"
weight: 23
featured: false
hero_visual: "alt-4"
pill: "Eurorack planner"
related_news: "/news/2026-11-23-iotone-oss-on-spicemine/"
related_projects:
  - "poplog"
summary: "A terminal assistant for planning Eurorack modular synthesizer racks. It checks power, fit, depth and cost, and you can talk to it in plain sentences."
tags: ["eurorack", "synthesizer", "pop-11", "poplog", "terminal", "ollama"]
---

## What it is

Will this module fit? Is there enough power? Is the case deep enough? What have I spent? modularry loads a rack file, draws the rack, and answers.

```
you> what is the rack missing?
you> how is the power?
you> move the filter to col 40
```

Changes are staged so you can review them before they apply, and a glossary explains modular terms.

## The model never does the arithmetic

If you run Ollama, modularry can use a local model to understand your sentences and phrase its answers. Every number comes from its own rules. Without a model it works from keywords.

## Status

Early. It runs on Apple silicon Macs with a built [Poplog](/projects/poplog/). An optional browser helper for ModularGrid racks has not been tried against the live site. No license is stated yet. Source is in the [IoTone.co OSS space on Spicemine](https://spicemine.iotj.cc/ui/iotone-oss/modularry).
