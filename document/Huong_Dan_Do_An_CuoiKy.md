# Hướng dẫn thực hiện đồ án cuối kỳ — bản trích xuất Markdown

> Nguồn: `Huong_Dan_Do_An_CuoiKy.pdf` (3 trang). Nội dung được trích xuất theo thứ tự trang bằng `pdftotext -layout`; bảng được giữ nguyên bố cục chữ trong khối văn bản để bảo toàn cột và tiêu chí. Ký tự bullet riêng của PDF được hiển thị thành `•`.

## Trang 1

```text
    TRƯỜNG ĐẠI HỌC HÙNG VƯƠNG TP. HỒ CHÍ MINH — KHOA KỸ THUẬT
                                                CÔNG NGHỆ

         Học phần: Lập trình cho Trí tuệ nhân tạo và Khoa học dữ liệu (Mã HP: 04224)

         HƯỚNG DẪN THỰC HIỆN ĐỒ ÁN CUỐI KỲ

            Hình thức: Báo cáo nhóm (3–5 sinh viên) · Học kỳ I, năm học 2026–2027

PHẦN A — HƯỚNG DẪN CHUNG

1. Mục tiêu đồ án
Đồ án cuối kỳ giúp sinh viên vận dụng trọn vẹn quy trình khoa học dữ liệu đã học trong Tuần
1–10: từ làm sạch dữ liệu, trực quan hóa, xây dựng và đánh giá mô hình học máy, đến trình bày
kết quả. Đồ án đánh giá các chuẩn đầu ra CLO1–CLO5 của học phần.

2. Tổ chức nhóm và chọn đề tài
• Mỗi nhóm gồm 3–5 sinh viên và chọn 01 đề tài trong 15 đề tài ở Phần B.
• Đăng ký đề tài với giảng viên trong tuần quy định; nêu rõ nguồn dữ liệu dự kiến và ít nhất

    03 mục tiêu / câu hỏi phân tích cụ thể để giảng viên xác nhận trước khi triển khai.
• Mỗi đề tài nên do không quá 1–2 nhóm thực hiện (theo sắp xếp của giảng viên).
• Phân công rõ vai trò từng thành viên; mọi thành viên phải hiểu và giải thích được toàn bộ

    bài làm khi vấn đáp.

3. Quy trình thực hiện
Bám theo quy trình xây dựng mô hình đã học trên lớp:
Bước 1 — Xác định bài toán: dự đoán hay mô tả; biến mục tiêu (nhãn); tiêu chí thành công;

    một đường cơ sở (baseline) để so sánh.
Bước 2 — Thu thập và tìm hiểu dữ liệu: nguồn hợp pháp, kiểm chứng được; báo cáo số dòng,

    số cột, kiểu dữ liệu, tỷ lệ thiếu theo cột.
Bước 3 — Làm sạch dữ liệu: xử lý giá trị thiếu, sai kiểu, trùng lặp, ngoại lai; ghi lại từng quyết

    định cùng lý do.
Bước 4 — Khám phá và trực quan hóa (EDA): ít nhất 05 biểu đồ có nhãn đầy đủ, mỗi biểu đồ

    kèm một nhận định.
Bước 5 — Chuẩn bị đặc trưng: mã hóa, chuẩn hóa; đặt trong Pipeline / ColumnTransformer;

    fit trên tập huấn luyện, transform trên mọi tập để tránh rò rỉ dữ liệu.
Bước 6 — Huấn luyện mô hình: chia train/test đúng cách; huấn luyện ít nhất 02 mô hình và so

    sánh với baseline.
Bước 7 — Đánh giá: chọn độ đo phù hợp bài toán; ma trận nhầm lẫn hoặc RMSE / MAE / R²;

    kiểm định chéo; tinh chỉnh siêu tham số bên trong pipeline.
Bước 8 — Phân tích lỗi và giới hạn: xem các mẫu bị dự đoán sai; nêu hạn chế và hướng cải

    tiến.
```

## Trang 2

