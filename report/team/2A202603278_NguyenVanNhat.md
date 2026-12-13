# Báo cáo cá nhân — Nguyễn Văn Nhất (2A202603278)

## 1. Thông tin thành viên

- **Họ tên** Nguyễn Văn Nhất
- **MSSV** 2A202603278
- **Email** nhatnvedelz@gmail.com
- **STT trong nhóm** 2 (`2.json`)
- **Khúc phụ trách** Frame 4–9
- **Vai trò** B, giữ guideline

## 2. Phần việc phụ trách

Phụ trách frame 4–9 trong cả hai phase và giữ sổ quyết định về guideline. Hai điểm bàn giao của khúc B là frame 4 với Đạt và frame 9 với Lộc. Phần kiểm chéo được phân công cho tôi là khúc 9–15 của Lộc.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh frame 0 và 12.** Đây là hai frame dùng để so số vật, lớp, kích thước và hướng. Sổ quyết định hiện chỉ lưu ca xe buýt ở khúc A, chưa có số liệu đối chiếu riêng cho hai frame hiệu chỉnh.
- **Phase 1 (cuboid).** Tôi gán các cuboid dạng Shape cho frame 4–9. Bản gốc trước kiểm chéo có 92 cuboid. Bản làm việc sau khi nhóm thống nhất có 96 cuboid, trong đó 16 khối ở frame 4 và 14 khối ở frame 9.
- **Kiểm chéo và sửa lỗi.** Tôi ghi quyết định xe buýt không gán lớp `Truck` và sửa lớp xe van xanh ở frame 9 từ `Car` sang `Van`. Bản Phase 1 đã chốt dùng nhãn `Van` cho xe này xuyên suốt frame 4–9. Ở Phase 2, biên bản ghi nhận `gid=18` lệch hướng 180° giữa khúc B và D, kèm chênh lệch chiều dài 3,40 m và 3,95 m. Sau khi đối chiếu ảnh RGB frame 22–24 (thấy đèn hậu và biển số sau), D đã sửa frame 20–24 về hướng `+X` và kích thước 3,40 × 1,59 × 1,42 m khớp với khúc B.
- **Phase 2 (tracking và `gid`).** Phần tracking có hỗ trợ AI để nối các cuboid Phase 1 trong CVAT, tạo 18 Track và giữ các `gid` từ 1 đến 18 của Đạt. Kiểm tra tự động frame 4 cho kết quả 0 sai khác với bản A. Ở frame 9, danh sách bàn giao cho Lộc gồm 14 `gid` đang hiện (`1–12`, `17`, `18`). ID mới tiếp theo là `19`.

## 4. Bằng chứng

- Phase 1 gồm [bản gốc cá nhân](../../nop_bai/p1/goc/2.json) và [bản làm việc](../../nop_bai/p1/2.json).
- Phase 2 gồm [bản gốc cá nhân](../../nop_bai/p2/goc/2.json) và [bản làm việc](../../nop_bai/p2/2.json).
- Tài liệu đối chiếu gồm [sổ quyết định](../../QUYET_DINH.md), [biên bản kiểm chéo](../../KIEM_CHEO.md) và [sổ ID](../../SO_ID.csv).

## 5. Tự đánh giá và bài học rút ra

Bản làm việc đã thống nhất lớp và ID tại hai frame gối. Ca `gid=18` cho thấy giới hạn của bước kiểm tự động ở frame gối. Xe vắng ở frame 10–19 nên chênh lệch hướng chỉ lộ ra khi so trước và sau lúc xe xuất hiện lại. Khi kiểm Track có khoảng gián đoạn, cần đối chiếu đầu xe trên ảnh RGB, rồi so trục và kích thước khối trong point cloud ở cả hai đoạn.
