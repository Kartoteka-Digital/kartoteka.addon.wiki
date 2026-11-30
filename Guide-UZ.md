[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · **Oʻzbekcha** · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka addoni — qo'llanma

Barcha panellar 3D ko'rinishning yon panelida (`N`) → **Kartoteka**. Til — Blender tili yoki addon sozlamalaridagi **Language**.

## Kartoteka Helper
- **Tezkor qo'llash** (Fast Apply) — Barcha transformatsiyalar → Unlink → Merge By Distance
- **Pivotni qo'yish** (Place Pivot) — Pivot yo'nalishini tanlang
- **Modifikatorlar qo'shish** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Guruh yaratish** (Create New Group) — Obyektlar guruhini yaratish

## Obyektlardagi materiallar (Materials on the Objects)
- **Materiallar bo'yicha ajratish** (Split by Materials) — Tanlangan meshlarni material slotlari bo'yicha obyektlarga ajratish
- **UV 1 m** (UV Scale 1m) — Faol UV ni 1 m² tekstura etaloniga masshtablash
- **Dunyo bo'yicha UV 1 m** (UV 1m World) — UV ni dunyo fazosida 1 m² etalon bilan proyeksiyalash: devorlar devor bo'ylab gorizontal va tik, pollar va tomlar X/Y bo'yicha
- **Teg uchun qayta nomlash** (Rename for Tag) — Tanlangan obyektlarning yagona materialini belgilangan tegga qayta nomlash

## Quest tekshiruvi (Quest Check)
- **Material bo'yicha birlashtirish** (Merge by Material) — Bir xil materialli meshlarni har material uchun bitta obyektga birlashtirish — Quest'da draw calls kamroq
- **Ikkining darajasiga keltirish** (Resize to Power of Two) — Rasm tomonlarini ikkining darajasiga keltirish, shunda Quest'da siqiladi. UV va tayling o'zgarmaydi, natija .blend ga joylanadi
- **Hammasini eng yaqiniga keltirish** (Resize All to Nearest) — Tanlangan obyektlarning ikkining darajasi bo'lmagan barcha rasmlarini eng yaqin darajaga keltirish

## Kartoteka eksporti (Kartoteka Export)
- **GLB eksport qilish** (Export GLB) — Pishirilgan soyali GLB eksport qilish; modifikatorlar doim qo'llaniladi

## AO pishirish (Bake AO)
1. Obyektlarni tanlang (hech narsa tanlanmasa — butun sahna).
2. **Tayyorlash** (Prepare) — Tanlangan obyektlarda (yoki butun sahnada) soya uchun sirtlarni topib, tahrirlash rejimida tanlash; tanlovni qo'lda tuzatish mumkin
3. **Bake**
4. **AO ko'rinishi** (Preview AO) — Pishirilgan soyani vyuportda ko'rsatish (Base Color ni ko'paytiradi); saqlanmaydi va eksport qilinmaydi
   - **Faqat AO** (AO Only) — Vyuportda faqat AO teksturasini ko'rsatish; saqlanmaydi va eksport qilinmaydi
5. **GLB eksport qilish** (Export GLB)

Sozlamalar: **Strength**, **Masofa, m**, **Minimum**, **Mayda qismlar, m² gacha**, **Samples**, **Resolution**. **AO ni olib tashlash** (Clear AO) — Pishirilgan soyaning UV va tugunlarini o'chirish.

⚠️ **File → Export → glTF 2.0** dan oldin ko'rinishni o'chiring; **GLB eksport qilish** va .blend saqlash buni o'zi qiladi.

## Ko'rinishlar va ikonkalar (Previews & Icons)
- **1:1 ko'rinish yaratish** (Create Preview 1:1) — Obyektning tezkor ko'rinishi
- **3:4 shakl ikonkasini yaratish** (Create Form Icon 3:4) — Tanlangan obyekt ikonkasini render qilish (har ViewLayer uchun bitta render)
- **Render sozlamalari** (Render Settings)
- **Skybox sozlamalari** (Skybox Settings)
- **Compositing sozlamalari** (Compositing Settings)

## Morph: O'lcham bo'yicha cho'zish (Morph: Stretch by Size)
- **Boshlang'ich boksni hisoblash** (Calculate Start Box)
- **Nuqtalar morfingi** (Morph points)

## Custom Properties
- **Xususiyatlar qo'shish** (Add Custom Properties) — Tanlangan obyektga o'qlar va cheklovlar xususiyatlarini qo'shish
