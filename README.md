# NZ park maps

Detailed maps of New Zealand parks for the Bushline app, which downloads them from here (Settings, Map store). `catalogue.json` lists them.
Written by `race/make_store.py` in nz-map-maker: don't edit anything here by hand, except `services.json`.
Phones look at that file once a day: `false` stops the app using OpenStreetMap's place search or walking routes, should OpenStreetMap ask.

**Test maps.** Nobody has checked them on the ground, and they don't show where you are allowed to walk or drive.

| Map | Made from |
| --- | --- |
| Arthur's Pass, Arthur's Pass village, Canterbury | LINZ, West Coast Regional Council and Environment Canterbury, CC BY 4.0; © OpenStreetMap contributors, ODbL (paths) |
| Barge Park, Whangārei, Northland | LINZ, Northland Regional Council and NIWA, CC BY 4.0; © OpenStreetMap contributors, ODbL (paths) |
| Mount Holdsworth, Tararua Range, Wellington and Wairarapa | LINZ and Greater Wellington Regional Council, CC BY 4.0; © OpenStreetMap contributors, ODbL (paths) |
| Parihaka, Whangārei, Northland | LINZ, Northland Regional Council and NIWA, CC BY 4.0; © OpenStreetMap contributors, ODbL (paths) |
| Pouto Dunes, Pouto Peninsula, Northland | LINZ, Regional Software Holdings Limited and NIWA, CC BY 4.0 |
| Pouto Forest, Pouto Peninsula, Northland | LINZ, Regional Software Holdings Limited and NIWA, CC BY 4.0 |
| Rangiwahia, Ruahine Range, Manawatū-Whanganui | LINZ, Horizons Regional Council, Regional Software Holdings Limited and Manawatū-Whanganui LASS, CC BY 4.0; © OpenStreetMap contributors, ODbL (paths) |
| Whangārei Heads, Whangārei, Northland | LINZ, Regional Software Holdings Limited and NIWA, CC BY 4.0; © OpenStreetMap contributors, ODbL (paths) |

- `*-paths.pmtiles` are © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, under the
  [Open Database Licence](https://opendatacommons.org/licenses/odbl/1-0/).
- The other maps contain data sourced from the [LINZ Data Service](https://data.linz.govt.nz) and licensed for re-use under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by the organisations named for each map. It has been changed: features were traced from the
  laser scans and photos, joined and simplified, and combined with LINZ's Topo50 map and building outlines. None of them endorses these maps.
- NIWA is the National Institute of Water and Atmospheric Research. LASS is Local Authority Shared Services.
- Some tracks were placed by models trained partly on OpenStreetMap data.
