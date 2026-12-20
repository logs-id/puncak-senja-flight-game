# Puncak Senja — Sunset Peaks

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/logs-id/puncak-senja-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/logs-id/puncak-senja-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

An original dusk flight game in one self-contained `game/index.html`
(canvas + WebAudio, no network, no assets). Fly the little Senja-9 bush
plane on the evening mail run through the volcanic valley of Lembah Api:
take off from Lapangan Awal, thread the seven golden mail gates strung
between the peaks, drop mail parcels over the lit villages, ride the
crater thermals over Gunung Senja's lake, then put her down on the
Puncak Pos strip before dark. Terraced rice fields, pine forests,
villages with lit windows, a winding river, birds, clouds and a
deepening dusk — with chase and cockpit views (lit instruments,
attitude indicator, heading drum), a full HUD with altitude, speed and
heading tapes, compass, minimap, throttle, stall warning, wind, and
synthesized engine/wind/chime audio.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts   # then open http://localhost:8080
```

Controls: **W/S** throttle · **↓** pull up / **↑** push down (or
mouse-drag) · **←/→** or **A/D** bank & turn · **Q/E** rudder ·
**Space** drop parcel · **C** chase ⇄ cockpit · **P** pause ·
**H** help · **M** mute · **R** restart. Rotate at 55 kt; centre hits
on the gates, parcel deliveries and a gentle arrival all score.

## Hand-in

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and
writes `dossier.json` via `vendor/makefun-game.ts` (kit copy, unchanged).

MIT licensed.
