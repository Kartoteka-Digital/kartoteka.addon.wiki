[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · **Bahasa Indonesia** · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — panduan

Semua panel ada di sidebar viewport 3D (`N`) → **Kartoteka**. Bahasa: mengikuti Blender atau **Language** di preferensi add-on.

## Kartoteka Helper
- **Terapkan cepat** (Fast Apply) — Semua transformasi → Unlink → Merge By Distance
- **Letakkan pivot** (Place Pivot) — Pilih arah pivot
- **Tambah modifier** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Buat grup** (Create New Group) — Buat grup objek

## Material pada objek (Materials on the Objects)
- **Pisahkan per material** (Split by Materials) — Pisahkan mesh terpilih menjadi objek per slot material
- **UV 1 m** (UV Scale 1m) — Skalakan UV aktif ke acuan ubin 1 m²
- **UV 1 m dunia** (UV 1m World) — Proyeksikan UV di ruang dunia dengan acuan 1 m²: dinding horizontal sepanjang dinding dan tegak lurus, lantai dan atap menurut X/Y
- **Ganti nama untuk tag** (Rename for Tag) — Ganti nama satu-satunya material objek terpilih menjadi tag tetap

## Cek Quest (Quest Check)
- **Gabung per material** (Merge by Material) — Gabungkan mesh dengan material yang sama menjadi satu objek per material — lebih sedikit draw call di Quest
- **Ubah ke pangkat dua** (Resize to Power of Two) — Ubah sisi gambar ke pangkat dua agar dikompresi di Quest. UV dan tiling tetap; hasil dikemas ke .blend
- **Ubah semua ke terdekat** (Resize All to Nearest) — Ubah semua gambar bukan pangkat dua pada objek terpilih ke pangkat dua terdekat

## Ekspor Kartoteka (Kartoteka Export)
- **Ekspor GLB** (Export GLB) — Ekspor GLB dengan bayangan hasil bake; modifier selalu diterapkan

## Bake AO
1. Pilih objek (tanpa pilihan — seluruh scene).
2. **Siapkan** (Prepare) — Temukan permukaan untuk bayangan pada objek terpilih (atau seluruh scene) dan pilih di mode edit; pilihan bisa diubah manual
3. **Bake**
4. **Pratinjau AO** (Preview AO) — Tampilkan bayangan hasil bake di viewport (mengalikan Base Color); tidak pernah disimpan atau diekspor
   - **Hanya AO** (AO Only) — Tampilkan hanya tekstur AO di viewport; tidak pernah disimpan atau diekspor
5. **Ekspor GLB** (Export GLB)

Pengaturan: **Strength**, **Jarak, m**, **Minimum**, **Bagian kecil hingga, m²**, **Samples**, **Resolution**. **Hapus AO** (Clear AO) — Hapus UV dan node bayangan hasil bake.

⚠️ Sebelum **File → Export → glTF 2.0** matikan pratinjau; **Ekspor GLB** dan menyimpan .blend melakukannya otomatis.

## Pratinjau & ikon (Previews & Icons)
- **Buat pratinjau 1:1** (Create Preview 1:1) — Pratinjau objek cepat
- **Buat ikon bentuk 3:4** (Create Form Icon 3:4) — Render ikon objek terpilih (satu render per ViewLayer)
- **Pengaturan render** (Render Settings)
- **Pengaturan Skybox** (Skybox Settings)
- **Pengaturan Compositing** (Compositing Settings)

## Morph: Regangkan sesuai ukuran (Morph: Stretch by Size)
- **Hitung kotak awal** (Calculate Start Box)
- **Morph titik** (Morph points)

## Custom Properties
- **Tambah properti** (Add Custom Properties) — Tambahkan properti sumbu dan batas ke objek terpilih
