<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=2200&pause=500&color=00FF88&center=true&vCenter=true&width=950&height=65&lines=INSTALL+%2F%2F+SUDACHI;KEYS+%2F%2F+FIRMWARE+%2F%2F+LIBRARY;PER+GAME+%2F%2F+PROFILES" alt="install sudachi">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=17&duration=1800&pause=400&color=00D9FF&center=true&vCenter=true&width=800&lines=%3E+CHECKING+ENVIRONMENT...;%3E+KEYS+VALIDATED;%3E+FIRMWARE+READ;%3E+EMULATOR+READY" alt="System status">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">
    <img src="https://img.shields.io/badge/DOWNLOAD-3CB043?style=for-the-badge&logo=github&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:7C4DFF&height=3&section=header" width="100%">
</p>

<h2 align="center">✦ zip to game // no guide in the second window ✦</h2>

<p align="center">
  a free windows setup helper for the sudachi emulator. guided install, keys checked before they fail, firmware read and reported, library scanned and every game given its own launch profile.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:7C4DFF,50:FF00D4,100:00FF88&height=3&section=header" width="100%">
</p>

the first run of an emulator is a checklist nobody enjoys: extract here, keys there, firmware somewhere else, and a game that crashes because two of those were in the wrong folder. the helper turns the checklist into steps that check themselves. each step reads what is on disk and says whether it is valid, missing or a version that will not load.

keys and firmware get an honest report: a keys file is parsed and the console revision it belongs to is named; firmware is read for its version and shown against the games that need a newer one.

the library side is the part that stays useful after install. a folder is scanned, duplicate titles collapse, and each game gets a profile with the renderer, resolution and controller layout that actually ran. one free build, windows 10 or 11, run as administrator.

<details>
<summary>📑 Contents</summary>

1. [Guided Setup](#-guided-setup)
2. [Keys and Firmware](#-keys-and-firmware)
3. [Library and Profiles](#-library-and-profiles)
4. [Module Overview](#-module-overview)
5. [Why Use It](#-why-use-it)
6. [About Sudachi](#-about-sudachi)
7. [FAQ](#-faq)

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,100:00D9FF&height=3&section=header" width="100%">
</p>

## ⚡ KEY FEATURES

### <img src="https://img.shields.io/badge/01-GUIDED_SETUP-00C853?style=for-the-badge"> GUIDED SETUP

- 🧭 **step check** — install, keys, firmware and library are separate steps, each verified against the disk before it turns green.
- 📂 **folder choice** — every path is chosen once and remembered, with the default kept if it is the right one.
- 🧾 **environment report** — gpu, driver and free space listed, with a note on the settings that suit them.
- 🧯 **repair mode** — a partial or broken install is detected and repaired step by step instead of reinstalled.

### <img src="https://img.shields.io/badge/02-KEYS_%26_FIRMWARE-00B8D4?style=for-the-badge"> KEYS AND FIRMWARE

- 🔑 **keys parse** — the prod keys file is read and the console revision it belongs to is named.
- 🧩 **missing key report** — the exact keys that are absent are listed, instead of a generic failure.
- 💿 **firmware version** — the installed firmware is read and shown with its build.
- ⚠️ **game requirement check** — titles that ask for a newer firmware are flagged before launch.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C4DFF,100:FF00D4&height=3&section=header" width="100%">
</p>

### <img src="https://img.shields.io/badge/03-LIBRARY_%26_PROFILES-7C4DFF?style=for-the-badge"> LIBRARY AND PROFILES

- 🗂️ **folder scan** — a game folder scanned with title and size read from the files, and duplicates collapsed.
- 🎛️ **per-game profile** — renderer, resolution and controller layout stored per title.
- ▶️ **launch preset** — a profile starts the game directly with its settings, without the emulator menu.
- 🧪 **profile test** — a new profile is benchmarked for a minute and the average frame time recorded.

<p align="center">
  <img src="https://img.shields.io/badge/TITLE-SCAN-FF00D4?style=flat-square">
  <img src="https://img.shields.io/badge/SETTINGS-PER-GAME-00D9FF?style=flat-square">
  <img src="https://img.shields.io/badge/FRAME-TEST-00FF88?style=flat-square">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF9100,50:FF00D4,100:7C4DFF&height=3&section=header" width="100%">
</p>

## 📋 MODULE OVERVIEW

| Module | What it does | Hotkey |
|--------|--------------|--------|
| Setup Steps | Verifies install, keys and firmware per step | F1 |
| Folder Picker | Chooses and remembers every path | F2 |
| Environment Report | Lists gpu, driver and free space | F3 |
| Repair Mode | Fixes a partial install step by step | F4 |
| Keys Parse | Reads the keys file and names its revision | F5 |
| Missing Key Report | Names the keys that are absent | F6 |
| Firmware Read | Shows the installed firmware build | F7 |
| Requirement Check | Flags titles needing newer firmware | F8 |
| Library Scan | Reads titles, collapses duplicates | Mouse4 |
| Per-Game Profile | Renderer, resolution and layout per title | Mouse5 |
| Launch Preset | Starts a title with its profile | INSERT |

## 🚀 why choose install sudachi

- ✅ every setup step proves itself instead of assuming it worked.
- ✅ keys and firmware are reported by name and version, not by a crash.
- ✅ profiles stay useful after install, with a frame-time test behind them.
- ✅ every module is open on a free install, with no paid tier.

## 💡 why use it

- 🎮 the first launch works, which is not the usual first launch.
- 🔍 a missing key is named instead of guessed.
- 🧭 one profile per game means no global setting that suits none of them.
- ⚡ a repair takes a minute instead of a fresh extract.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,100:00FF88&height=3&section=header" width="100%">
</p>

## 🎮 about sudachi

| Field | Details |
|-------|---------|
| Project | Sudachi |
| Type | Nintendo Switch emulator |
| Core | yuzu-based, maintained fork |
| Platforms | Windows, Android |
| Setup | keys file, firmware, game folder |
| Input | Keyboard, gamepad, controllers |

sudachi is a switch emulator built on the yuzu core, and its setup depends on a keys file, a firmware image and a game folder — three things that must be correct before anything runs.

## ❓ FAQ

**do i need to run it as administrator?**
yes — admin rights are required for the folder writes and the keys placement.

**does it include the emulator or games?**
no, it prepares and checks an installation you provide, and scans your own game folder.

**is it free?**
yes, every module downloads at no cost and nothing sits behind a paid version.

**will it change my emulator settings globally?**
profiles are stored per title and applied on launch, so the global settings stay as they were.

**does it run on windows 11?**
yes, it targets windows 10 and 11 on 64-bit builds.

## 🔎 SEO KEYWORDS

install sudachi, sudachi setup, sudachi emulator windows, sudachi keys, sudachi firmware, sudachi prod keys, switch emulator setup, sudachi library scan, sudachi profiles, sudachi launcher, sudachi repair, yuzu fork setup, switch emulator keys tool, sudachi free tool, sudachi windows install, switch game profiles, sudachi emulator free, sudachi guide tool, switch emulator manager, install sudachi download

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:FF00D4&height=4&section=header" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=27&duration=2000&pause=500&color=00FF88&center=true&vCenter=true&width=750&lines=READY+TO+DOWNLOAD%3F;INSTALL+SUDACHI;SETUP+%2F%2F+CHECK+%2F%2F+PLAY" alt="Download now">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">⬇ get install sudachi</a>
</p>
