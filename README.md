# Factory Sandbox

A private, browser-based top-down factory automation sandbox. All simulation and saves run locally in the browser; no account or game server is required.

## Run
Open `index.html` in a modern browser, or enable GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main` / root).

## Current systems
- Procedural resource fields: iron, copper, coal and stone
- Mining drills and directional conveyor belts
- Splitters, inserters, furnaces and assemblers
- Recipes for iron/copper plates, gears, circuits and science packs
- Coal generators and pole-connected electricity networks
- Chests, inventory, demolition refunds and local autosaves
- Camera pan/zoom, quick-build hotkeys, inspect panel and basic research

## Controls
- WASD / arrow keys: pan camera
- Mouse wheel: zoom
- Left click: place selected building; click an existing building to inspect it
- Right click: demolish a building
- R: rotate placement / selected building
- 1–9: select a building
- Q: cancel placement
- Space: pause/resume
- E: harvest a tree or a resource tile under the map's player marker (currently player harvesting is a simple helper)

## Notes
This is an actively evolving prototype. Balance, advanced logistics, fluid handling, research progression, and automated regression tests are planned follow-up work. Saves are stored in the browser's localStorage and are local to that browser/device.

All code and original placeholder visuals in this repository are created for this project; no Factorio source files or assets are included.
