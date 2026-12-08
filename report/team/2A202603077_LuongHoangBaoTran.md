# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Lương Hoàng Bảo Trân
- **MSSV:** `2A202603077`
- **Vai trò:** Người E — Quản lý repo, tổng hợp QC, viết tài liệu & kiểm tra nộp bài

## Phần việc phụ trách

- **Quản lý repo và tài liệu nhóm:** Cập nhật danh sách thành viên và MSSV trong [TEAM.md](../../TEAM.md), tổng hợp báo cáo nhóm [report/team/group_report.md](group_report.md) và chuẩn hóa cấu trúc 5 báo cáo cá nhân trong `report/team/`.
- **Tổng hợp QC:** Hoàn thiện phiếu kiểm tra 8 tiêu chí [qc/qc_form.csv](../../qc/qc_form.csv) và nhật ký [qc/review_log.csv](../../qc/review_log.csv) từ kết quả tự kiểm của checker (`issues.csv`, `compare.json`) và log đối chiếu độc lập của Người D.
- **Kiểm tra trước nộp:** Rà soát metadata XML (`strip-metadata`), đối chiếu điều kiện `verify-submission` và chuẩn bị quy trình commit/push/tag `day22-submission`.

## Đóng góp và kiểm chéo

- Tham gia calibration 4 ảnh `d22_c01`–`d22_c04` cùng nhóm để thống nhất quy chuẩn gán nhãn và tiêu chí QC.
- **Kết quả rà soát QC trên bản `before` và `after`:**
  - Xác nhận `exports/after/pose.xml` đã bổ sung từ 4 lên 9 skeleton trên 7/8 ảnh `pose_required=true`, và giải trình hợp lệ ca `d22_wa05.jpg` chưa đủ scope Pose (<6 điểm `visible` và không thấy đầu).
  - Xác nhận 3 cảnh báo `REVIEW` (`R_PENDING` ở `d22_wa04.jpg`, `d22_wa05.jpg` và `R_DUP_SEAT` ở `d22_wa14.jpg`) đều đúng quy định.
  - Phát hiện và giữ trạng thái **Hold** đối với 1 lỗi `E_SEAT_LAYOUT` còn tồn tại trên `d22_wa11.jpg` (`seat=S1` trong `exports/after/oms.xml`, cần đổi sang `S5` và export lại) cùng 1 mục `belt` ở `d22_wa08.jpg` để nhóm chốt trước khi `Release`.

## Bằng chứng

- **Phiếu QC & Review log:** [qc/qc_form.csv](../../qc/qc_form.csv), [qc/review_log.csv](../../qc/review_log.csv)
- **Báo cáo nhóm & danh sách thành viên:** [report/team/group_report.md](group_report.md), [TEAM.md](../../TEAM.md)
- **Lệnh kiểm tra đã đối chiếu:**
  ```powershell
  python -m oms_lab strip-metadata
  python -m oms_lab verify-submission
  ```
