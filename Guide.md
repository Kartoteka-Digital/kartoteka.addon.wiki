**English** · [Русский](Guide-RU)

# Kartoteka Addon — guide

All panels are in the 3D Viewport sidebar (`N`) → **Kartoteka**.

## Helper
- **Fast Apply** — apply all transforms, unlink, merge by distance.
- **Place Pivot** — pivot to a side of the object: top, bottom, left, right, front, back.
- **Add Modifiers** — Decimate Collapse (on), Decimate Planar and Weighted Normals (off).
- **Create New Group** — group the selected objects.

## Materials on the Objects
- **Split by Materials** — one object per material slot.
- **UV Scale 1m** — scale the UV to the 1 m² texture tile.
- **UV 1m World** — UV from world space at 1 m²: walls horizontal, floors and roofs by X/Y.
- **Rename for Tag** — rename the material to a tag, e.g. `tag_wall-outside`.

## Quest Check
Checks the selection (or the scene) for Quest: draw calls, small objects, texture memory. Click a row to select the objects; **Merge by Material** joins objects with the same material; **Resize to Power of Two** fixes textures that are not compressed on Quest.

## Kartoteka Export
**Export GLB** — glb with the baked AO, modifiers always applied.

## Bake AO
Soft shading in corners, exported in the glb.
1. Select the objects.
2. **Prepare** — selects the surfaces that get AO; adjust by hand if needed.
3. **Bake**.
4. **Preview AO** / **AO Only** — check it in the viewport.
5. **Export GLB**.

Before **File → Export → glTF 2.0** turn the preview off. **Export GLB** and saving the `.blend` do it automatically.

## Previews & Icons
- **Create Preview 1:1** and **Create Form Icon 3:4** — renders into **Save Path**.
- **Render / Skybox / Compositing settings** — engine, camera, distance, HDRI, rotation, blur.

## Morph: Stretch by Size
Stretch points by direction and start box sizes.

## Custom Properties
**Add Custom Properties** — Kartoteka axis and limit properties for the selected object.
