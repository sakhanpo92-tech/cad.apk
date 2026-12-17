# CadPocket – DWG & DXF viewer / editor for Android

A mobile-first CAD app inspired by *DWG FastView* and AutoCAD mobile. It is built as an installable
**Progressive Web App** (Next.js + PostgreSQL), so it runs in Chrome on any Android phone or tablet and can be
wrapped into a real `.apk` / `.aab` (see below).

## Features

**Viewer**
- Open **DWG** (R13 → 2018, decoded on-device with the LibreDWG WebAssembly build) and **DXF** (ASCII) files
- Smooth pan / pinch-zoom / mouse-wheel zoom, zoom-to-fit (ignores stray far-away objects), dark & light background
- Layers panel: show/hide, lock, colour, current layer, add/delete
- Tap / box (window & crossing) / multi-select, properties inspector
- Object snap (endpoint, midpoint, centre, quadrant, intersection), grid snap, ortho mode
- Measure **distance** (ΔX, ΔY, angle) and **area / perimeter**
- Blocks (INSERT), dimensions, splines, ellipses, MTEXT, polylines with bulges are rendered

**Editor**
- Draw: line, polyline, rectangle, circle, 3-point arc, text, point
- Modify: move, copy, rotate, scale, mirror, erase, drag-grips to reshape objects
- Edit properties numerically (coordinates, radius, text, height, rotation, layer, colour)
- Unlimited-ish undo / redo (100 steps), autosave to PostgreSQL
- Touch precision cursor: drag the crosshair (offset above your finger), snap marker shows, press ✓ to place
- Export **DXF (R12)**, export view as **PNG**, share via the Android share sheet

**Units, precise input and XYZ call-outs**
- **Drawing units:** choose units when creating a drawing, or change them any time (⋮ → *Drawing units*, or tap the unit chip in the status bar). Switch between *convert the drawing* (all geometry, Z and text sizes are scaled) and *relabel only*. Decimal places are configurable. Measurements, areas and properties show the unit.
- **Typed / random input (“Type XY” button while a draw tool is active):** place any start point by **X · Y**, then each next point by **Distance · Angle**, **ΔX · ΔY**, or **X · Y** (circle: **Radius**, rectangle: **Width · Height**). A live preview follows what you type. **Random** fills sensible random values (random location, or random distance / angle – angles snap to 0/90/180/270 when Ortho is on); you can still just tap the drawing to pick points freely. Works for line, polyline, rectangle, circle, arc, text, point, move, copy, mirror, distance and area.
- **XYZ tool (View / Measure tab, shortcut `X`):** pick a point (snaps to object points) → pick the text location → a leader with arrow, landing line and the point’s **X / Y / Z** is created. It repeats, so you can drop many leaders (multi-leader). Options: Z value, use the object’s own Z, 3-line or 1-line text, text size, *Clear all*. Leaders live on layer `XYZ`, work in view-only mode, and their text follows the coordinates when you move the target (grips, properties, move).
- **Every property is editable:** line start/end/length/angle (X Y Z), circle radius / diameter / circumference / area, arc radius / angles / length, polyline & solid vertex tables (X Y Z, bulge, insert, delete, resize by length or area), text, point, leader; plus move / rotate / scale of any selection from the panel.
- DXF export keeps Z values, the units (as a comment) and writes leaders as lines + arrow + text.

**App**
- File browser with thumbnails, rename / duplicate / delete, drag & drop on desktop
- Installable (manifest + service worker), works offline for the app shell and the DWG decoder

## Using it on Android

1. Open the deployed URL in **Chrome for Android**.
2. Menu ⋮ → **Install app** (or "Add to Home screen"). It launches full-screen like a native app.

## Turning it into an APK / AAB

Because the app is a PWA served over HTTPS you have two good options:

### Option A – Trusted Web Activity with Bubblewrap (recommended, ~1 MB APK)
```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest https://YOUR-DOMAIN/manifest.webmanifest
bubblewrap build          # produces app-release-signed.apk and .aab
```
Then publish `/.well-known/assetlinks.json` (Bubblewrap prints the exact content) so the browser bar is hidden.

### Option B – Capacitor shell
```bash
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init CadPocket com.example.cadpocket --web-dir=public
# point capacitor.config server.url at your deployed HTTPS URL, then
npx cap add android && npx cap open android
```

## Keyboard shortcuts (desktop / tablet keyboards)

`L` line · `P` polyline · `R` rectangle · `C` circle · `A` arc · `T` text · `M` move · `O` copy · `E`/`Del` erase ·
`D` distance · `F` zoom fit · `Enter` finish · `Esc` cancel · `Ctrl+Z/Y` undo/redo · `Ctrl+A` select all ·
`F3` object snap · `F7` grid · `F8` ortho

## Architecture

| Area | Location |
|------|----------|
| CAD data model, geometry, snapping, grips | `src/lib/cad/types.ts`, `geometry.ts` |
| Canvas renderer & overlays | `src/lib/cad/render.ts`, `overlay.ts` |
| DXF import / export, DWG → DXF (WASM) | `src/lib/cad/dxfImport.ts`, `dxfExport.ts`, `dwgImport.ts` |
| Editor UI (canvas gestures, tools, panels) | `src/components/editor/*` |
| File browser | `src/components/HomeClient.tsx` |
| REST API + PostgreSQL (Drizzle) | `src/app/api/drawings/**`, `src/db/schema.ts` |
| PWA | `src/app/manifest.ts`, `src/app/icons/[size]/route.tsx`, `public/sw.js` |

## Known limitations

- HATCH fills, images/OLE, 3D solids and mesh entities are not displayed (they are listed after import).
- Blocks are flattened into plain geometry on import (block instances are not re-editable as blocks).
- DXF export is R12 (widest compatibility); true-colour values are mapped to the nearest AutoCAD index colour.
- Saving back to **DWG** is not supported – export DXF instead (every CAD app opens it).
- `libredwg-web` is **GPL-3.0** licensed; keep this in mind when distributing the app.
