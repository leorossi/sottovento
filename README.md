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
| `C` | Switch between the stern camera and the fixed camera (3D view) |
| `Space` | Pause / resume |
| `R` | Restart |
| `Esc` | Cancel placing a buoy |

The view fills the window, and the rudder, sheets and wind also have sliders overlaid on it. Click the wind or destination panel header to fold it away.

### Rudder

While the boat moves forward, the bow turns to the **same side as the blade**: blade to port, boat turns to port. A real tiller moves the opposite way. The rudder needs water flowing past it, so it does little when the boat is stopped, and its effect reverses when the boat drifts backwards.

### Sheets

A sheet only limits **how far the sail can open**, from 0° (fully in) to 85° (fully out). The wind decides which side the sail is on.

- **Close to the wind:** sheet in.
- **Reaching and running:** ease out.
- **Tacking:** the sails cross to the new side by themselves. Build up speed first, and straighten the rudder just before you reach the new course.
- **Gybing:** the boom swings across suddenly. Sheet in before it does.

The label next to each sheet shows whether the sail is trimmed well (*In regola*), too tight (*Troppo cazzata*), too loose (*Troppo lasca*) or luffing (*Fileggia*).

### Telltales

Both sails carry telltales (*filetti*), red on the port side and green on the starboard side. You can see them on the 3D sails and, in miniature, under each sheet slider:

- **Both streaming aft:** the sail is working well.
- **Windward one lifting:** the sail is too loose, or you are pointing too high. Sheet in or bear away.
- **Leeward one dropping:** the flow has separated. Ease out or head up.

On a run the leeward telltales always drop, so ignore them there. In strong wind it is normal for the windward ones to lift a little.

### Heel and capsizing

Wind also pushes the sails sideways and heels the boat. The crew hikes out automatically, but in strong wind that is not enough. Watch the heel indicator (*Sbandamento*), at the top centre on wide screens and above the sail controls on narrow ones:

- **Orange, from 22°:** ease the sheet or head up towards the wind.
- **Red, from 32°:** ease the sheet right away.
- **Past 70°:** the boat capsizes. Choose *Raddrizza la barca* to right it and carry on with the sheets eased, or *Ricomincia* to restart.

In strong wind the best trim is looser than usual. *In regola* already takes into account how much the crew can hold.

### 3D view

The game starts in 3D. Press **2D** to switch to the top-down view, where you can also scroll to zoom.

The camera follows the boat from astern. Press `C` or the camera button to fix its direction, so you can watch the boat turn, and again to go back to the stern. With either camera, drag to orbit, scroll to zoom and double-click to return behind the boat.

In both views a pink line marks the whole path you have sailed since the last restart.

### Rocks and other boats

Rocks are scattered between you and the buoy, and four other boats sail across your path. Turn either off with *Scogli* and *Barche* in the destination panel. `R` keeps the rocks where they are, and *Nuova boa* moves them.

A warning appears when you are on a collision course, and the hint at the bottom suggests what to do. After a collision you can restart, or carry on from open water a little earlier on your path.

The other boats follow the right-of-way rules for sailing vessels, and expect you to do the same:

1. A boat overtaking another keeps clear.
2. On opposite tacks, the boat with the wind from port keeps clear.
3. On the same tack, the windward boat keeps clear.

### Wind and buoys

- **Direzione / Intensità:** set where the wind comes from and how strong it is.
- **Casuale:** pick a random wind.
- **Variabile:** add shifts and gusts.
- **Posiziona boa:** click on the water to place the buoy. This switches to the 2D view until the buoy is placed.
- **Nuova boa:** restart with a buoy in a random place.
- **1×:** run the simulation at 1×, 2× or 4× speed.

## Reading the instruments

- **Prua** is where the bow points. **Rotta** is where the boat is actually going. The gap between them is leeway.
- **Vento reale** is the true wind. **Vento apparente** is the wind felt on board, which combines the true wind with the boat's own movement. Trim to the apparent wind.

## About the model

The simulation covers apparent wind, sail lift and drag, hull and centreboard resistance, leeway, heel, capsizing and rudder response. Waves are visual only, and there is no current. It is a learning aid, not a substitute for time on the water.

## Credits

3D rendering uses [Three.js](https://threejs.org/), under the licence in `vendor/THREE-LICENSE.txt`.
