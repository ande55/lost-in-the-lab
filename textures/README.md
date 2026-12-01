# Textures

The detailed furniture uses four repeating surface swatches: `oak`, `resin` (black worktop), `steel` and `rubber`.
Each is generated in code by default. To replace one with a photo-scanned surface, add the image files here and
list them in `manifest.json`.

## What to export

- A **tileable surface**, not a 3D asset.
- **Base colour** and **normal** maps, as JPG, 1024 x 1024.
- Name them by slot, for example `oak_color.jpg` and `oak_normal.jpg`.

## manifest.json

```json
{
  "oak":   { "color": "oak_color.jpg",   "normal": "oak_normal.jpg",   "tile": 0.3 },
  "resin": { "color": "resin_color.jpg", "normal": "resin_normal.jpg", "tile": 0.25, "roughness": 0.3 },
  "steel": { "color": "steel_color.jpg", "normal": "steel_normal.jpg" }
}
```

- `tile`: how many metres of real surface one image covers (the scan's stated size, often 0.3 to 2 m). Optional.
- `normalFlipY`: set to `true` if bumps look like dents.
- `roughness`: 0 is mirror-smooth, 1 is fully matt. Optional.

Slots left out of the manifest keep their generated swatch.

## Licence

This repository is public. Only add textures whose licence allows the raw files to be publicly downloadable.
