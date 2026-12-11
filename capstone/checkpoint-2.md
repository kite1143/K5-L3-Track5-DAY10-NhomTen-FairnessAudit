# Checkpoint 2 · Khung quản trị AI v1 · Nhóm NhomTen

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Danh mục ghi A10 DriverFast là hệ thống AI tác động CAO, hỗ trợ quyết định và có chủ hệ thống là Trưởng phòng Tuyển dụng tài xế. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | A10 xếp CAO theo EU (Phụ lục III điểm 4a) và THAP theo Việt Nam vì không thuộc QĐ 33/2026; nhóm chọn quản trị theo mức cao hơn. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | A10 là CAP_3, do Ủy ban Quản trị AI duyệt, hạn thẩm định lại là 2027-10. |
| DPIA (Ngày 6) | fork Ngày 6 (ngay-06/dpia.md, không có trong fork này) | Đánh giá tác động Ngày 9 dùng lại luồng dữ liệu và biện pháp bảo mật của DPIA, nhưng chưa chép bản DPIA vào fork này nên cần chép trước khi nộp. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Có nêu rủi ro thiên lệch tuyển dụng, từ chối tự động và kênh khiếu nại 3 ngày làm việc; rủi ro còn lại là nhân viên phụ thuộc quá mức vào điểm số mô hình. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | v2 đưa DI của cả ba thuộc tính lên trên 0.80 (khu vực từ 0.47 lên 0.99) với độ chính xác giảm 0.708 xuống 0.692; EO theo giới tính và nhóm tuổi vẫn trên 0.10 nên đề xuất là duyệt có điều kiện. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Đủ 10 mục, bảng kết quả theo nhóm khớp ket-qua/ và có bản tóm tắt cho ứng viên kèm cách khiếu nại. |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | tác động CAO | EU CAO, VN THAP | EU CAO, VN THAP, CAP_3 | CAP_3 (tác động cao) | CAP_3 | CO |
| Tác hại hay chỉ số công bằng chính | tác động lên ứng viên tài xế | nghĩa vụ EU-RM, EU-DG, EU-HO, EU-CA, EU-AR | quy tắc R3a, R3b, R2a | thiên lệch tuyển dụng, từ chối tự động | DI, ngưỡng 0.80 | CO |

## Điểm yếu nhất nhóm tự thấy

Chúng tôi chưa chắc v2 công bằng thật: DI đạt nhưng EO theo giới tính (0.12) và theo nhóm tuổi (0.16, chỉ 40 người từ 50 tuổi trở lên) vẫn trên 0.10, nhãn vẫn là quyết định cũ của nhân viên, và còn biến đại diện như số năm kinh nghiệm. Ngoài ra bản DPIA Ngày 6 chưa có trong fork này.
