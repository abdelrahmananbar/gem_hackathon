# Bastet: GEM Journey

A hackathon prototype of a visitor app for the Grand Egyptian Museum (GEM) in Giza. It plans a personal route through the museum, guides the visitor on a live 3D map of the building, and turns the visit into a team game. It works in Arabic and English.

Built by a team at a hackathon in December 2026. It is a prototype: everything runs in the browser, with no server.

![The GEM Journey start screen beside the app on a phone](docs/screenshots/i_desk.png)

## What it does

- **Plans a visit.** The visitor answers a few questions (how long they have, accessibility needs, language, the kind of visit they like) and gets a suggested route. The visitor can also link an AI assistant (ChatGPT, Claude or Gemini) to shape the plan. In this prototype the planning and the account linking are simulated in the browser.
- **Shows a live 3D map.** A three.js model of the museum shows the main zones (Grand Hall and Plaza, Grand Staircase, Main Galleries, Tutankhamun) and highlights the route, the next stop and nearby services. The main attractions are hand-built 3D models: the Colossus of Ramesses II, the Hanging Obelisk, Khufu's solar boat, the golden mask and others. An AR map mode demonstrates on-site navigation.

  | Turn-by-turn route on the 3D map | The Colossus of Ramesses II |
  |---|---|
  | ![A route drawn on the 3D map with step-by-step directions](docs/screenshots/o_nav.png) | ![The Grand Hall with the Colossus of Ramesses II and its details](docs/screenshots/s_ram.png) |

- **Makes the visit a game.** Visitors play as a team. They scan artefacts, answer quick check-in questions, open chests, race a rival team to the next stop and wake the Golden Relic.
- **Remembers the visit.** Afterwards, "My GEM Journey" shows what the visitor uncovered, as an album that can be printed at the Plaza, with suggestions for the next visit. Progress is kept in the browser's local storage.

## Run it

It is a static page, so serve the folder over HTTP and open it in a browser:

```sh
cd gem-journey
python -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` by double-clicking mostly works, but real 3D scans (see below) only load over HTTP. `index-map-only.html` opens straight to the 3D map.

### Using real 3D scans

The hand-built models can be replaced by photogrammetry scans in `.glb` format. Put a scan in `gem-journey/models/` with one of the names listed in [`models/README.txt`](gem-journey/models/README.txt) (for example `ramesses.glb`) and add its name to `models/manifest.json`. The app scales the scan and puts it in place. Check that the scan's licence allows reuse, and credit its author.

## What's in the repository

| Path | Contents |
|---|---|
| `gem-journey/index.html` | The app: one HTML file with its own CSS and JavaScript; three.js loads from a CDN |
| `gem-journey/index-map-only.html` | Just the 3D map |
| `gem-journey/img/`, `gem-journey/video/` | Images and short AR demo clips used by the app |
| `gem-journey/models/` | Where optional 3D scans go |
| `BESTAT_wireframes.html` | Mobile wireframes of the app's screens |
| `docs/screenshots/` | Screenshots of the app's screens |
| `gem_maps/GEM_reference_notes.md` | Research for the 3D model: building facts, dimensions and their sources |
| `masterplan from brochure/` | Photos of the museum's master plan from its brochure |

The 3D model follows the published plans of the building: a chamfered triangle of about 190 m by 210 m, with galleries that fan out towards the pyramids. [`gem_maps/GEM_reference_notes.md`](gem_maps/GEM_reference_notes.md) lists the facts and their sources.

## Built with

HTML, CSS and JavaScript with no build step, and [three.js](https://threejs.org/) for the 3D map.
