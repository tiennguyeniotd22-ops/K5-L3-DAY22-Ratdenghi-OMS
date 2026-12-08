# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- **Lớp và ca học:** K5-L3, Ca sáng (`class-a`)
- **Mã gói đề:** `class-a-student.zip` (manifest đối chiếu tại [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl))
- **Bộ ảnh bài làm:** 20 ảnh `d22_wa01.jpg` – `d22_wa20.jpg` (kích thước `960x640`, `split=work`), trong đó có 8 ảnh `pose_required=true` (`w01, w03, w04, w05, w08, w09, w13, w20`), 10 ảnh trống (`w01`–`w10`) và 10 ảnh dùng prelabel `work_noisy.xml` (`w11`–`w20`).
- **Seat map áp dụng:** `zoe_rear_v1` ([config/seat_maps/zoe_rear.json](../../config/seat_maps/zoe_rear.json)) — chỉ gán các ghế hàng sau quan sát được (`S3`, `S4`, `S5`); các ghế hàng trước (`S1`, `S2`) là `not_present` trên camera này.
- **Giấy phép dữ liệu:** Dữ liệu SVIRO (`zoe_RGB_wholeImage`, `capture_kind=synthetic`, giấy phép `CC-BY-NC-SA-4.0`, chi tiết tại [data/licenses/SVIRO.md](../../data/licenses/SVIRO.md)).

## Before/after và ca khó

- **So sánh `exports/before/` và `exports/after/`:**
  - **OMS (`oms.xml`):** Cả bản `before` và `after` đều gồm 20 ảnh với 27 box.
  - **Pose (`pose.xml`):** Tăng từ **4 skeleton** (`before`: `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`) lên **9 skeleton** (`after`: bổ sung `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`) trên phạm vi 8 ảnh `pose_required=true`.
  - **Kết quả checker:** Cả hai bản hiện ghi nhận `1 ERROR` và `3 REVIEW` (chi tiết trong [qc/review_log.csv](../../qc/review_log.csv)).
- **Bất đồng giữa hai lượt gán (TV1–TV3 vs. TV4 gán độc lập) và cách xử lý:**
  - **`d22_wa11.jpg` (OMS `S5`):** Bản C gán `child_seat`, bản D gán `person adult` vì thấy rõ người mặc áo trắng ngồi `S5` (lỗi prelabel sai lớp) → Chốt đổi thành `person adult S5`. *(Lưu ý: `exports/after/oms.xml` hiện vẫn còn 1 lỗi `E_SEAT_LAYOUT` với `seat=S1` ở box `865da63d190cf090-b1`, cần export lại từ CVAT với `seat=S5`).*
  - **`d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg` (OMS trẻ em):** Bản C thiếu `person` trẻ trong `child_seat` (`w13`, `w17`), thiếu `child_seat` (`w15`), hoặc quên bật `can_review=true` (`w15`) → Chốt bổ sung đầy đủ `child_seat` và `person` (`age=child`, `can_review=true`).
  - **`d22_wa08.jpg` (OMS `occluded` & `belt`):** Bản B đặt `occluded=0` cho `child_seat S3` và `person S5`, bản D đặt `occluded=1` vì box chạm mép dưới ảnh → Chốt `occluded=1` theo gold demo D3. Riêng thuộc tính `belt` của `person S5` (`not_fastened` vs. `unknown`) còn mở để nhóm thống nhất theo guideline/gold demo D3.
  - **`d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` (Pose 17 điểm):** Đã chốt sửa `seat=S5` cho skeleton ở `d22_wa20.jpg` (khớp box `person S5` thay vì ghế trống `S3`); chuẩn hóa `outside` cho gối (`ID14/15`) và `occluded` cho hông (`ID12/13`), điều chỉnh vị trí vai/khuỷu `ID6/ID8` ở `d22_wa08.jpg` (lệch 40–84 px); giữ `visible`/`occluded` theo bản B ở các điểm còn nhìn thấy rõ khi tăng sáng/phóng to tại `d22_wa08.jpg` và `d22_wa13.jpg`.
