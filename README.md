# Renault Clio Sport 182 — FH04 FDC

A running log of my 2004 Clio Sport 182 in Black (BG 267): what I've done to it, what's left to do and what it's cost. Bought 5 Dec 2026 from Dereham, Norwich, for £2,650 at 111,191 miles.

Live page: GitHub Pages (`main` / root).

## How it works

The site is a single static page with no build step.

| File | What it is |
|---|---|
| `index.html` | The page. It reads `data.json` and renders everything from it. |
| `data.json` | All the content: car details, photos, to-do lists, parts notes, the update log and costs. |
| `photos/` | Car photos referenced from `data.json`. |

## Updating it

Everything is edited in `data.json`; you never need to touch `index.html`.

**Log an update** (newest first is handled automatically):
```json
{ "date": "2026-12-20", "text": "Cam & aux belt done." }
```

**Tick off a to-do:** change `"done": false` to `"done": true`.

**Add a cost** (the total is added up on the page):
```json
{ "date": "2026-12-20", "item": "Cambelt kit + water pump", "cost": 185.50 }
```

**Add a parts note** (bolt sizes, part numbers, torque figures):
```json
{ "topic": "Engine mount bolts", "note": "M10 x 50mm" }
```

**Add a photo:** put the file in `photos/`, then add it to `photos` in `data.json`:
```json
{ "src": "photos/calipers-done.jpg", "caption": "Calipers painted" }
```

## To-do

The current list lives in `data.json` and shows on the page with progress bars.

- **Mechanical:** cam & aux belt, brake switch, gear shifter
- **Body & interior:** exhaust mounts, headlights, driver's window & doorcard, boot pistons, rear bumper, passenger side corner, stone chips, calipers, deep clean, leather seats
- **Upgrades:** Cup spoiler, Recaro Trendline seats
- **Nice to have:** OEM airbox & new filter, OEM headunit, new front grille, KAM Racing front road brake kit, Pure Motorsport stub axle spacer kit, Xcarlink Bluetooth interface, engine mounts
