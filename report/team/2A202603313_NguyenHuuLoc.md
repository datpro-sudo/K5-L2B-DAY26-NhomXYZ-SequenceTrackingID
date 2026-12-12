# Báo cáo cá nhân — Nguyễn Hữu Lộc (2A202603313)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hữu Lộc
- MSSV: 2A202603313
- Email: nguyenhuuloc.122004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 3 (`3.json`)
- Khúc phụ trách (frame): 9–15 (gồm 2 frame gối 9 và 15)
- Vai trò trong nhóm: C · Giữ sổ ID (`SO_ID.csv`), kiểm chéo khúc D (frame 15–24)

## 2. Phần việc phụ trách

- Gán cuboid 3D dạng `Shape` trên CVAT cho khúc frame 9–15 ở Phase 1, bảo đảm bám sát 3 hình chiếu, đúng hướng, đáy chạm mặt đường và chỉ gán vật thấy trong ảnh camera, ≤ 40 m, ≥ 10 điểm LiDAR.
- Kiểm chéo khúc D (frame 15–24) và ghi nhận các lỗi cụ thể vào `KIEM_CHEO.md`, đồng thời thống nhất frame gối 9 với B và frame gối 15 với D.
- Ở Phase 2, nối các cuboid cùng vật thành `Track` trong khúc 9–15 (giữ `Shape` kèm `gid` cho vật chỉ xuất hiện 1 frame tại frame gối), tiếp nhận `gid` từ B ở frame 9, cấp `gid` mới cho vật xuất hiện ở frame 15 và quản lý sổ `SO_ID.csv` để bàn giao sang D.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Thống nhất với nhóm về ngưỡng 10 điểm LiDAR, phạm vi 40 m, cách căn đáy chạm mặt đường và quy ước không gán xe buýt vào lớp `Truck` trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành 83 cuboid 3D trên task `P1` cho 7 frame (9–15) gồm các lớp `Car`, `Van`, `Cyclist`, `Pedestrian`; xuất bản gốc vào `nop_bai/p1/goc/3.json` và bản làm việc `nop_bai/p1/3.json`, ghép Phase 1 đạt 0 bất đồng trên toàn bộ 308 khối.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc D (frame 15–24) và phát hiện 3 nhóm lỗi ghi vào `KIEM_CHEO.md` (bỏ sót xe đen thứ 2 đỗ bên trái tại x≈31.6, y≈7.0; đặt ngược hướng 180° cho 3 người đi bộ đi ra xa camera; thiếu thuộc tính `truncated = có` cho người áo trắng mép phải frame 15). D đã sửa đủ cả 3 lỗi, giúp frame gối 15 đạt 0 bất đồng.
- **Phase 2 (tracking & `gid`):** Chuyển đổi khúc 9–15 sang 13 Track (`gid` 1–11, 16, 17) và 3 Shape 1-frame tại frame gối (`gid` 12, 18 ở frame 9; cấp mới `gid` 19 cho người đi bộ vỉa hè xa bên phải ở frame 15). Cập nhật `frame_cuoi` và dòng `gid` 19 trong `SO_ID.csv`, xuất `nop_bai/p2/goc/3.json` và `nop_bai/p2/3.json`, bàn giao 10 vật đang hiện tại frame 15 (`gid` 2, 3, 6, 7, 8, 9, 10, 16, 17, 19) cho D.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Cần luôn đối chiếu đồng thời point cloud 360° với ảnh camera `rgb` để tránh gán nhầm các vật đã đi ra ngoài khung hình camera (ví dụ xe và nhóm người đi ngang hông xe ở frame 14–15).
- Việc kiểm tra kỹ hướng di chuyển giữa các frame giúp phát hiện nhanh lỗi đặt ngược hướng 180° trên người đi bộ và giữ sự nhất quán kích thước ở các frame gối.
- Quản lý sổ `SO_ID.csv` rõ ràng ngay từ đầu giúp bàn giao `gid` qua frame gối 9 và 15 trơn tru, tránh trùng hoặc tráo ID khi ghép toàn bộ 25 frame ở Phase 2.
