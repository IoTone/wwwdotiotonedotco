---
title: "Poplog in December — containers, stricter Linux systems, and a pocket-sized eighth machine"
date: 2026-12-27
draft: false
tags: ["poplog", "pop-11", "linux", "docker", "selinux", "benchmarks", "cardputer", "book", "robots"]
summary: "Poplog now runs in an ordinary Docker container and on SELinux-enforcing systems such as AlmaLinux, with no special settings. The free book has a new chapter that ships a fleet of robots in containers, and the benchmark set adds the M5Stack Cardputer Zero, a handheld with a 1 GHz chip."
source_url: "https://github.com/IoTone/poplog"
hero_image: "/images/news/poplog-swarm.png"
repo_url: "https://github.com/IoTone/poplog"
related_projects:
  - "poplog"
---

Three changes to our [Poplog](/projects/poplog/) port this month, one of which removes a real obstacle to using it on servers.

## It runs in containers now

Poplog compiles to machine code while it runs, so it needs memory it can both write and execute. It used to get that in a way that modern Linux treats as suspicious:

- Under **Docker's default security settings**, Poplog could not start.
- On an **SELinux-enforcing** system (the default on Fedora, RHEL and AlmaLinux), it crashed as soon as it needed more memory.

Both are fixed. The change covers x86-64, ARM and RISC-V, and the SELinux case was confirmed on an x86-64 AlmaLinux 9.5 server. Poplog now reserves its memory in one fixed region at startup, which needs no special permission. There is no `--security-opt` flag to add and no policy to loosen. The [write-up](https://github.com/IoTone/poplog/blob/master/docs/bugs/linux-selinux-execheap.md) covers the cause, the fix, and the second bug that the first version of the fix introduced.

To build Poplog yourself, use the new [December seed binaries](https://github.com/IoTone/poplog/releases/tag/corepops-2026.12.1).

## The robots ship

*[Pop-11 and the Robot Army](https://iotone.github.io/poplog/poplog-book.pdf)*, our free book, is at version 1.11 with a new chapter, "The fleet ships". It puts the book's swarm into Docker, one container per robot. The robots have no leader and no shared clock, and they still fall into step: on a scale where 1 is perfect unison, six coupled robots reached **0.972**. With the coupling turned off, they managed 0.180.

## The eighth machine fits in a pocket

After last month's [performance update](/news/2026-11-23-poplog-performance-q4-2026/), we measured the **M5Stack Cardputer Zero**: a handheld Linux computer with a 1 GHz Cortex-A53, 512 MB of memory and a battery. It ran the standard ARM Linux build unchanged.

| Workload | Poplog | Python 3.13 compared with Poplog |
|---|---|---|
| Calls | 203 ms | 4.3× slower |
| Integer loop | 985 ms | 6.2× slower |
| Lists | 164 ms | 7.8× slower |
| Closures | 121 ms | 6.2× slower |
| Garbage collection | 380 ms | 1.7× faster |
| Strings | 23.2 ms | 1.8× faster |
| Compile | 104 ms | 1.2× slower |

It is seven to eight times slower than a Raspberry Pi 5 on most rows, as you would expect. The surprise is the last row. This is the only machine we have compared where Poplog compiles a procedure to machine code faster than Python builds its bytecode. A slow, simple chip hurts Python more than it hurts native code.

## Also fixed

- On macOS, taking a value from an empty stack now reports an error. It used to read whatever was in memory beyond the stack.
- The [Pop-11 skill for Claude](/news/2026-10-27-pop11-claude-skill/) has a self-test of 56 checks. Writing it turned up two bugs on Windows, both fixed.

Source, book and benchmarks are at [github.com/IoTone/poplog](https://github.com/IoTone/poplog).
