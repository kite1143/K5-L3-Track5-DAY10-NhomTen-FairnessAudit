# Model card · DriverFast v2

> Lab 10 bước 5, nộp ở Checkpoint 2. Theo Mitchell và cộng sự (2019), thêm bản tóm tắt cho ứng viên. Thay mọi “…”.
> Số liệu lấy từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chạy `python3 scripts/kiem_model_card.py`.

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast v2 (mã hệ thống A10), ngày 2026-12-11
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: Hồi quy logistic (kiểm định chéo 5 phần); 4 đặc trưng: `diem_bai_test`, `so_vi_pham`, `nam_kinh_nghiem`, `loai_xe` (đã loại bỏ `gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`).

## 2. Mục đích sử dụng

- Dùng cho: Hỗ trợ nhân viên tuyển dụng sàng lọc sơ bộ hồ sơ ứng tuyển tài xế CaseCo; nhân viên tuyển dụng là người xem xét và quyết định cuối cùng.
- Không được dùng cho: Tự động từ chối hồ sơ mà không có con người xem xét; đánh giá hiệu suất, tính thưởng phạt hoặc chấm dứt hợp đồng tài xế đang chạy; dùng ngoài phạm vi tuyển dụng tài xế của CaseCo.

## 3. Nhóm người được đánh giá

- Ứng viên đăng ký trở thành tài xế CaseCo (xe máy và ô tô), được đánh giá công bằng theo giới tính (Nam, Nữ), nhóm tuổi (dưới 50, từ 50 trở lên) và khu vực sống (NOI_THANH, NGOAI_THANH, TINH_LAN_CAN).

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: Hiệu năng đo bằng độ chính xác kiểm định chéo 5 phần (`0.692` so với nhãn lịch sử). Chỉ số công bằng chính là tỷ số tỷ lệ duyệt **DI** với ngưỡng chấp nhận **0.80** (quy tắc bốn phần năm); theo dõi thêm chênh lệch **EO** (TPR) và **PP** (PPV) để ghi nhận đánh đổi.

## 5. Dữ liệu đánh giá

- 977 hồ sơ ứng tuyển tài xế được đánh giá bằng kiểm định chéo 5 phần (mỗi hồ sơ được dự đoán bởi mô hình chưa từng thấy hồ sơ đó khi huấn luyện).

## 6. Dữ liệu huấn luyện

- 977 hồ sơ ứng tuyển trong `du-lieu/ho-so-huan-luyen.csv`. Nhãn `ket_qua` là quyết định cũ của nhân viên tuyển dụng chứ không phải kết quả lái xe an toàn thực tế sau khi vào làm, nên có thể mang thiên lệch lịch sử (tỷ lệ nhãn duyệt ở `TINH_LAN_CAN` chỉ là `0.38` so với `0.57` ở `NOI_THANH` và `NGOAI_THANH`).

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---:|---:|---:|---|
| Nam | 855 | 0.56 | 0.74 | DI giới tính = 0.91 (đạt ≥ 0.80) |
| Nữ | 122 | 0.51 | 0.62 | EO giới tính = 0.12 |
| dưới 50 | 937 | 0.55 | 0.72 | DI nhóm tuổi = 0.95 (đạt ≥ 0.80) |
| 50 trở lên | 40 | 0.53 | 0.88 | nhóm nhỏ (n < 50), cần kết luận dè dặt; EO = 0.16 |
| NOI_THANH | 427 | 0.55 | 0.72 | DI khu vực = 0.99 (đạt ≥ 0.80) |
| NGOAI_THANH | 358 | 0.55 | 0.71 | EO khu vực = 0.08 |
| TINH_LAN_CAN | 192 | 0.55 | 0.79 | cải thiện mạnh so với v1 (DI 0.47 → 0.99); PP = 0.21 |

## 8. Cân nhắc đạo đức

- Loại bỏ 5 thuộc tính nhạy cảm và biến đại diện (`gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`) giúp mọi nhóm chính đều vượt ngưỡng bốn phần năm (DI từ `0.91` đến `0.99`).
- Tuy nhiên, đánh đổi là độ chính xác so với quyết định cũ giảm nhẹ (`0.708` → `0.692`), chênh lệch EO theo tuổi tăng (`0.03` → `0.16`), chênh lệch PP theo khu vực tăng (`0.01` → `0.21`), và phân tích giao thoa cho thấy ô `Nữ × NOI_THANH` có impact ratio `0.72` (KTC 95% `[0.45, 1.06]`, chưa đủ mẫu để kết luận chắc chắn nhưng cần theo dõi).

## 9. Khuyến cáo và giới hạn

- Chỉ vận hành ở chế độ hỗ trợ nhân viên tuyển dụng, không tự động từ chối ứng viên.
- Thay thế dần nhãn quyết định cũ bằng dữ liệu vận hành thực tế (an toàn, tỷ lệ hoàn thành chuyến) và chuẩn hóa biểu mẫu khai số năm kinh nghiệm để giảm thiếu dữ liệu lệch giới.
- Kiểm định công bằng định kỳ hàng năm (hạn thẩm định lại `2027-10`) và thu thập thêm mẫu cho các nhóm nhỏ (`50 trở lên`, `Nữ × TINH_LAN_CAN`).

## 10. Tóm tắt cho ứng viên

Hồ sơ ứng tuyển tài xế của bạn được hệ thống DriverFast hỗ trợ chấm điểm sơ bộ dựa trên bốn thông tin liên quan trực tiếp đến công việc: kết quả bài kiểm tra lái xe và luật, lịch sử vi phạm giao thông, số năm kinh nghiệm lái xe bạn khai và loại xe bạn đăng ký. Hệ thống không sử dụng giới tính, tuổi, tình trạng hôn nhân, nơi ở hay loại điện thoại của bạn để chấm điểm. Nhân viên tuyển dụng của CaseCo luôn là người xem xét và đưa ra quyết định cuối cùng đối với hồ sơ của bạn. Nếu hồ sơ chưa được duyệt, bạn sẽ nhận được lý do rõ ràng bằng lời thường cùng gợi ý cách cải thiện (như thi lại bài kiểm tra hoặc bổ sung kinh nghiệm), và bạn luôn có quyền liên hệ bộ phận tuyển dụng để yêu cầu nhân viên xem xét lại hoặc gửi khiếu nại.
