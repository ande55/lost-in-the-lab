# Textures

Repeating surface swatches used by the room. Each slot has a generated stand-in in the code; a file listed in
`manifest.json` replaces it when the page is hosted.

| Slot | Source scan | Used on |
|---|---|---|
| `oak` | Poplar Veneer | Desk and counter bodies, student desk tops, wall cabinets, lab table frames |
| `walnut` | Walnut Veneer | Tall cabinets |
| `laminate` | Plywood | Island counter body, darker wood pieces |
| `resin` | Black Slate | All worktops |
| `steel` (rough) | Scratched Metal, roughness map | Scratch pattern on sinks, taps, pulls, chair legs |
| `plastic` | Scratched Polypropylene Plastic (colour removed so it can be tinted) | Chairs, in three colours |
| `floor` | Checkered Linoleum Tiles (2048 px) | Floor, by default |
| `floor_terrazzo` | Terrazzo Floor | Floor, when the address ends in `?floor=terrazzo` |
| `wall` | Painted Wall Plaster | Walls |
| `ceiling` | Soundproofed Ceiling | Ceiling |
| `cork` | Cork | Notice boards |
| `cardboard` | Cardboard | Stacked boxes |
| `fabric` | Fabric Clothes Cotton Plain Weave White | Curtains (tinted), lab coats |
| `denim` | Denim | Backpack |

Files are resized from the originals (1024 px for main surfaces, 512 px for small ones). The originals are in the
`textures-v1` release.

## Adding or changing one

1. Export base colour (and normal, for glossy slots) as JPG.
2. Save as `<slot>_color.jpg` / `<slot>_normal.jpg` here and list them in `manifest.json`.
3. Real-world size, grain direction and gloss for each slot are set in the `MATS` table in `index.html`.

## Licence

This repository is public. Only add textures whose licence allows the files to be publicly downloadable.
