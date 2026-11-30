[English](Guide) · [Русский](Guide-RU) · **Deutsch** · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — Anleitung

Alle Panels befinden sich in der Seitenleiste des 3D-Viewports (`N`) → **Kartoteka**. Sprache: wie Blender oder **Language** in den Addon-Einstellungen.

## Kartoteka Helper
- **Schnell anwenden** (Fast Apply) — Alle Transformationen → Unlink → Merge By Distance
- **Pivot setzen** (Place Pivot) — Pivot-Richtung wählen
- **Modifikatoren hinzufügen** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Neue Gruppe erstellen** (Create New Group) — Gruppe von Objekten erstellen

## Materialien der Objekte (Materials on the Objects)
- **Nach Materialien trennen** (Split by Materials) — Ausgewählte Meshes nach Materialslots in Objekte trennen
- **UV 1 m** (UV Scale 1m) — Aktive UV auf die 1-m²-Kachelreferenz skalieren
- **UV 1 m Welt** (UV 1m World) — UV im Weltraum mit 1-m²-Referenz projizieren: Wände horizontal entlang der Wand und senkrecht, Böden und Dächer nach X/Y
- **Für Tag umbenennen** (Rename for Tag) — Das einzige Material der ausgewählten Objekte in einen festen Tag umbenennen

## Quest-Prüfung (Quest Check)
- **Nach Material zusammenführen** (Merge by Material) — Meshes mit demselben Material zu einem Objekt pro Material zusammenführen — weniger Draw Calls auf Quest
- **Auf Zweierpotenz skalieren** (Resize to Power of Two) — Bildseiten auf Zweierpotenzen bringen, damit es auf Quest komprimiert wird. UV und Kachelung bleiben gleich; das Ergebnis wird in die .blend gepackt
- **Alle auf nächste skalieren** (Resize All to Nearest) — Alle Bilder der ausgewählten Objekte ohne Zweierpotenz auf die nächste Zweierpotenz skalieren

## Kartoteka-Export (Kartoteka Export)
- **GLB exportieren** (Export GLB) — GLB mit gebackener Verschattung exportieren; Modifikatoren werden immer angewendet

## AO backen (Bake AO)
1. Objekte auswählen (ohne Auswahl — die ganze Szene).
2. **Vorbereiten** (Prepare) — Flächen für die Verschattung auf den ausgewählten Objekten (oder der ganzen Szene) finden und im Bearbeitungsmodus auswählen; die Auswahl lässt sich von Hand anpassen
3. **Bake**
4. **AO-Vorschau** (Preview AO) — Gebackene Verschattung im Viewport zeigen (multipliziert Base Color); wird nie gespeichert oder exportiert
   - **Nur AO** (AO Only) — Nur die AO-Textur im Viewport zeigen; wird nie gespeichert oder exportiert
5. **GLB exportieren** (Export GLB)

Einstellungen: **Strength**, **Abstand, m**, **Minimum**, **Kleine Teile bis, m²**, **Samples**, **Resolution**. **AO entfernen** (Clear AO) — UV und Nodes der gebackenen Verschattung entfernen.

⚠️ Vor **File → Export → glTF 2.0** die Vorschau ausschalten; **GLB exportieren** und das Speichern der .blend tun das automatisch.

## Vorschauen & Icons (Previews & Icons)
- **Vorschau 1:1 erstellen** (Create Preview 1:1) — Schnelle Objektvorschau
- **Form-Icon 3:4 erstellen** (Create Form Icon 3:4) — Icon des ausgewählten Objekts rendern (ein Render pro ViewLayer)
- **Render-Einstellungen** (Render Settings)
- **Skybox-Einstellungen** (Skybox Settings)
- **Compositing-Einstellungen** (Compositing Settings)

## Morph: Strecken nach Maß (Morph: Stretch by Size)
- **Start-Box berechnen** (Calculate Start Box)
- **Punkte morphen** (Morph points)

## Custom Properties
- **Eigenschaften hinzufügen** (Add Custom Properties) — Achsen- und Grenzeigenschaften zum ausgewählten Objekt hinzufügen
