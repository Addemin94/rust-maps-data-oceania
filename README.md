# rust-maps-data-oceania

Prebuilt map data of **Australia, New Zealand and the Pacific islands** for **rust-maps**, a compact OpenStreetMap backend (reverse and
forward geocoding, routing, road snapping, map matching) meant to serve a whole region, and one
day the planet, from a Raspberry Pi.

One of the data repos of the hub [`Addemin94/rust-maps-data`](https://github.com/Addemin94/rust-maps-data),
which lists them in its `index.json` and holds the binaries, the shared pipeline (scripts and
reusable workflows, documented in its `pipeline/README.md`) and the planet diffs.

| What | Where |
|---|---|
| **Map data** (ODbL) | releases `data-YYYY-MM-DD-r<run>` (daily anchors), one set of files per region |
| **`latest.json`**, `graph/` | on `main`: the newest build of every region and the patch graph; read by `rust-maps fetch` / `update` through the hub's index |
| **This repo's pipeline** | `pipeline/regions.json` (the regions, `data_repo`, `hub_repo`), `pipeline/polys/`, and `.github/workflows/build-maps.yml`, `schedule.yml` (daily, 18:00 UTC) and `bases.yml`, calling the hub's at a pinned commit |

**Regions** (26), all from openstreetmap.fr:
- **25 from their own osm.fr extract:** `american-samoa`, `australia`, `cook-islands`, `fiji-east`, `fiji-west`, `french-polynesia`, `guam`, `kiribati-east`, `kiribati-west`, `marshall-islands`, `micronesia`, `nauru`, `new-caledonia`, `niue`, `northern-mariana-islands`, `palau`, `papua-new-guinea`, `pitcairn`, `samoa`, `solomon-islands`, `tokelau`, `tonga`, `tuvalu`, `vanuatu`, `wallis-and-futuna`.
- **1 cut from osm.fr's oceania extract** (no extract of their own; `bases.yml`, polygon in `pipeline/polys/`): `new-zealand`. `new-zealand` is the main islands and Stewart Island (a rectangle; the Chatham Islands, east of the 180th meridian, are not included yet).

## Licence

The map data is © OpenStreetMap contributors, available under the Open Database License (ODbL
1.0); see [`LICENSE-DATA`](LICENSE-DATA).
