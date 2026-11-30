**English** · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — guide

All panels are in the 3D Viewport sidebar (`N`) → **Kartoteka**. Language: Blender's, or **Language** in the add-on preferences.

## Kartoteka Helper
- **Fast Apply** — All Transforms -> Unlink -> Merge By Distance
- **Place Pivot** — Choose Pivot Direction
- **Add Modifiers** — Decimate Collapse, Decimate Planar, Weighted Normals
- **Create New Group** — Create a group of objects

## Materials on the Objects
- **Split by Materials** — Split selected meshes into separate objects by material slot
- **UV Scale 1m** — Scale active UV map to match the standard 1 m² texture tile reference
- **UV 1m World** — Project UVs in world space at the 1 m² reference: walls go horizontal along the wall and straight up, floors and roofs by X/Y
- **Rename for Tag** — Rename the single material of selected objects to a fixed tag

## Quest Check
- **Merge by Material** — Join mesh objects that use the same single material into one object per material — fewer draw calls on Quest
- **Resize to Power of Two** — Resize the image to power-of-two sides so it gets compressed on Quest. UVs and tiling stay the same; the result is packed into the .blend
- **Resize All to Nearest** — Resize every non power-of-two image used by the selected objects to the nearest power of two

## Kartoteka Export
- **Export GLB** — Export GLB with baked AO; modifiers are always applied

## Bake AO
1. Select the objects (nothing selected — the whole scene).
2. **Prepare** — Find surfaces to bake on the selected objects (or the whole scene if nothing is selected) and select them in Edit Mode; adjust the selection by hand if needed
3. **Bake**
4. **Preview AO** — Show baked AO in the viewport (multiplies Base Color); never saved or exported
   - **AO Only** — Show only the baked AO texture in the viewport; never saved or exported
5. **Export GLB**

Settings: **Strength**, **Distance, m**, **Minimum**, **Small parts up to, m²**, **Samples**, **Resolution**. **Clear AO** — Remove the baked AO UV map and nodes.

⚠️ Before **File → Export → glTF 2.0** turn the preview off; **Export GLB** and saving the .blend do it automatically.

## Previews & Icons
- **Create Preview 1:1** — Quick object preview
- **Create Form Icon 3:4** — Render an icon of the selected object (one render per ViewLayer)
- **Render Settings**
- **Skybox Settings**
- **Compositing Settings**

## Morph: Stretch by Size
- **Calculate Start Box**
- **Morph points**

## Custom Properties
- **Add Custom Properties** — Add custom axis and limits properties to the selected object
