<p align="center"><img src="./assets/banner.svg" width="100%" alt="Rajarajan: build, code, launch"></p>

<p align="center">
  <a href="https://youtube.com/@UG_creations19"><img src="https://img.shields.io/badge/YouTube-watch_the_builds-ff0000?logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://instagram.com/ug_creations.tech"><img src="https://img.shields.io/badge/Instagram-ug__creations.tech-E4405F?logo=instagram&logoColor=white" alt="Instagram"></a>
</p>

## I build digital products in public

Web apps by day, and then the fun stuff: AI agents that run on my own machine, hardware that reports back, and home server experiments.

## Things I've built

### 🧠 Jarvis: a desktop agent that runs locally
It talks back, opens apps, handles files and generates images, with wake-word voice control.

`Python` `pywebview` `LM Studio` `Qwen 2.5` `Piper TTS` `Stable Diffusion Forge`

### 🛰️ Solar Rover: a scout for places people shouldn't go first
A prototype that sends obstacle, temperature and humidity data from hazardous areas, with plain-language status from a local model.

```mermaid
flowchart LR
  A[ESP32 rover] -->|HTTP over WiFi| B[Flask server]
  B --> C[React dashboard]
  B --> D[Local Gemma]
  D --> E[Status messages]
  B -->|emergency| F[WhatsApp alert]
```

## On the web

| | |
|---|---|
| [portfolio](https://github.com/ug-creations/portfolio) | [KalaiNaturals](https://github.com/ug-creations/KalaiNaturals) |
| [JEELibrary](https://github.com/ug-creations/JEELibrary) | [cbse-summary](https://github.com/ug-creations/cbse-summary) |

## Toolbox

<p><img src="https://skillicons.dev/icons?i=react,nodejs,express,mongodb,js,tailwind,python,cpp,arduino,linux,git,vercel&perline=6" alt="React, Node.js, Express, MongoDB, JavaScript, Tailwind, Python, C++, Arduino, Linux, Git, Vercel"></p>

## Next up

- [ ] An all-in-one home assistant: coding, planning and reminders

<p align="center"><b>build → code → launch</b></p>
