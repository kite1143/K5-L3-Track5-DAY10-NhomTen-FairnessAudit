# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác giảm từ 0.708 (v1) xuống 0.692 (v2), tức 0.016. Độ chính xác ở đây đo mức khớp với quyết định cũ của nhân viên, mà quyết định đó đã thiên lệch (tỷ lệ nhãn duyệt ở TINH_LAN_CAN chỉ 0.38 so với 0.57 ở hai khu vực còn lại). Vì vậy mô hình khớp nhãn hơn chưa chắc công bằng hơn, và mức giảm nhỏ này là cái giá chấp nhận được để DI khu vực tăng từ 0.47 lên 0.99.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: Sau v2, DI cả ba thuộc tính đều trên 0.80 nhưng EO còn chênh: giới tính 0.12 và nhóm tuổi 0.16, đều trên 0.10. PP theo khu vực cũng xấu đi từ 0.01 lên 0.21. Nhóm đề nghị bổ sung dữ liệu kinh nghiệm và thay nhãn cũ của nhân viên bằng kết quả lái thử thực tế, có người nghiệp vụ xem lại hồ sơ sát ngưỡng và kiểm định lại định kỳ.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Kết luận được rằng DI nhóm này tăng từ 0.78 lên 0.95 và v1 có dấu hiệu duyệt thấp hơn nhóm còn lại. Không kết luận được EO 0.16 là chênh thật hay chỉ là dao động ngẫu nhiên, vì với n = 40 chỉ cần vài người đổi quyết định là tỷ lệ thay đổi nhiều, khoảng tin cậy rất rộng. Cần thêm dữ liệu trước khi kết luận.

## Nguồn đã kiểm lại

- ket-qua/v1-cong-bang.md, ket-qua/v2-cong-bang.md (bảng so với v1), ket-qua/v1-mo-hinh.json, ket-qua/v2-mo-hinh.json và kết quả giai_thich.py cho H00914 (điểm 0.44 so với ngưỡng 0.50).

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
