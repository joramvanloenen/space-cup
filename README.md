# SPACE / CUP

A small orbital ceramics game. Mine asteroids for clay and glaze minerals, jettison spent shells, refine your cargo at the station, shape pottery, fire it and sell it to upgrade your mining ship.

## Play

Open `index.html` in a modern browser. No build step, dependencies, assets or server required. For GitHub Pages, select Settings → Pages → Deploy from a branch → main / (root).

## Controls

- Click or tap an asteroid to approach and drill automatically.
- WASD / arrow keys or touch joystick: manual flight.
- Space: toggle mining (select nearest rock if no target).
- E: jettison depleted shells; R: return to the station.
- Refine cargo, select a cup, bowl or vase, then drag the profile or adjust its four sliders.
- Fire the vessel and sell the finished piece. Quality depends on the match to the dashed template.
- Buy drill and cargo upgrades at the station.

Progress, materials, finished pieces and the kiln timer are saved in browser localStorage. The asteroid field regenerates when the page loads. Reset save clears local progression.

## Prototype scope

Canvas 2D with procedural assets, responsive touch controls, renewable asteroid field, cargo constraints, refining, pottery profile editor, kiln, sales and upgrade economy. No external dependencies.
