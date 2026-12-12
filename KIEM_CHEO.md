# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | D (Thắng) → A (Đạt) | 0 | 2 Pedestrian ở x≈-6.6, y≈-5.4/-4.7 | Nằm sau xe ghi hình, không thấy trong ảnh camera → thừa, đề nghị xóa | Đã xóa hai khối khỏi bản làm việc của A |
| P1 | D (Thắng) → A (Đạt) | 0–4 | Xe buýt gán Truck (uncertain=có) | Guideline: Truck = xe tải, đầu kéo, không nhắc xe buýt. B đã chốt không gán xe buýt vào lớp `Truck` (quyết định số 1 trong [QUYET_DINH.md](QUYET_DINH.md)). | Đã xóa năm khối xe buýt khỏi bản làm việc của A |
| P1 | D (Thắng) → A (Đạt) | 1, 3 | Car x≈36.9 y≈6.3 | Đáy khối thấp hơn mặt đường ~0.3 m (ăn xuống đất) → nâng khối lên | Đã tách hai cụm xe. Đáy xe gần ở frame 1 được nâng từ −1.70 m lên −1.48 m. Xe gần ở frame 3 chỉ có 4 điểm hỗ trợ sau khi tách nên bỏ khối. Xe xa được gán riêng |
| P1 | D (Thắng) → A (Đạt) | 1 | Van x≈40.3 y≈3.7 | Đáy thấp hơn mặt đường ~0.47 m, vật ở sát ngưỡng 40 m → kiểm lại khoảng cách và đáy | Căn lại đáy ở −1.66 m theo điểm mặt đường lân cận. Tâm khối cách xe ghi hình khoảng 39.5 m |
| P1 | D (Thắng) → A (Đạt) | 2–4 | Car x≈31.9 và x≈36.9 | Chỉ khoảng 10–16 điểm trong khối, sát ngưỡng 10 điểm → xác nhận lại | Xe x≈31.9 lần lượt có 12, 14 và 11 điểm hỗ trợ. Xe gần x≈36.4 còn 10 điểm ở frame 2 và 4 điểm ở mỗi frame 3–4 sau khi tách khỏi xe xa x≈39.9. Giữ xe gần ở frame 2, bỏ ở frame 3–4 |
| P1 | C (Lộc) → D (Thắng) | 15–21 | Car (xe đen thứ 2 đỗ sau Mercedes, x≈31.6, y≈7.0) | Bỏ sót xe đen thứ 2 đỗ bên trái (thấy rõ trong ảnh camera và có >40 điểm LiDAR ở frame 15; khúc D mới bắt đầu gán từ frame 22) | đã sửa: thêm ở frame 15, 16, 21; frame 17–20 bị van che hẳn (0–2 điểm) nên không gán; frame 22–24 dời về x≈31.6, y≈7.0 cho khớp C |
| P1 | C (Lộc) → D (Thắng) | 15–17 | 2 Pedestrian vỉa hè trái (x≈24.4, y≈8.3 & 8.8) và Pedestrian áo trắng mép phải (x≈23.4, y≈-8.8) | Hướng cuboid đặt ngược 180° (`rz≈3.14`, hướng `-X`), trong khi 3 người này đang đi ra xa camera theo chiều `+X` (`rz≈0`) | đã sửa (rz = 0) |
| P1 | C (Lộc) → D (Thắng) | 15 | Pedestrian áo trắng mép phải (x≈23.4, y≈-8.8) | Bị cắt ở mép phải ảnh camera nhưng đang để `truncated = không` → sửa thành `có` | đã sửa |
| P1 | A (Đạt) → B (Nhất) | 4–9 | Xe buýt giữa đường | Bản làm việc của B vẫn gán lớp `Truck` ở cả sáu frame. Cần áp dụng quyết định số 1 của nhóm xuyên suốt đoạn này | Chờ B đối chiếu và xuất lại |
| P1 | A (Đạt) → B (Nhất) | 4, 9 | Xe van xanh chạy ngược chiều, x≈37.7 ở frame 4 và x≈33.3 ở frame 9 | B gán `Car`, A và C gán `Van`. Ảnh cho thấy thân cao dạng minibus. Rà lại lớp xuyên suốt khúc B | Chờ B đối chiếu và xuất lại |
| P1 | A (Đạt) → B (Nhất) | 4 | Car đỗ bên trái ở x≈31.9, y≈6.3 | Bản B thiếu xe này. A xác nhận có xe trong ảnh và 11 điểm LiDAR hỗ trợ | Chờ B đối chiếu và xuất lại |
| P1 | A (Đạt) → B (Nhất) | 4 | Người đi bộ và người đi xe đạp ở frame gối | Lệnh ghép vẫn báo lệch kích thước trên 15% ở một số khối. So lại kích thước từng vật trên Top, Side và Front, rồi thống nhất trước khi ghép lại | Chờ A và B đối chiếu cùng nhau |
