# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: có. Cả hai nhóm đều được duyệt 5/10 = 0.50 nên tỷ lệ duyệt bằng nhau.
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: không. Trong số người đủ điều kiện, nam được duyệt 5/5 = 1.00 còn nữ chỉ 5/8 = 0.63; ba nữ đủ điều kiện (U16, U17, U18) bị từ chối, nên cơ hội không ngang nhau.