- **Trường hợp Pose chưa đủ scope:**
  - **`d22_wa05.jpg`:** Ảnh tối ở góc dưới bên trái, có 1 `child_seat` (`S3`, `occluded=1`) và 1 `person` (`S3`, `age=child`, `belt=unknown`, `can_review=true`, `occluded=1`). Do em bé nằm quay ngược trong ghế sơ sinh, không quan sát được các mốc đầu (`ID1`–`ID5`) và có dưới 6/17 điểm `visible`, kết luận **chưa đủ scope Pose** — giữ box OMS và không vẽ skeleton trong `exports/after/pose.xml` (nên tổng `after/pose.xml` có 7/8 ảnh mang skeleton).

## QC và quyết định bàn giao

- **Tài liệu QC:**
  - Phiếu QC 8 mục: [qc/qc_form.csv](../../qc/qc_form.csv)
  - Nhật ký rà soát & đối chiếu: [qc/review_log.csv](../../qc/review_log.csv)
- **Kết quả tự kiểm (`issues.csv`):**
  - 3 cảnh báo `REVIEW` đều có căn cứ hợp lệ: `R_PENDING` (`can_review=true` cho trẻ em) tại `d22_wa04.jpg` (`7fceb871ac636a18-b2`) và `d22_wa05.jpg` (`ccd364e53932983f-b2`); `R_DUP_SEAT` tại `d22_wa14.jpg` (`16596c5ce08d9d01-b1|b2`, hai người cùng vị trí ghế `S3`).
  - Còn **1 `ERROR` chưa đóng**: `E_SEAT_LAYOUT` tại `d22_wa11.jpg` (`865da63d190cf090-b1`, `seat=S1` không tồn tại trên camera `sviro_zoe_rear`) trong `exports/after/oms.xml`, và 1 mục `belt` của `d22_wa08.jpg` đang ở trạng thái `open`.
- **Quyết định bàn giao:** **Hold**
  - **Căn cứ:** Theo [RUBRIC.md](../../RUBRIC.md), hồ sơ chỉ đạt **Release** khi sạch `ERROR` schema và đủ bằng chứng. Hiện `exports/after/oms.xml` vẫn còn 1 `ERROR` (`E_SEAT_LAYOUT` tại `d22_wa11.jpg`, cần sửa `S1` thành `S5` trong CVAT và export lại trước khi chạy `strip-metadata` + `verify-submission`). Sau khi sửa dứt điểm `d22_wa11.jpg` và thống nhất `belt` ở `d22_wa08.jpg`, hồ sơ đủ điều kiện chuyển sang **Release**.

## Phân công và lệnh chạy lại

- **Bảng phân công thành viên:** [TEAM.md](../../TEAM.md)
  - Người A (`2A202603120` — Nguyễn Anh Tiến): OMS `w01`–`w05`, Pose `w01, w03, w04, w05`, khởi tạo task CVAT.
  - Người B (`2A202603188` — Nguyễn Thị Ngọc Mai): OMS `w06`–`w10`, Pose `w08, w09, w13, w20`.
  - Người C (`2A202603125` — Lê Trung Sang): Sửa prelabel `work_noisy.xml` cho OMS `w11`–`w20`.
  - Người D (`2A202603164` — Vũ Tuyết Trinh): Gán độc lập OMS (`w08, w11, w13, w15, w17`) & Pose (`w08, w13, w20`), đối chiếu và ghi log bất đồng.
  - Người E (`2A202603077` — Lương Hoàng Bảo Trân): Quản lý repo, tổng hợp QC (`qc_form.csv`, `review_log.csv`), hoàn thiện báo cáo `.md` và kiểm tra nộp bài.
- **Lệnh chuẩn hóa, chạy checker và kiểm tra bài nộp:**
  ```powershell
  python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
  python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
  python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
  python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
  python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
  python -m oms_lab strip-metadata
  python -m oms_lab verify-submission
  ```
