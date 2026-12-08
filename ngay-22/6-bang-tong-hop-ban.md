# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 3
- Thành viên và ngành: <br>Nguyễn Công Hoàn - HR / tuyển dụng; <br>Nguyễn Quang Thành - Y tế / symptom checker / health assistant; <br>Nguyễn Thị Thùy Dung - Y tế / symptom checker / health assistant <!-- Điền thêm các thành viên khác trong bàn nếu có -->

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Nguyễn Công Hoàn) | Cao (ảnh hưởng trực tiếp cơ hội việc làm, ứng viên ít biết và khó phản đối) | Opportunity loss · Dignity loss · Privacy loss | Giả thuyết: Safety system (thiếu quy tắc chặn tiêu chí phân biệt đối xử) và Model / UX thiếu minh bạch | Recruiter rà soát hồ sơ bị loại trước khi từ chối, có quyền gạt kết quả AI và ghi lý do |
| Y tế / symptom checker / health assistant (Nguyễn Quang Thành, Nguyễn Thị Thùy Dung) | Cao: người dùng tự quyết có đi khám, đi cấp cứu hay không dựa trên AI; tổn hại tới sức khỏe, tính mạng, khó đảo ngược (Thành) <br> Cao: quyết định y tế tác động trực tiếp đến sức khỏe, tính mạng và quyền riêng tư bệnh án; sai sót rất khó hoặc không thể đảo ngược (Dung) | Injury (nguy cơ), misinformation, opportunity loss - case Tessa (Thành) <br> Physical / Health harm (nguy cơ chậm cấp cứu, điều trị sai hướng), Fairness / Discrimination harm (bất công phân bổ chăm sóc) - case Epic Sepsis Model, IBM Watson for Oncology, Optum ImpactPro (Dung) | Safety system + System message và grounding (có căn cứ [NPR]) (Thành) <br> Model (hiệu năng thực tế thấp [JAMA]), Data / Synthetic cases (dữ liệu giả định [STAT News]), Problem formulation / Target label (biến đại diện chi phí [Science]) (Dung) | Cao: trợ lý cho bác sĩ thì bác sĩ ký duyệt trước khi kết quả vào bệnh án; chatbot cho người dân thì có quy tắc cứng chuyển sang 115, bác sĩ duyệt nội dung trước khi triển khai, rà soát định kỳ (Thành) <br> Rất cao (bắt buộc): bác sĩ, dược sĩ hoặc nhân viên y tế review trước khi chẩn đoán, kê đơn hoặc điều trị chính thức; kiểm duyệt định kỳ các kịch bản cảnh báo khẩn cấp (escalation) (Dung) |
## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | **Y tế / symptom checker / health assistant** high stakes hơn **HR / tuyển dụng**. Cả hai đều ở mức Cao, nhưng sai sót trong Y tế tác động trực tiếp tới sức khỏe, tính mạng và rất khó hoặc không thể đảo ngược, trong khi HR chủ yếu tác động tới cơ hội việc làm và thu nhập. | Tessa (Nguyễn Quang Thành — Y tế); Epic Sepsis Model, IBM Watson for Oncology (Nguyễn Thị Thùy Dung — Y tế); đối chiếu với iTutorGroup (Nguyễn Công Hoàn — HR / tuyển dụng) |
| Harm nào hay lặp lại? | **Opportunity loss** (mất cơ hội việc làm hoặc mất cơ hội tiếp cận/điều trị kịp thời) và **Thiên lệch / bất công (Bias / Discrimination)** lặp lại ở cả 2 ngành; ngoài ra Y tế nổi bật **Physical / Injury harm** và **Misinformation**, còn HR nổi bật **Dignity loss** và **Privacy loss**. | iTutorGroup, HireVue (Nguyễn Công Hoàn — HR / tuyển dụng); Tessa (Nguyễn Quang Thành — Y tế); Optum ImpactPro, Epic Sepsis Model (Nguyễn Thị Thùy Dung — Y tế) |
| Layer nào hay bắt đầu lỗi? | **Safety system** và **Model / Dữ liệu huấn luyện** xuất hiện lặp lại nhiều nhất. Trong đó ngành Y tế có căn cứ trực tiếp từ nguồn về Safety system, System message/grounding, Model, Data và Target label; ngành HR là **giả thuyết** về Safety system và Model/UX do nguồn không công bố kiến trúc hệ thống. | Tessa (Nguyễn Quang Thành — Y tế, có căn cứ [NPR]); Epic Sepsis Model, Optum ImpactPro (Nguyễn Thị Thùy Dung — Y tế, có căn cứ [JAMA], [Science]); iTutorGroup, HireVue (Nguyễn Công Hoàn — HR, giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Y tế / symptom checker / health assistant** cần mức độ chặt hơn (**Rất cao / bắt buộc**): bác sĩ hoặc nhân viên y tế phải ký duyệt trước khi chẩn đoán/kê đơn/đưa vào bệnh án và có quy tắc cứng chuyển sang 115, vì sai một lần có thể gây hậu quả không thể đảo ngược. Ngành HR vẫn cần recruiter rà soát trước khi gửi thư từ chối. | Tessa (Nguyễn Quang Thành — Y tế); Epic Sepsis Model, IBM Watson for Oncology (Nguyễn Thị Thùy Dung — Y tế); đối chiếu với iTutorGroup (Nguyễn Công Hoàn — HR / tuyển dụng) |
