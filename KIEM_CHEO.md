# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | D (Thắng) → A (Đạt) | 0 | 2 Pedestrian ở x≈-6.6, y≈-5.4/-4.7 | Nằm sau xe ghi hình, không thấy trong ảnh camera → thừa, đề nghị xóa | chưa |
| P1 | D (Thắng) → A (Đạt) | 0–4 | Xe buýt gán Truck (uncertain=có) | Guideline: Truck = xe tải, đầu kéo, không nhắc xe buýt. B đã chốt không gán xe buýt vào lớp `Truck` (quyết định số 1 trong [QUYET_DINH.md](QUYET_DINH.md)). | Chờ A sửa |
| P1 | D (Thắng) → A (Đạt) | 1, 3 | Car x≈36.9 y≈6.3 | Đáy khối thấp hơn mặt đường ~0.3 m (ăn xuống đất) → nâng khối lên | chưa |
| P1 | D (Thắng) → A (Đạt) | 1 | Van x≈40.3 y≈3.7 | Đáy thấp hơn mặt đường ~0.47 m, vật ở sát ngưỡng 40 m → kiểm lại khoảng cách và đáy | chưa |
| P1 | D (Thắng) → A (Đạt) | 2–4 | Car x≈31.9 và x≈36.9 | Chỉ khoảng 10–16 điểm trong khối, sát ngưỡng 10 điểm → xác nhận lại | chưa |
| P1 | C (Lộc) → D (Thắng) | 15–21 | Car (xe đen thứ 2 đỗ sau Mercedes, x≈31.6, y≈7.0) | Bỏ sót xe đen thứ 2 đỗ bên trái (thấy rõ trong ảnh camera và có >40 điểm LiDAR ở frame 15; khúc D mới bắt đầu gán từ frame 22) | đã sửa: thêm ở frame 15, 16, 21; frame 17–20 bị van che hẳn (0–2 điểm) nên không gán; frame 22–24 dời về x≈31.6, y≈7.0 cho khớp C |
| P1 | C (Lộc) → D (Thắng) | 15–17 | 2 Pedestrian vỉa hè trái (x≈24.4, y≈8.3 & 8.8) và Pedestrian áo trắng mép phải (x≈23.4, y≈-8.8) | Hướng cuboid đặt ngược 180° (`rz≈3.14`, hướng `-X`), trong khi 3 người này đang đi ra xa camera theo chiều `+X` (`rz≈0`) | đã sửa (rz = 0) |
| P1 | C (Lộc) → D (Thắng) | 15 | Pedestrian áo trắng mép phải (x≈23.4, y≈-8.8) | Bị cắt ở mép phải ảnh camera nhưng đang để `truncated = không` → sửa thành `có` | đã sửa |