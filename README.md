# jarvisdev-systems.github.io

Jaume's public hub: one static page (`index.html`, no build) shaped like a sticker album, plus short redirect pages
(`prorroga/`, `prorroga/descargar/`, `r6/`, `lyoko/`) that forward to the home server's Tailscale Funnel
(`https://casa-server.tail9d965e.ts.net`).

## What is on it, and what is not

Four cromos only, decided by Jaume on 2026-12-25: **Prórroga** (`/mister`, APK at `/prorroga.apk`), **Mazos**
(`:10000/join`), **Rainbow Six** cards (`/r6/`) and **Código Lyoko** cards (`/lyoko/`). Page 2 holds empty slots for
what comes next.

Nothing else goes on it without Jaume's word. This repo is public: keep anything private (invites, private
paths, private apps) out of the page and out of this file.

## How it works

- **Colours** are the tokens on the first line of the stylesheet (`:root{...}`). The palette is black and gold,
  picked by Jaume from four. Change it there and nowhere else.
- **Pages** are stacked `.page` sections; `go(n)` in the script turns them (arrows, swipe, keyboard). Four `.slot`s
  a page.
- **Each cromo plays only while it is hovered, focused or held.** Everything on a stage (`.st`) reads
  `animation-play-state` from `--ps`, which is `paused` until then. On a phone a hold plays it and a quick tap opens
  it. Every loop must end on its first frame: check it by seeking the animations (`document.getAnimations()`, set
  `currentTime` just before and just after the end of a cycle and compare `transform` and `opacity`), not by watching.
  The holo sheen on Prórroga is the one exception: it jumps, but it is out of view at both ends.
- **Sticking in** (`.page.stick`): on load, and on the page turned to, each cromo comes in lifted, is pressed into its
  slot and catches a glint. It uses `fill-mode: backwards` and ends on the resting tilt, so hover keeps working.
  Right-hand cromos come in from the inside so nothing hangs off a phone screen.
- **Prórroga's cromo** is a made-up Barça v Madrid (12 s): Pedri, Raphinha, Olmo, Yamal and Joan García against
  Bellingham, Mbappé, Valverde, Vinícius and Courtois. Positions are `translate(x%, y%)` of the pitch, one
  `@keyframes` per player.

## Images live in this repo, on purpose

A public page cannot load images from the funnel on a phone inside the tailnet (Private Network Access), so every
picture is a copy in `img/`:

- `img/cromos/caras/*.png`: player faces, 72 px, from Prórroga's image cache
  (`https://casa-server.tail9d965e.ts.net/football/img?kind=player&id=<sofascore id>`).
- `img/cromos/r6-*.jpg`, `ly-*.jpg`: cards from the R6 and Lyoko card sites on the home server, resized to 240 px
  wide. **When the R6 cards get their art, copy them again.**
- `img/cromos/dorso.jpg`: the Magic card back from the Mazos app; `mazos-fondo.jpg`, `lyoko-fondo.jpg`: backgrounds.
- `img/og.jpg`: the link preview, a 1200 × 630 capture of the page.

## Checking a change

Serve the folder on `127.0.0.1` (`python -m http.server`), look at it at 375 px and at desktop width, and after a push
wait for the live page with a loop on a string that only the new version has (GitHub Pages takes about a minute).