```text
Bước 9 — (Tùy chọn) Triển khai demo: Streamlit hoặc FastAPI; lưu cả pipeline bằng joblib.
Bước 10 — Viết báo cáo và chuẩn bị trình bày, demo, vấn đáp.

4. Sản phẩm nộp

• Báo cáo (PDF hoặc DOCX) theo cấu trúc gợi ý ở mục 7.
• Mã nguồn: notebook (.ipynb) hoặc module Python, chạy được từ đầu đến cuối.
• Tệp requirements.txt và README.md (hướng dẫn chạy).
• Mô hình đã lưu (nếu có demo); dữ liệu hoặc liên kết tới dữ liệu.
• Slide trình bày và (khuyến khích) liên kết tới bản demo.
• Nộp dưới dạng kho mã nguồn (Git) hoặc tệp nén; phải chạy được trên môi trường sạch.

5. Yêu cầu kỹ thuật bắt buộc

• Luôn có baseline để so sánh — không có baseline thì con số độ chính xác không mang
    nhiều ý nghĩa.

• Không rò rỉ dữ liệu (data leakage): mọi tiền xử lý nằm trong pipeline và chỉ fit trên tập huấn
    luyện.

• Tái lập được: cố định seed ngẫu nhiên; ghi lại phiên bản thư viện.
• Chọn độ đo là một quyết định nghiệp vụ, phải giải thích vì sao chọn độ đo đó.

6. Liêm chính học thuật và sử dụng công cụ AI

• Được dùng trợ lý AI để giải thích lỗi, tra cứu API, gợi ý hướng tiếp cận — nhưng phải ghi
    rõ tên công cụ và cách đã dùng.

• Không nộp bài mà mã nguồn hoặc phần phân tích do AI sinh ra toàn bộ; mỗi thành viên
    phải giải thích và chỉnh sửa được mã của nhóm tại buổi vấn đáp.

• Dữ liệu phải hợp pháp, tôn trọng quyền riêng tư và ghi rõ nguồn.

7. Cấu trúc báo cáo gợi ý

(1) Trang bìa (tên đề tài, nhóm, danh sách thành viên, lớp). (2) Giới thiệu bài toán và mục tiêu.
(3) Dữ liệu và làm sạch. (4) Khám phá và trực quan hóa. (5) Phương pháp (đặc trưng, mô hình,
cách đánh giá). (6) Kết quả và so sánh với baseline. (7) Phân tích lỗi và giới hạn. (8) (Tùy chọn)
Triển khai. (9) Kết luận. (10) Phân công công việc và tài liệu tham khảo; phụ lục.

8. Tiêu chí chấm điểm (10 điểm)

Phần                             Nội dung đánh giá                               Điểm
                                                                                  4,0
Câu 1 (4,0đ)  Dữ liệu, khám phá và chuẩn bị: xác định bài toán và baseline; làm   4,0
              sạch dữ liệu; EDA ≥ 5 biểu đồ có nhận định; chuẩn bị đặc trưng
              không rò rỉ; báo cáo – mã nguồn tái lập được.                       2,0

Câu 2 (4,0đ)  Mô hình hóa và đánh giá: chia dữ liệu đúng cách; ≥ 2 mô hình so
              với baseline; chọn độ đo phù hợp, ma trận nhầm lẫn hoặc
              RMSE/MAE/R²; kiểm định chéo và tinh chỉnh; phân tích lỗi; (tùy
              chọn) demo.

Câu 3 (2,0đ) Trình bày, demo và vấn đáp: demo trực tiếp; mỗi thành viên bảo
                    vệ và giải thích phần đóng góp của mình.
```

## Trang 3

```text
Tổng                                                                            10,0

Chi tiết thang điểm xem Đáp án (BM06). Việc chọn và giải thích độ đo được chấm ngang với phần viết
mã.

9. Mốc thời gian gợi ý

Giai đoạn               Công việc chính

Đăng ký đề tài  Chọn đề tài; xác định bài toán, nguồn dữ liệu và baseline; đăng ký với giảng viên.

Giữa chặng      Hoàn thành làm sạch dữ liệu và khám phá / trực quan hóa (EDA).

Trước khi nộp   Hoàn thành huấn luyện, đánh giá và phân tích lỗi; (tùy chọn) dựng demo.

Nộp và bảo vệ   Nộp báo cáo và mã nguồn; trình bày, demo và vấn đáp.

Thời điểm cụ thể của từng mốc theo lịch của giảng viên phụ trách.

PHẦN B — CÂU HỎI ĐỊNH HƯỚNG CHO TỪNG ĐỀ TÀI

Với đề tài đã chọn, nhóm cần trả lời được các câu hỏi định hướng tương ứng trong báo cáo và
khi vấn đáp. Ngoài ra, mọi đề tài đều phải trả lời bộ câu hỏi chung dưới đây.

Bộ câu hỏi chung (áp dụng cho mọi đề tài)

• Đây là bài toán gì (phân lớp, hồi quy hay phân cụm)? Biến mục tiêu là gì?
• Tiêu chí thành công và đường cơ sở (baseline) của nhóm là gì?
• Dữ liệu lấy từ đâu, có hợp pháp và kiểm chứng được không? Bao nhiêu mẫu / đặc trưng, tỷ

    lệ thiếu ra sao?
• Nhóm đã gặp và xử lý những vấn đề làm sạch dữ liệu nào?
• Đã phòng tránh rò rỉ dữ liệu (data leakage) bằng cách nào?
• Chọn độ đo nào và vì sao phù hợp với bài toán?
• So với baseline, mô hình tốt hơn ở điểm nào? Những mẫu bị dự đoán sai điển hình là gì?
• Giới hạn của giải pháp và hướng cải tiến?

                                     ĐỀ TÀI NHÓM THỰC HIỆN:

Đề tài 8 — Dự đoán nhu cầu thuê xe đạp công cộng (UCI Bike Sharing)

• Đây là hồi quy theo thời gian / thời tiết — nhóm chia dữ liệu thế nào cho trung thực?
• Các đặc trưng mùa, ngày lễ, giờ cao điểm được tạo và sử dụng ra sao?
• Baseline hợp lý (ví dụ trung bình theo giờ) là gì? Mô hình vượt bao nhiêu?
• Thời tiết (nhiệt độ, mưa) ảnh hưởng tới nhu cầu thế nào — trực quan hóa ra sao? • Kết quả

    dự đoán dùng để làm gì (điều phối xe)?
```
