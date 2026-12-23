# Sottovento

A small browser game for practising the basics of sailing: steering, sail trim, tacking, gybing and working upwind to a buoy. The interface is in Italian.

**Play it:** https://leorossi.github.io/sottovento/

There is nothing to install or build. To run it locally, clone the repository and open `index.html` in a browser. It works offline: Three.js is bundled in `vendor/`.

## Goal

Pick a boat, then sail to the orange buoy. The first buoy lies directly upwind, so you cannot point straight at it: sail about 45° off the wind and tack your way up.

| Boat | Sails | Character |
| --- | --- | --- |
| Deriva a due vele | Mainsail and jib | Heavier, more stable, slower to react |
| Laser | Mainsail only | Lighter and quicker to turn, planes off the wind, capsizes sooner |

To change boat, reload the page.

## Controls

| Key | Action |
| --- | --- |
| `←` / `→` | Move the rudder blade to port / starboard |
| `↑` or `↓` | Centre the rudder |
| `A` / `D` | Sheet the mainsail in / ease it out |
| `S` | Sheet the mainsail fully in |
| `Q` / `E` | Sheet the jib in / ease it out (two-sail boat only) |
| `W` | Sheet the jib fully in (two-sail boat only) |
| `Space` | Pause / resume |
| `R` | Restart |
| `Esc` | Cancel placing a buoy |

The rudder, the sheets and the wind also have sliders in the side panel.

### Rudder

While the boat moves forward, the bow turns to the **same side as the blade**: blade to port, boat turns to port. A real tiller moves the opposite way. The rudder needs water flowing past it, so it does little when the boat is stopped, and its effect reverses when the boat drifts backwards.

### Sheets

A sheet only limits **how far the sail can open**, from 0° (fully in) to 85° (fully out). The wind decides which side the sail is on.

- **Close to the wind:** sheet in.
- **Reaching and running:** ease out.
- **Tacking:** the sails cross to the new side by themselves. Build up speed first, and straighten the rudder just before you reach the new course.
- **Gybing:** the boom swings across suddenly. Sheet in before it does.

The label next to each sheet shows whether the sail is trimmed well (*In regola*), too tight (*Troppo cazzata*), too loose (*Troppo lasca*) or luffing (*Fileggia*).

### Heel and capsizing

Wind also pushes the sails sideways and heels the boat. The crew hikes out automatically, but in strong wind that is not enough. Watch the heel indicator (*Sbandamento*) at the top left:

- **Orange, from 22°:** ease the sheet or head up towards the wind.
- **Red, from 32°:** ease the sheet right away.
- **Past 70°:** the boat capsizes. Choose *Raddrizza la barca* to right it and carry on with the sheets eased, or *Ricomincia* to restart.

In strong wind the best trim is looser than usual. *In regola* already takes into account how much the crew can hold.

### 3D view

Press **Vista 3D** to switch views. Drag to orbit, scroll to zoom and double-click to reset the camera.

In both views a pink line marks the whole path you have sailed since the last restart.

### Wind and buoys

- **Direzione / Intensità:** set where the wind comes from and how strong it is.
- **Casuale:** pick a random wind.
- **Variabile:** add shifts and gusts.
- **Posiziona boa:** click on the water to place the buoy.
- **Nuova boa:** restart with a buoy in a random place.
- **1×:** run the simulation at 1×, 2× or 4× speed.

## Reading the instruments

- **Prua** is where the bow points. **Rotta** is where the boat is actually going. The gap between them is leeway.
- **Vento reale** is the true wind. **Vento apparente** is the wind felt on board, which combines the true wind with the boat's own movement. Trim to the apparent wind.

## About the model

The simulation covers apparent wind, sail lift and drag, hull and centreboard resistance, leeway, heel, capsizing and rudder response. Waves are visual only, and there is no current. It is a learning aid, not a substitute for time on the water.

## Credits

3D rendering uses [Three.js](https://threejs.org/), under the licence in `vendor/THREE-LICENSE.txt`.
