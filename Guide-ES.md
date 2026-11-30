[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · **Español** · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — guía

Todos los paneles están en la barra lateral del viewport 3D (`N`) → **Kartoteka**. Idioma: el de Blender o **Language** en las preferencias del complemento.

## Kartoteka Helper
- **Aplicar rápido** (Fast Apply) — Todas las transformaciones → Unlink → Merge By Distance
- **Colocar pivote** (Place Pivot) — Elegir dirección del pivote
- **Añadir modificadores** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Crear grupo** (Create New Group) — Crear un grupo de objetos

## Materiales de los objetos (Materials on the Objects)
- **Separar por materiales** (Split by Materials) — Separar las mallas seleccionadas en objetos por slot de material
- **UV 1 m** (UV Scale 1m) — Escalar la UV activa a la referencia de tesela de 1 m²
- **UV 1 m mundo** (UV 1m World) — Proyectar UV en espacio mundial a 1 m²: paredes en horizontal a lo largo y en vertical, suelos y tejados por X/Y
- **Renombrar para etiqueta** (Rename for Tag) — Renombrar el único material de los objetos seleccionados a una etiqueta fija

## Revisión para Quest (Quest Check)
- **Unir por material** (Merge by Material) — Unir mallas con el mismo material en un objeto por material: menos draw calls en Quest
- **Ajustar a potencia de dos** (Resize to Power of Two) — Ajustar los lados de la imagen a potencias de dos para que se comprima en Quest. UV y teselado no cambian; el resultado se empaqueta en el .blend
- **Ajustar todas a la más cercana** (Resize All to Nearest) — Ajustar todas las imágenes no potencia de dos de los objetos seleccionados a la potencia de dos más cercana

## Exportar Kartoteka (Kartoteka Export)
- **Exportar GLB** (Export GLB) — Exportar GLB con sombreado horneado; los modificadores siempre se aplican

## Hornear AO (Bake AO)
1. Seleccione los objetos (sin selección — toda la escena).
2. **Preparar** (Prepare) — Buscar superficies para el sombreado en los objetos seleccionados (o toda la escena) y seleccionarlas en modo edición; la selección se puede ajustar a mano
3. **Bake**
4. **Vista previa AO** (Preview AO) — Mostrar el sombreado horneado en el viewport (multiplica Base Color); nunca se guarda ni se exporta
   - **Solo AO** (AO Only) — Mostrar solo la textura AO en el viewport; nunca se guarda ni se exporta
5. **Exportar GLB** (Export GLB)

Ajustes: **Strength**, **Distancia, m**, **Minimum**, **Piezas pequeñas hasta, m²**, **Samples**, **Resolution**. **Quitar AO** (Clear AO) — Eliminar la UV y los nodos del sombreado horneado.

⚠️ Antes de **File → Export → glTF 2.0** apague la vista previa; **Exportar GLB** y guardar el .blend lo hacen solos.

## Vistas previas e iconos (Previews & Icons)
- **Crear vista previa 1:1** (Create Preview 1:1) — Vista previa rápida
- **Crear icono de forma 3:4** (Create Form Icon 3:4) — Renderizar un icono del objeto seleccionado (un render por ViewLayer)
- **Ajustes de render** (Render Settings)
- **Ajustes de Skybox** (Skybox Settings)
- **Ajustes de Compositing** (Compositing Settings)

## Morph: Estirar por tamaño (Morph: Stretch by Size)
- **Calcular caja inicial** (Calculate Start Box)
- **Morfología de puntos** (Morph points)

## Custom Properties
- **Añadir propiedades** (Add Custom Properties) — Añadir propiedades de ejes y límites al objeto seleccionado
