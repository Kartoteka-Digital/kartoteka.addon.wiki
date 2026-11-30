[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · **Polski** · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — instrukcja

Wszystkie panele są w pasku bocznym widoku 3D (`N`) → **Kartoteka**. Język: jak w Blenderze lub **Language** w ustawieniach dodatku.

## Kartoteka Helper
- **Szybkie zastosowanie** (Fast Apply) — Wszystkie transformacje → Unlink → Merge By Distance
- **Ustaw pivot** (Place Pivot) — Wybierz kierunek pivota
- **Dodaj modyfikatory** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Utwórz grupę** (Create New Group) — Utwórz grupę obiektów

## Materiały obiektów (Materials on the Objects)
- **Rozdziel wg materiałów** (Split by Materials) — Rozdziel zaznaczone siatki na obiekty wg slotów materiałów
- **UV 1 m** (UV Scale 1m) — Skaluj aktywną UV do wzorca kafla 1 m²
- **UV 1 m w świecie** (UV 1m World) — Rzutuj UV w przestrzeni świata wg wzorca 1 m²: ściany poziomo wzdłuż ściany i pionowo, podłogi i dachy wg X/Y
- **Zmień nazwę na tag** (Rename for Tag) — Zmień nazwę jedynego materiału zaznaczonych obiektów na stały tag

## Kontrola Quest (Quest Check)
- **Scal wg materiału** (Merge by Material) — Scal siatki z tym samym materiałem w jeden obiekt na materiał — mniej draw calli na Quest
- **Skaluj do potęgi dwójki** (Resize to Power of Two) — Doprowadź boki obrazu do potęg dwójki, by był kompresowany na Quest. UV i kafelkowanie bez zmian; wynik jest pakowany do .blend
- **Skaluj wszystkie do najbliższej** (Resize All to Nearest) — Skaluj wszystkie obrazy zaznaczonych obiektów, które nie są potęgą dwójki, do najbliższej potęgi

## Eksport Kartoteki (Kartoteka Export)
- **Eksportuj GLB** (Export GLB) — Eksportuj GLB z wypieczonym zacienieniem; modyfikatory są zawsze stosowane

## Wypiecz AO (Bake AO)
1. Zaznacz obiekty (bez zaznaczenia — cała scena).
2. **Przygotuj** (Prepare) — Znajdź powierzchnie do zacienienia na zaznaczonych obiektach (lub całej scenie) i zaznacz je w trybie edycji; zaznaczenie można poprawić ręcznie
3. **Bake**
4. **Podgląd AO** (Preview AO) — Pokaż wypieczone zacienienie w widoku (mnoży Base Color); nigdy nie jest zapisywane ani eksportowane
   - **Tylko AO** (AO Only) — Pokaż w widoku tylko teksturę AO; nigdy nie jest zapisywana ani eksportowana
5. **Eksportuj GLB** (Export GLB)

Ustawienia: **Strength**, **Zasięg, m**, **Minimum**, **Małe elementy do, m²**, **Samples**, **Resolution**. **Usuń AO** (Clear AO) — Usuń UV i węzły wypieczonego zacienienia.

⚠️ Przed **File → Export → glTF 2.0** wyłącz podgląd; **Eksportuj GLB** i zapis .blend robią to same.

## Podglądy i ikony (Previews & Icons)
- **Utwórz podgląd 1:1** (Create Preview 1:1) — Szybki podgląd obiektu
- **Utwórz ikonę kształtu 3:4** (Create Form Icon 3:4) — Wyrenderuj ikonę zaznaczonego obiektu (jeden render na ViewLayer)
- **Ustawienia renderu** (Render Settings)
- **Ustawienia Skybox** (Skybox Settings)
- **Ustawienia Compositing** (Compositing Settings)

## Morph: Rozciąganie wg wymiarów (Morph: Stretch by Size)
- **Oblicz box startowy** (Calculate Start Box)
- **Morfing punktów** (Morph points)

## Custom Properties
- **Dodaj właściwości** (Add Custom Properties) — Dodaj właściwości osi i ograniczeń do zaznaczonego obiektu
