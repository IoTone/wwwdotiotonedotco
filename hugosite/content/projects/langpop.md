---
title: "langpop"
date: 2026-10-30
draft: false
status: "active"
language: "Pop-11 · Prolog"
github_url: "https://github.com/IoTone/pop-11-langpop"
weight: 17
featured: false
hero_visual: "/images/news/langpop.png"
pill: "Japanese ↔ English"
related_news: "/news/2026-11-13-langpop/"
related_projects:
  - "poplog"
summary: "A tutor for Japanese and English that knows what each thing you learn depends on. It runs on your own computer with no server and no AI model, and prints your study plan as a pocket zine."
tags: ["language-learning", "japanese", "english", "jlpt", "pop-11", "prolog", "poplog"]
---

## What it is

langpop teaches **Japanese** to Western learners and **English** to Japanese test-takers. The curriculum is a graph: each word waits until you know the characters that spell it, so the next question is always one you are ready for. Ask `:why` and it shows its reasoning.

## What it does

- **A full course.** With freely available reference files imported, the Japanese track holds 6,212 words and 1,023 characters, N5 through N2 reading.
- **Practice without the course.** Travel phrases by situation, including what to say back when somebody speaks to you, with an optional countdown.
- **Numbers.** Counting in Japanese, and hearing prices, times and dates.
- **Things to print.** A kana chart, and an eight-page zine of your own progress.

Your answers stay on your machine, in a plain-text file you can read.

## Status

Active. The phrase and number practice is on a [development branch](https://github.com/IoTone/pop-11-langpop/tree/phrase-practice-time-attack). Some material has not yet been reviewed by a native speaker, and the files say which. See [langpop in December](/news/2026-12-27-langpop-december/). It runs on [Poplog](/projects/poplog/).
