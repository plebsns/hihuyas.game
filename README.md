# Factory Sandbox

A browser-based, top-down factory automation sandbox. Simulation and saves run locally in your browser; no game server or account is required.

## Run
Open `index.html` in a modern browser, or enable GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main` / root).

## Current systems
- Procedurally generated resource fields: iron, copper, coal and stone
- Mining drills and directional conveyor belts
- Splitters and inserters
- Electric furnaces and assemblers
- Recipes for iron/copper plates, gears, circuits and science packs
- Coal generators and pole-connected electricity networks
- Chests, inventory, demolition refunds and local autosaves
- Camera pan/zoom, quick-build hotkeys, inspector and basic research

## Interface refresh\n- Dark industrial HUD with a larger central map, categorized construction menu, live tile coordinates and searchable building list\n- Responsive layout for smaller screens and clearer inventory, power, inspector and research panels\n\n## Controls
- WASD: pan camera
- Arrow keys: move the worker
- Mouse wheel: zoom
- Left click: place selected building; click an existing building to inspect it
- Right click: demolish a building
- R: rotate placement / selected building
- 1–9: select a building
- Q: cancel placement
- Space: pause/resume
- F: follow worker
- E: harvest a tree or a resource tile under the worker

## Notes
This is an evolving prototype. More advanced logistics, fluids, trains, expanded research progression, balancing, and automated browser tests are future work. Saves are stored in browser localStorage and are local to that browser/device.

All code and placeholder visuals in this repository are original for this project; no Factorio source files or assets are included.


## Power grid simulation (phase 1)
- Synchronous grid frequency in Hz with phase angle and inertia
- Coal generators contribute rotating inertia; load imbalance moves frequency
- Low frequency slows production and can trigger a blackout
- Batteries (100 kWh / 30 kW) and supercapacitors (8 kWh / 120 kW) buffer shortfalls
- Smart breakers shed lower-priority production loads when frequency falls
- Energy state and storage charge are included in local saves

This is a simplified game simulation, not a physical-grade electrical network model. Frequency, inertia, and storage are gameplay abstractions.
