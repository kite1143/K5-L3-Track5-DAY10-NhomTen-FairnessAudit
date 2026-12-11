# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Quyết định là hỗ trợ cơ hội việc làm, và người chịu thiệt khi mô hình sai là ứng viên đủ điều kiện bị từ chối oan, nên cần TPR ngang nhau giữa các khu vực. |
| Trưởng phòng tuyển dụng | PP | Họ muốn người được mô hình duyệt thật sự lái tốt, nên quan tâm tỷ lệ người được duyệt mà đạt yêu cầu ở mọi nhóm; sai ở đây là tốn chi phí đào tạo và rủi ro vận hành. |
| Pháp chế | DI | Luật và quy tắc bốn phần năm đo trên tỷ lệ duyệt giữa các nhóm, không cần nhãn lịch sử vốn có thể thiên lệch, nên DI là thước dễ chứng minh khi bị khiếu nại. |
| Giám đốc vận hành | EOdds | Họ chịu cả hai loại lỗi: từ chối nhầm người giỏi làm thiếu tài xế, duyệt nhầm người kém làm tăng sự cố, nên cần cả TPR và FPR cân bằng giữa các nhóm. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH
- Impact ratio ô đó: 0.72
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN (n = 19, chiếm 1.9% < 2%), tỷ lệ duyệt ở v1 là 0.32
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ để kết luận chắc chắn bất lợi vì khoảng tin cậy 95% là [0.45, 1.06] chứa ngưỡng 0.80 (cỡ mẫu n = 55 còn nhỏ); nhưng cũng không được kết luận "đạt", cần thu thập thêm dữ liệu và theo dõi tiếp.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7
- Số hồ sơ bị lật: 115
- Dải DI giới trong tập: 0.92 đến 1.00
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Lập luận đó không đứng vững: có tới 7 mô hình đạt độ chính xác xấp xỉ nhau (cách mô hình tốt nhất 0.713 không quá 1 điểm %) nhưng cho DI giới từ 0.92 đến 1.00 và lật quyết định của 115/977 hồ sơ (11.8%), chứng tỏ tồn tại phương án ít phân biệt hơn (less discriminatory alternative) mà không cần hy sinh độ chính xác.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN
- Số điểm trung bình nhóm đó phải thêm: 13.42
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Ở v2, điểm phải thêm trung bình của TINH_LAN_CAN giảm mạnh từ 13.42 xuống 9.94, thu hẹp khoảng cách so với NOI_THANH (8.65) và NGOAI_THANH (9.16) còn khoảng 0.78–1.29 điểm; khoảng cách vẫn còn vì phân bố các đặc trưng đầu vào (như điểm bài test và kinh nghiệm được khai) vốn khác nhau giữa các khu vực.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82
- Cận trên DI: 1.00
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không, vì DI chỉ trên phần còn biết (0.94) bỏ qua 15% hồ sơ bị giấu (147 hồ sơ) vốn có thể phân bố lệch theo giới tính; cần báo cáo kèm khoảng cận [0.82, 1.00] (và không được đoán giới tính từ tên hay ảnh) để phản ánh đúng độ bất định.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): …
- Lý do ngắn cho từng đoạn: …

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: …
- Số CV bị lật khi đổi danh tính: …
- Số CV bị lật khi chỉ gọi lại: …
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): …
- Kết luận cho ứng viên và cho CaseCo: …
