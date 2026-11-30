[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · **Čeština** · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — návod

Všechny panely jsou v postranním panelu 3D výřezu (`N`) → **Kartoteka**. Jazyk: jako Blender nebo **Language** v nastavení doplňku.

## Kartoteka Helper
- **Rychlé použití** (Fast Apply) — Všechny transformace → Unlink → Merge By Distance
- **Umístit pivot** (Place Pivot) — Vyberte směr pivotu
- **Přidat modifikátory** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Vytvořit skupinu** (Create New Group) — Vytvořit skupinu objektů

## Materiály objektů (Materials on the Objects)
- **Rozdělit podle materiálů** (Split by Materials) — Rozdělit vybrané meshe na objekty podle slotů materiálů
- **UV 1 m** (UV Scale 1m) — Škálovat aktivní UV na referenční dlaždici 1 m²
- **UV 1 m ve světě** (UV 1m World) — Promítnout UV ve světových souřadnicích na 1 m²: stěny vodorovně podél stěny a svisle, podlahy a střechy podle X/Y
- **Přejmenovat na tag** (Rename for Tag) — Přejmenovat jediný materiál vybraných objektů na pevný tag

## Kontrola pro Quest (Quest Check)
- **Sloučit podle materiálu** (Merge by Material) — Sloučit meshe se stejným materiálem do jednoho objektu na materiál — méně draw callů na Quest
- **Změnit na mocninu dvou** (Resize to Power of Two) — Upravit strany obrázku na mocniny dvou, aby se na Quest komprimoval. UV a opakování zůstanou; výsledek se zabalí do .blend
- **Změnit vše na nejbližší** (Resize All to Nearest) — Změnit všechny obrázky vybraných objektů, které nejsou mocninou dvou, na nejbližší mocninu

## Export Kartotéky (Kartoteka Export)
- **Exportovat GLB** (Export GLB) — Exportovat GLB se zapečeným stínováním; modifikátory se vždy aplikují

## Zapéct AO (Bake AO)
1. Vyberte objekty (bez výběru — celá scéna).
2. **Připravit** (Prepare) — Najít plochy pro stínování na vybraných objektech (nebo v celé scéně) a vybrat je v režimu úprav; výběr lze upravit ručně
3. **Bake**
4. **Náhled AO** (Preview AO) — Zobrazit zapečené stínování ve výřezu (násobí Base Color); nikdy se neukládá ani neexportuje
   - **Pouze AO** (AO Only) — Zobrazit ve výřezu jen texturu AO; nikdy se neukládá ani neexportuje
5. **Exportovat GLB** (Export GLB)

Nastavení: **Strength**, **Vzdálenost, m**, **Minimum**, **Malé díly do, m²**, **Samples**, **Resolution**. **Odstranit AO** (Clear AO) — Odstranit UV a uzly zapečeného stínování.

⚠️ Před **File → Export → glTF 2.0** vypněte náhled; **Exportovat GLB** a uložení .blend to udělají samy.

## Náhledy a ikony (Previews & Icons)
- **Vytvořit náhled 1:1** (Create Preview 1:1) — Rychlý náhled objektu
- **Vytvořit ikonu tvaru 3:4** (Create Form Icon 3:4) — Vyrenderovat ikonu vybraného objektu (jeden render na ViewLayer)
- **Nastavení renderu** (Render Settings)
- **Nastavení Skybox** (Skybox Settings)
- **Nastavení Compositing** (Compositing Settings)

## Morph: Natažení podle rozměrů (Morph: Stretch by Size)
- **Spočítat počáteční box** (Calculate Start Box)
- **Morfing bodů** (Morph points)

## Custom Properties
- **Přidat vlastnosti** (Add Custom Properties) — Přidat vlastnosti os a limitů vybranému objektu
