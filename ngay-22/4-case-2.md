# 4 · Case study 2 — EBU/BBC đánh giá sai lệch khi AI trả lời tin tức

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nghiên cứu do EBU điều phối, BBC dẫn dắt; đánh giá ChatGPT, Copilot, Gemini và Perplexity [1]. |
| 2. Thời gian, địa điểm / bối cảnh | Công bố 22/10/2025; nghiên cứu quốc tế về tiếp cận tin tức qua trợ lý AI [1]. |
| 3. AI được dùng để làm gì | Trả lời câu hỏi tin tức, tổng hợp nội dung và dẫn nguồn báo chí [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đánh giá ghi nhận vấn đề độ chính xác và nguồn dẫn. Đây là nguy cơ quan sát trong nghiên cứu, không phải thống kê mọi tương tác thực tế [1]. |
| 5. Số liệu có nguồn | 22 tổ chức truyền thông công, 18 quốc gia, 14 ngôn ngữ và hơn 3.000 câu trả lời. 45% câu trả lời có ít nhất một vấn đề đáng kể; 31% có vấn đề nghiêm trọng về nguồn; 20% có vấn đề lớn về độ chính xác [1]. Nhóm lỗi có thể chồng lấn, không cộng thành tổng tỷ lệ. |
| 6. Nguồn | [1] “Largest study of its kind shows AI assistants misrepresent news content 45% of the time – regardless of language or territory” · European Broadcasting Union (EBU) · 22/10/2025 · https://www.ebu.ch/news/2025/10/ai-s-systemic-distortion-of-news-is-consistent-across-languages-and-territories-international-study-by-public-service-broadcaste · Truy cập 08/12/2026. |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** EBU công bố kết quả mẫu nghiên cứu ở mục 5 [1]. **Nhận định của tôi:** có đường dẫn chưa đủ; cần kiểm nguồn có thực sự hỗ trợ khẳng định và còn cập nhật không. **Chưa có bằng chứng:** số người đổi hành vi vì tin sai, thiệt hại từng người, cấu hình nội bộ và hiệu năng phiên bản hiện tại. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Trợ lý trả lời tin tức kèm nguồn nhưng câu trả lời không được nguồn hỗ trợ; người đọc có thể dừng tìm hiểu tại đây. |
| 2. Stakeholder bị ảnh hưởng | Người đọc; người hoặc tổ chức trong tin dù không dùng AI; nhà báo, tòa soạn nguồn; nhà cung cấp trợ lý AI. |
| 3. Failure mode | Sai thông tin (Factual error / hallucination) và sai nguồn (Wrong citation / attribution), căn cứ hai nhóm vấn đề được đo trong [1]. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. **Giả thuyết: System message và grounding**, nếu câu trả lời không khớp tài liệu; **Giao diện (UX)** có thể góp phần nếu đường dẫn tạo cảm giác đã kiểm chứng. Đầu ra chưa chứng minh được nguyên nhân nội bộ. |
| 5. Harm xảy ra là gì? | Người đọc: nghiên cứu ghi nhận đầu ra sai lệch [1], chưa chứng minh số người tin hoặc làm theo. Người trong tin: nguy cơ bị gán thông tin sai. Nhà báo và tòa soạn: nguy cơ bị gắn tên với nội dung không phản ánh bài gốc. Nhà cung cấp AI: nguy cơ giảm niềm tin. Các hậu quả hành vi này chưa được đo. |
| 6. Harm lens | Misinformation; nguy cơ tổn hại danh dự với chủ thể trong tin. |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | Phạm vi kiểm thử ở mục 5 [1]. Chưa đủ dữ liệu để đánh giá số người bị hại ngoài nghiên cứu. |
| 9. Probability | Trong mẫu nghiên cứu, 45% câu trả lời có ít nhất một vấn đề đáng kể [1]. Đây là tỷ lệ quan sát theo thiết kế nghiên cứu, không phải xác suất lỗi mọi câu hỏi hoặc phiên bản sau đó. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Phân biệt tỷ lệ trong mẫu với tần suất theo ngày hoặc tháng. Quy mô và tỷ lệ ở mục 5 chưa đo hậu quả trên người đọc. Đề xuất kiểm ngày nguồn, kiểm từng khẳng định với tài liệu và chuyển biên tập viên với chủ đề nhạy cảm; chưa đo hiệu quả các biện pháp này. |
