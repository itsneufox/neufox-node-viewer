# neufox's Node Viewer

English | [Português (Brasil)](README.pt-BR.md)

[![License](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

Interactive map viewer for GTA San Andreas path nodes. Click any node to see its connections to adjacent nodes.

Live at <https://nodes.itsneufox.xyz>.

## Features

- Every vehicle and ped node from the SA `NODES*.DAT` files on the San Andreas map
- Click a node to see its info and the nodes it connects to
- Filter by node type, area, Z range and vehicle flags
- Available in English and Português (Brasil): it follows your browser language, and the **EN / PT** picker in the top bar switches it

## Installation

It's a static page, so there's nothing to install. Use the live site, or serve it locally with Python 3:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

The node data (`data/nodes.json`) is already in the repo. To regenerate it from your own `NODES0.DAT`–`NODES63.DAT`, point `NODES_DIR` at the top of `extract.py` to the folder they're in, then run:

```bash
python3 extract.py
```

## Usage

### What are path nodes?

GTA SA uses a system of 64 `NODES*.DAT` files (one per 750×750 unit sector) to define where vehicles and pedestrians can drive/walk. Each node is a point in 3D space; connections between nodes form the road/path network the game uses for navigation.

This viewer lets you explore that network visually, useful for understanding how NPC routing works, debugging NPC paths on your server, or just curiosity.

### Node colors (vehicle)

| Color | Type |
|-------|------|
| Green | Regular road |
| Blue | Highway |
| Red | Emergency vehicles only |
| Cyan | Boat / water |
| Yellow | Parking |
| Purple | Ped path |

### Data

Node data extracted from the SA `NODES0.DAT`–`NODES63.DAT` files using `extract.py`. Format documented at [GTAMods Wiki – Paths (GTA SA)](https://gtamods.com/wiki/Paths_(GTA_SA)).

### File format

Each node file has a 20-byte header, followed by vehicle nodes, ped nodes, navi nodes, and a links table. Coordinates are stored as signed 16-bit integers divided by 8 to get world units.

## Contributing

### Releasing

Bump the `?v=` number on the `style.css`, `i18n.js` and `app.js` links in `index.html` whenever those files change: browsers keep scripts cached for hours, and the version makes them fetch the new ones.

## License

This project is licensed under the GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
