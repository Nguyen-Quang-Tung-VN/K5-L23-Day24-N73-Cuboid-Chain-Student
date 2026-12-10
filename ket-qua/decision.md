# Quyết định QC 5 · N73 / L23

**Trạng thái hiện tại: HOLD — chưa đủ bằng chứng để nghiệm thu.**

Đây là quyết định tạm thời theo hồ sơ đang có trong repo, không phải kết quả kiểm
nhãn đã hoàn tất. Phạm vi dự kiến là ba phần việc L1–L3 theo `schedule.csv`;
L3 của Thai gồm `s05f05`, `s05f09`, `s05f16`, `s05f17`, `s05f25`, `s05f48`.

## Căn cứ

- Có task CVAT 25 và bộ snapshot vòng 1/vòng 2 của cả ba phần việc.
- `qc5.csv` có 60 cuboid: 20 cuboid mỗi phần việc, nhưng cả 60 dòng đều
  `ambiguous_pending=1`; chưa có camera xác nhận.
- `qc5-frames.csv` ghi 6 frame đã quét, 2 frame mỗi phần việc; cả 6 finding
  đều `cho_phan_xu`, chưa xác minh E5.
- Chưa có mã băm snapshot đã khóa hoặc kết quả Gold.
- Chưa có danh sách frame bẫy do Coach chỉ định. Vì vậy chưa thể xác nhận độ
  phủ frame bẫy hay độ phủ lớp/khoảng cách.

Không được diễn giải các trường còn trống thành “0 lỗi” hoặc “không có E5”.
Khi phạm vi và bằng chứng chưa xác minh, quy tắc QC 5 yêu cầu giữ **Hold**.

## Điều kiện để tính lại

1. Khóa task/job, danh sách frame, guideline v1 và bộ snapshot K2 vòng 2 của cả
   nhóm; ghi mốc commit hoặc mã băm vào phiếu.
2. Mở camera cho 60 cuboid đang chờ và xác nhận đúng/sai theo rule hiện hành.
3. Xác minh 6 frame quét, phân loại E5 nặng/chính/chờ và ghi bằng chứng.
4. Đối chiếu phạm vi, số liệu và bằng chứng của cả hai CSV, sau đó tính lại
   quyết định theo Phiếu QC 5. E5 nặng đã xác minh dẫn đến **Rework**; thiếu
   bằng chứng hoặc còn ca chờ dẫn đến **Hold**.
