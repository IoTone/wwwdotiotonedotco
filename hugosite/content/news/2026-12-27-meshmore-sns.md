---
title: "Meshmore SNS — the phone app for a mesh with no internet grows up"
date: 2026-12-27
draft: false
tags: ["meshmore", "meshcore", "lora", "mesh", "offline", "flutter", "android", "japan"]
summary: "Meshmore SNS is our open-source phone app for MeshCore LoRa radios: messages between people nearby with no cell service, no server and no account. December brought its largest update yet, with tabs you can find, a real map, an SOS alarm that is honest about its limits, and five new themes. It is in development, and there is no store release yet."
source_url: "https://github.com/IoTone/meshmore-sns"
hero_image: "/images/news/meshmore-sns.jpg"
repo_url: "https://github.com/IoTone/meshmore-sns"
related_projects:
  - "meshmore-xr"
  - "offlinesns"
---

[**Meshmore SNS**](https://github.com/IoTone/meshmore-sns) connects a phone to a small [MeshCore](https://github.com/ripplebiz/MeshCore) radio and lets you message people through other radios nearby. It needs no cell tower, no server and no account. It is the phone companion to [Meshmore XR](/projects/meshmore-xr/), which shows the same mesh through glasses.

On December 20 its largest update so far reached the main branch. Much of it is the work of contributor [Lincoln504](https://github.com/Lincoln504), in a pull request that explains every change as what, why and how.

## Easier to find your way around

- **Six tabs** (dashboard, chat, nodes, grid, map, settings) replace a stack of pages you had to discover by swiping.
- **The map is its own tab**, where it used to be a mode hidden inside the grid.
- **One place to connect a radio.** Pairing, disconnecting and forgetting are three separate actions.
- **Drafts stay put.** A half-written message used to follow you into the next conversation, where it could be sent to the wrong person. Now it belongs to one conversation.

## New ways to see the mesh

The grid now has five views: radar, weather, mesh tree, message heat and altitude. The altitude view plots each radio's height against a house, a redwood, the Empire State Building and Mount Fuji.

You can also draw a fence around a real shape by dragging its corners, and be told when it is crossed and in which direction.

## An alarm that tells you the truth

The new SOS screen sends your words, name and position when you hold the button. It also says what it can't do: *nobody is notified unless they are in LoRa radio range.* An alarm goes out even when the app has used up its airtime budget for the hour. A check-in message can carry a deadline of 15, 30 or 60 minutes.

These safety screens are still being worked on, and the alarm's hold and cancel steps have not been fully tested on a phone. Do not depend on them yet.

## Eleven themes

Five are new: Studio, Forest, Air, Daybreak and Umber. Each has its own dashboard layout as well as its own colors.

## Meshmore XR, worn in Fukuoka

The glasses app had fixes of its own, from wearing it with a Seeed T1000-E radio in Japan. Radio settings now really reach the radio when you commit them, the menu no longer closes because your hand relaxed, and the headset's position wins over a stale one from the radio.

## Where it stands

Meshmore SNS is **in development**, with Android as the target. There is no store release; you can build it from source with Flutter. It is under the MIT License, at [github.com/IoTone/meshmore-sns](https://github.com/IoTone/meshmore-sns).
