# jarvisdev-systems.github.io

Jaume's public hub: one static page (`index.html`, no build) shaped like a sticker album, plus short redirect pages
(`prorroga/`, `prorroga/descargar/`, `r6/`, `lyoko/`, and `casa/` for La Casa, which Jaume's parents use) that forward to the home server's Tailscale Funnel
(`https://casa-server.tail9d965e.ts.net`).

## What is on it, and what is not

Four cards only, decided by Jaume on 2026-12-25 (no buttons or notes under the album since then; the cards are
the links): **Prórroga** (`/mister`, APK at `/prorroga.apk`), **Mazos**
(`:10000/join`), **Rainbow Six** cards (`/r6/`) and **Código Lyoko** cards (`/lyoko/`). Page 2 holds empty slots for
what comes next.

Nothing else goes on it without Jaume's word. This repo is public: keep anything private (invites, private
paths, private apps) out of the page and out of this file.

## How it works

- **Colours** are the tokens on the first line of the stylesheet (`:root{...}`). The palette is black and gold,
  picked by Jaume from four. Change it there and nowhere else.
- **Pages** are stacked `.page` sections; `go(n)` in the script turns them (arrows, swipe, keyboard). Four `.slot`s
  a page. Internally a card is still `.cromo`.
- **Each card plays only while it is hovered, focused or held.** Everything on a stage (`.st`) reads
  `animation-play-state` from `--ps`, which is `paused` until then. On a phone a hold plays it and a quick tap opens
  it. Every loop must end on its first frame: check it by seeking the animations (`document.getAnimations()`, set
  `currentTime` just before and just after the end of a cycle and compare `transform` and `opacity`), not by watching.
  The holo sheen on Prórroga is the one exception: it jumps, but it is out of view at both ends.
- **A binder of cards, not stickers** (Jaume 2026-12-25). Each `.slot` is a clear pocket open on its outer side
  (`--from`: -1 left, 1 right; on desktop the two left pockets open left, the two right ones right). The film
  (`.slot::after`) lies over the card; hovered, the card slides part way out towards the open side and comes up over it.
- **Putting a card in** (`.page.stick`): on load, and on the page turned to, each card comes in from its pocket's open
  side (the page clips it, so it appears from the album's edge), slides in, settles, and the light runs over the film.
  It uses `fill-mode: backwards` and ends on the resting tilt, so hover keeps working.
- **Prórroga's card** is a made-up Barça v Madrid (12 s): Pedri, Raphinha, Olmo, Yamal and Joan García against
  Bellingham, Mbappé, Valverde, Vinícius and Courtois. Positions are `translate(x%, y%)` of the pitch, one
  `@keyframes` per player.

- **Mazos** is sixteen card backs, each with its own keyframes (`sh0`...`sh15`, 9 s): into the left hand, sprung
  across to the right one card at a time in an arc, squared, opened into a full wheel that spins and closes, and the
  top half loops over the deck and lands back on top. The wheel and the loop end on whole turns, so the last frame is
  the first. The keyframes are written by a script (Jaume, 2026-12-25, after the first riffle: "shuffle animations are
  shit"); to change the shuffle, change them all together and check the loop again.
- **R6 and Lyoko** are a carousel (`car`, 10 s, five cards, 2 s each): the next card waits on the right, comes to the
  middle and leaves on the left; the dots under it say which is showing. A card's number fades while it plays.

## Images live in this repo, on purpose

A public page cannot load images from the funnel on a phone inside the tailnet (Private Network Access), so every
picture is a copy in `img/`:

- `img/cromos/caras/*.png`: player faces, 72 px, from Prórroga's image cache
  (`https://casa-server.tail9d965e.ts.net/football/img?kind=player&id=<sofascore id>`).
- `img/cromos/r6-*.jpg`, `ly-*.jpg`: cards from the R6 and Lyoko card sites on the home server, resized to 240 px
  wide. The R6 cards carry temporary art (Jaume, 2026-12-25: "es el temporal para tener algo"); copy them
  again when the art changes.
- `img/cromos/dorso.jpg`: the Magic card back from the Mazos app; `mazos-fondo.jpg`, `lyoko-fondo.jpg`: backgrounds.
- `img/og.jpg`: the link preview, a 1200 × 630 capture of the page.

## Checking a change

Serve the folder on `127.0.0.1` (`python -m http.server`), look at it at 375 px and at desktop width, and after a push
wait for the live page with a loop on a string that only the new version has (GitHub Pages takes about a minute).
