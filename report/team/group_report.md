# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: NhomXYZ (lớp L2B)
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

| STT | Thành viên | Khúc | Vai trò |
|---:|---|---|---|
| 1 | Nguyễn Tiến Đạt | 0–4 | A · Trưởng nhóm, ghép và tự kiểm |
| 2 | Nguyễn Văn Nhất | 4–9 | B · Giữ guideline (`QUYET_DINH.md`) |
| 3 | Nguyễn Hữu Lộc | 9–15 | C · Giữ sổ ID (`SO_ID.csv`) |
| 4 | Lê Minh Thắng | 15–24 | D · QC, kiểm hướng và kích thước, tổng hợp báo cáo nhóm |

## 2. Quy trình phối hợp và hiệu chỉnh

- **Hiệu chỉnh frame 0 và 12:** cả nhóm gán độc lập rồi so số vật, lớp, hướng và kích thước. Nhóm không lưu bảng số liệu riêng cho hai frame này; các điểm thống nhất được đưa vào quy trình và sổ quyết định:
  - Chỉ gán vật thấy trong ảnh camera `rgb` (camera trước), cách xe ghi hình ≤ 40 m, có ≥ 10 điểm LiDAR. Point cloud quét 360° nên vật phía sau hoặc ngang hông xe không gán.
  - Xác định mũi khối bằng **Appearance → Cuboid orientation** (vạch đỏ là mũi khối), đối chiếu ảnh `rgb`: thấy đuôi xe thì mũi khối chỉ ra xa camera (`+X`), thấy đầu xe thì quay về camera (`−X`).
  - Đáy khối chạm mặt đường, kiểm trên hình chiếu Side.
- **Sổ quyết định:** quyết định số 1 trong [QUYET_DINH.md](../../QUYET_DINH.md): không gán xe buýt vào lớp `Truck`.
- **Kiểm chéo theo vòng A → B → C → D → A:** mỗi lỗi được ghi vào [KIEM_CHEO.md](../../KIEM_CHEO.md) với phase, frame, vật, vấn đề và trạng thái. Chủ khúc sửa trên CVAT, xuất lại `<số>.json`, giữ nguyên bản trong `goc/`.
- **Bàn giao `gid` (Phase 2):** A → B ở frame 4, B → C ở frame 9, C → D ở frame 15. Người nhận dùng lại `gid` của vật còn hiện rồi mới cấp số mới; mọi `gid` được ghi vào [SO_ID.csv](../../SO_ID.csv) (25 `gid`, khớp 25 Track trong `nop_bai/p2/nhom.json`).

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 30 | 0 | Khác tập vật và kích thước ở frame gối (frame 4 và 9: xe đỗ, xe van, người sát mép ảnh) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Không có dòng nào. Một lỗi lệch hướng 180° (`gid=18`) chỉ phát hiện được bằng kiểm chéo thủ công (ca khó 2) |

Ngoài các dòng bất đồng ở frame gối, biên bản kiểm chéo ghi **14 lỗi** trong khúc (P1: 13, P2: 1), tất cả đã xử lý: thừa khối sau xe ghi hình, xe buýt gán `Truck`, đáy khối ăn xuống mặt đường, vật sát ngưỡng 10 điểm, sót xe bị che, ngược hướng người đi bộ, thiếu `truncated`, sai lớp `Car`/`Van`.

## 4. Ba ca khó nhất

1. **Xe buýt giữa đường (frame 0–9).** A và B gán `Truck` với `uncertain=có`, D không gán. Guideline định nghĩa `Truck` là xe tải, đầu kéo, không nhắc xe buýt, và 5 lớp của bài không có lớp riêng cho xe buýt. **Chốt:** không gán xe buýt (quyết định số 1). A xóa 5 khối, B xóa 6 khối. **Lý do:** gán vào lớp không đúng định nghĩa sẽ tạo khối sai lớp; giữ một quy ước cho cả chuỗi để Track không đứt giữa các khúc.
2. **`gid=18`, xe con đỗ xa bên trái (frame 1–9 và 20–24).** Khúc B đặt mũi `+X`, dài 3,40 m; khúc D đặt `−X`, dài 3,95 m (lệch 180° và 16%). Xe vắng ở frame 10–19 nên `khac_biet_p2.csv` không báo; B phát hiện khi kiểm chéo thủ công. **Chốt:** ảnh `rgb` frame 22–24 thấy rõ đèn hậu và biển số sau → đầu xe hướng `+X`, khúc B đúng. D sửa frame 20–24 về `rz=0`, kích thước 3,40 × 1,59 × 1,42 m giống B, rồi A ghép lại Phase 2. **Lý do:** một Track phải giữ một hướng và một kích thước; hướng xe đỗ phải đối chiếu ảnh, không suy ra từ hướng xe khác.
3. **Xe đen thứ 2 đỗ bên trái, `gid=3` (frame 15–24).** Ở Phase 1, D bỏ sót xe ở frame 15–21 vì xe bị xe van chạy ngược chiều che gần hết; C phát hiện khi kiểm chéo (frame 15 có > 40 điểm). Kiểm lại từng frame: frame 15, 16, 21 đủ điểm; frame 17–20 chỉ còn 0–2 điểm. **Chốt:** Phase 1 gán ở frame 15, 16, 21–24; Phase 2 giữ **một Track** từ frame 15 đến 24, đặt **Occluded** ở frame 17–20. **Lý do:** guideline yêu cầu vật bị che hẳn rồi hiện lại vẫn giữ một Track và một `gid`; tách thành hai Track sẽ vỡ ID.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Ghi rõ trong `GUIDELINE.md` cách xử lý **xe buýt** (và xe không thuộc 5 lớp) ngay từ đầu.
- Ghi số liệu **hiệu chỉnh frame 0 và 12** thành bảng (số vật mỗi người, cặp lệch lớp, lệch hướng, lệch kích thước) trước khi bắt đầu Phase 1.
- Thêm bước tự kiểm: mỗi `gid` chỉ có **một hướng và một kích thước** xuyên suốt 25 frame, kể cả khi vật biến mất rồi hiện lại (`ghep.py` chỉ so frame gối nên không bắt được ca này).
- Khi bàn giao `gid`, kèm danh sách vật **đang vắng** nhưng có thể hiện lại ở khúc sau (ví dụ `gid=18`), để khúc sau dùng lại đúng `gid` và đúng hướng.
