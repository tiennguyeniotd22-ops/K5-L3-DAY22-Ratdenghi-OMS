# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Thị Ngọc Mai
- **MSSV:** `2A202603188`
- **Vai trò:** Người B — Annotator OMS + Pose (Nhóm ảnh trống 2)

## Phần việc phụ trách

- **OMS (Task `class-a-Ratdenghi-OMS`, Job 2):** Gán nhãn mới hoàn toàn cho 5 ảnh trống `d22_wa06.jpg` – `d22_wa10.jpg` với các lớp `person`, `child_seat` và đầy đủ thuộc tính `seat`, `age`, `belt`, `can_review`, `occluded` theo seat map `config/seat_maps/zoe_rear.json`.
- **Pose 17 điểm (Task `class-a-Ratdenghi-Pose`, Job 2):** Gán skeleton 17 điểm trên 4 ảnh `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` (đảm bảo thuộc tính `seat` của skeleton khớp với box `person` tương ứng trong OMS).

## Đóng góp và kiểm chéo

- Tham gia calibration 4 ảnh `d22_c01`–`d22_c04` cùng nhóm để thống nhất quy tắc `seat`, `belt`, `occluded` và Pose 17 điểm.
- **Ca khó và đối chiếu chéo với Người D (`d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`):**
  - **`d22_wa08.jpg`:** Đối chiếu lại trạng thái `occluded=1` cho `child_seat S3` và `person S5` do box chạm mép dưới ảnh; điều chỉnh vị trí vai (`ID6`) và khuỷu (`ID8`) bên phải ảnh của `person S5` theo đúng ống tay áo, đặt gối (`ID14/15`) là `outside` và hông (`ID12/13`) là `occluded`; với trẻ ở `S3`, chốt mũi `occluded` và mắt `outside` do bé cúi gằm mặt.
  - **`d22_wa13.jpg`:** Tăng sáng kiểm tra vùng mặt, cánh tay (`ID8`) và cổ chân phải (`ID16`) của em bé ở `S3`, xác nhận các điểm vẫn nhìn thấy rõ (`visible`).
  - **`d22_wa20.jpg`:** Chỉnh lại thuộc tính `seat` của skeleton từ `S3` sang `S5` để khớp đúng với box `person` của bé ngồi ở `S5` (`S3` là ghế trẻ trống).

## Bằng chứng

- **Tệp export:** `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`
- **Nhật ký đối chiếu:** [qc/review_log.csv](../../qc/review_log.csv) (các dòng ghi nhận xử lý trên `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`)
- **Báo cáo nhóm:** [report/team/group_report.md](group_report.md)
