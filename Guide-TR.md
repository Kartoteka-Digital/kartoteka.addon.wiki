[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · **Türkçe** · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Kartoteka Addon — kılavuz

Tüm paneller 3D görünümün kenar çubuğunda (`N`) → **Kartoteka**. Dil: Blender'ınki veya eklenti tercihlerindeki **Language**.

## Kartoteka Helper
- **Hızlı uygula** (Fast Apply) — Tüm dönüşümler → Unlink → Merge By Distance
- **Pivotu yerleştir** (Place Pivot) — Pivot yönünü seçin
- **Değiştirici ekle** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Grup oluştur** (Create New Group) — Bir nesne grubu oluştur

## Nesnelerin malzemeleri (Materials on the Objects)
- **Malzemelere göre ayır** (Split by Materials) — Seçili meshleri malzeme yuvalarına göre nesnelere ayır
- **UV 1 m** (UV Scale 1m) — Etkin UV'yi 1 m² karo referansına ölçekle
- **Dünya UV 1 m** (UV 1m World) — UV'yi dünya uzayında 1 m² referansla yansıt: duvarlar duvar boyunca yatay ve dikey, zeminler ve çatılar X/Y'ye göre
- **Etiket için yeniden adlandır** (Rename for Tag) — Seçili nesnelerin tek malzemesini sabit bir etikete yeniden adlandır

## Quest kontrolü (Quest Check)
- **Malzemeye göre birleştir** (Merge by Material) — Aynı malzemeyi kullanan meshleri malzeme başına tek nesnede birleştir — Quest'te daha az draw call
- **İkinin kuvvetine boyutlandır** (Resize to Power of Two) — Görselin kenarlarını ikinin kuvvetine getir, böylece Quest'te sıkıştırılır. UV ve döşeme aynı kalır; sonuç .blend içine paketlenir
- **Tümünü en yakına boyutlandır** (Resize All to Nearest) — Seçili nesnelerdeki ikinin kuvveti olmayan tüm görselleri en yakın ikinin kuvvetine boyutlandır

## Kartoteka dışa aktarma (Kartoteka Export)
- **GLB dışa aktar** (Export GLB) — Pişirilmiş gölgeyle GLB dışa aktar; değiştiriciler her zaman uygulanır

## AO pişir (Bake AO)
1. Nesneleri seçin (seçim yoksa — tüm sahne).
2. **Hazırla** (Prepare) — Seçili nesnelerde (veya tüm sahnede) gölgelendirilecek yüzeyleri bul ve düzenleme modunda seç; seçim elle düzeltilebilir
3. **Bake**
4. **AO önizleme** (Preview AO) — Pişirilmiş gölgeyi görünümde göster (Base Color ile çarpar); asla kaydedilmez veya dışa aktarılmaz
   - **Yalnızca AO** (AO Only) — Görünümde yalnızca AO dokusunu göster; asla kaydedilmez veya dışa aktarılmaz
5. **GLB dışa aktar** (Export GLB)

Ayarlar: **Strength**, **Mesafe, m**, **Minimum**, **Küçük parçalar, m²'ye kadar**, **Samples**, **Resolution**. **AO'yu kaldır** (Clear AO) — Pişirilmiş gölgenin UV'sini ve düğümlerini kaldır.

⚠️ **File → Export → glTF 2.0** öncesinde önizlemeyi kapatın; **GLB dışa aktar** ve .blend kaydetme bunu kendiliğinden yapar.

## Önizlemeler ve simgeler (Previews & Icons)
- **1:1 önizleme oluştur** (Create Preview 1:1) — Hızlı nesne önizlemesi
- **3:4 form simgesi oluştur** (Create Form Icon 3:4) — Seçili nesnenin simgesini işle (ViewLayer başına bir render)
- **Render ayarları** (Render Settings)
- **Skybox ayarları** (Skybox Settings)
- **Compositing ayarları** (Compositing Settings)

## Morph: Boyuta göre germe (Morph: Stretch by Size)
- **Başlangıç kutusunu hesapla** (Calculate Start Box)
- **Nokta morph** (Morph points)

## Custom Properties
- **Özellik ekle** (Add Custom Properties) — Seçili nesneye eksen ve sınır özellikleri ekle
