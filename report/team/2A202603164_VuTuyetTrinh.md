# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Vũ Tuyết Trinh
- **MSSV:** `2A202603164`
- **Vai trò:** Người D — Gán độc lập lần 2 (OMS & Pose) và đối chiếu bất đồng

## Phần việc phụ trách

- **Gán độc lập OMS lần 2:** Thực hiện gán lại độc lập từ ảnh (không mở bản của TV1–TV3 trước khi export) trên 5 ảnh `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`.
- **Gán độc lập Pose 17 điểm lần 2:** Thực hiện gán lại độc lập trên 3 ảnh `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- **Đối chiếu & tổng hợp bất đồng:** So sánh hai bản gán, chốt phương án sửa và bàn giao nhật ký bất đồng kèm lý do cho Người E.

## Đóng góp và kiểm chéo

- Tham gia calibration 4 ảnh `d22_c01`–`d22_c04` cùng nhóm.
- **Các ca bất đồng tiêu biểu đã đối chiếu và chốt phương án:**
  - **OMS (`w11`, `w13`, `w15`, `w17`, `w08`):** Phát hiện lỗi prelabel sai lớp ở `d22_wa11.jpg` (`child_seat` → `person adult S5`), thiếu `person` trẻ ở `d22_wa13.jpg` và `d22_wa17.jpg`, thiếu `child_seat` và `can_review=true` ở `d22_wa15.jpg`, và thiếu `occluded=1` cho box chạm mép dưới ảnh ở `d22_wa08.jpg`. Ghi nhận ca `belt` ở `d22_wa08.jpg` (`not_fastened` vs. `unknown`) ở trạng thái `open` để nhóm thống nhất.
  - **Pose (`w08`, `w13`, `w20`):** Chốt sửa `seat=S5` cho skeleton ở `d22_wa20.jpg`, chuẩn hóa `outside`/`occluded` cho các mốc chân/hông/đầu và chỉnh lệch `ID6/ID8` ở `d22_wa08.jpg`; đồng thời giữ lại các điểm `visible`/`occluded` hợp lý từ bản B sau khi phóng to/tăng sáng ảnh ở `d22_wa08.jpg` và `d22_wa13.jpg`.

## Bằng chứng

- **Nhật ký đối chiếu 16 mục:** [qc/review_log.csv](../../qc/review_log.csv) (reviewer `Vũ Tuyết Trinh`)
- **Tệp đối chiếu:** `exports/after/oms.xml`, `exports/after/pose.xml`
- **Báo cáo nhóm:** [report/team/group_report.md](group_report.md)
