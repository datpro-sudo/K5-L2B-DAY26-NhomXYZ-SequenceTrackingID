# Báo cáo cá nhân — Lê Minh Thắng (2A202603292)

## 1. Thông tin thành viên

- Họ tên: Lê Minh Thắng
- MSSV: 2A202603292
- Email: —
- STT trong nhóm (khớp `<số>.json`): 4 (`4.json`)
- Khúc phụ trách (frame): 15–24 (frame gối 15 với C)
- Vai trò trong nhóm: D · QC, kiểm hướng và kích thước, tổng hợp báo cáo nhóm

## 2. Phần việc phụ trách

- Gán cuboid dạng `Shape` cho frame 15–24 ở Phase 1, gộp Track và gán `gid` cho cùng khúc ở Phase 2.
- Nhận `gid` từ C ở frame 15, cấp `gid` mới cho vật xuất hiện từ frame 16, cập nhật `SO_ID.csv`.
- Giữ `KIEM_CHEO.md`, kiểm chéo khúc A (frame 0–4), rà hướng và kích thước ở frame gối.
- Tổng hợp `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán frame 0 cùng nhóm; đề xuất cách xác định mũi khối bằng **Appearance → Cuboid orientation** (vạch đỏ = mũi khối) và đối chiếu ảnh `rgb` (thấy đuôi xe → `+X`, thấy đầu xe → `−X`).
- **Phase 1 (cuboid):** bản gốc `nop_bai/p1/goc/4.json` có 81 cuboid cho frame 15–24 (`Car`, `Van`, `Pedestrian`): xe van chạy ngược chiều, 3 xe đỗ bên trái, nhóm 3 người đi về phía camera, 2 người đứng cạnh tòa nhà, người áo trắng ở mép phải và người đi bộ ở xa (≤ 40 m, ≥ 10 điểm). Không gán xe buýt theo quyết định số 1 của nhóm.
- **Kiểm chéo & sửa lỗi:**
  - Kiểm chéo khúc A, ghi 5 lỗi vào `KIEM_CHEO.md`: 2 Pedestrian nằm sau xe ghi hình (không có trong ảnh camera), xe buýt gán `Truck`, 2 khối có đáy thấp hơn mặt đường 0,3–0,47 m, 2 xe sát ngưỡng 10 điểm. A đã sửa cả 5.
  - Sửa 3 lỗi C ghi cho khúc D: thêm xe đen thứ 2 (x≈31,6) ở frame 15, 16, 21; xoay 180° cho 3 người đi ra xa camera; đặt `truncated = có` cho người ở mép phải frame 15. So frame gối 15 giữa `3.json` và `4.json`: 10/10 vật khớp lớp, lệch hướng 0°, lệch kích thước < 5%.
- **Phase 2 (tracking & `gid`):** khúc 15–24 có 15 Track và 2 Shape 1-frame. Nhận đúng 10 `gid` C bàn giao ở frame 15 (2, 3, 6, 7, 8, 9, 10, 16, 17, 19), dùng lại `gid=18` cho xe đỗ xa hiện lại ở frame 20–24, cấp mới `gid` 20–25. `gid=3` bị van che hẳn ở frame 17–20 nên giữ một Track và đặt **Occluded**; vật rời vùng gán được đặt **Outside**. Sau kiểm chéo của B, sửa `gid=18` ở frame 20–24 về hướng `+X` và kích thước 3,40 × 1,59 × 1,42 m (đối chiếu đèn hậu, biển số sau trên ảnh `rgb`). Ghép thử `--track` với đủ 4 tệp: 25 Track, 0 dòng bất đồng.
- **Báo cáo nhóm:** viết `report/team/group_report.md` (số liệu bất đồng Phase 1: 30 → 0, Phase 2: 0 → 0; ba ca khó; đề xuất bổ sung guideline).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md` (5 dòng D → A, 3 dòng C → D, 1 dòng B → D), `SO_ID.csv` (`gid` 20–25, cập nhật `frame_cuoi` các `gid` 2, 3, 6–10, 16–19), `report/team/group_report.md`

**Sử dụng AI:** Theo cho phép của mentor và trưởng nhóm khi lớp gần hết giờ, tôi dùng trợ lý AI để đề xuất vị trí cuboid Phase 1 và cách gộp Track Phase 2 trong khúc 15–24 (tách cụm điểm LiDAR, đối chiếu ảnh camera), và hỗ trợ lệnh Git, kiểm tra số liệu, soạn báo cáo. Tôi đã kiểm tra lại từng frame trên CVAT (ba hình chiếu, ảnh `rgb`, **Color by → Instance**) và chịu trách nhiệm về kết quả. Các quyết định về lớp, hướng và `gid` được đối chiếu với guideline và thống nhất với nhóm qua `KIEM_CHEO.md`.

## 5. Tự đánh giá và bài học rút ra

- Point cloud quét 360° nhưng chỉ được gán vật thấy trong camera trước. Phải xác định phía trước bằng trục đỏ và mốc trong ảnh trước khi gán.
- Hướng xe đỗ phải xem đèn pha/đèn hậu trên ảnh của **chính xe đó**. Tôi từng suy hướng `gid=18` theo các xe bên cạnh nên sai 180°, và lỗi này chỉ phát hiện qua kiểm chéo vì xe vắng ở frame 10–19.
- Vật bị che hẳn vài frame (xe sau van) dễ bị bỏ sót ở Phase 1; cần tua cả khúc để thấy vật hiện lại, rồi ở Phase 2 giữ một Track với Occluded.
- Giữ một kích thước cố định cho mỗi vật ngay từ Phase 1 giúp Phase 2 không phải sửa lại.
