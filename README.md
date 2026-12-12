<p align="center"><img src="assets/icon-512.png" alt="Colour Split" width="128"></p>

# Colour Split for OrcaSlicer

**No AMS? No problem. Split it, print it, stack it.**

Split a model **by colour** into separate, closed, printable parts, right inside OrcaSlicer. A **Colour Split** tab sits
next to *Prepare* and *Preview*: it reads the model (and its colour paint) from your plate, lets you cut it up, and
puts the result back on the plate with each part on the right filament.

Made for multi-colour 3D printing only. Dark UI, teal accent. Free for personal and other non-commercial use.

**Current version: 0.1.1.**

## What you can do

- **Select, then split.** Click regions on the model (or colour swatches) to select them. Nothing is cut until you press
  **Split selected** (a button at the bottom-left of the view, or the space bar).
- **Patch or Interlocking.** Pick one of two cut methods:
  - **Patch:** a plain cut along the colour border. Methods: *Soap film*, *CDT boundary*, *Winding fill*, *Flat sheet*,
    *Centroid cap*. The colours are cut one after the other, smallest first, each from what the previous cuts left, so the
    parts tile the original exactly, even where three colours meet.
  - **Interlocking:** the colour is extended into the body as a plug, with a matching pocket and a clearance gap, so the
    parts print separately and still fit. Options: depth, taper, flat back, gap, and a **live preview** that follows the
    sliders as you drag them.
- **Interlocking in detail.**
  - The plug always goes from what you selected into the rest; between two selected regions the smaller one is the plug.
  - The inner face of each plug can be one flat plane (*Flat back*), so the piece lies flat on the bed.
  - The extension never breaks through the far wall of the body, and plugs of different borders are shortened so they
    never cross each other (the preview says so).
  - A **negative** extension makes a **raised relief**: the body keeps its shape and each coloured patch becomes a block
    standing that many mm above the surface.
- **Connectors.** Pegs and sockets between the colour parts and on plane cuts (round, triangular or square; size as a
  percentage of the cut face; length and tolerance). **Loose pins** give sockets in both parts and a separate dowel that
  prints flat on its own.
- **Clean borders.** *Smooth colour borders before splitting* rounds off jagged paint borders. Tiny paint specks are
  absorbed instead of becoming zero-volume parts. A long wavy border that does not flatten cleanly is cut along a better
  direction instead of producing flaps.
- **Manual cut:** up to six planes at once, with optional connectors. **Fit to printer** cuts an oversized model to the bed
  (about 25 printer presets or a custom size).
- **Made for printing.** **Auto-orient** lays each part on the flattest face that can really rest on the bed, with the least
  overhang; new pieces are oriented like this automatically after a split. **Cut a flat base** shaves a thin layer off so a
  curved part sits flat. Overhang overlay, volume, weight and cost estimates.
- **One screen.** Splitting never changes screens: the pieces appear as more objects on the bed. Object tools: Move,
  Rotate, 90° turn, Drop to bed, Auto-orient, Orient all, Arrange on bed, Delete, undo / redo.
- **View.** Camera presets (Iso, Front, Back, Left, Right, Top, Bottom), perspective / orthographic, wireframe, X-ray,
  always-on colour border lines.
- **Also:** paint, size and position, mirror, repair, simplify, copies.
- **Files.** It opens 3MF (with Bambu / Orca paint), OBJ + MTL and binary STL directly, and works as a normal web app
  outside Orca.

## Requirements

- OrcaSlicer **2.5.x** with the plugin system (tested on 2.5.2).
- **Windows, Linux or macOS.** Orca Cloud expects plugin file names to end with a supported OS and architecture suffix ([list in the Orca Cloud wiki](https://cloud.orcaslicer.com/wiki/)), so there is one copy per platform (same content): `win_x86_64`, `linux_x86_64`, `linux_arm64`, `macosx_arm64` and `macosx_x86_64`.

## Install

1. Download the file for your system from [`plugin/`](plugin/): `colour_split_win_x86_64.py` (Windows), `colour_split_linux_x86_64.py` or `colour_split_linux_arm64.py` (Linux), `colour_split_macosx_arm64.py` (Apple silicon Mac) or `colour_split_macosx_x86_64.py` (Intel Mac).
2. In Orca: **Plugins → Install local plugin**, pick the file, accept the dialog.
3. Close Orca completely and start it again (an old instance of a reinstalled plugin stays in memory).
4. A **Colour Split** tab appears next to *Prepare* / *Preview*.

## Use

1. In Orca, put the model on the plate. Paint it with the colour tool if you want to split by colours.
2. Open the **Colour Split** tab and press **Load from Orca plate**. The colours come with it.
3. Choose **Patch** or **Interlocking**, select the regions you want to split off, and press **Split selected**.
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
- **Files:** only the plugin's own data folder (on Windows `%APPDATA%\OrcaSlicer\orca_plugins\plugin_data\colour_split_win_x86_64\`; on Linux and macOS the same `orca_plugins/plugin_data/` folder inside Orca's data directory).
  It writes the 3MF it hands to Orca there, a short-lived copy of your project when loading the plate, and a small
  `cs_debug.log`. Files older than an hour are removed. It declares no extra permissions.
- **Orca:** it asks Orca for a copy of the open project (`export_3mf_copy`) and hands the result to the running Orca the
  same way a second launch of Orca does: on Windows a `WM_COPYDATA` message to its main window; on Linux and macOS it
  starts the OrcaSlicer program (AppImage, or `open -a` for the app) with the file, which forwards it to the running
  instance.
- **Resources:** the tab is a web view with WebGL; everything runs on one thread, so very large models (hundreds of
  thousands of triangles) are slow, and the live preview is off above 250k triangles.

## Limits

- *Send to Orca* depends on how Orca opens files from a second launch, which is not a documented plugin API. **Only the
  Windows version has been tested;** the Linux and macOS versions are written but untested. A future Orca release may change it; the file is also kept in the data folder so you can open it with
  *File → Import*.
- Loading from the plate currently merges all objects into one model; choosing a single object is not done yet.
- Interlocking cuts each border separately, so where three or more colours meet along one curve the parts are closed but
  may not tile exactly (Patch cuts tile exactly).
- On very wavy borders a cap can still touch the body surface in small spots; check the result in the preview.
- Slicer paint is stored per triangle, so colour borders are jagged at triangle size; use *Smooth colour borders*.
- Pegs need a region of about 2 mm radius plus walls, and enough body thickness behind it.
- Tested with OrcaSlicer 2.5.2 on Windows 11 only.

## Source

The source code is not public.

## Credits

- The idea of handing a file to the running Orca like a second launch comes from
  [Mesh Splitter](https://github.com/d-carrigg/mesh-splitter) by d-carrigg (MIT), a different plugin that splits a mesh by
  its creases. The mechanism was checked against OrcaSlicer's `InstanceCheck.cpp`.
- The macOS hand-off (`open -a` with the running app) was written and tested on a Mac by [Deepy1975](https://github.com/Deepy1975) in a fork of this plugin.
- Bundled libraries (three.js, fflate, earcut, tess2): see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- Not affiliated with OrcaSlicer, Bambu Lab or Elegoo.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE): free to use, copy and modify for personal and other non-commercial
purposes. No selling and no commercial use.
