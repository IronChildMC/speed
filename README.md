# DriveSim Web — GitHub Pages

Browser adaptation of the DriveSim PSP project. The entry point is `index.html`.

## Publish it

1. Download and extract this ZIP.
2. Upload the extracted `index.html`, `fonts/` folder and `.nojekyll` file directly into the root of your GitHub repository (or into the folder configured as the Pages publishing source).
3. Commit and push.
4. In GitHub, open **Settings → Pages** and publish from the branch/folder containing `index.html`.

There is no backend, build step, Node.js or GitHub Actions workflow. The game loads Three.js as an ES module from jsDelivr, so a browser needs internet access to load that library. The bitmap font atlases are included locally in `fonts/`.

## Controls

- **A / D**: gentle steering; **← / →**: full steering
- **W** or **Space**: accelerate
- **S** or **Shift**: brake
- **X** or **H**: handbrake
- **C**: cycle chase, far chase, bumper and cockpit cameras
- **R**: reset the car
- Manual gearbox: **E / Q** or **↑ / ↓** (unless the analog-pedal control scheme is selected)
- With analog-pedal controls, **↑ / ↓** act as throttle/brake; **W / Space** and **S / Shift** always work
- **Enter**: select / pause
- **Esc**: back / pause

Touch controls are shown on touch devices.

## Ported from the PSP source

- Original 480×272 screen proportions, Spanish menu wording, menu structure, options, pause screen, four game modes and bitmap font atlases.
- Original track control points, Catmull-Rom interpolation, elevation curve, 4 m resampling, curvature calculation, kerb flags, surface classification, track query and deterministic scenery placement for bushes, poles, trees, buildings, stands and braking boards.
- Original three car definitions, including dimensions, drive layout, mass, engine torque curves, gearbox ratios, steering, tyre and aerodynamic parameters.
- `vehicle.c` physics translated to JavaScript: clutch and engine response, gearbox logic, separate front/rear wheel speeds, tyre relaxation, nonlinear tyre forces, friction circle, load transfer, ABS, traction control, ESC, tyre temperature/wear, fuel use, drag, rolling resistance, slope forces and wall collision response.
- Fixed 240 Hz physics stepping, as in `game_update`.
- Drift scoring thresholds and multiplier from `game.c`.
- AI curvature speed profiles, pure-pursuit steering, lane avoidance, race grid placement and race positions adapted from `ai.c` / `game.c`.
- Four camera views, including a cockpit overlay; options for car, colour, weather, time of day, assists, transmission, laps, opponents, difficulty, units, minimap and FPS display. Settings and best times persist in browser local storage.

## Fidelity note

This is a substantial browser port, **not a frame-for-frame identical build**. The original PSP renderer uses the PSP GU and custom rasterization; the browser version uses Three.js/WebGL. Car models, environment-prop meshes, audio, AI vehicle motion and parts of the HUD are re-created for the browser rather than rendered by the original PSP code. The AI speed profiles, target steering, lane avoidance and grid placement are ported, but the AI cars do not yet run the full player tyre/drivetrain simulation or car-to-car collision model. The player vehicle dynamics and track calculations have been ported closely from the C source, but visual parity still needs comparison against a running PSP build and further iteration.
