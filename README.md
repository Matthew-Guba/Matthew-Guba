# Matvei Hubanau

College student, aspiring software technician. Looking for an internship in **Linux/DevOps** or **backend**.

Available 18 hours/week in the afternoons, remote or on-site in Minsk, Belarus.

[Telegram](https://t.me/MaThEwHu) · [Email](mailto:mattthewgubnnn@gmail.com)

---

## What I work with

**Used in projects:** Ubuntu Server, nginx, systemd, Docker Compose, Tailscale Funnel, ufw, netplan, CUPS, llama.cpp (Vulkan), Flask, Claude Code, Claude API (basics)

**Confident:** HTML, CSS, JavaScript, PWA

**Basics:** Git, Python, Go, PostgreSQL, Express, C++, React (Vite)

**Currently learning:** Node.js, React, Angular, Vue

---

## Projects

### [Home AI Server](https://github.com/Matthew-Guba/home-ai-server)
A 24/7 home server on an old PC (i5-3570K, RX 470 4 GB, 8 GB DDR3). It gives friends a free AI chat, network printing and a landing page behind a public link.

- Local LLM: llama.cpp on the GPU via Vulkan, Qwen3-4B Q4_K_M, about 34 tokens per second
- Flask web printing (PDF, Office files, images, HEIC) through CUPS and headless LibreOffice
- Published through Tailscale Funnel behind nginx: rate limiting, internal paths closed, CUPS and SSH not exposed
- Autostart with systemd, ufw, monitoring scripts, config backups
- Troubleshot the network (netplan, DHCP), moved the printer to another subnet, fixed CUPS queue freezes

[Live server](https://mat.taile19e43.ts.net/)

### [Home AI Chat](https://github.com/Matthew-Guba/home-ai-chat)
Web chat for the home AI server: React interface, Node.js/Express layer, Qwen3-4B in llama.cpp.

- Streaming replies (SSE) with a stop button
- Public-access protection: per-IP and global rate limits, at most two concurrent generations, input validation
- Runs with Docker Compose using a multi-stage build

### [Coinflip](https://github.com/Matthew-Guba/coinflip)
Backend for a heads-or-tails game with configurable RTP, written in Go (chi, PostgreSQL, Docker).

- REST API: bet, balance, history
- Token-protected admin endpoints for changing RTP
- Provably fair outcome generation based on server and client seeds

### [Termux Telegram Bot](https://github.com/Matthew-Guba/Termux)
Python bot that controls an Android device through Telegram: system info, file manager, plugin architecture, access limited to allowed users.

### [cubeRotation](https://github.com/Matthew-Guba/cubeRotation)
C++ console app: a 3D cube rotating in real time, rendered through a character buffer with no external libraries.

### [personality-quiz](https://github.com/Matthew-Guba/personality-quiz)
30-question personality test (JavaScript, PWA, Service Worker) that works offline and can be installed on a phone.

---

## Education and certificates

- Minsk State College of Digital Technologies (MGKCT), Software Technician, 2nd year (2025 – present)
- IT Academy STEP: C++ basics (Module 1), HTML/CSS/JavaScript (Module 2), React, Angular, Vue and Node.js (Module 3, in progress)
- Claude Academy (Anthropic), 6 courses completed: [certificates](https://github.com/Matthew-Guba/anthropic-courses)
- English: C1, [EF SET certificate](https://cert.efset.org/6k329T); private lessons on an individual program
