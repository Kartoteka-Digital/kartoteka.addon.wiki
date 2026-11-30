[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · **Azərbaycanca** · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka əlavəsi — bələdçi

Bütün panellər 3D görünüşün yan panelindədir (`N`) → **Kartoteka**. Dil — Blender-in dili və ya əlavə ayarlarındakı **Language**.

## Kartoteka Helper
- **Sürətli tətbiq** (Fast Apply) — Bütün çevrilmələr → Unlink → Merge By Distance
- **Pivotu yerləşdir** (Place Pivot) — Pivot istiqamətini seçin
- **Modifikator əlavə et** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Qrup yarat** (Create New Group) — Obyektlər qrupu yarat

## Obyektlərin materialları (Materials on the Objects)
- **Materiallara görə ayır** (Split by Materials) — Seçilmiş meşləri material slotlarına görə obyektlərə ayır
- **UV 1 m** (UV Scale 1m) — Aktiv UV-ni 1 m² tekstura etalonuna miqyasla
- **Dünya üzrə UV 1 m** (UV 1m World) — UV-ni dünya fəzasında 1 m² etalonla proyeksiya et: divarlar divar boyu üfüqi və şaquli, döşəmələr və damlar X/Y üzrə
- **Teq üçün adını dəyiş** (Rename for Tag) — Seçilmiş obyektlərin yeganə materialının adını sabit teqə dəyiş

## Quest yoxlaması (Quest Check)
- **Materiala görə birləşdir** (Merge by Material) — Eyni materiallı meşləri hər material üçün bir obyektdə birləşdir — Quest-də daha az draw call
- **İkinin qüvvətinə gətir** (Resize to Power of Two) — Şəklin tərəflərini ikinin qüvvətinə gətir ki, Quest-də sıxılsın. UV və təkrarlanma dəyişmir, nəticə .blend-ə qablaşdırılır
- **Hamısını ən yaxına gətir** (Resize All to Nearest) — Seçilmiş obyektlərin ikinin qüvvəti olmayan bütün şəkillərini ən yaxın qüvvətə gətir

## Kartoteka ixracı (Kartoteka Export)
- **GLB ixrac et** (Export GLB) — Bişirilmiş kölgəli GLB ixrac et; modifikatorlar həmişə tətbiq olunur

## AO bişir (Bake AO)
1. Obyektləri seçin (heç nə seçilməyibsə — bütün səhnə).
2. **Hazırla** (Prepare) — Seçilmiş obyektlərdə (və ya bütün səhnədə) kölgə üçün səthləri tap və redaktə rejimində seç; seçimi əllə düzəltmək olar
3. **Bake**
4. **AO önbaxışı** (Preview AO) — Bişirilmiş kölgəni görünüşdə göstər (Base Color-u vurur); saxlanmır və ixrac olunmur
   - **Yalnız AO** (AO Only) — Görünüşdə yalnız AO teksturasını göstər; saxlanmır və ixrac olunmur
5. **GLB ixrac et** (Export GLB)

Ayarlar: **Strength**, **Məsafə, m**, **Minimum**, **Kiçik hissələr, m²-yə qədər**, **Samples**, **Resolution**. **AO-nu sil** (Clear AO) — Bişirilmiş kölgənin UV və düyünlərini sil.

⚠️ **File → Export → glTF 2.0** öncəsi önbaxışı söndürün; **GLB ixrac et** və .blend saxlanması bunu özü edir.

## Önbaxışlar və ikonlar (Previews & Icons)
- **1:1 önbaxış yarat** (Create Preview 1:1) — Obyektin sürətli önbaxışı
- **3:4 forma ikonu yarat** (Create Form Icon 3:4) — Seçilmiş obyektin ikonunu render et (hər ViewLayer üçün bir render)
- **Render ayarları** (Render Settings)
- **Skybox ayarları** (Skybox Settings)
- **Compositing ayarları** (Compositing Settings)

## Morph: Ölçüyə görə dartma (Morph: Stretch by Size)
- **Başlanğıc qutunu hesabla** (Calculate Start Box)
- **Nöqtələrin morfinqi** (Morph points)

## Custom Properties
- **Xüsusiyyət əlavə et** (Add Custom Properties) — Seçilmiş obyektə ox və məhdudiyyət xüsusiyyətləri əlavə et
