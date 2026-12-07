# Factory Sandbox

A browser-based, top-down factory automation sandbox. Simulation and saves run locally in your browser; no game server or account is required.

## Run
Open `index.html` in a modern browser, or enable GitHub Pages for this repository (Settings → Pages → Deploy from a branch → `main` / root).

## Current systems
- Procedurally generated resource fields: iron, copper, coal, stone, water and crude oil
- Mining drills and directional conveyor belts
- Splitters and inserters
- Electric furnaces and assemblers
- Recipes for iron/copper plates, gears, circuits and science packs
- First research upgrade consumes 10 science packs and increases powered production speed by 15%
- Coal generators and pole-connected electricity networks
- Chests, inventory, demolition refunds and local autosaves
- Fluid networks: powered pumps, connected pipes, 500-unit tanks, oil refining into polymer and water-fed concrete mixing
- Camera pan/zoom, quick-build hotkeys, inspector and basic research

## Interface refresh
- Dark industrial HUD with a larger central map, categorized construction menu, live tile coordinates and searchable building list\n- Responsive layout for smaller screens and clearer inventory, power, inspector and research panels

## Controls
- WASD: pan camera
- Arrow keys: move the worker
- Mouse wheel: zoom
- Left click: place selected building; click an existing building to inspect it
- Right click: demolish a building
- R: rotate placement / selected building
- 1–9, 0, - and =: select build slots 1–12
- Shift+1–5: select build slots 13–17
- Q: eyedropper on a hovered building; otherwise cancel placement
- Alt or I: toggle detailed hover information
- B: toggle the build panel; N: toggle the information panel
- Ctrl+C / Ctrl+V: copy and place a building
- Inserters can move items between belts and chests; cycle the item filter in the inspector
- Splitters alternate their output side
- Space: pause/resume
- Click the speed readout or press +: cycle simulation speed (1× / 2× / 3×)
- Export / Import: create or restore a portable JSON backup
- F: follow worker
- E: harvest a tree or a resource tile under the worker

## Fluids (first implementation)
- Water and crude-oil deposits are generated in the world and can be inspected like ore fields. Existing saves without fluid deposits receive new deposits automatically.
- Place a pump directly on a water or oil deposit, then connect it to a pipe or tank on an adjacent tile.
- Pumps require electrical power and move up to 0.8 fluid units per second.
- A pipe stores up to 12 units; a connected tank adds 500 units of storage.
- A powered refinery adjacent to the same oil network consumes 1 crude-oil unit per 4 seconds and produces 1 polymer.
- A powered concrete mixer next to a water network consumes 0.5 water and 1 stone every 2 seconds to produce 1 concrete. Feed stone from an adjacent conveyor.
- A connected pipe network can carry only one fluid type at a time. Water is used by concrete mixers; steam systems, water-fed power generation and multi-output refining are future work.

## Notes
This is an evolving prototype. Trains, advanced logistics, expanded research progression, balancing, and automated browser tests are future work. Saves are stored in browser localStorage and are local to that browser/device.

All code and placeholder visuals in this repository are original for this project; no Factorio source files or assets are included.


## Power grid simulation (phase 1)
- Synchronous grid frequency in Hz with phase angle and inertia
- Coal generators contribute rotating inertia; load imbalance moves frequency
- Low frequency slows production and can trigger a blackout
- Batteries (100 kWh / 30 kW) and supercapacitors (8 kWh / 120 kW) buffer shortfalls
- Smart breakers shed lower-priority production loads when frequency falls
- Energy state and storage charge are included in local saves

This is a simplified game simulation, not a physical-grade electrical network model. Frequency, inertia, and storage are gameplay abstractions.
