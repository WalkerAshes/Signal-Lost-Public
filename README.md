<div align="center">

<a href="https://walkerashes.github.io/Signal-Lost-Public/#trailer"><img src="docs/media/thumbnail.jpg" width="100%" alt="Watch the official trailer of Signal Lost: a radio mast on a snowy summit at dusk, its beacon lit"></a>

# SIGNAL LOST

**Someone is still listening.**

An atmospheric first-person mountain exploration game that runs in your browser.<br>
A game by **Ahnaf Alvi**

### [▶ Play in Browser](https://walkerashes.github.io/Signal-Lost-Public/play/) &nbsp;·&nbsp; [🎬 Watch Official Trailer](https://walkerashes.github.io/Signal-Lost-Public/#trailer)

![Release](https://img.shields.io/badge/release-v1.0.0--rc.3-ffbd78?style=flat-square)
![Platform](https://img.shields.io/badge/platform-desktop_browser-2a3850?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-0.187-2a3850?style=flat-square&logo=threedotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-7.1-2a3850?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.4-2a3850?style=flat-square&logo=vite&logoColor=white)
![Rapier](https://img.shields.io/badge/Rapier-0.21-2a3850?style=flat-square)
![Blender](https://img.shields.io/badge/Blender-5.2_LTS-2a3850?style=flat-square&logo=blender&logoColor=white)

[The game](#the-game) · [Controls](#controls) · [How it is built](#how-it-is-built) · [Compatibility](#compatibility) · [Credits and copyright](#credits-and-copyright)

<sub>⚠️ Flashing lights: the trailer contains quick cuts and flashes that may affect people with photosensitive epilepsy.</sub>

</div>

---

## The game

The station on the far ridge stopped transmitting eleven days ago. Tonight something up there is still keeping time.

You have a paper map, a direction finder that hums when it faces what it hears, and what is left of the daylight. Leave the shelter, follow the signal across the valley and the pass, and find out who is calling. The creator's own complete run, with every paper found, took thirteen and a half minutes.

| | |
|:---:|:---:|
| ![The direction finder held up towards a distant mast at sunset](docs/media/overlook.webp) | ![A round-roofed red hut among snowy spruces](docs/media/outpost.webp) |
| The overlook, and the ridge you have to reach | The valley outpost |
| ![Flashlight and direction finder in a snowstorm beside a glowing lamp](docs/media/whiteout.webp) | ![A bunk room lit by a lantern](docs/media/quarters.webp) |
| Lamp to lamp across the pass | The line crew's quarters |
| ![A wooden shelter in low golden sun](docs/media/shelter.webp) | ![A red house in a clearing, a mast on the mountain behind it](docs/media/settlement.webp) |
| The shelter, where it begins | The settlement |

<sub>Rendered by the released build at 1920 × 1080 on the High setting, with the on-screen text hidden.</sub>

### What is in it

- **Find your way by ear and needle.** The receiver's tone and dial rise as you face the signal. The dial means you can play without sound.
- **A paper map** in two sheets, drawn from the same terrain you walk on.
- **One evening.** The light goes from sunset to night as you travel, and the weather changes with it.
- **Places off the path**, and 16 papers left by the people who worked here.
- **No enemies and no combat.**
- **Sound made in your browser.** Wind, steps, fire and radio are computed while you play; the game contains no audio files.
- **It looks after you.** The game saves by itself, *Return to the last safe place* gets you out of trouble, and graphics, mouse speed, volume and walking sway can be set.

## Controls

| Key | Action |
|---|---|
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Walk |
| <kbd>Shift</kbd> | Walk faster |
| <kbd>Space</kbd> | Jump |
| Mouse | Look around |
| <kbd>E</kbd> or left button | Use, read, take |
| Right button, held | Look closer |
| <kbd>R</kbd> | Raise or stow the direction finder |
| <kbd>M</kbd> | Map |
| <kbd>N</kbd> | Notebook: what to do, and the papers you have found |
| <kbd>F</kbd> | Flashlight |
| <kbd>Esc</kbd> | Pause and settings |
| <kbd>F3</kbd> | Frame rate and graphics card |

## How it is built

No game engine: a program written for this one place, in TypeScript on top of Three.js.

| Part | Made with |
|---|---|
| Picture | [Three.js](https://threejs.org) with WebGL 2, [postprocessing](https://github.com/pmndrs/postprocessing), [N8AO](https://github.com/N8python/n8ao) |
| Collision | [Rapier](https://rapier.rs) (WebAssembly) |
| Program | TypeScript and [Vite](https://vite.dev) |
| Models and textures | Python scripts for [Blender](https://www.blender.org) 5.2 LTS, optimised with [glTF Transform](https://gltf-transform.dev) |
| Sound | Web Audio, computed while you play |
| Tests | Vitest for the logic, Playwright for the running game |

A few decisions that shaped it:

- **One formula for the land.** The same height function drives the snow you see, the ground you stand on, the map and where trees grow, so they cannot disagree.
- **The story is plain data**, without any graphics. It is tested in milliseconds, and a saved game is simply that data.
- **Assets are programs.** Every model is built by a script, so it can be repeated and changed.
- **Light is one set of colours per hour** for sky, fog, sun or moon and reflections. Bounced light indoors is baked in Blender.
- **Everything is prepared while loading**, so that no shader has to be built in the middle of play.
- **Only files.** The game needs no server program, no account and no outside service. Saved games stay in your browser.

This repository holds the finished game and its website, in [`docs`](docs). It is developed in a separate, private repository.

## Compatibility

Developed and tested on **one computer**: a Windows 11 laptop with an RTX 5060 and integrated Intel graphics.

| | |
|---|---|
| Chrome, Edge (version 159) | Work |
| Firefox (version 162) | Works, but took about 30 seconds to load |
| Safari, macOS, Linux | Not tested |
| Phones and tablets | Not playable: the game needs a keyboard and mouse |
| Dedicated graphics (RTX 5060) | High at 1920 × 1080 stayed above 60 fps |
| Integrated graphics (Intel UHD) | Low, about 50 to 75 fps depending on the place |
| Download | About 40 MB on the first visit |

If the title screen names your integrated graphics although you have a dedicated card, set your browser to *High performance* under Windows Settings, System, Display, Graphics, and restart it.

Saved games stay in the browser you play in. Clearing its site data deletes them, and a private window forgets them when it is closed.

## Credits and copyright

**A game by Ahnaf Alvi.** Made with a genuine love of video games and the help of Claude, my programming assistant.

© 2026 Ahnaf Alvi. All rights reserved. The game is free to play, but it is not open source: please ask before copying, changing or reusing any part of it. The details are in **[LICENSE.md](LICENSE.md)**.

The libraries and other parts it uses keep their own licences: **[CREDITS.md](CREDITS.md)**, [full texts](THIRD-PARTY-LICENCES.txt).
