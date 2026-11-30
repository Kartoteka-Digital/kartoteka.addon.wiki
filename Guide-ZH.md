[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · **中文**

# Kartoteka 插件 — 使用指南

所有面板都在 3D 视口侧边栏（`N`）→ **Kartoteka**。语言：跟随 Blender，或在插件偏好设置的 **Language** 中选择。

## Kartoteka Helper
- **快速应用** (Fast Apply) — 全部变换 → Unlink → Merge By Distance
- **放置轴心** (Place Pivot) — 选择轴心方向
- **添加修改器** (Add Modifiers) — Decimate Collapse、Decimate Planar、Weighted Normals
- **创建组** (Create New Group) — 创建对象组

## 对象上的材质 (Materials on the Objects)
- **按材质拆分** (Split by Materials) — 按材质槽将所选网格拆分为独立对象
- **UV 1 米** (UV Scale 1m) — 将活动 UV 缩放到 1 平方米贴图基准
- **世界空间 UV 1 米** (UV 1m World) — 按 1 平方米基准在世界空间投射 UV：墙面沿墙水平、竖直向上，地面和屋顶按 X/Y
- **重命名为标签** (Rename for Tag) — 将所选对象唯一的材质重命名为固定标签

## Quest 检查 (Quest Check)
- **按材质合并** (Merge by Material) — 将使用相同材质的网格合并为每种材质一个对象——减少 Quest 上的 draw call
- **调整为 2 的幂** (Resize to Power of Two) — 将图像边长调整为 2 的幂以便在 Quest 上压缩。UV 和平铺不变，结果打包进 .blend
- **全部调整为最接近值** (Resize All to Nearest) — 将所选对象中所有非 2 的幂图像调整为最接近的 2 的幂

## Kartoteka 导出 (Kartoteka Export)
- **导出 GLB** (Export GLB) — 导出带烘焙阴影的 GLB；始终应用修改器

## 烘焙 AO (Bake AO)
1. 选中对象（未选中时为整个场景）。
2. **准备** (Prepare) — 在所选对象（或整个场景）上查找需要阴影的表面，并在编辑模式下选中；可手动调整选择
3. **Bake**
4. **预览 AO** (Preview AO) — 在视口中显示烘焙阴影（与基础色相乘）；不会保存或导出
   - **仅 AO** (AO Only) — 在视口中只显示 AO 贴图；不会保存或导出
5. **导出 GLB** (Export GLB)

设置: **Strength**, **距离（米）**, **Minimum**, **小部件面积上限（平方米）**, **Samples**, **Resolution**. **清除 AO** (Clear AO) — 移除烘焙阴影的 UV 和节点.

⚠️ 使用 **File → Export → glTF 2.0** 前请关闭预览；**导出 GLB** 和保存 .blend 会自动关闭。

## 预览与图标 (Previews & Icons)
- **创建 1:1 预览** (Create Preview 1:1) — 快速对象预览
- **创建 3:4 形状图标** (Create Form Icon 3:4) — 渲染所选对象的图标（每个 ViewLayer 渲染一次）
- **渲染设置** (Render Settings)
- **Skybox 设置** (Skybox Settings)
- **Compositing 设置** (Compositing Settings)

## Morph: 按尺寸拉伸 (Morph: Stretch by Size)
- **计算起始包围盒** (Calculate Start Box)
- **点变形** (Morph points)

## Custom Properties
- **添加属性** (Add Custom Properties) — 为所选对象添加轴和限制属性
