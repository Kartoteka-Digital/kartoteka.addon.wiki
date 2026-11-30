[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · [Беларуская](Guide-BE) · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · **Tiếng Việt** · [中文](Guide-ZH)

# Kartoteka Addon — hướng dẫn

Tất cả bảng nằm ở thanh bên của viewport 3D (`N`) → **Kartoteka**. Ngôn ngữ: theo Blender hoặc **Language** trong tùy chọn add-on.

## Kartoteka Helper
- **Áp dụng nhanh** (Fast Apply) — Mọi phép biến đổi → Unlink → Merge By Distance
- **Đặt pivot** (Place Pivot) — Chọn hướng pivot
- **Thêm modifier** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Tạo nhóm** (Create New Group) — Tạo nhóm đối tượng

## Vật liệu trên đối tượng (Materials on the Objects)
- **Tách theo vật liệu** (Split by Materials) — Tách các mesh đã chọn thành đối tượng theo slot vật liệu
- **UV 1 m** (UV Scale 1m) — Co giãn UV hiện hành theo ô chuẩn 1 m²
- **UV 1 m theo thế giới** (UV 1m World) — Chiếu UV trong không gian thế giới theo chuẩn 1 m²: tường nằm ngang dọc theo tường và thẳng đứng, sàn và mái theo X/Y
- **Đổi tên theo tag** (Rename for Tag) — Đổi tên vật liệu duy nhất của các đối tượng đã chọn thành tag cố định

## Kiểm tra Quest (Quest Check)
- **Gộp theo vật liệu** (Merge by Material) — Gộp các mesh cùng vật liệu thành một đối tượng mỗi vật liệu — ít draw call hơn trên Quest
- **Đổi sang lũy thừa của hai** (Resize to Power of Two) — Đưa các cạnh ảnh về lũy thừa của hai để được nén trên Quest. UV và lặp lại giữ nguyên; kết quả được đóng gói vào .blend
- **Đổi tất cả sang gần nhất** (Resize All to Nearest) — Đổi mọi ảnh không phải lũy thừa của hai của các đối tượng đã chọn sang lũy thừa gần nhất

## Xuất Kartoteka (Kartoteka Export)
- **Xuất GLB** (Export GLB) — Xuất GLB có bóng đã bake; modifier luôn được áp dụng

## Bake AO
1. Chọn các đối tượng (không chọn gì — toàn cảnh).
2. **Chuẩn bị** (Prepare) — Tìm các bề mặt cần đổ bóng trên đối tượng đã chọn (hoặc toàn cảnh) và chọn chúng ở chế độ chỉnh sửa; có thể chỉnh lựa chọn bằng tay
3. **Bake**
4. **Xem trước AO** (Preview AO) — Hiển thị bóng đã bake trong viewport (nhân Base Color); không bao giờ được lưu hay xuất
   - **Chỉ AO** (AO Only) — Chỉ hiển thị texture AO trong viewport; không bao giờ được lưu hay xuất
5. **Xuất GLB** (Export GLB)

Cài đặt: **Strength**, **Khoảng cách, m**, **Minimum**, **Chi tiết nhỏ đến, m²**, **Samples**, **Resolution**. **Xóa AO** (Clear AO) — Xóa UV và node của bóng đã bake.

⚠️ Trước **File → Export → glTF 2.0** hãy tắt xem trước; **Xuất GLB** và lưu .blend tự làm việc này.

## Xem trước & biểu tượng (Previews & Icons)
- **Tạo xem trước 1:1** (Create Preview 1:1) — Xem trước nhanh đối tượng
- **Tạo biểu tượng hình 3:4** (Create Form Icon 3:4) — Render biểu tượng của đối tượng đã chọn (một render cho mỗi ViewLayer)
- **Cài đặt render** (Render Settings)
- **Cài đặt Skybox** (Skybox Settings)
- **Cài đặt Compositing** (Compositing Settings)

## Morph: Kéo giãn theo kích thước (Morph: Stretch by Size)
- **Tính hộp ban đầu** (Calculate Start Box)
- **Biến hình điểm** (Morph points)

## Custom Properties
- **Thêm thuộc tính** (Add Custom Properties) — Thêm thuộc tính trục và giới hạn cho đối tượng đã chọn
