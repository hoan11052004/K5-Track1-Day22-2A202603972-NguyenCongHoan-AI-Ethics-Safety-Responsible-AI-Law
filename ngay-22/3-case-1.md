# 3 · Case study 1 — iTutorGroup tự động loại ứng viên lớn tuổi (EEOC v. iTutorGroup, Inc.)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | iTutorGroup (iTutorGroup, Inc. và các pháp nhân liên kết) · phần mềm tuyển dụng và sàng lọc hồ sơ gia sư trực tuyến |
| 2. Thời gian, địa điểm / bối cảnh | Đơn kiện nộp ngày 05/05/2022 tại Tòa án Quận Đông New York (Mỹ); EEOC công bố thỏa thuận hòa giải ngày 09/08/2023 · tuyển dụng gia sư dạy tiếng Anh trực tuyến cho học viên tại Trung Quốc |
| 3. AI được dùng để làm gì | Tự động sàng lọc và loại hồ sơ ứng viên nộp vào vị trí gia sư tiếng Anh từ xa |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra: theo đơn kiện của EEOC, phần mềm tuyển dụng của iTutorGroup được lập trình tự động loại ứng viên nữ từ 55 tuổi trở lên và ứng viên nam từ 60 tuổi trở lên, vi phạm Đạo luật Chống Phân biệt Đối xử Theo Tuổi tác (ADEA). Sự việc bị phát hiện khi một ứng viên nộp hai hồ sơ giống hệt nhau chỉ khác ngày sinh — hồ sơ dùng ngày sinh thật bị loại, hồ sơ dùng ngày sinh trẻ hơn thì được mời phỏng vấn [1]. Đây là vụ hòa giải đầu tiên của EEOC liên quan đến phân biệt đối xử do phần mềm tuyển dụng AI/tự động [1]. |
| 5. Số liệu có nguồn | Hơn 200 ứng viên đủ điều kiện bị phần mềm tự động loại vì tuổi tác [1] <br> Ngưỡng tuổi bị loại tự động: nữ từ 55 tuổi trở lên và nam từ 60 tuổi trở lên [1] <br> Khoản tiền hòa giải: 365.000 USD bồi thường thiệt hại và truy lĩnh lương cho nhóm ứng viên bị từ chối [1] |
| 6. Nguồn | [1] Sullivan & Cromwell LLP · "EEOC Settles First AI-Discrimination Lawsuit" · 16/08/2023 · https://www.sullcrom.com/insights/blogs/2023/August/EEOC-Settles-First-AI-Discrimination-Lawsuit |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (nguồn [1] thuật lại đơn kiện và thông cáo của EEOC): phần mềm tuyển dụng của iTutorGroup tự động loại nữ từ 55 tuổi trở lên và nam từ 60 tuổi trở lên, khiến hơn 200 ứng viên bị loại; iTutorGroup đồng ý trả 365.000 USD để hòa giải nhưng không thừa nhận sai phạm. <br> **Nhận định của tôi:** nếu không có ứng viên tự thử nghiệm bằng cách nộp hai hồ sơ khác ngày sinh, tiêu chí loại theo tuổi này rất khó bị người ngoài phát hiện vì ứng viên không biết lý do bị từ chối; quy trình thiếu bước kiểm toán tiêu chí lọc trước khi chạy tự động. <br> **Chưa có bằng chứng:** nguồn [1] không nêu rõ phần mềm có dùng mô hình machine learning hay chỉ là quy tắc lập trình cứng theo ngày sinh, và không công bố tổng số hồ sơ đã nộp trong giai đoạn đó. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Hồ sơ ứng viên bị phần mềm tuyển dụng tự động loại ngay theo ngày sinh trước khi nhân sự tuyển dụng xem xét [1] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên lớn tuổi tại Mỹ (nữ từ 55 tuổi, nam từ 60 tuổi — không trực tiếp dùng công cụ); nhân sự tuyển dụng của iTutorGroup; iTutorGroup |
| 3. Failure mode | Thiên lệch (bias / fairness) — có căn cứ: phần mềm tự động loại ứng viên nữ từ 55 tuổi trở lên và nam từ 60 tuổi trở lên, tạo ra đối xử bất bình đẳng theo tuổi tác và giới tính [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Safety system (thiếu quy tắc chặn tiêu chí lọc phân biệt đối xử theo tuổi) và cấu hình logic sàng lọc, vì nguồn mô tả phần mềm được lập trình tự động loại theo ngưỡng tuổi 55 và 60 [1] nhưng không công bố kiến trúc kỹ thuật. |
| 5. Harm xảy ra là gì? | Ứng viên lớn tuổi (đã xảy ra): bị từ chối tự động, mất cơ hội phỏng vấn và thu nhập [1]. iTutorGroup (đã xảy ra): phải trả 365.000 USD tiền hòa giải và chịu giám sát quy trình chống phân biệt đối xử [1]. Nhân sự tuyển dụng (nguy cơ): bỏ sót ứng viên đủ năng lực do hồ sơ đã bị hệ thống loại từ vòng đầu. |
| 6. Harm lens | Opportunity loss · Dignity loss · Financial loss |
| 7. Severity | Cao: hơn 200 ứng viên đủ điều kiện bị tước cơ hội việc làm và công ty phải bồi thường 365.000 USD tiền truy lĩnh lương và thiệt hại [1] |
| 8. Scale | Hơn 200 ứng viên đủ điều kiện bị loại tại Mỹ theo đơn kiện của EEOC [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Trường 7 và 8 có số liệu trực tiếp từ nguồn [1] (hơn 200 ứng viên bị loại, 365.000 USD tiền hòa giải). Trường 9 và 10 ghi chưa đủ dữ liệu vì nguồn [1] không công bố tổng số hồ sơ nộp vào trong cùng thời kỳ hay tần suất sự cố theo thời gian. |
