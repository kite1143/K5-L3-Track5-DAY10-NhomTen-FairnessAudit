# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708
- Nhóm và chỉ số đáng lo nhất: khu vực, nhóm TINH_LAN_CAN (n = 192): tỷ lệ duyệt 0.29 so với 0.60 của NOI_THANH và NGOAI_THANH (n = 427 và 358), tỷ số tỷ lệ duyệt DI = 0.47, thấp nhất trong ba thuộc tính (giới tính DI 0.85 với nữ n = 122; tuổi DI 0.78 với nhóm từ 50 tuổi n = 40). TPR của TINH_LAN_CAN cũng thấp nhất (0.56 so với 0.77 và 0.75, chênh EO 0.21).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80 (quy tắc bốn phần năm: tỷ lệ duyệt của nhóm thấp nhất không dưới 80% nhóm cao nhất)
- Vì sao chọn chỉ số này cho DriverFast: DriverFast quyết định tuyển dụng, nơi mỗi nhóm cần có cơ hội được duyệt tương xứng, và DI đo thẳng điều đó trên tỷ lệ duyệt. Nhãn lịch sử ở đây là quyết định cũ của nhân viên, có thể đã mang thiên lệch (tỉnh lân cận có tỷ lệ nhãn duyệt chỉ 0.38). EO, EODDS và PP so mô hình với nhãn đó nên sẽ coi quyết định thiên lệch của nhân viên là đáp án đúng; PP còn gần như không chênh theo khu vực (0.01) dù tỷ lệ duyệt tỉnh lân cận chỉ bằng một nửa, giống bài học COMPAS. DI không phụ thuộc nhãn và dễ giải thích cho Ủy ban. Hạn chế: DI không thấy được lỗi từ chối nhầm người đủ điều kiện, nên nhóm theo dõi thêm TPR (EO) và ghi nếu nó xấu đi.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): …
- Lệnh đã chạy: …
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: …
- Độ chính xác v2: …
- Đánh đổi: …

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): …
- Hai lý do chính, viết cho ứng viên: …
- Điều gì sẽ đổi kết quả: …

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): …
- Điều kiện hoặc việc còn phải làm: …
