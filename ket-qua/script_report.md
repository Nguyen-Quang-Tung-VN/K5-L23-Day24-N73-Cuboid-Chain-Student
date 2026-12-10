# Báo cáo script · L23_N73

`checks.py` có 6 luật. Ba luật khởi đầu là `R_DAY`, `R_SIZE` và `R_PTS`. Nhóm bổ sung `R_YAW_AXIS` (Học), `R_CENTER` (Thái) và `R_GROUND_ONLY` (Học chốt khi hoàn thiện).

## Đối chiếu cờ với audit

Chạy `scripts/script_eval.py` trên 6 snapshot T/K1 của mỗi vòng. Khớp theo snapshot, frame, ID và mã lỗi. Mẫu số precision gồm các cờ duy nhất. Mẫu số recall gồm các mã lỗi audit đối chiếu được với hộp trong snapshot tương ứng.

| Vòng | Recall theo audit | Precision tối thiểu theo audit |
| --- | ---: | ---: |
| 1 | 368/368 (100,0%) | 368/371 (99,2%) |
| 2 | 9/9 (100,0%) | 9/11 (81,8%) |

| Luật | Khớp / cờ vòng 1 | Khớp / cờ vòng 2 |
| --- | ---: | ---: |
| `R_CENTER` | 300/300 | 8/8 |
| `R_DAY` | 42/42 | 0/0 |
| `R_PTS` | 11/11 | 0/0 |
| `R_YAW_AXIS` | 9/9 | 1/1 |
| `R_SIZE` | 6/6 | 0/0 |
| `R_GROUND_ONLY` | 0/3 | 0/2 |

`R_CENTER` khớp nhiều dòng audit nhất ở vòng 1. Nhật ký gốc của hai vòng ghi tên luật ở các dòng tương ứng với cờ script. Các tỷ lệ trên đo mức khớp với nhật ký này. Đánh giá chất lượng nhãn có bằng chứng riêng ở [QC5](decision.md). Ô 0/0 nghĩa là luật không có cờ ở vòng đó.

`R_GROUND_ONLY` gắn E6 nếu có ít nhất 8 điểm trong hộp, ít nhất 95% nằm trong ±0,15 m quanh nền ước lượng và hộp không đặt che khuất. Ở `s02f02 #4037`, luật gắn cờ trên T và K1 của cả hai vòng. Cam05/cam09 và 12 điểm gần nền ở snapshot v1 xác nhận đây là mặt đường cạnh xe đã có hộp. Ca này nằm ngoài audit cũ. `s04f56 #6766` có cờ trên K1 vòng 1 và cần đối chiếu trước khi phân loại. Cây, rào và vật thể bị thiếu hộp vẫn cần xem trực tiếp.

`R_YAW_AXIS` đo trục không phân biệt đầu và đuôi. `s01f11 #3902` là một ca ngược đầu được QC5 xác minh bằng hai hướng camera trong khi trục hộp vẫn khớp.

## Cổng kiểm tra vòng 2

Chạy lại checks trên cả 9 snapshot đã lưu. Các số bên dưới là kết quả chạy lại phục vụ bàn giao, bao gồm luật vừa bổ sung.

| Phần | Cờ sau T | Cờ sau K1 | Cờ sau K2 | Hộp sau K2 |
| --- | ---: | ---: | ---: | ---: |
| L1 | 4 | 2 | 2 | 75 |
| L2 | 5 | 0 | 0 | 101 |
| L3 | 0 | 0 | 0 | 179 |

| Phần | Hộp còn cờ K2 | Luật | Mã |
| --- | --- | --- | --- |
| L1 | `s01f11 #3910` | `R_CENTER` | E7 |
| L1 | `s02f02 #4037` | `R_GROUND_ONLY` | E6 |

Giữ bộ K2 đã khóa để đối chiếu QC5 theo cùng phiên bản. Xử lý các cờ còn lại theo bằng chứng camera/LiDAR, gồm hộp ma #4037 đã được xác minh. Với E7, đo cụm điểm cùng góc camera trước khi dời tâm.
