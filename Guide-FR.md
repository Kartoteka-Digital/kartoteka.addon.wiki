[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · **Français** · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — guide

Tous les panneaux sont dans la barre latérale de la vue 3D (`N`) → **Kartoteka**. Langue : celle de Blender ou **Language** dans les préférences de l'addon.

## Kartoteka Helper
- **Application rapide** (Fast Apply) — Toutes les transformations → Unlink → Merge By Distance
- **Placer le pivot** (Place Pivot) — Choisir la direction du pivot
- **Ajouter des modificateurs** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Créer un groupe** (Create New Group) — Créer un groupe d'objets

## Matériaux des objets (Materials on the Objects)
- **Séparer par matériaux** (Split by Materials) — Séparer les maillages sélectionnés en objets par slot de matériau
- **UV 1 m** (UV Scale 1m) — Mettre l'UV active à l'échelle de la tuile de référence de 1 m²
- **UV 1 m monde** (UV 1m World) — Projeter les UV dans l'espace monde à 1 m² : murs à l'horizontale le long du mur et à la verticale, sols et toits en X/Y
- **Renommer pour un tag** (Rename for Tag) — Renommer l'unique matériau des objets sélectionnés en un tag fixe

## Vérification Quest (Quest Check)
- **Fusionner par matériau** (Merge by Material) — Fusionner les maillages au même matériau en un objet par matériau : moins de draw calls sur Quest
- **Redimensionner en puissance de deux** (Resize to Power of Two) — Ramener les côtés de l'image à des puissances de deux pour la compression sur Quest. UV et répétition inchangées ; le résultat est empaqueté dans le .blend
- **Tout redimensionner au plus proche** (Resize All to Nearest) — Ramener toutes les images non puissance de deux des objets sélectionnés à la puissance de deux la plus proche

## Export Kartoteka (Kartoteka Export)
- **Exporter GLB** (Export GLB) — Exporter le GLB avec l'ombrage cuit ; les modificateurs sont toujours appliqués

## Cuire l'AO (Bake AO)
1. Sélectionnez les objets (sans sélection — toute la scène).
2. **Préparer** (Prepare) — Trouver les surfaces à ombrer sur les objets sélectionnés (ou toute la scène) et les sélectionner en mode édition ; la sélection peut être ajustée à la main
3. **Bake**
4. **Aperçu AO** (Preview AO) — Afficher l'ombrage cuit dans la vue (multiplie Base Color) ; jamais enregistré ni exporté
   - **AO seule** (AO Only) — Afficher uniquement la texture AO dans la vue ; jamais enregistrée ni exportée
5. **Exporter GLB** (Export GLB)

Réglages: **Strength**, **Distance, m**, **Minimum**, **Petites pièces jusqu'à, m²**, **Samples**, **Resolution**. **Supprimer l'AO** (Clear AO) — Supprimer l'UV et les nœuds de l'ombrage cuit.

⚠️ Avant **File → Export → glTF 2.0**, désactivez l'aperçu ; **Exporter GLB** et l'enregistrement du .blend le font automatiquement.

## Aperçus et icônes (Previews & Icons)
- **Créer un aperçu 1:1** (Create Preview 1:1) — Aperçu rapide de l'objet
- **Créer une icône de forme 3:4** (Create Form Icon 3:4) — Rendre une icône de l'objet sélectionné (un rendu par ViewLayer)
- **Réglages de rendu** (Render Settings)
- **Réglages Skybox** (Skybox Settings)
- **Réglages Compositing** (Compositing Settings)

## Morph: Étirer par taille (Morph: Stretch by Size)
- **Calculer la boîte de départ** (Calculate Start Box)
- **Morphing des points** (Morph points)

## Custom Properties
- **Ajouter des propriétés** (Add Custom Properties) — Ajouter des propriétés d'axes et de limites à l'objet sélectionné
