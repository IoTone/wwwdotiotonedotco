---
title: "langpop in December — someone says \"Cash or card?\" and you have five seconds"
date: 2026-12-27
draft: false
tags: ["langpop", "pop-11", "poplog", "language-learning", "japanese", "english", "travel", "jlpt"]
summary: "langpop, our Japanese and English tutor, can now rehearse real exchanges: it shows what a clerk or a station attendant says and asks what you would say back, against a clock if you like. It also teaches counting and hearing numbers in Japanese, and the English track gains 1,608 words."
source_url: "https://github.com/IoTone/pop-11-langpop/tree/phrase-practice-time-attack"
hero_image: "/images/news/langpop.png"
repo_url: "https://github.com/IoTone/pop-11-langpop"
related_projects:
  - "langpop"
  - "poplog"
---

When we [introduced langpop](/news/2026-11-13-langpop/), it was a course: learn the characters, then the words they open, then the next level. That is no help to someone whose flight is on Friday. This month's work, on a [development branch](https://github.com/IoTone/pop-11-langpop/tree/phrase-practice-time-attack), adds practice you can start today.

## What would you say back?

`:phrases` practices the sentences for one situation: trains, hotels, food, shops, asking for help. You can practice understanding a phrase or saying it. The new third way is **replying**. It shows what is said to you, with no translation, and you choose your answer:

```
  REPLY.  Someone says this to you.  What do you say back?  Type the number.
  Cash or card?
    1) Card, please.
    2) Yes, the name is Tanaka.
    3) I speak a little English.
    4) Just water, please.
```

It works in both directions: English for a Japanese speaker, and Japanese for a visitor to Japan.

`:attack` puts a clock on it. `:attack 5 food reply` gives you five seconds a question, and a right answer that comes late counts as wrong. The rest of langpop lets you think for as long as you like. This is for the words you know but can't find when somebody is waiting.

## Counting, and hearing numbers

Japanese numbers change their sound depending on what you count. Three long things are *sanbon*, six cups are *roppai*, three nights are *sanpaku*. langpop now teaches these with the common mistakes offered as wrong answers.

It also plays a price, a time or a date and asks you to type what you heard, which is a fair description of shopping in a second language. These listening questions are now part of finishing the N5 level.

## More English

The English track has **1,608 new B1 words**, each with a Japanese meaning. Near-synonyms have meanings that tell them apart, so *huge* and *enormous* are not the same answer.

## Waiting for a native speaker

A set of business phrases, and questions about choosing the right level of politeness for a friend, a colleague or a customer, are written but switched off. They stay hidden until a Japanese reviewer has passed them.

The other new material, including the travel replies and the B1 meanings, has **not been reviewed by a native speaker** yet, and the files say so. If you can help, please open an issue.

langpop runs on [Poplog](/projects/poplog/), on your own computer. The terminal tutor needs no server and no AI model. Source is at [github.com/IoTone/pop-11-langpop](https://github.com/IoTone/pop-11-langpop).
