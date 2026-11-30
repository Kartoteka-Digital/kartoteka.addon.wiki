**English** · [Русский](Bake-AO-RU)

# Bake AO

Soft ambient occlusion in corners — under eaves and balconies, in window reveals, where walls meet the ground. It is baked into a separate texture on a second UV map and exported as glTF occlusion, so the model looks less flat in the Kartoteka viewer, design and the apps. The model's own materials and UVs stay as they are, and catalog materials can still be applied to `tag_*` surfaces — the shading stays.

The panel is in the 3D Viewport sidebar (`N`) → **Kartoteka** → **Bake AO**.

## Quick start

1. **Select the objects** to bake. Nothing selected — the whole visible scene is used.
2. Press **Prepare**. The add-on switches to Edit Mode and selects the faces that will get AO: walls, floors, roofs, paving, everything on `tag_*` and `*-outside` materials. Add or remove faces by hand if needed.
3. Press **Bake**. It takes from a few seconds to a couple of minutes on the GPU. In Edit Mode your face selection is used.
4. Check the result with **Preview AO** or **AO Only** (switch the viewport to Material Preview).
5. Export with the **Export GLB** button in the **Export** panel.

## Settings

| Setting | What it does |
|---|---|
| **Strength** | How dark the corners get |
| **Distance, m** | How far nearby surfaces cast occlusion (2.5 m by default) |
| **Minimum** | The darkest value, so there are no black spots |
| **Small parts up to, m²** | Separate parts smaller than this get no AO (chairs, railings, lamps), but they still occlude the walls and floor |
| **Samples** | Bake quality; 256 is enough |
| **Resolution** | Size of the AO texture: 1024, 2048 or 4096 |

Trees and glass never cast or receive AO.

## Preview

- **Preview AO** — the viewport shows the model with the AO applied.
- **AO Only** — the viewport shows only the AO texture on white materials.

The two buttons are exclusive. The preview never gets into the file:

- saving the `.blend` — switched off automatically;
- **Export GLB** button — switched off automatically;
- **File → Export → glTF 2.0** (the standard exporter) — **turn the preview off yourself first**, otherwise the darkened Base Color will be exported.

## Export

The **Export** panel (right after Quest Check) has **Export GLB**: a glTF binary with the baked AO. Modifiers are always applied.

## Rebake and remove

- Change the settings and press **Bake** again — the previous bake is replaced.
- **Clear AO** removes the AO UV map, the texture and the nodes.

## Where to see it in Blender

Shader Editor → any baked material → the **glTF Material Output** group node: the chain *UV Map (KRT_AO) → Image Texture (KRT_AO_bake) → Separate Color* goes into its **Occlusion** input. Press `Home` if the nodes are off screen. The texture itself is **KRT_AO_bake** in the Image Editor.
