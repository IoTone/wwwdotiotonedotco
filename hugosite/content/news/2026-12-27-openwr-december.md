---
title: "OpenWR in December — an e-paper pass that works, and a photo that lands on your glasses"
date: 2026-12-27
draft: false
tags: ["openwr", "open-hardware", "wearables", "e-paper", "zines", "android-xr", "xreal", "espidforth"]
summary: "Two OpenWR projects moved from drawings to devices. SubverseReader, the e-paper reader on a lanyard, has working firmware and a phone app that sends it zines. SwitchbackXR now runs on the XREAL Aura with no phone, and sends each picture to Spyglass, a small transparent display driven by an M5StickC Plus."
source_url: "https://github.com/IoTone/OpenWR/tree/dev"
hero_image: "/images/news/openwr-setlist.jpg"
repo_url: "https://github.com/IoTone/OpenWR"
related_projects:
  - "openwr"
  - "espidforth"
---

[Last month](/news/2026-11-23-openwr-nfc-tap-in/) we described the new projects on [OpenWR](https://github.com/IoTone/OpenWR/tree/dev)'s `dev` branch. Two of them have since become things you can hold.

## SubverseReader: from renders to a reader

SubverseReader is a wearable e-paper reader the size of a backstage pass. In November it was sixteen designs and a parts list. It now has three working pieces:

- **Firmware.** The **SR-15 Dial Pass** runs on real hardware: a shelf of zines, page turns with a dial, and a deep sleep that leaves the page on the glass.
- **A phone app.** It browses a zine catalog, converts PDFs and comic archives on the phone, previews the pages, and sends them to the pass over Bluetooth.
- **Command-line tools** that build and send the same packs from a computer.

The zines can come from any OPDS catalog, the format library apps use. [Spicemine](/news/2026-11-13-spicemine/), the repository host we are building with IoTone Japan, publishes one.

The smaller **SR-16 Setlist** (pictured) has a new case, plus two variants: one with a card slot, and a long, thin one with fewer layers. Its firmware compiles and has not yet run on a device. A pass with no buttons at all can be driven from the phone.

## SwitchbackXR on Android XR, with no phone

SwitchbackXR began as a Spectacles lens. It now also runs on the **XREAL Aura**, on the glasses' own computer. You frame a target, pinch, and the picture joins a reel that floats beside you.

Then it does something odder. The app turns the photo into a glitchy black-and-white image of 128 by 64 dots and sends it to **Spyglass**.

## Spyglass: a tiny clear screen

[**Spyglass**](https://github.com/IoTone/OpenWR/tree/dev/projects/prototypes/spyglass_stickcplus_espidforth) is an orange M5StickC Plus with a transparent M5Stack display plugged into it. About **1.5 seconds** after you take a picture, it appears on the clear glass. The device keeps the last 16 frames, and shows the newest again when it powers up.

It is a bench prototype. The capture and transfer work; its buttons and battery life have not been tested yet.

## One language underneath

Spyglass and SubverseReader both run [ESPIDFORTH](/news/2026-08-14-espidforth/), and so do OpenWR's camera remote and its ski-goggle display. The app and a person at a keyboard use the same words. `img-show` puts a held frame back on the glass, whoever asks.

Everything is at [github.com/IoTone/OpenWR](https://github.com/IoTone/OpenWR/tree/dev), on the `dev` branch.
