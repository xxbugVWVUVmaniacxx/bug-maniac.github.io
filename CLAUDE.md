# Descent — bug-maniac.github.io

An endless neon spiderweb tunnel the visitor spirals down. Personal landing page for GitHub user `xxbugVWVUVmaniacxx`.

- Live: https://xxbugvwvuvmaniacxx.github.io/bug-maniac.github.io/ (GitHub Pages, deploys from `main`, root)
- Linked from the profile README in `xxbugVWVUVmaniacxx/xxbugVWVUVmaniacxx` (banner image + "descend" link)
- Everything is one self-contained `index.html`: inline CSS and JS, no build step, no libraries. Only outside request: Google Fonts (Chakra Petch, Inter).

## How it works

- **One web, baked once.** A single orb web (frame threads, radii, capture spiral, torn hub) is generated once from a fixed seed in `makeWeb()`, then baked into three glowing textures (cyan, magenta, violet) in `bake()`. Every layer reuses those textures.
- **Three stacked canvases, drawn every frame.** `#c` (2D): void, glow, room, anchors, dew, dust. `#g` (WebGL 2): the web layers, one textured square each, mipmapped so far webs don't shimmer; it keeps alpha at 0, so the browser adds it over `#c` like the 2D `'lighter'` mode. `#fx` (2D): fly and spider on top, so their dark halos cover the silk. No WebGL 2 or a lost context falls back to drawing the layers on `#c`. Canvas 2D `drawImage` caused visible stutter on the webs; keep them in WebGL.
- **Endless tunnel.** 18 layers spaced `GAP` apart. When a layer passes the camera it jumps to the back; fog fades the far end to black so the jump never shows. Each layer's twist and colour come from its position index, so the loop has no seam.
- **Speed model.** The page does not scroll. Wheel, touch and arrow keys add `boost`; speed eases toward `VMIN × dir + boost`. Boost bleeds away fast (strong braking). The cruise keeps the direction of the last scroll (`dir`), so scrolling up and stopping keeps drifting up, counter-clockwise.
- **Corkscrew.** The tunnel axis is straight and its far end stays fixed at screen centre; the camera orbits the axis (`ORB`, `ORBW`), so near webs swing around the viewer.
- **Panel.** Top left: handle, then icon tabs (hammer = building, $ = money, pen = writing, notes = music, envelope = contact), each showing a short list of links. Appears after a short dive, then stays.

## Tuned defaults (keep unless asked)

| Name | Value | Meaning |
|---|---|---|
| `VMIN` | 0.045 | cruise speed |
| `PUSH` | 1 | how much a scroll adds |
| `BOOST_MAX` | 3.6 | top speed |
| `BOOST_DECAY` | 0.42 | braking (lower = stronger) |
| `EASE_UP` / `EASE_DOWN` | 0.22 / 0.32 | speed-up and slow-down easing |
| `TWIST` | 0.21 | rotation offset between webs |
| `SPIN` | 0.38 | spin while moving |
| `ORB` / `ORBW` | 0.16 / 0.9 | corkscrew size / tightness |
| `NL` / `GAP` | 18 / 0.55 | layer count / spacing |

## Easter eggs

- **Fly** — every 20–50 s an acid-lime glitchy fly sticks to a nearby web (never under the panel), with a "Known issue · won't fix" tag. Click opens a fake bug report: "There is a spider in production #404".
- **Spider's room** — dive past depth 32 (about 8–10 s of hard scrolling). Input locks, the tunnel ends at a neon living room; a spider in a bathrobe turns, eight eyes light, says "it's 2am. what." then "out." and ejects you. Toast: "Achievement unlocked: woke the neighbor".
- **Tuning panel** — scroll back a little and a red spider appears ("Tune me"). Click opens sliders in the top right for all the defaults above. Values persist in that browser only; "Copy values" gives text to paste into chat.

## Design rules

- Neon on near-black void. Silk is cyan, magenta and violet only. Lime is reserved for the fly, red for the tuning spider.
- Everything drawn in the same three-pass neon glow (see `neon()`); new art should match it.
- Panel stays minimal: handle, icons, lists of links with a couple of words each. No taglines, slogans or filler.
- Icons are simple hand-drawn line SVGs, no brand logos or emoji.
- Respect `prefers-reduced-motion`: static view, no eggs.

## Open items

- Content needed: money, writing, music and contact tabs (currently placeholders).
- Optional: rename the repo to `xxbugVWVUVmaniacxx.github.io` for the short address, then update the profile README link.

## Working on it

- Committing to `main` publishes the live site. Preview changes first (an artifact copy in Claude works well), then commit.
- Commits follow Conventional Commits 1.0.0: `type(scope): description`, subject under 72 characters, lowercase, no trailing period.
- Batch several changes per request. Use the tuning panel to find the feel, then paste the copied values.
- Only screenshot-check visual changes; number tweaks don't need it.
