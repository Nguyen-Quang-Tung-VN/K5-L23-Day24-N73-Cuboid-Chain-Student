# Báo cáo thành viên · N73 / L23

## Nguyễn Quang Tùng · L1

- Vai trò: tác giả L1, Sprint script.
- L1 gồm `s01f11`, `s01f37`, `s01f56`, `s02f02`, `s02f33`, `s02f43`.
- Đã tạo snapshot `_T`, `_K1`, `_K2` vòng 1 và vòng 2 cho L1.
- Chỉ số cải thiện: số cờ `R_CENTER` trên 10 hộp.

| Mốc | Cờ E7 | Cờ/10 hộp |
| --- | ---: | ---: |
| T vòng 1 | 49 | 6,53 |
| K1 vòng 1 | 7 | 0,93 |
| K2 vòng 1 | 2 | 0,27 |

Mục tiêu: 0 cờ E7 trên 10 hộp. Mức đạt mục tiêu theo công thức rubric:
`(2 - 49) / (0 - 49) = 0,959`. Snapshot vòng 2 K2 còn 1 cờ `R_CENTER`,
nên ca này được giữ chờ camera xác nhận.

## Đỗ Quốc Học · L2

- Vai trò: tác giả L2, Guideline và mã lỗi, gom audit/snapshot.
- L2 gồm `s03f10`, `s03f23`, `s03f32`, `s04f26`, `s04f50`, `s04f56`.
- Đã tạo snapshot `_T`, `_K1`, `_K2` vòng 1 và vòng 2 cho L2.
- Chỉ số cải thiện: số cờ `R_CENTER` trên 10 hộp.

| Mốc | Cờ E7 | Cờ/10 hộp |
| --- | ---: | ---: |
| T vòng 1 | 79 | 7,90 |
| K1 vòng 1 | 15 | 1,50 |
| K2 vòng 1 | 5 | 0,50 |

Mục tiêu: 0 cờ E7 trên 10 hộp. Mức đạt mục tiêu:
`(5 - 79) / (0 - 79) = 0,937`. Snapshot vòng 2 K2 có 0 cờ checks.

## Trần Như Thái · L3

- Vai trò: tác giả L3, nghiệm thu QC 5.
- L3 gồm `s05f05`, `s05f09`, `s05f16`, `s05f17`, `s05f25`, `s05f48`.
- Tạo task CVAT `25` từ đúng bộ `data/Data-VF/sequence_05`.
- Chạy PointPillars, nạp 188 hộp r0 và xuất snapshot.
- Đóng góp `R_CENTER` (`E7`) vào `checks.py`.

| Mốc | Cờ E7 | Cờ/10 hộp |
| --- | ---: | ---: |
| T vòng 1 | 125 | 6,79 |
| K1 vòng 1 | 25 | 1,36 |
| K2 vòng 1 | 0 | 0,00 |

Mục tiêu: 0 cờ E7 trên 10 hộp. Mức đạt mục tiêu: 1,000.
Snapshot vòng 2 K2 có 0 cờ checks.

## Hành động chung

- Dùng cùng định nghĩa, đơn vị và cơ sở so sánh trên snapshot `_T`, `_K1`,
  `_K2`.
- Các số script là kết quả tự động trên Data-VF, chưa thay camera xác nhận.
- Chưa có Gold; mọi kết luận Gold hoặc Release phải chờ Coach công bố.
