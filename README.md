<p align="center"><img src="assets/icon-512.png" alt="Colour Split" width="128"></p>

# Colour Split for OrcaSlicer

**No AMS? No problem. Split it, print it, stack it.**

Split a model **by colour** into separate, closed, printable parts, right inside OrcaSlicer. A **Colour Split** tab sits
next to *Prepare* and *Preview*: it reads the model (and its colour paint) from your plate, lets you cut it up, and
puts the result back on the plate with each part on the right filament.

Made for multi-colour 3D printing only. Dark UI, teal accent. Free for personal and other non-commercial use.

## What you can do

- **Split by colour:** click a colour (or a region on the model) and it is cut off along the colour border and capped,
  so every part is a closed solid. Cut methods: *Soap film*, *CDT boundary*, *Winding fill*, *Projected normal*
  (extend the colour inward), *Flat sheet*, *Centroid cap*.
- **Patch or Interlocking:** with *Interlocking* the colour is extended into the body and a clearance gap is left, so the
  parts can be printed separately and still fit. A live preview shows what is extended.
- **Connectors:** pegs and sockets between the colour parts and on plane cuts (round, triangular or square; size as a
  percentage of the cut face; length and tolerance).
- **Manual cut:** up to six planes at once, with optional connectors. **Fit to printer** cuts an oversized model to the bed
  (about 25 printer presets or a custom size).
- **Made for printing:** **Auto-orient** lays each part on the flattest face that can really rest on the bed, with the least
  overhang. **Cut a flat base** shaves a thin layer off so a curved part sits flat. Overhang overlay, volume, weight and
  cost estimates.
- **Also:** paint, size and position, mirror, repair, simplify, smooth colour borders with a live slider, camera presets
  (Front, Back, Left, Right, Top, Bottom, Iso), perspective / orthographic, wireframe, X-ray, always-on colour border lines.
- **Files:** it also opens 3MF (with Bambu / Orca paint), OBJ + MTL and binary STL directly, and works as a normal web
  app outside Orca.

## Requirements

- OrcaSlicer **2.5.x** with the plugin system (tested on 2.5.2).
- **Windows 64-bit.** The plugin file name must end with the OS and architecture, and *Send to Orca* uses a Win32 call.

## Install

1. Download [`plugin/colour_split_win_x86_64.py`](plugin/colour_split_win_x86_64.py).
2. In Orca: **Plugins → Install local plugin**, pick the file, accept the dialog.
3. Close Orca completely and start it again (an old instance of a reinstalled plugin stays in memory).
4. A **Colour Split** tab appears next to *Prepare* / *Preview*.

## Use

1. In Orca, put the model on the plate. Paint it with the colour tool if you want to split by colours.
2. Open the **Colour Split** tab and press **Load from Orca plate**. The colours come with it.
3. Click a colour swatch (or a region on the model) to split it off. Use *Auto-orient* if you want the parts laid flat.
4. Press **Send to Orca**. Orca asks how to open the file:
   - **Open as project:** replaces the plate with the result.
   - **Import geometry only:** adds the parts to the current plate.

**Colours and filaments.** Each part becomes one object with its own filament, and triangles of another colour inside a
part are written as slicer paint. Colours are matched by hex value to the filaments of the project you loaded, so the
filament numbers stay the same. A colour that is not a filament of the project gets the next free number and the tab
tells you to add that filament in Orca.

## What it touches (no network)

- **Network:** none. There is no request code in the plugin or in the page, and every library is bundled (no CDN), so it
  works offline.
- **Files:** only the plugin's own data folder, `%APPDATA%\OrcaSlicer\orca_plugins\plugin_data\colour_split_win_x86_64\`.
  It writes the 3MF it hands to Orca there, a short-lived copy of your project when loading the plate, and a small
  `cs_debug.log`. Files older than an hour are removed. It declares no extra permissions.
- **Orca:** it asks Orca for a copy of the open project (`export_3mf_copy`) and hands the result to the running Orca the
  same way a second launch of Orca does (a `WM_COPYDATA` message to its main window).
- **Resources:** the tab is a web view with WebGL; everything runs on one thread, so very large models (hundreds of
  thousands of triangles) are slow.

## Limits

- **Windows only**, and *Send to Orca* depends on how Orca opens files from a second launch, which is not a documented
  plugin API. A future Orca release may change it; the file is also kept in the data folder so you can open it with
  *File → Import*.
- Loading from the plate currently merges all objects into one model; choosing a single object is not done yet.
- Where three or more colours meet along one curve, the parts are closed but do not tile exactly (a few percent of volume).
- Slicer paint is stored per triangle, so colour borders are jagged at triangle size; use *Smooth boundary*.
- Pegs need a region of about 2 mm radius plus walls, and enough body thickness behind it.
- Only tested with OrcaSlicer 2.5.2 on Windows 11.

## Source

The source code of the app is **not public**: it lives in a private repository,
[`0xpraet0rian/colorsplit`](https://github.com/0xpraet0rian/colorsplit). This repository contains the built plugin. The
whole app is embedded in the `.py` file as a compressed, minified page, so the plugin is a single file that works offline.
Bug reports and ideas are welcome here as issues.

## Credits

- The idea of handing a file to the running Orca like a second launch comes from
  [Mesh Splitter](https://github.com/d-carrigg/mesh-splitter) by d-carrigg (MIT), a different plugin that splits a mesh by
  its creases. The mechanism was checked against OrcaSlicer's `InstanceCheck.cpp`.
- Bundled libraries (three.js, fflate, earcut, tess2): see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- Not affiliated with OrcaSlicer, Bambu Lab or Elegoo.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE): free to use, copy and modify for personal and other non-commercial
purposes. No selling and no commercial use.
