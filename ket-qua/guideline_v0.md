# Guideline v0 · Nhóm N73 (Lớp L23)

## 1. 5 Lớp cố định & Kích thước chuẩn `(l, w, h)` (m)
Theo `scripts/checks_starter.py`:
- **Car**: `l=(3.8, 5.3)`, `w=(1.7, 2.1)`, `h=(1.4, 2.1)`
- **Truck**: `l=(2.0, 16.0)`, `w=(1.5, 2.6)`, `h=(0.8, 4.1)`
- **Bus**: `l=(10.0, 18.5)`, `w=(2.5, 3.1)`, `h=(3.0, 3.5)`
- **Cyclist**: `l=(1.6, 3.5)`, `w=(0.5, 1.5)`, `h=(1.4, 2.0)`
- **Pedestrian**: `l=(0.3, 0.9)`, `w=(0.3, 0.9)`, `h=(0.9, 1.95)`

## 2. 5 Luật đo được (Rule IDs)
- **[R-N73-01] Che khuất (`occluded`)**: Gán `occluded=1` khi vật thể bị che ≥ 15–20% diện tích/cấu trúc trên camera hoặc LiDAR; ngược lại `occluded=0`.
- **[R-N73-02] Vật hợp lệ & Hộp ma**: Chỉ giữ vật trong bán kính ≤ 50 m có ≥ 5 điểm LiDAR hoặc được xác nhận rõ trên camera. Xóa ngay các hộp ma (không có vật thật).
- **[R-N73-03] Hướng đầu (`yaw`)**: Sai lệch hướng đầu ≤ 30°. Lệch 30°–90° là lỗi **E1** chính; lệch > 90° (ngược đầu) là lỗi **E1** nặng.
- **[R-N73-04] Đáy, Kích thước & Tâm**: Đáy hộp (`z - h/2`) cách mặt đường ≤ 0.20 m (> 0.30 m là **E2**). Khi hạ đáy ở góc nhìn Side, kéo **trong lòng hộp** để giữ nguyên `h`. Sai số kích thước `(l, w, h)` ≤ 15% (**E3**), lệch tâm ≤ 0.30 m (**E7**).
- **[R-N73-05] Ranh giới lớp**:
  - `Car` / `Truck` / `Bus`: Xe bán tải/van nhỏ ≤ 5.3 m → `Car`; xe có thùng hàng/thùng kín → `Truck`; xe chở khách ≥ 10 m → `Bus`.
  - `Pedestrian` / `Cyclist`. Người đi bộ, kể cả người đang dắt hoặc đẩy xe, gán `Pedestrian`. Người đang ngồi trên và điều khiển xe hai bánh gán `Cyclist`.

## 3. Tóm tắt mã lỗi E1–E8 & Kiểm soát thay đổi
- **E1**: Sai hướng đầu (`yaw`) | **E2**: Hộp lơ lửng/chìm đáy (`z`) | **E3**: Sai kích thước `(l, w, h)` | **E4**: Sai lớp (`class`)
- **E5**: Bỏ sót vật thật (thiếu hộp) | **E6**: Hộp ma / nhiễu điểm (< 5 pts không xác nhận) | **E7**: Lệch tâm `(x, y)` | **E8**: Sai thuộc tính `occluded`
- **Change Control**: Mọi chỉnh sửa quy tắc để nâng cấp lên `guideline_v1.md` bắt buộc phải ghi nhận qua `ket-qua/cr_form.csv` và được nhóm duyệt.
