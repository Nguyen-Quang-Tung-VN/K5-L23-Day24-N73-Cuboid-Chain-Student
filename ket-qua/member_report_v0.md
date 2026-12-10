# Báo cáo vòng 1 · Nhóm N73, lớp L23

**Trạng thái.** Đã lưu lượt tác giả L2. Hai bảng audit của nhóm và chỉ số vòng 1 sẽ được điền sau khi nhận snapshot và nhật ký K1/K2. Các số bên dưới mô tả lượt tác giả L2 của Hoc.

## Phần việc và lịch kiểm của Hoc

| Vòng | Tác giả | K1 | K2 |
| --- | --- | --- | --- |
| 1 | L2 | L1 trên máy Tung | L3 trên máy Thai |
| 2 | L2 | L3 trên máy Thai | L1 trên máy Tung |

L2 gồm `s03f10`, `s03f23`, `s03f32`, `s04f26`, `s04f50`, `s04f56`. Task CVAT 35, job 36 trên máy Hoc có đủ sáu frame và bảy ảnh camera mỗi frame. Bản CVAT 2.74.1 dùng theo xác nhận của Hoc về chấp thuận của Coach. Nhãn gợi ý dùng cấu hình PointPillars mặc định để chuẩn bị L2 trong khi nhóm chốt cấu hình chung.

## Kết quả lượt tác giả L2

| Frame | Hộp r0 | Xóa E6 | Sửa hộp | Thêm E5 | Hộp sau T |
| --- | ---: | ---: | ---: | ---: | ---: |
| `s03f10` | 21 | 5 | 1 | 0 | 16 |
| `s03f23` | 32 | 12 | 1 | 0 | 20 |
| `s03f32` | 42 | 23 | 1 | 0 | 19 |
| `s04f26` | 24 | 1 | 2 | 0 | 23 |
| `s04f50` | 20 | 5 | 1 | 0 | 15 |
| `s04f56` | 19 | 7 | 0 | 1 | 13 |
| **Tổng** | **158** | **53** | **6** | **1** | **106** |

Nguồn số liệu là [snapshot r0](snapshots/r0_L2.csv) và [snapshot sau tác giả](snapshots/r1_L2_T.csv) đọc lại từ CVAT. Sáu hộp sửa gồm 1 E1, 2 E2, 1 E4 và 2 E8. Script `prelabel.py cost` ghép hộp theo BEV-IoU và cho chi phí sửa 19,7 so với chi phí vẽ lại 106 trên bản sau lượt T.

- **E1, `s04f26` #6727.** Cam08 và cam09 cho thấy mũi xe ở bên phải ảnh. Đầu hộp cũ chỉ sang phía đuôi. Đã xoay yaw 180°.
- **E2, `s03f10` #6621.** Góc bên cho thấy đáy cũ ở −1,37 m và dải điểm nền ở khoảng −1,79 m. Đã hạ đáy đến −1,79 m và căn mép trên theo điểm của thân xe.
- **E4, `s03f32` #6684.** Cam01, cam03 và cam07 cho thấy người đi bộ ở lề. Đã đổi `Cyclist` thành `Pedestrian` và thu chiều dài hộp từ 1,55 m xuống 0,75 m. Hộp mới chứa 21/22 điểm trong hộp cũ.
- **E5, `s04f56` #6774.** Cam01 và cam03 cho thấy người đang lái xe hai bánh ở 39,0 m. Đã thêm `Cyclist` theo 35 điểm chiếu vào vùng xe trong ảnh. Hộp đã lưu chứa 32 điểm LiDAR.

### Bàn giao L2 cho Thai kiểm lượt K1

Bản sau lượt T còn 32 cờ để xem lại, gồm 24 cờ đáy, 4 cờ kích thước, 3 cờ thưa điểm và 1 cờ trục yaw. Ưu tiên `s03f10` #6625 vì vật ở phía sau xe gần trong ảnh cam09. Đối chiếu vị trí của `s04f50` #6746 và #6751, cùng `s04f56` #6767 vì mỗi hộp chỉ chứa 1 điểm LiDAR. Ghi mức lỗi và nguồn lỗi vào audit sau khi xác minh.

## Luật do Hoc đóng góp

`rule_yaw_axis` gắn cờ E1 cho Car, Truck hoặc Bus với thuộc tính `occluded=0` khi trục chính XY lệch yaw quá 30°. Luật dùng tối thiểu 30 điểm cách đáy ít nhất 0,20 m và yêu cầu phương sai theo trục chính ít nhất gấp ba phương sai theo trục còn lại. Xác nhận đầu và đuôi bằng camera, như ca #6727.

Đã thử 8 tình huống tự tạo, gồm trục khớp, lệch 50°, quay 180°, thưa điểm, bị che, cụm điểm không có trục rõ và lớp ngoài phạm vi luật. Chạy trên L2 ghi 4 cờ `R_YAW_AXIS` ở r0 và 1 cờ sau lượt T. Chẳng hạn `s03f32` #6675 có 92 điểm và bị gắn E1, trong khi cam03 cho thấy một bụi cây tại tâm hộp. Ca này được xử lý là E6. Precision và recall cần snapshot T/K1 cùng nhật ký kiểm của đúng lượt để tính.

## Đề xuất và mục tiêu vòng 2 của Hoc

Đề xuất `ĐX-HOC-01` làm rõ cách xử lý cờ `R_PTS` với hai ca có cùng 1 điểm trong hộp nhưng bằng chứng camera khác nhau. Xem [phiếu đề xuất](cr_form.csv).

Điểm cần cải thiện của Hoc là rà hộp ma trước khi bàn giao. Trước vòng 2, xác định số nền bằng số E6 được K1 xác nhận trên snapshot `T` của L2 trên mỗi 10 hộp. Thao tác cải thiện là quét lại dải phân cách, hàng rào và vùng gần xe mang cảm biến rồi kiểm cờ thưa điểm bằng camera trước khi lưu. Nếu số nền lớn hơn 0, mục tiêu đề xuất là giảm ít nhất 50% theo cùng cách tính ở vòng 2. Chốt chỉ số và giá trị mục tiêu sau khi có audit vòng 1.

## Phần việc của Thai

Thai giữ vai tác giả L3, nghiệm thu QC 5 và trình bày. L3 gồm
`s05f05`, `s05f09`, `s05f16`, `s05f17`, `s05f25`, `s05f48`.

- Tạo task CVAT 25 từ đúng bộ `data/Data-VF/sequence_05`, gồm 6 frame và 7
  ảnh camera mỗi frame.
- Chạy PointPillars cho 6 frame, nạp 188 hộp r0 và xuất snapshot.
- Đóng góp `R_CENTER` để gắn E7 khi tâm hộp cách trọng tâm điểm trong hộp
  quá 0,30 m.
- Dùng 161 dòng audit L3 để đo script; recall và precision tối thiểu đều 1,000
  trên phạm vi audit có thể đối chiếu.
- Chốt snapshot K2 của L3 với 179 hộp và 0 cờ checks.
