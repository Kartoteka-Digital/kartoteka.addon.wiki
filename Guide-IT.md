[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · **Italiano** · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — guida

Tutti i pannelli sono nella barra laterale del viewport 3D (`N`) → **Kartoteka**. Lingua: quella di Blender o **Language** nelle preferenze dell'addon.

## Kartoteka Helper
- **Applica rapido** (Fast Apply) — Tutte le trasformazioni → Unlink → Merge By Distance
- **Posiziona pivot** (Place Pivot) — Scegli direzione del pivot
- **Aggiungi modificatori** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Crea gruppo** (Create New Group) — Crea un gruppo di oggetti

## Materiali degli oggetti (Materials on the Objects)
- **Separa per materiali** (Split by Materials) — Separa le mesh selezionate in oggetti per slot di materiale
- **UV 1 m** (UV Scale 1m) — Scala la UV attiva sul riferimento di tile da 1 m²
- **UV 1 m mondo** (UV 1m World) — Proietta le UV nello spazio mondo a 1 m²: pareti orizzontali lungo la parete e verticali, pavimenti e tetti per X/Y
- **Rinomina per tag** (Rename for Tag) — Rinomina l'unico materiale degli oggetti selezionati in un tag fisso

## Controllo Quest (Quest Check)
- **Unisci per materiale** (Merge by Material) — Unisci le mesh con lo stesso materiale in un oggetto per materiale: meno draw call su Quest
- **Ridimensiona a potenza di due** (Resize to Power of Two) — Porta i lati dell'immagine a potenze di due per la compressione su Quest. UV e ripetizione restano uguali; il risultato è impacchettato nel .blend
- **Ridimensiona tutte alla più vicina** (Resize All to Nearest) — Porta tutte le immagini non potenza di due degli oggetti selezionati alla potenza di due più vicina

## Esportazione Kartoteka (Kartoteka Export)
- **Esporta GLB** (Export GLB) — Esporta GLB con l'ombreggiatura cotta; i modificatori sono sempre applicati

## Cuoci AO (Bake AO)
1. Selezionate gli oggetti (senza selezione — tutta la scena).
2. **Prepara** (Prepare) — Trova le superfici da ombreggiare sugli oggetti selezionati (o su tutta la scena) e selezionale in modalità modifica; la selezione si può correggere a mano
3. **Bake**
4. **Anteprima AO** (Preview AO) — Mostra l'ombreggiatura cotta nel viewport (moltiplica Base Color); mai salvata né esportata
   - **Solo AO** (AO Only) — Mostra solo la texture AO nel viewport; mai salvata né esportata
5. **Esporta GLB** (Export GLB)

Impostazioni: **Strength**, **Distanza, m**, **Minimum**, **Pezzi piccoli fino a, m²**, **Samples**, **Resolution**. **Rimuovi AO** (Clear AO) — Rimuovi la UV e i nodi dell'ombreggiatura cotta.

⚠️ Prima di **File → Export → glTF 2.0** spegnete l'anteprima; **Esporta GLB** e il salvataggio del .blend lo fanno da soli.

## Anteprime e icone (Previews & Icons)
- **Crea anteprima 1:1** (Create Preview 1:1) — Anteprima rapida dell'oggetto
- **Crea icona forma 3:4** (Create Form Icon 3:4) — Renderizza un'icona dell'oggetto selezionato (un render per ViewLayer)
- **Impostazioni di render** (Render Settings)
- **Impostazioni Skybox** (Skybox Settings)
- **Impostazioni Compositing** (Compositing Settings)

## Morph: Allunga per misura (Morph: Stretch by Size)
- **Calcola box iniziale** (Calculate Start Box)
- **Morph dei punti** (Morph points)

## Custom Properties
- **Aggiungi proprietà** (Add Custom Properties) — Aggiungi proprietà di assi e limiti all'oggetto selezionato
