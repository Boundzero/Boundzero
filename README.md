# Ross Fazio

**Network & Systems Specialist | IT Support Specialist**
(ISC)² Member · Certified in Cybersecurity (CC) · Google Cybersecurity Certificate

Infrastructure and security professional with an extensive hands-on home lab. I build, break, and self-host things — from a Debian server running my entire home network to red-team research devices and custom AI-powered applications. Most of my software projects are developed with the assistance of Claude Code.

**Focus areas:** Linux & self-hosting · Docker & containerization · networking (CCNA in progress) · offensive security research · local AI/LLM integration · application development

📍 Connect with me on [LinkedIn](https://www.linkedin.com/in/ross-fazio-a0346166/)

Help support my projects the development of my projects!
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B6U7259U1Y)

---

## Infrastructure & Self-Hosting Projects

### Home Lab Server

A self-built, always-on Debian server that runs the core services for my entire home network. Designed for reliability and low maintenance, it has run continuously for roughly two years. Every service is containerized with Docker for clean isolation, simple updates, and easy recovery.

**Hardware (self-assembled)**

| Component | Spec |
|---|---|
| CPU | Intel Core i5-13500 |
| GPU | NVIDIA RTX 3090 (local AI inference) |
| Memory | 64 GB RAM |
| Storage | 22 TB total |
| Cooling | MSI 240mm AIO liquid cooler |
| Power | Seasonic 1000W |
| OS | Debian Linux |
| Network | Hardwired via QNAP switch |

**Services**

- **AdGuard Home** — Network-wide DNS resolver with ad and tracker filtering
- **Immich** — Self-hosted photo and video backup (Google Photos alternative)
- **Plex** — Personal movie and music streaming server
- **Open WebUI + Ollama** — Local, GPU-accelerated LLM inference server
- **Wyze Bridge** — Bridges Wyze security cameras to standard RTSP streams
- **Cloudflare Tunnel** — Secure remote access with no exposed inbound ports
- **Speedtest Tracker** — Continuous logging and graphing of network performance

**Skills:** Linux administration · Docker & containerization · networking & DNS · self-hosting & service orchestration · hardware assembly · GPU compute for AI

---

### Home Assistant Smart Home

A self-hosted home automation platform running Home Assistant OS in a VirtualBox VM on a dedicated always-on Ubuntu laptop, configured to relaunch the VM automatically on reboot or crash for persistent uptime. It controls lighting, climate, security, and audio across my home and integrates with my Home Lab Server for fully local, private AI voice control.

- **AI voice assistant** — A self-assembled Future Proof Homes Satellite1 speaker connects to the local Ollama LLM on my server for private, on-network voice interaction
- **Security dashboard** — Wyze cameras (via Wyze Bridge) displayed on a Kiosk-mode dashboard
- **Touch automations** — One-touch controls for door locks, HVAC, and lighting
- **Whole-home audio** — Music Assistant streams my Plex music library throughout the home
- **Lighting & automations** — Custom routines across the home

**Skills:** Virtualization · home automation & IoT · DIY hardware assembly · local AI/LLM integration · dashboard configuration · multi-system integration

---

### Splunk Home Lab & Cisco Networking

A dedicated always-on laptop running Splunk for log aggregation and analysis, connected to the network through a Cisco switch that links to my router's mesh network. The Cisco hardware doubles as a hands-on training environment for Cisco IOS and CCNA study.

**Skills:** Splunk / SIEM · log analysis · Cisco IOS · network switching & configuration · CCNA fundamentals

---

### Self-Hosted Cloud Storage (Raspberry Pi)

A personal cloud storage appliance built on a Raspberry Pi 5 (16 GB) with a 256 GB NVMe drive and a 1 TB external drive. It serves the **File Browser** container and is published to a domain I own through a Cloudflare Tunnel, accessible via web, Android/iOS apps, or local IP.

| Component | Spec |
|---|---|
| Hardware | Raspberry Pi 5 (16 GB) |
| Storage | 256 GB NVMe + 1 TB external |
| Stack | File Browser (Docker) + Cloudflare Tunnel (Docker) |
| Access | Web · Android/iOS · local IP |

**Skills:** Raspberry Pi · Docker · Cloudflare Tunnel · DNS & domain management · self-hosted storage

---

## Security Research Projects

> The devices below were built for learning offensive security and were used only against my own network and hardware.

### Pwnagotchi (Red Team Practice Device)

A self-built, self-contained Wi-Fi security research device used to learn handshake capture and the fundamentals of wireless security testing on my own network.

| Component | Spec |
|---|---|
| Board | Raspberry Pi Zero 2 W |
| Storage | 64 GB microSD |
| Display | e-paper display HAT |
| Power | PiSugar battery |
| Case | 3D-printed (custom) |

Used to capture WiFi handshakes and then practice analyzing them with Kali Linux tooling.

**Skills:** wireless security fundamentals · Kali Linux · Raspberry Pi · 3D printing · hardware assembly

---

