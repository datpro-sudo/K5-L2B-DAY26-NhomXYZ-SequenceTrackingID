# Báo cáo cá nhân — Nguyễn Tiến Đạt (2A202603289)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Tiến Đạt
- MSSV: 2A202603289
- STT: 1, tương ứng với `1.json` trong mỗi phase
- Khúc phụ trách: frame 0–4, gối với Nhất tại frame 4
- Vai trò: A · Trưởng nhóm, quản lý fork và ghép bài

## 2. Phần việc phụ trách

- Chuẩn bị fork và bộ sổ nhóm. Thiết lập task `P1` trên CVAT, gán cuboid cho frame 0–4 và giữ bản trước kiểm chéo.
- Kiểm chéo đoạn của Nhất, xử lý các mục Thắng ghi cho đoạn của Đạt và đối chiếu frame gối trước khi ghép.
- Theo dõi vật thể trong đoạn 0–4, cấp `gid` đầu chuỗi và bàn giao các ID đang hiện tại frame 4. Nhận bản xuất của các thành viên để ghép và tự kiểm toàn chuỗi.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh frame 0 và 12.** Rà cuboid trên ảnh RGB và LiDAR, chú ý người bị che và người ở sát mép ảnh. Dùng ngưỡng 10 điểm LiDAR và quy ước về xe buýt trong sổ quyết định khi xử lý kiểm chéo.
- **Phase 1.** Bản gốc có 90 Shape trong frame 0–4. Sau kiểm chéo, bản làm việc dùng để ghép còn 85 Shape. Đã bỏ các khối ở ngoài ảnh và các khối xe buýt, rà các cụm xe đỗ và đối chiếu với Nhất tại frame 4. Bản ghép nhóm có 308 cuboid trên 25 frame và 0 dòng bất đồng tại lần ghép chốt.
- **Phase 2.** Nối 85 cuboid thành 18 Track và cấp `gid` 1–18. Bàn giao 16 ID đang hiện ở frame 4 cho Nhất, kèm hai ID có thể dùng lại khi vật xuất hiện lại. Ghép bốn bản thành 25 Track trên 25 frame.
- **Kiểm chéo toàn chuỗi.** Đối chiếu ca `gid 18` giữa các đoạn xuất hiện. Bản ghép cuối dùng bản Thắng đã sửa theo bằng chứng RGB ở frame 22–24, với hướng `+X` và kích thước 3,40 × 1,59 × 1,42 m. Lệnh ghép báo 0 dòng sai khác ở frame gối, còn ca này được phát hiện qua kiểm chéo ngoài frame gối.

## 4. Bằng chứng

- Bản gốc cá nhân: [Phase 1](../../nop_bai/p1/goc/1.json) và [Phase 2](../../nop_bai/p2/goc/1.json).
- Bản làm việc: [Phase 1](../../nop_bai/p1/1.json) và [Phase 2](../../nop_bai/p2/1.json).
- Bản ghép nhóm: [Phase 1](../../nop_bai/p1/nhom.json) và [Phase 2](../../nop_bai/p2/nhom.json).
- Hồ sơ phối hợp: [sổ quyết định](../../QUYET_DINH.md), [biên bản kiểm chéo](../../KIEM_CHEO.md) và [sổ ID](../../SO_ID.csv).

## 5. Tự đánh giá và bài học rút ra

- Frame gối giúp bắt sai khác giữa hai đoạn liền nhau. Các vật xuất hiện lại sau nhiều frame cần được so riêng về nhận dạng, hướng và kích thước, như trường hợp `gid 18`.
- Khi bàn giao ID, mô tả vị trí và ngoại hình giúp thành viên kế tiếp nhận ra đúng vật, đặc biệt với người ở mép ảnh hoặc xe đỗ có thể bị che qua nhiều frame.
- Giữ bản gốc ngay sau khi xuất giúp đối chiếu chính xác phần sửa theo kiểm chéo và tái tạo bản ghép từ các bản làm việc đã chốt.
