# Quyết định QC5 · Nhóm L23_N73

**Rework.** Đã xác minh E5 nặng tại `s05f48` (van xanh cách 4,61 m) và E1 nặng tại `s01f11 #3902` (yaw ngược khoảng 180°). Theo [phiếu QC5](../docs/qc5.html), chỉ một lỗi nặng đã đủ để trả lô về sửa sau khi xác nhận đúng phiên bản và phạm vi.

**Phụ trách chốt của nhóm** Đỗ Quốc Học (Hoc), ngày 11/12/2026 (UTC+7).

## Lô đã khóa

Lô `L23-N73-R2-K2`, **18 frame, 355 cuboid** trong 50 m. Khóa ở commit `9bbeafbfbde30a99699be3d81029b5516c6dace0`. [Lịch vòng 2](schedule_r2.csv) là manifest của cả lô. Hồ sơ CVAT ghi task 35/job 36 cho L2 trên máy Học và task 25 cho L3 trên máy Thái. Hai nhật ký QC đối chiếu trực tiếp với bộ CSV đã khóa và dữ liệu camera/LiDAR cùng frame.

| Tệp | Git blob tại mốc khóa |
| --- | --- |
| `snapshots/r2_L1_K2.csv` | `8d82bb8c9e016fa843b870f955a121a187127dc6` |
| `snapshots/r2_L2_K2.csv` | `9020c832494451f9c44cc88144eaa763332c8d5e` |
| `snapshots/r2_L3_K2.csv` | `acaa2115c5060f28a28d9813fedb50f03b065737` |
| `guideline_v1.md` | `e02ecaa3066601a654c4645d02a8809d05cb45a9` |
| `schedule_r2.csv` | `b04a971f63edfb2f4b5f7f40f9ba983f4108bbc0` |

## Mẫu cuboid

Seed **73**. Theo thứ tự L1/L2/L3, trong mỗi phần lấy ngẫu nhiên 3 hộp ở frame khó do nhóm chọn, bổ sung Truck/Bus, Cyclist và Pedestrian khi có, sau đó bổ sung cho đủ ít nhất 6 hộp dải >30 đến 50 m nếu có đủ, cuối cùng rút ngẫu nhiên cho đủ 20. Bốc không hoàn lại từ danh sách sắp xếp theo frame và ID. Phạm vi của từng hộp tính bằng `hypot(x, y)`.

| Phần | Hộp trong lô | Mẫu | >30 đến 50 m | Frame khó nhóm chọn | Đúng theo bằng chứng | Nặng | Chính | Nhẹ | Chờ phân xử |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| L1 | 75 | 20 | 8 | 3 | 9 | 1 | 3 | 3 | 4 |
| L2 | 101 | 20 | 10 | 6 | 7 | 0 | 5 | 0 | 8 |
| L3 | 179 | 20 | 12 | 7 | 5 | 0 | 9 | 0 | 6 |
| **Tổng** | **355** | **60** | **30** | **16** | **21** | **1** | **17** | **3** | **18** |

Mẫu có 39 Car, 1 Bus, 14 Cyclist và 6 Pedestrian. Ba frame khó do nhóm chọn để tăng độ phủ là `s02f02`, `s03f32`, `s05f48`. Hạn ngạch **≥6 hộp ở frame do Coach chỉ định** cần danh sách chính thức để xác nhận. Số lỗi chính đã xác minh là **17/60 (28,3%)** trên toàn mẫu. 18 ca chờ có `dung_sai` trống trong [nhật ký cuboid](qc5.csv).

## Quét frame và xử lý

Quét **6/6 frame** đã chốt, 2 mỗi phần việc. Xác minh **2/6 frame có E5**. Bus đỏ tại `s03f32` là E5 chính, van xanh tại `s05f48` là E5 nặng. Có **4 phát hiện E5 chờ phân xử** trong [nhật ký frame](qc5-frames.csv).

Ưu tiên thêm cuboid cho van `s05f48` và sửa hướng `s01f11 #3902`. Sau đó xử lý Bus `s03f32`, rà hộp ma ở dải cây và xác minh các ca chờ. Khi có bản sửa, khóa snapshot mới, chạy checks và thực hiện QC5 lại cho phiên bản đó.