### Bjorn the Cyber Viking (Offensive Security Tool)

A self-built network reconnaissance and offensive-security research device. It discovers network targets, identifies open ports, and surfaces exposed services and vulnerabilities, with capabilities for brute-force testing, file retrieval, host pivoting, and custom attack scripts. Built and configured as a learning platform.

| Component | Spec |
|---|---|
| Board | Raspberry Pi Zero 2 W |
| Storage | 64 GB microSD |
| Display | e-paper display HAT |
| Case | 3D-printed (custom) |

**Skills:** network scanning & enumeration · offensive security concepts · Raspberry Pi · 3D printing · hardware assembly

---

## Software Development Projects

> Developed with the assistance of Claude Code.

### [Immich Kiosk — Fullscreen Photo Display](https://github.com/Boundzero/Immich-Kiosk-Fullscreen-via-Raspberry-Pi)

A fullscreen photo-slideshow kiosk for a self-hosted Immich server, built for Raspberry Pi. It connects to Immich over the REST API, pulls the full photo library, and runs an auto-advancing slideshow with a live clock — designed to auto-start on boot and run reliably for long overnight sessions.

- One-command installer that handles dependencies, autostart, and display config
- API client with multiple fallback strategies for compatibility across Immich versions
- Portrait-photo pairing, brightness/interval controls, and an auto-hiding HUD
- Watchdog and prefetch logic for crash recovery and smooth playback on low-power Pis

**Tech:** Python · Shell · PIL/Tkinter · Immich REST API · Raspberry Pi

---

### [ScreenSense Desktop](https://github.com/Boundzero/ScreenSense_Desktop)

A portable Windows app that watches your screen and answers questions about it using a vision LLM — runs entirely from a USB stick with no install. Originally built as a technical assistant for on-screen problem solving.

- **Four AI backends** — Claude, OpenAI, Gemini, and self-hosted Open WebUI/Ollama (with Cloudflare Tunnel support)
- **Local cost gates** — perceptual-hash change detection + OCR keep idle API cost at zero
- **Ask & Quiz modes** — conversational screen Q&A, plus accessibility-focused highlighting
- **Telegram output** — optionally route answers to a private chat instead of the screen
- **Encrypted credentials** — optional passphrase encryption for stored API keys

**Tech:** Python · PySide6 (Qt) · PyInstaller · mss · OCR · multi-provider LLM APIs

---

### [ScreenSense Extensions](https://github.com/Boundzero/ScreenSense-Extensions)

A browser-extension port of ScreenSense for Firefox and Chromium (Chrome, Edge, Opera, Brave), bringing the same capabilities into the browser. Built from a single shared codebase with byte-identical core logic across both targets.

- Manifest V3 for both Firefox (event page) and Chromium (service worker)
- Same four LLM backends and Telegram output as the desktop version
- Clear, ethics-forward intended-use and privacy documentation

**Tech:** JavaScript · CSS · HTML · WebExtensions (MV3) · multi-provider LLM APIs

---

### CPU Monitor — Docker Container + Android App

My first programming project. A Docker container on my Home Lab Server reports live CPU temperature and utilization over a Cloudflare Tunnel to a custom Android app that refreshes every five seconds and raises an alert if CPU temperature exceeds 80°C, so I can act before things overheat.

**Tech:** Docker · Cloudflare Tunnel · Android development · real-time monitoring & alerting

---

## Licenses & Certifications

| Certification | Issuer | Issued | Notes |
|---|---|---|---|
| Certified in Cybersecurity (CC) | ISC2 | Jan 2024 | Credential ID 1876688 · Expires Jan 2027 |
| Google Cybersecurity Specialization | Coursera | Nov 2023 | Credential ID AFZN9LWULCDZ |
| Google IT Support Professional Certificate | Coursera | Feb 2024 | |
| Google AI (Specialization) | Google | May 2026 | Credential ID MVV2PYVU09D4 |
| AI for Research and Insights | Google | May 2026 | Credential ID 99M506MUZBHU |
| AI for Brainstorming and Planning | Google | May 2026 | Credential ID M2FR0RH2OHG1 |
| AI Fundamentals | Google | May 2026 | Credential ID USDCHLCNLBNC |
| Managing Windows Environments with Group Policy | Global Knowledge | Nov 2022 | |
| MCTS: Windows Client | Global Knowledge | Jul 2022 | |

---

## Skills Summary

**Infrastructure:** Linux (Debian/Ubuntu) · Docker · self-hosting · virtualization · Raspberry Pi · hardware assembly
**Networking:** DNS · Cloudflare Tunnel · Cisco IOS · CCNA (in progress) · mesh & switched networks
**Security:** offensive security research · wireless testing · Kali Linux · Splunk / SIEM · log analysis
**AI:** local LLM hosting (Ollama / Open WebUI) · vision-LLM apps · multi-provider API integration
**Development:** Python · JavaScript · Android · browser extensions · Shell

---

*Most software projects were developed with the assistance of Claude Code.*
