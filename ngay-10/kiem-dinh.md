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

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: python scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt (sau đó python scripts/do_cong_bang.py --ten v2 --so-sanh v1)
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI giới tính 0.85 → 0.91; DI nhóm tuổi 0.78 → 0.95; DI khu vực 0.47 → 0.99. Sau giảm thiểu cả ba thuộc tính đều đạt ngưỡng 0.80. Bỏ khu_vuc, thiet_bi, tuoi, gioi_tinh, hon_nhan khỏi đặc trưng, còn diem_bai_test, so_vi_pham, nam_kinh_nghiem, loai_xe.
- Độ chính xác v2: 0.692 (v1 là 0.708, giảm 0.016)
- Đánh đổi: độ chính xác giảm 0.016, nhưng "chính xác" ở đây là khớp với quyết định cũ của nhân viên, vốn đã thiên lệch. Một số chỉ số xấu đi sau khi bỏ biến: EO theo nhóm tuổi tăng từ 0.03 lên 0.16 (TPR nhóm từ 50 tuổi 0.88, dưới 50 là 0.72; n chỉ 40 nên chưa chắc chắn); PP theo khu vực tăng từ 0.01 lên 0.21 (PPV tỉnh lân cận chỉ 0.54 so với 0.73 và 0.75 vì mô hình duyệt nhiều người ở đó hơn nhãn cũ, nhãn duyệt 0.38 còn tỷ lệ duyệt 0.55); với nữ (n = 122), FPR tăng từ 0.33 lên 0.41 và PPV giảm từ 0.63 xuống 0.58. EO theo giới tính vẫn 0.12 và EO theo nhóm tuổi 0.16 đều vượt 0.10, nên chưa thể coi v2 đã công bằng ở mọi thước đo. Nhóm không giấu các số này: DI chỉ là một thước đo, và bỏ biến chưa chắc loại được biến đại diện còn lại như nam_kinh_nghiem.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00914
- Hai lý do chính, viết cho ứng viên: (1) Điểm bài kiểm tra lái xe của anh/chị còn thấp so với mức mô hình cần, đây là lý do ảnh hưởng nhiều nhất. (2) Loại xe đăng ký là xe máy cũng kéo kết quả nhẹ về phía chưa đạt, nhưng ảnh hưởng nhỏ hơn nhiều.
- Điều gì sẽ đổi kết quả: Nếu anh/chị thi lại và có điểm bài kiểm tra cao hơn khoảng 3 điểm, hồ sơ sẽ được duyệt. Hoặc nếu bổ sung thêm 2 năm kinh nghiệm lái xe có thể khai báo và chứng minh, hồ sơ cũng được duyệt. Cả hai đều là việc anh/chị tự làm được.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Dữ liệu kinh nghiệm: bổ sung và kiểm chứng dữ liệu năm kinh nghiệm, vì nam_kinh_nghiem có thể còn là biến đại diện; v2 vẫn có EO theo giới tính 0.12 và theo nhóm tuổi 0.16 (n = 40) vượt 0.10, cần thu thêm dữ liệu cho nhóm nhỏ. (2) Nhãn: nhãn lịch sử là quyết định cũ của nhân viên; rà soát và gán lại nhãn bằng kết quả lái thử thực tế trước khi huấn luyện lại. (3) Kiểm định lại: kiểm định độc lập lại theo từng quý với cùng ngưỡng DI 0.80, theo dõi cả EO, PP và FPR của nữ (0.41), và giao thoa các nhóm. (4) Người quyết định cuối: người của bộ phận nghiệp vụ tuyển dụng xem lại mọi hồ sơ bị từ chối ở sát ngưỡng, mô hình chỉ hỗ trợ. (5) Khiếu nại: ứng viên bị từ chối nhận thư giải thích bằng lời thường kèm việc có thể làm, và có kênh khiếu nại để người thật xem xét lại.
