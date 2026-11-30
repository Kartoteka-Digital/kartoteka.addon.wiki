[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · **Nederlands** · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — handleiding

Alle panelen staan in de zijbalk van de 3D-viewport (`N`) → **Kartoteka**. Taal: die van Blender of **Language** in de add-on-voorkeuren.

## Kartoteka Helper
- **Snel toepassen** (Fast Apply) — Alle transformaties → Unlink → Merge By Distance
- **Pivot plaatsen** (Place Pivot) — Pivotrichting kiezen
- **Modifiers toevoegen** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Nieuwe groep maken** (Create New Group) — Een groep objecten maken

## Materialen van de objecten (Materials on the Objects)
- **Splitsen op materialen** (Split by Materials) — Geselecteerde meshes per materiaalslot splitsen
- **UV 1 m** (UV Scale 1m) — Actieve UV schalen naar de referentietegel van 1 m²
- **UV 1 m wereld** (UV 1m World) — UV in wereldruimte projecteren op 1 m²: muren horizontaal langs de muur en recht omhoog, vloeren en daken op X/Y
- **Hernoemen voor tag** (Rename for Tag) — Het enige materiaal van de geselecteerde objecten hernoemen naar een vaste tag

## Quest-controle (Quest Check)
- **Samenvoegen per materiaal** (Merge by Material) — Meshes met hetzelfde materiaal samenvoegen tot één object per materiaal — minder draw calls op Quest
- **Schalen naar macht van twee** (Resize to Power of Two) — Zijden van de afbeelding naar machten van twee brengen zodat ze op Quest gecomprimeerd wordt. UV en tegeling blijven gelijk; het resultaat wordt in de .blend verpakt
- **Alles naar dichtstbijzijnde** (Resize All to Nearest) — Alle afbeeldingen van de geselecteerde objecten die geen macht van twee zijn naar de dichtstbijzijnde schalen

## Kartoteka-export (Kartoteka Export)
- **GLB exporteren** (Export GLB) — GLB exporteren met gebakken schaduw; modifiers worden altijd toegepast

## AO bakken (Bake AO)
1. Selecteer de objecten (zonder selectie — de hele scène).
2. **Voorbereiden** (Prepare) — Oppervlakken voor schaduw zoeken op de geselecteerde objecten (of de hele scène) en in bewerkmodus selecteren; de selectie kan met de hand worden aangepast
3. **Bake**
4. **AO-voorbeeld** (Preview AO) — Gebakken schaduw in de viewport tonen (vermenigvuldigt Base Color); nooit opgeslagen of geëxporteerd
   - **Alleen AO** (AO Only) — Alleen de AO-textuur in de viewport tonen; nooit opgeslagen of geëxporteerd
5. **GLB exporteren** (Export GLB)

Instellingen: **Strength**, **Afstand, m**, **Minimum**, **Kleine onderdelen tot, m²**, **Samples**, **Resolution**. **AO verwijderen** (Clear AO) — UV en nodes van de gebakken schaduw verwijderen.

⚠️ Zet vóór **File → Export → glTF 2.0** het voorbeeld uit; **GLB exporteren** en het opslaan van de .blend doen dat vanzelf.

## Voorbeelden en iconen (Previews & Icons)
- **Voorbeeld 1:1 maken** (Create Preview 1:1) — Snel objectvoorbeeld
- **Vormicoon 3:4 maken** (Create Form Icon 3:4) — Icoon van het geselecteerde object renderen (één render per ViewLayer)
- **Renderinstellingen** (Render Settings)
- **Skybox-instellingen** (Skybox Settings)
- **Compositing-instellingen** (Compositing Settings)

## Morph: Uitrekken op maat (Morph: Stretch by Size)
- **Startbox berekenen** (Calculate Start Box)
- **Punten morphen** (Morph points)

## Custom Properties
- **Eigenschappen toevoegen** (Add Custom Properties) — As- en limieteigenschappen aan het geselecteerde object toevoegen
