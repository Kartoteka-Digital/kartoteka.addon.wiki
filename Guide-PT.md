[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · **Português** · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — guia

Todos os painéis estão na barra lateral do viewport 3D (`N`) → **Kartoteka**. Idioma: o do Blender ou **Language** nas preferências do add-on.

## Kartoteka Helper
- **Aplicar rápido** (Fast Apply) — Todas as transformações → Unlink → Merge By Distance
- **Posicionar pivô** (Place Pivot) — Escolher direção do pivô
- **Adicionar modificadores** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Criar grupo** (Create New Group) — Criar um grupo de objetos

## Materiais dos objetos (Materials on the Objects)
- **Separar por materiais** (Split by Materials) — Separar as malhas selecionadas em objetos por slot de material
- **UV 1 m** (UV Scale 1m) — Escalar a UV ativa para a referência de 1 m²
- **UV 1 m no mundo** (UV 1m World) — Projetar UV no espaço do mundo a 1 m²: paredes na horizontal ao longo da parede e na vertical, pisos e telhados por X/Y
- **Renomear para tag** (Rename for Tag) — Renomear o único material dos objetos selecionados para uma tag fixa

## Verificação Quest (Quest Check)
- **Unir por material** (Merge by Material) — Unir malhas com o mesmo material em um objeto por material: menos draw calls no Quest
- **Redimensionar para potência de dois** (Resize to Power of Two) — Ajustar os lados da imagem a potências de dois para compressão no Quest. UV e repetição não mudam; o resultado é empacotado no .blend
- **Redimensionar todas para a mais próxima** (Resize All to Nearest) — Ajustar todas as imagens não potência de dois dos objetos selecionados à potência de dois mais próxima

## Exportação Kartoteka (Kartoteka Export)
- **Exportar GLB** (Export GLB) — Exportar GLB com sombreamento assado; modificadores sempre aplicados

## Assar AO (Bake AO)
1. Selecione os objetos (sem seleção — a cena inteira).
2. **Preparar** (Prepare) — Encontrar as superfícies para sombreamento nos objetos selecionados (ou na cena toda) e selecioná-las no modo edição; a seleção pode ser ajustada à mão
3. **Bake**
4. **Pré-visualizar AO** (Preview AO) — Mostrar o sombreamento assado no viewport (multiplica Base Color); nunca é salvo nem exportado
   - **Só AO** (AO Only) — Mostrar só a textura AO no viewport; nunca é salva nem exportada
5. **Exportar GLB** (Export GLB)

Ajustes: **Strength**, **Distância, m**, **Minimum**, **Peças pequenas até, m²**, **Samples**, **Resolution**. **Remover AO** (Clear AO) — Remover a UV e os nós do sombreamento assado.

⚠️ Antes de **File → Export → glTF 2.0** desligue a pré-visualização; **Exportar GLB** e salvar o .blend fazem isso sozinhos.

## Pré-visualizações e ícones (Previews & Icons)
- **Criar pré-visualização 1:1** (Create Preview 1:1) — Pré-visualização rápida
- **Criar ícone de forma 3:4** (Create Form Icon 3:4) — Renderizar um ícone do objeto selecionado (um render por ViewLayer)
- **Configurações de render** (Render Settings)
- **Configurações de Skybox** (Skybox Settings)
- **Configurações de Compositing** (Compositing Settings)

## Morph: Esticar por tamanho (Morph: Stretch by Size)
- **Calcular caixa inicial** (Calculate Start Box)
- **Morph de pontos** (Morph points)

## Custom Properties
- **Adicionar propriedades** (Add Custom Properties) — Adicionar propriedades de eixos e limites ao objeto selecionado
