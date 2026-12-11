# TEAM · Track 5 · Day 10

- **Tên nhóm** NhomTen
- **Lớp** Track5-L3
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | kite1143 | Nguyễn Tuấn Kiệt | 2A202603417 | Chu trình 1 & 3; chạy v1, giảm thiểu v2, giải thích H00914; Phần B (mục 1–4); model-card.md, soát chéo A10, kiểm tra labkit |
| 2 | PhiHoangNamRaymond | Phí Hoàng Nam | 2A202603435 | Chép file Ngày 9; Chu trình 2; viết kiem-dinh.md & lab-10.md; Phần B (mục 0, 5, 6); checkpoint-2.md, Charter Ngày 10 |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | @kite1143 | @PhiHoangNamRaymond | @kite1143 |
| Chu trình 2 · Đo công bằng | @PhiHoangNamRaymond | @kite1143 | @PhiHoangNamRaymond |
| Chu trình 3 · Thư từ chối | @kite1143 | @PhiHoangNamRaymond | @kite1143 |
| Lab 10 | @PhiHoangNamRaymond | @PhiHoangNamRaymond | @kite1143 |
| Checkpoint 2 · người trình bày nếu được gọi | @kite1143 | @PhiHoangNamRaymond | @PhiHoangNamRaymond |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kite1143

- Việc đã làm: Soát biến đại diện (bien-dai-dien.csv) và viết thư từ chối cho H01232 (thu-tu-choi.md); huấn luyện mô hình gốc v1, giảm thiểu v2 (bỏ 5 biến nhạy cảm/đại diện đưa DI mọi nhóm lên ≥ 0.91) và chạy giải thích cho H00914; chạy 4 phân tích Phần B (giao thoa, Rashomon, khiếu nại, thiếu nhân khẩu học); hoàn thiện 10 mục model-card.md, soát chéo A10 và chạy kiểm tra tổng labkit.
- Điều học được: Bỏ thuộc tính nhạy cảm và biến đại diện giúp DI các nhóm đơn đạt ngưỡng 4/5 nhưng vẫn có thể lộ chênh lệch ở nhóm giao thoa (Nữ × NOI_THANH có impact ratio 0.72), và tập Rashomon cho thấy có nhiều mô hình gần cùng độ chính xác nhưng mức độ công bằng khác nhau.

### @PhiHoangNamRaymond

- Việc đã làm: Tính tay tỷ lệ duyệt và TPR theo giới tính trên 20 ứng viên; viết kiem-dinh.md (chọn DI ngưỡng 0.80, so sánh v1 và v2, đề xuất duyệt có điều kiện) và lab-10.md; điền Thẻ vai, bắt lỗi fairness theatre và kiểm định LLM ở Phần B; hoàn thiện checkpoint-2.md và mục công bằng trong Charter.
- Điều học được: Cùng một mô hình có thể công bằng theo tỷ lệ duyệt nhưng không theo cơ hội (TPR), và bỏ cột nhạy cảm giúp DI đạt nhưng vẫn làm một số chỉ số khác xấu đi, nên phải báo cáo cả các số xấu.


