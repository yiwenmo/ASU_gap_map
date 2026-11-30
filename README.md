# ASU Gap Map

You have a gap between two classes. Gap Map lists the events on ASU's Tempe campus you can walk to in that gap and still make your next class, with coffee and food on the way.

- **Try it:** https://yiwenmo.github.io/ASU_gap_map/web/gap.html
- **About the project:** https://yiwenmo.github.io/ASU_gap_map/

Python scripts do the heavy work ahead of time (events, buildings, walking times) and save plain files. The page reads those files and does everything else in the browser, so there is no server code.

## Run it on your computer

The pages load data files, so open them through a local server, not by double-clicking:

```
python3 -m http.server
```

Then open http://localhost:8000/web/gap.html

## Pages

| Page | What it is |
| --- | --- |
| `web/gap.html` | **The app.** Enter where you are, your next class and when it starts; it lists the events you can make. |
| `web/about.html` | The project page for visitors. `index.html` opens it, so it is the first page on GitHub Pages. |
| `web/asu_events_map.html` | The first map: all events, with search and filters. |
| `web/qa_walk.html` | For developers: click two buildings to check the walking time and where each walk starts. |

## Folders

| Folder | What's in it |
| --- | --- |
| `web/` | The pages and their JavaScript, CSS and screenshots. |
| `data/` | The files the pages read: events, buildings, walking times, coffee and food places. Made by the scripts. |
| `data/source/` | Inputs kept by hand or saved once (ASU entrances and outlines, the dining list and hours, Cade's OpenStreetMap places). The scripts read them; the pages never do. |
| `pipeline/` | The Python scripts that build `data/`. |
| `asu_events_output/` | The full event download: CSV, GeoJSON (opens in QGIS or ArcGIS) and the geocoding cache. |
| `docs/` | Project plan, architecture diagrams, data sources, data contract, team conventions, wireframe. |

## Rebuild the data

Set up Python once:

```
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

On Windows, use `.venv\Scripts\` instead of `.venv/bin/`, for example `.venv\Scripts\python test_WebGIS.py`.

Then run the scripts in this order with `.venv/bin/python <script>`. Each one reads what the earlier ones wrote. **To refresh only the events (the usual case), run steps 2 and 3.**

| Step | Script | Makes |
| --- | --- | --- |
| 1 | `pipeline/buildings.py` | `data/buildings.geojson`: Tempe buildings with their ASU code |
| 2 | `test_WebGIS.py` | `data/events_data.js` and `asu_events_output/`: events, geocoded |
| 3 | `pipeline/match_events.py` | `data/event_buildings.csv`: which building each event is in |
| 4 | `pipeline/entrances.py` | `data/building_entrances.json`: where a walk starts at each building |
| 5 | `pipeline/network.py` | `data/walk_matrix.json`: walking seconds between every pair of buildings |
| 6 | `pipeline/match_pois.py` | `data/pois.geojson`: coffee and food places with building and hours |

## Good to know

- Step 2 keeps only upcoming events and overwrites the files, so past days drop out (git keeps the old versions).
- To refresh ASU's entrance points or building outlines, run `pipeline/asu_entrances.py` and `pipeline/asu_outlines.py` before step 4.
- Don't edit `data/pois.geojson` by hand. Change the files in `data/source/` and rerun step 6.
- If the OpenStreetMap download in step 5 fails with an SSL error (macOS system Python 3.9), make the venv with a newer Python.
- Edit the pages in `web/` directly; no script copies or overwrites them.
- Add an entry to `CHANGELOG.md` (newest at the bottom) when you finish something.
