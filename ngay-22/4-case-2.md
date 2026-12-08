# 4 · Case study 2 — HireVue dừng phân tích khuôn mặt sau khiếu nại lên FTC

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | HireVue · nền tảng phỏng vấn video và đánh giá ứng viên bằng AI |
| 2. Thời gian, địa điểm / bối cảnh | Dịch vụ đánh giá AI triển khai từ 2014 tại Mỹ và toàn cầu; EPIC nộp đơn khiếu nại lên FTC ngày 06/11/2019; HireVue thông báo dừng phân tích khuôn mặt ngày 12/01/2021 [1][2] |
| 3. AI được dùng để làm gì | Ghi hình phỏng vấn video của ứng viên và dùng thuật toán độc quyền phân tích biểu cảm khuôn mặt, từ ngữ và giọng nói để chấm điểm năng lực/mức độ phù hợp công việc [1][2] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: EPIC (Electronic Privacy Information Center) nộp đơn khiếu nại lên FTC cáo buộc HireVue dùng thuật toán thiếu minh bạch, chưa được kiểm chứng khoa học để suy đoán trí tuệ cảm xúc, đặc điểm tâm lý từ dữ liệu sinh trắc học khuôn mặt, gây rủi ro thiên lệch và xâm phạm quyền riêng tư [1]. Trước phản ứng của dư luận và cơ quan quản lý, HireVue thông báo dừng tính năng "facial analysis" ngày 12/01/2021 nhưng vẫn tiếp tục phân tích giọng nói, ngữ điệu và hành vi [1]. |
| 5. Số liệu có nguồn | Hơn 700 công ty đã sử dụng phần mềm phỏng vấn video của HireVue cho gần 12 triệu cuộc phỏng vấn trên toàn thế giới [2] <br> Unilever cho biết đã tiết kiệm 100.000 giờ tuyển dụng mỗi năm khi sử dụng HireVue [2] |
| 6. Nguồn | [1] EPIC · "HireVue, Facing FTC Complaint From EPIC, Halts Use of Facial Recognition" · 12/01/2021 · https://epic.org/hirevue-facing-ftc-complaint-from-epic-halts-use-of-facial-recognition/ <br> [2] Harvard Business School Digital Initiative · "HireVue: A face-scanning algorithm decides whether you deserve the job" · cập nhật 12/04/2020 · https://aiinstitute.hbs.edu/platform-peopleanalytics/submission/hirevue-a-face-scanning-algorithm-decides-whether-you-deserve-the-job/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (nguồn [1][2]): EPIC nộp đơn khiếu nại FTC về tính minh bạch và dữ liệu sinh trắc học của HireVue; nền tảng đã được hơn 700 công ty dùng cho gần 12 triệu cuộc phỏng vấn [2]; ngày 12/01/2021 HireVue thông báo dừng phân tích khuôn mặt nhưng vẫn phân tích giọng nói, ngữ điệu và hành vi [1]. <br> **Nhận định của tôi:** dù đã bỏ phân tích khuôn mặt, việc tiếp tục chấm điểm dựa trên giọng nói và ngữ điệu vẫn tiềm ẩn rủi ro bất lợi cho ứng viên có giọng vùng miền, không phải người bản ngữ hoặc có đặc điểm phát âm khác biệt nếu thiếu kiểm định thiên lệch độc lập. <br> **Chưa có bằng chứng:** nguồn [1] và [2] không công bố số lượng hoặc tỷ lệ ứng viên cụ thể bị đánh giá sai hay bị loại oan do tính năng phân tích khuôn mặt, cũng như không công bố cấu trúc mô hình vì lý do bí mật thương mại [2]. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Hệ thống AI ghi hình và chấm điểm biểu cảm khuôn mặt, giọng nói của ứng viên trong phỏng vấn video để xếp hạng năng lực trước khi nhà tuyển dụng quyết định chọn lọc [1][2] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên xin việc (người chịu chấm điểm nhưng không biết cơ chế đánh giá); doanh nghiệp tuyển dụng sử dụng HireVue (như Unilever, Hilton); HireVue (nhà cung cấp công cụ) [1][2] |
| 3. Failure mode | Thiên lệch (bias / fairness) và Tin AI quá mức (over reliance) — có căn cứ: EPIC nêu thuật toán thiếu minh bạch, chưa được kiểm chứng và dễ thiên lệch khi suy đoán phẩm chất từ khuôn mặt [1], trong khi doanh nghiệp dùng công cụ để thay thế hàng trăm nghìn giờ sàng lọc của con người [2] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Model (giả định thiếu cơ sở khoa học về "biểu cảm khuôn mặt phổ quát" và thuật toán chưa được kiểm chứng) và Giao diện / quy trình minh bạch (ứng viên không được biết cách hệ thống chấm điểm), vì nguồn [1][2] cho biết HireVue không công bố chi tiết thuật toán. |
| 5. Harm xảy ra là gì? | Ứng viên: bị thu thập và phân tích dữ liệu sinh trắc học thiếu minh bạch (đã xảy ra [1]); có thể bị đánh giá sai năng lực và mất cơ hội phỏng vấn tiếp theo (nguy cơ [1][2]). Doanh nghiệp tuyển dụng: nguy cơ dựa vào điểm số chưa kiểm chứng và đối mặt rủi ro pháp lý/uy tín (nguy cơ [1]). HireVue: phải dừng tính năng phân tích khuôn mặt sau khi bị khiếu nại và phản ứng dư luận (đã xảy ra [1]). |
| 6. Harm lens | Privacy loss · Opportunity loss · Dignity loss |
| 7. Severity | Cao (nguy cơ) và Trung bình (đã xảy ra): chạm trực tiếp tới dữ liệu sinh trắc học nhạy cảm và cơ hội việc làm của ứng viên [1][2], dù nguồn chưa xác nhận số ca bị loại oan cụ thể |
| 8. Scale | Nền tảng được hơn 700 công ty dùng cho gần 12 triệu cuộc phỏng vấn toàn cầu [2] (lưu ý: nguồn không tách riêng bao nhiêu cuộc phỏng vấn trong số này có bật tính năng phân tích khuôn mặt) |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Trường 7 và 8 dựa trên mô tả tác động quyền riêng tư sinh trắc học từ [1] và quy mô triển khai nền tảng từ [2]. Trường 9 và 10 ghi chưa đủ dữ liệu vì cả hai nguồn [1][2] đều không công bố tỷ lệ hay tần suất ứng viên bị thuật toán đánh giá sai. |
