# 3D Thermal Cooking Lab

An interactive Three.js cooking simulator for exploring heat transfer, searing, and carryover cooking in a skillet.

## Run locally

This is a static HTML app. From this directory, start a local web server:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000/thermal.html](http://localhost:8000/thermal.html) in a browser. The page loads Three.js and OrbitControls from a CDN, so an internet connection is required.

## Simulator features

- 3D kitchen scene with a gas cooktop, cast-iron skillet, food, plate, and utensils.
- 7×7×7 heat-transfer simulation for each food chunk, with surface temperatures, sear, salt effects, and carryover telemetry.
- Beef, chicken, and potato presets; adjustable chunk thickness and burner heat.
- Chunk selection, adding/removing chunks, spatula interactions, and a thermal X-ray view.
- Touch controls and a compact layout for mobile screens.

## Controls

| Action | Keyboard / mouse |
| --- | --- |
| Move spatula | WASD or arrow keys |
| Flip / roll meat | Space or F / Q or E |
| Scoop or plate | P or Enter |
| Grab or put down spatula | G or Esc |
| Season with salt | K or T |
| Adjust burner heat | + or − |
| Select a chunk | Tab or 1–6 |
| Toggle thermal X-ray / controls | X / C |
| Orbit / pan / zoom camera | Drag / right-drag / scroll |

On touch screens, use the on-screen d-pad and action buttons. The controls drawer also includes camera presets, food settings, and live thermal telemetry.
