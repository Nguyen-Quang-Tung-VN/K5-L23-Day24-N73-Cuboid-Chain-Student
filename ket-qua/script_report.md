# Báo cáo script · N73 / L23

## Phạm vi

- L1: `s01f11`, `s01f37`, `s01f56`, `s02f02`, `s02f33`, `s02f43`.
- L2: `s03f10`, `s03f23`, `s03f32`, `s04f26`, `s04f50`, `s04f56`.
- L3: `s05f05`, `s05f09`, `s05f16`, `s05f17`, `s05f25`, `s05f48`.

`ket-qua/checks.py` có 5 hàm `rule_*`: `rule_day`, `rule_size`, `rule_pts`,
`rule_center` và `rule_yaw_axis`. Luật `R_CENTER` do Thai đóng góp gắn `E7`
khi trọng tâm XY của điểm trong hộp cách tâm hộp quá 0,30 m.

## Vòng 1

`script_eval.py` chạy trên `_T` và `_K1` của cả 3 phần việc, đối chiếu
368 dòng audit:

- Recall: 1,000.
- Precision tối thiểu: 1,000.
- `R_CENTER`: 300 cờ, khớp 300.
- `R_DAY`: 42 cờ, khớp 42.
- `R_PTS`: 11 cờ, khớp 11.
- `R_SIZE`: 6 cờ, khớp 6.
- `R_YAW_AXIS`: 9 cờ, khớp 9.

Precision là giá trị tối thiểu vì cờ chưa có dòng audit cần mở bằng
`bev_viz.py` trước khi gọi là báo nhầm.

## Vòng 2

`audit_log_r2.csv` ghi 9 cờ có thể đối chiếu:

- Recall: 1,000.
- Precision tối thiểu: 1,000.
- `R_CENTER`: 8 cờ, khớp 8.
- `R_YAW_AXIS`: 1 cờ, khớp 1.

Các cờ còn lại trong `_T`/`_K1` chưa có dòng audit nên không được diễn giải
thành “0 lỗi”. Bảng cờ giữ mọi kết quả để mở lại bằng `bev_viz.py`.

## Hành động

- Vòng 1 đã tạo và khóa 3 snapshot K2 cho L1/L2/L3.
- Vòng 2 đã tạo `_T`, `_K1`, `_K2` cho cả 3 phần việc.
- L2 và L3 có 0 cờ checks ở snapshot K2.
- L1 còn 1 cờ `R_CENTER` ở `r2_L1_K2.csv`; ca này được giữ chờ xác nhận
  camera và không được ghi là “đúng”.
