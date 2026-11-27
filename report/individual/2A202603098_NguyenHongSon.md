# Báo cáo Day 14 — Nguyen Hong Son — 2A202603098

- Mã học viên dùng với `--student`: `098`
- `seed_tag` trong `frames_A.txt`: `6216907d39`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr = 0.2 và min_points = 5.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Mô hình dự đoán khá nhiều box nhiễu/box ảo ở rìa và các cụm điểm thưa, trong khi số xe thật bị sót ít hơn. Tăng nhẹ score_thr và lọc min_points kỳ vọng sẽ giảm được nhiều box thừa mà chưa làm tăng mạnh số box bị sót.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 67 | 4 | 0 | 24.1 |
| `best_config.json` | 7 | 8 | 0 | 10.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.5` (`min_points` giữ ở `0`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s01f12: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.9 (tốt nhất có thể 2.9)
  s03f53: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.2 (tốt nhất có thể 6.2)
  s04f43: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.0 (tốt nhất có thể 1.0)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Trên cả 3 frame tập A (`s01f12`: `8.5 -> 2.9`, `s03f53`: `11.9 -> 6.2`, `s04f43`: `3.7 -> 1.0`), `score_thr = 0.5` đều cho chi phí thấp nhất trong lưới sweep.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_098/compare/s01f12.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) 58% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_098/frames_B.txt --config d14_098/best_config.json --gt d14_098/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 38 | 9 | 1 | 20.9 |

- Loại box tốn công sửa nhất ở tập B: Cyclist

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): 
- Chỉ tune trên 3 frame tập A nên cấu hình tối ưu (`score_thr = 0.5`) dễ bị overfit theo mật độ vật thể của 3 frame đó; sang 12 frame tập B vẫn còn 38 box thừa và 9 box bị sót.
- Model pre-trained trên KITTI (3 lớp, quét 90° phía trước) nên không nhận diện được riêng `Truck`/`Bus` và hay bỏ sót `Pedestrian`/`Cyclist` trên dữ liệu VF.
- Công thức chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` chỉ là thước đo quy ước, chưa phản ánh đúng thời gian thao tác thực tế khi căn 3D cuboid trên CVAT.
