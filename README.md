# GPX Path Optimizer

A single-file HTML tool that takes a list of GPS coordinates and finds the shortest visiting order using a nearest-neighbor algorithm, then displays the result on an interactive map.

## Usage

Open `path-optimizer.html` directly in any modern browser — no server or build step required.

## Input Formats

**CSV with header:**
```
lat,lon,name
25.0478,121.5318,台北車站
25.0330,121.5654,松山機場
```

**CSV (coordinates only):**
```
25.0478,121.5318
25.0330,121.5654
```

**JSON array of objects:**
```json
[{"lat": 25.04, "lon": 121.53, "name": "A"}]
```

**JSON array of arrays:**
```json
[[25.04, 121.53], [25.03, 121.56]]
```

Supported field names: `lat`/`latitude`, `lon`/`lng`/`longitude`, `name`, `ele`/`elevation`.

## Features

- Nearest-neighbor path optimization across all possible starting points
- Interactive map via Leaflet + OpenStreetMap
- Export result as CSV, JSON, or GPX
- Keyboard shortcut: `Ctrl+Enter` / `Cmd+Enter` to run

## Dependencies

All loaded from CDN at runtime — no installation needed.

- [Leaflet 1.9.4](https://leafletjs.com/)
