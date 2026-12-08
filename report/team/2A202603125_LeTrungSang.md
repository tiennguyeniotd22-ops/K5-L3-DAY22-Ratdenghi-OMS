# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Lê Trung Sang
- **MSSV:** `2A202603125`
- **Vai trò:** Người C — Sửa prelabel OMS (`w11`–`w20`)

## Phần việc phụ trách

- **OMS (Task `class-a-Ratdenghi-OMS`, Job 3 & Job 4):** Kiểm tra và sửa nhãn khởi tạo từ `data/prelabels/work_noisy.xml` trên 10 ảnh `d22_wa11.jpg` – `d22_wa20.jpg` theo ảnh gốc và `docs/GUIDELINE.md`.

## Đóng góp và kiểm chéo

- Tham gia calibration 4 ảnh `d22_c01`–`d22_c04` cùng nhóm để thống nhất cách nhận diện `child_seat`, `person` (`age=child`), `can_review` và seat map `zoe_rear_v1`.
- **Các lỗi prelabel và ca khó đã phối hợp xử lý với Người D (`d22_wa11.jpg` – `d22_wa20.jpg`):**
  - **`d22_wa11.jpg`:** Prelabel gán sai lớp thành `child_seat` và lệch mã ghế `S1` (không tồn tại trên camera `sviro_zoe_rear`); đối chiếu với bản độc lập của Người D xác nhận là `person adult` ngồi `S5` *(cần export lại bản sửa `S1` → `S5` trong `exports/after/oms.xml`)*.
  - **`d22_wa13.jpg` & `d22_wa17.jpg`:** Prelabel bỏ sót `person` trẻ em nằm trong `child_seat S3`; qua tăng sáng và đối chiếu bản D đã xác định bổ sung `person` (`age=child`, `can_review=true`).
  - **`d22_wa15.jpg`:** Bổ sung `child_seat` ở `S5` (vì guideline yêu cầu gán mọi ghế trẻ em kể cả khi có trẻ ngồi) và bật `can_review=true` cho `person` trẻ em.
  - **`d22_wa14.jpg`:** Xác nhận 2 box `person` cùng ghế `S3` là đúng thực tế ảnh (`R_DUP_SEAT` hợp lệ).

## Bằng chứng

- **Tệp export:** `exports/before/oms.xml`, `exports/after/oms.xml`
- **Nhật ký kiểm tra & đối chiếu:** [qc/review_log.csv](../../qc/review_log.csv) (các dòng xử lý `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa14.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`)
- **Báo cáo nhóm:** [report/team/group_report.md](group_report.md)
