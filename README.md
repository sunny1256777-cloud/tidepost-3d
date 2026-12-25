# Tidepost (青凪 / Aonagi, Japan) — Interactive 3D Coastal Life Game

A self-contained, single-file **WebGL2** 3D coastal Japanese town & cozy life simulator set in **Aonagi (`青凪`)**. Zero external runtime dependencies or CDN fetches — the entire 3D engine, shaders, town geometry, procedural textures, embedded character textures, audio, and UI are packed into one portable `3.98 MB` `index.html`.

**Live Playable Demo:** https://tidepost-3d.vercel.app

![Tidepost title screen with green coastal train, sakura blossoms, and Mt. Fuji at sunset](./screenshots/01_title.png)

## Features
- **Open Coastal Town (`青凪 / Aonagi`)**: 19 fast-travel destinations including Rail Crossing, Sakura Street, Mugi Coffee, Ao Stationery, My Home & Kitchen Garden, Minato Market, Lookout Shrine, Red Postbox, Fishing Pier, East Beach, Blossom Park, West & East Lighthouses, Hill District, Garden Lane, and 3 Train Stations (`Aonagi`, `Westhaven`, `East Garden`).
- **Cozy Life Gameplay & Economy (`¥` Yen)**:
  - **Rideable Train & Bicycle**: Board the coastal train between 3 stations (`E`) or ride the town bicycle along the waterfront.
  - **Your Home & Kitchen Garden**: Plant and harvest tomatoes, cook recipes (`Onigiri`, `Bento`, `Milk coffee`, `Buttered toast`), and eat for energy speed boosts.
  - **Part-Time Jobs**: Work barista shifts at **Mugi Coffee** (3-order drink prep), run stock & deliveries for **Minato Market**, and talk with local residents.
  - **Ao Stationery & Red Postbox**: Design and flip customizable postcards (using built-in coastal prints or your own camera photos!), write a message, export PNGs, and mail them at the red postbox by the pier.
- **Dynamic Time & Weather**: Continuous day-night cycle (`Dawn`, `Day`, `Sunset`, `Night`) plus automatic rain showers.
- **Camera, View Modes & Photo Album**: Toggle **First-Person / Third-Person** (`V`), capture framed photos with zoom (`F`), store photos locally, and track 6 coastal memories in your Travel Journal.
- **Desktop & Mobile Ready**: Full keyboard/mouse controls (`WASD`, `E`, `V`, `I`, `M`, `P`) plus responsive touch joystick and Run toggle for mobile browsers.

## Screenshots

| Sakura Street & Townsfolk | Coastal Train Crossing |
| :---: | :---: |
| ![Sakura street](./screenshots/02_crossing_main.png) | ![Train crossing](./screenshots/03_train_crossing.png) |

| Fishing Pier & Mt. Fuji | Mugi Coffee Exterior |
| :---: | :---: |
| ![Fishing pier](./screenshots/04_fishing_pier.png) | ![Mugi Coffee](./screenshots/06_mugi_coffee.png) |

## Controls
- `WASD` / Touch Joystick: Walk · `E`: Interact (doors, train, NPCs, postbox, cat)
- `V`: Switch First-Person / Third-Person view
- `I`: Bag & Jobs · `M`: Town Map (19 quick-travel spots)
- `T`: Time & Weather · `F`: Camera mode · `P`: Pause & Settings

## Run Locally
Open `index.html` directly in any modern WebGL2 browser, or serve locally:
```bash
python -m http.server 4190
```
Then visit `http://127.0.0.1:4190/`.
