<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="storagebits@workshop: public repos, commits in the last 30 days, languages, latest release and today's moon, regenerated every morning. Create. Share. Explore. Love.">
</picture>

<p>
  <a href="https://blok.storagebits.workers.dev"><img src="https://img.shields.io/badge/blog-blok-E89E5C?style=flat-square&labelColor=0E0D0B" alt="Blog: blok"></a>
  <a href="https://github.com/algotitanhq"><img src="https://img.shields.io/badge/agentic%20organization-ALGOTITAN-F2B35B?style=flat-square&labelColor=0E0D0B" alt="Agentic organization: ALGOTITAN"></a>
  <img src="https://img.shields.io/badge/runs%20on-real%20hardware-F2EDE4?style=flat-square&labelColor=0E0D0B" alt="Runs on real hardware">
  <a href="https://x.com/storagebits"><img src="https://img.shields.io/badge/X-@storagebits-F2EDE4?style=flat-square&labelColor=0E0D0B" alt="X: @storagebits"></a>
</p>

More ideas than nights. I invent things for the pleasure of seeing them run: a firmware for a forgotten watch, apps for the living-room TV,
a kernel on a board nobody ported it to. To keep up with the ideas, I gave them an organization of AI agents: **[ALGOTITAN](https://github.com/algotitanhq)**.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-repos-dark.svg">
  <img src="assets/section-repos-light.svg" width="100%" alt="01, repositories: code that runs on real hardware">
</picture>

<!-- repos:start -->
| Project | What it is | Stack & topics |
|---|---|---|
|  <a href="https://github.com/storagebits/ttlm"><img src="assets/thumbs/ttlm.png" width="160" alt="A real Gigatron's screen: the model as colored noise on top, below it the chat: who are you, i am a tiny model. no cpu. only wires."></a><br>**[TTLM](https://github.com/storagebits/ttlm)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-ttlm-dark.svg"><img src="assets/status-ttlm-light.svg" width="140" alt="WEEKEND POC"></picture>  | A language model on a computer with no CPU: a 22k-weight ternary transformer, integer-only, chatting on the Gigatron TTL's 30 logic chips. It plays the 1947 moth. [Talk to it in your browser](https://storagebits.github.io/ttlm/). | <img src="https://img.shields.io/badge/Gigatron%20TTL-16140F?style=flat-square" alt="Gigatron TTL"> <img src="https://img.shields.io/badge/C-16140F?style=flat-square&logo=c&logoColor=F2EDE4" alt="C"> <img src="https://img.shields.io/badge/PyTorch-16140F?style=flat-square&logo=pytorch&logoColor=F2EDE4" alt="PyTorch"> <img src="https://img.shields.io/badge/Python-16140F?style=flat-square&logo=python&logoColor=F2EDE4" alt="Python"><br><br><code>8-bit</code> <code>bitnet</code> <code>gigatron</code> <code>homebrew-computer</code> <code>integer-arithmetic</code> <code>language-model</code> |
|  <a href="https://github.com/storagebits/microbrawl"><img src="assets/thumbs/microbrawl.png" width="160" alt="The micro:brawl interface: two robots tracked by their ArUco markers from the ceiling camera"></a><br>**[micro:brawl](https://github.com/storagebits/microbrawl)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-microbrawl-dark.svg"><img src="assets/status-microbrawl-light.svg" width="140" alt="ONE-EVENING POC"></picture>  | Two micro:bit robots play cat and mouse under a ceiling camera, driven from a web page by visitors or by an AI. ArUco markers give position and heading. [The write-up](https://blok.storagebits.workers.dev/blog/microbrawl/). | <img src="https://img.shields.io/badge/micro%3Abit-16140F?style=flat-square" alt="micro:bit"> <img src="https://img.shields.io/badge/Raspberry%20Pi-16140F?style=flat-square&logo=raspberrypi&logoColor=F2EDE4" alt="Raspberry Pi"> <img src="https://img.shields.io/badge/OpenCV-16140F?style=flat-square&logo=opencv&logoColor=F2EDE4" alt="OpenCV"> <img src="https://img.shields.io/badge/FastAPI-16140F?style=flat-square&logo=fastapi&logoColor=F2EDE4" alt="FastAPI"> |
|  <a href="https://github.com/algotitanhq/exploded"><img src="assets/thumbs/exploded.png" width="160" alt="A hard drive platter with its head over a lit track beside the two cabinets of a photonic quantum computer behind blue glass"></a><br>**[Exploded](https://github.com/algotitanhq/exploded)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-exploded-dark.svg"><img src="assets/status-exploded-light.svg" width="140" alt="CI PASSING"></picture>  | Real machines taken apart in the browser, with their real numbers: Spindl, a 7,200 rpm hard drive, and Quantum, a photonic quantum computer modelled on Quandela's Belenos (not affiliated). Every gauge reads the model that moves the parts. [Visit it](https://exploded.storagebits.workers.dev). | <img src="https://img.shields.io/badge/Three.js-16140F?style=flat-square&logo=threedotjs&logoColor=F2EDE4" alt="Three.js"> <img src="https://img.shields.io/badge/JavaScript-16140F?style=flat-square&logo=javascript&logoColor=F2EDE4" alt="JavaScript"> <img src="https://img.shields.io/badge/Cloudflare%20Workers-16140F?style=flat-square&logo=cloudflareworkers&logoColor=F2EDE4" alt="Cloudflare Workers"><br><br><code>hard-drive</code> <code>quantum-computing</code> <code>simulation</code> <code>threejs</code> |
|  <a href="https://github.com/algotitanhq/uberblok"><img src="assets/thumbs/uberblok.png" width="160" alt="Uberblok: an exploded hard disk beside the uberblock struct and its block tree"></a><br>**[Uberblok](https://github.com/algotitanhq/uberblok)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-uberblok-dark.svg"><img src="assets/status-uberblok-light.svg" width="140" alt="RELEASE 1.0.0"></picture>  | An interactive museum of ZFS, visited room by room: copy-on-write, transaction groups, RAID-Z, the ARC, the ZIL. Every animation is read from the OpenZFS source. [Visit it](https://uberblok.storagebits.workers.dev). | <img src="https://img.shields.io/badge/Astro-16140F?style=flat-square&logo=astro&logoColor=F2EDE4" alt="Astro"> <img src="https://img.shields.io/badge/TypeScript-16140F?style=flat-square&logo=typescript&logoColor=F2EDE4" alt="TypeScript"> <img src="https://img.shields.io/badge/Three.js-16140F?style=flat-square&logo=threedotjs&logoColor=F2EDE4" alt="Three.js"> <img src="https://img.shields.io/badge/OpenZFS-16140F?style=flat-square" alt="OpenZFS"><br><br><code>filesystem</code> <code>openzfs</code> <code>storage</code> <code>zfs</code> |
|  <a href="https://github.com/storagebits/lukarne"><img src="assets/thumbs/lukarne.png" width="160" alt="Lukarne's night globe of live webcams"></a><br>**[Lukarne](https://github.com/storagebits/lukarne)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-lukarne-dark.svg"><img src="assets/status-lukarne-light.svg" width="140" alt="RELEASE 1.0.1"></picture>  | A window onto the world for Android TV: spin a night-and-day globe with the remote, dive into a region, zap through walls of live webcams. MIT, an APK to sideload. [The project page](https://blok.storagebits.workers.dev/projects/lukarne/). | <img src="https://img.shields.io/badge/Android%20TV-16140F?style=flat-square&logo=android&logoColor=F2EDE4" alt="Android TV"> <img src="https://img.shields.io/badge/Kotlin-16140F?style=flat-square&logo=kotlin&logoColor=F2EDE4" alt="Kotlin"> <img src="https://img.shields.io/badge/OpenGL%20ES-16140F?style=flat-square&logo=opengl&logoColor=F2EDE4" alt="OpenGL ES"><br><br><code>android-tv</code> <code>day-night</code> <code>globe</code> <code>kotlin</code> <code>nvidia-shield</code> <code>webcams</code> |
|  <a href="https://github.com/storagebits/kronograf"><img src="assets/thumbs/kronograf.png" width="160" alt="Kronograf aviator face on the T-Watch"></a><br>**[Kronograf](https://github.com/storagebits/kronograf)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-kronograf-dark.svg"><img src="assets/status-kronograf-light.svg" width="140" alt="BETA 0.7.0"></picture>  | A from-scratch firmware for the LilyGO T-Watch 2020: aviator chronograph, *Back to the Future* time circuits, iPhone notifications over BLE, live buses, a network toolbox, and a macOS simulator. | <img src="https://img.shields.io/badge/ESP32-16140F?style=flat-square&logo=espressif&logoColor=F2EDE4" alt="ESP32"> <img src="https://img.shields.io/badge/C-16140F?style=flat-square&logo=c&logoColor=F2EDE4" alt="C"> <img src="https://img.shields.io/badge/LVGL-16140F?style=flat-square" alt="LVGL"> <img src="https://img.shields.io/badge/PlatformIO-16140F?style=flat-square&logo=platformio&logoColor=F2EDE4" alt="PlatformIO"> <img src="https://img.shields.io/badge/BLE-16140F?style=flat-square&logo=bluetooth&logoColor=F2EDE4" alt="BLE"><br><br><code>ancs</code> <code>ble</code> <code>esp32</code> <code>firmware</code> <code>gtfs-realtime</code> <code>lilygo</code> |
|  <a href="https://github.com/algotitanhq/almanak"><img src="assets/thumbs/almanak.png" width="160" alt="Almanak, Nocturne theme on the TV"></a><br>**[Almanak](https://github.com/algotitanhq/almanak)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-almanak-dark.svg"><img src="assets/status-almanak-light.svg" width="140" alt="RELEASE 1.0.1"></picture>  | An ambient almanac for Android TV, made to be left on: time, weather, the next bus in real time, sun and moon, a generative sky. Open data, no account. | <img src="https://img.shields.io/badge/Android%20TV-16140F?style=flat-square&logo=android&logoColor=F2EDE4" alt="Android TV"> <img src="https://img.shields.io/badge/Kotlin-16140F?style=flat-square&logo=kotlin&logoColor=F2EDE4" alt="Kotlin"> <img src="https://img.shields.io/badge/Compose-16140F?style=flat-square&logo=jetpackcompose&logoColor=F2EDE4" alt="Compose"><br><br><code>android-tv</code> <code>compose-for-tv</code> <code>kotlin</code> <code>open-data</code> <code>screensaver</code> |
|  <a href="https://github.com/storagebits/humility"><img src="assets/thumbs/humility.png" width="160" alt="The NUCLEO-F412ZG board running Hubris"></a><br>**[Humility](https://github.com/storagebits/humility)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-humility-dark.svg"><img src="assets/status-humility-light.svg" width="140" alt="FORK OF OXIDE"></picture>  | Fork of Oxide's Hubris debugger, used to bring Hubris up on a NUCLEO-F412ZG, a board it does not support. [The write-up](https://blok.storagebits.workers.dev/blog/hubris-f412/). | <img src="https://img.shields.io/badge/Rust-16140F?style=flat-square&logo=rust&logoColor=F2EDE4" alt="Rust"> <img src="https://img.shields.io/badge/STM32-16140F?style=flat-square&logo=stmicroelectronics&logoColor=F2EDE4" alt="STM32"> <img src="https://img.shields.io/badge/Hubris-16140F?style=flat-square" alt="Hubris"> |
|  <a href="https://github.com/storagebits/KISSS"><img src="assets/thumbs/kisss.png" width="160" alt="The KISSS slide scanner rig"></a><br>**[KISSS](https://github.com/storagebits/KISSS)**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-kisss-dark.svg"><img src="assets/status-kisss-light.svg" width="140" alt="DIY HARDWARE"></picture>  | *Keep It Simple Slide Scanner*: a DIY rig to digitise old film slides. | <img src="https://img.shields.io/badge/Raspberry%20Pi-16140F?style=flat-square&logo=raspberrypi&logoColor=F2EDE4" alt="Raspberry Pi"> <img src="https://img.shields.io/badge/Python-16140F?style=flat-square&logo=python&logoColor=F2EDE4" alt="Python"> <img src="https://img.shields.io/badge/Bash-16140F?style=flat-square&logo=gnubash&logoColor=F2EDE4" alt="Bash"> <img src="https://img.shields.io/badge/Nextcloud-16140F?style=flat-square&logo=nextcloud&logoColor=F2EDE4" alt="Nextcloud"><br><br><code>nextcloud</code> <code>opencv-python</code> <code>photography</code> <code>raspberry</code> <code>relay-switch</code> <code>scanning</code> |
<!-- repos:end -->

<details>
<summary><b>Earlier work</b></summary>
<br>

| Project | What it was |
|---|---|
| [nasa-meteor-to-planetaryjs](https://github.com/storagebits/nasa-meteor-to-planetaryjs) | NASA Space Apps hackathon: meteorite falls on a 3D globe, with an international team of six. |
| [vectests](https://github.com/storagebits/vectests) | Programming the Vectrex, a 1982 vector-display console. |
| [board-explorer](https://github.com/storagebits/board-explorer) | Electronics meets board games, in Go. |
| [terraform-oci-free-compute](https://github.com/storagebits/terraform-oci-free-compute-maximal-example) | Getting the most out of Oracle Cloud's free tier with Terraform. |

</details>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-stack-dark.svg">
  <img src="assets/section-stack-light.svg" width="100%" alt="02, stack: what I reach for">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="100%" alt="Embedded: C on ESP32 with LVGL, Rust on STM32 (Hubris), BLE, IR and I²C sensors. Apps: Kotlin and Compose for TV, OpenGL ES on Android, Expo and React Native. Infra: Incus, Docker, Pangolin, Go, Python, Terraform, GitHub Actions, Cloudflare.">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-lately-dark.svg">
  <img src="assets/section-lately-light.svg" width="100%" alt="03, lately: latest commits, refreshed every morning">
</picture>

<!-- activity:start -->
- [`storagebits/lukarne-catalog`](https://github.com/storagebits/lukarne-catalog) · [Catalogue 2026-12-08T15:34Z](https://github.com/storagebits/lukarne-catalog/commit/4eb9b1379648ba7edabe06ece89f31ca65e8a396) <sub>today</sub>
- [`storagebits/gigaplay`](https://github.com/storagebits/gigaplay) · [Gigaplay: browse Gigatron programs and play them on the real machine…](https://github.com/storagebits/gigaplay/commit/6f112c41b77867eb418824baba59648ad5ccbabe) <sub>12 days ago</sub>
- [`storagebits/storagebits.github.io`](https://github.com/storagebits/storagebits.github.io) · [Redirect the root to the storagebits site](https://github.com/storagebits/storagebits.github.io/commit/ab5d6a7073c54b5a6796f9ca6ff09de1a6586f68) <sub>16 days ago</sub>
- [`storagebits/ttlm`](https://github.com/storagebits/ttlm) · [The moth flips a coin on close calls, so answers vary; full name…](https://github.com/storagebits/ttlm/commit/8145635e38fab3654901f905c0228a12fcd54e55) <sub>16 days ago</sub>
- [`algotitanhq/exploded`](https://github.com/algotitanhq/exploded) · [From algotitanhq/docs/agents-md](https://github.com/algotitanhq/exploded/commit/c67306ef298bcd513deff8a6a4e9c370de79ecef) <sub>1 months ago</sub>
- [`algotitanhq/tividrive-auth`](https://github.com/algotitanhq/tividrive-auth) · [Merge ALG-395: privacy policy in English first (alg-395-english-first)](https://github.com/algotitanhq/tividrive-auth/commit/3c3119f5b61a103f9a8993afc3de4b3786086f86) <sub>1 months ago</sub>
<!-- activity:end -->

**Writing.** The stories behind the code are on [blok](https://blok.storagebits.workers.dev), in French, English and Spanish:

<!-- posts:start -->
- **[usb-rea on a 3-key Sayo macropad: recorded sequences, replayed, then an AI creation studio](https://blok.storagebits.workers.dev/blog/sayo-rea/)** <sub>Dec 7, 2026</sub><br/>Recording the configurator's WebHID traffic, converting it into a usbmon capture for usb-rea, recovering the frame and its checksum, replaying…
- **[Two micro:bit robots play cat and mouse, built in one evening](https://blok.storagebits.workers.dev/blog/microbrawl/)** <sub>Nov 15, 2026</sub><br/>Two micro:bit robots bought during Covid, a Raspberry Pi, a camera on the ceiling and ArUco markers printed on paper: in one evening, a robotics…
<!-- posts:end -->

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" width="100%" alt="Create. Share. Explore. Love. — not necessarily in that order.">
</picture>
