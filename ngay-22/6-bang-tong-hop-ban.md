# 6 · Bảng tổng hợp ngắn của cả bàn

- Bàn số: 6
- Thành viên và ngành: Nguyễn Xuân Hùng — Media / news / social / political assistant; Bùi Quang Hiếu (2A202603639) — HR / tuyển dụng.

**Trạng thái:** Phần A tổng hợp từ bài Media và tài liệu Hiếu gửi. Phần B là đề xuất để hai thành viên trao đổi, chưa được xác nhận là kết luận đã thống nhất của bàn.

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Media / news / social / political assistant (Nguyễn Xuân Hùng) | Cao khi tin ảnh hưởng quyết định tài chính, sức khỏe hoặc an toàn. | Misinformation; Financial loss là nguy cơ chưa xác nhận trong case CNET. | System message và grounding; Safety system — đều là giả thuyết trong CNET, chưa xác định kiến trúc. | Biên tập viên kiểm nguồn và phép tính trước xuất bản, có quyền dừng đăng, sửa và đính chính. |
| HR / tuyển dụng (Bùi Quang Hiếu) | Cao: hồ sơ có thể bị loại trước khi người tuyển dụng xem. | Opportunity loss theo cáo buộc trong iTutorGroup; không coi dàn xếp là thừa nhận vi phạm. | Safety system (giả thuyết); hồ sơ chưa xác định lớp bắt đầu lỗi. | Nhân sự và người phụ trách tuân thủ kiểm tiêu chí trước triển khai; người tuyển dụng xem lại hồ sơ và có quyền đảo kết quả trước khi loại. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn (bản đề xuất chờ thống nhất) | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai có bối cảnh high stakes. HR tác động trực tiếp vào bước tiếp cận việc làm; Media tác động quyết định qua thông tin. Chưa đủ dữ liệu hậu quả để xếp hạng ngành nào nặng hơn. | iTutorGroup (Bùi Quang Hiếu — HR); CNET Money (Nguyễn Xuân Hùng — Media). |
| Harm nào hay lặp lại? | Trong hai case này, HR nổi bật mất cơ hội theo cáo buộc, Media nổi bật thông tin sai. Chưa đủ bằng chứng cho một harm lens lặp lại giữa hai ngành. | iTutorGroup (Bùi Quang Hiếu — HR); CNET Money (Nguyễn Xuân Hùng — Media). |
| Layer nào hay bắt đầu lỗi? | Safety system là giả thuyết chung cần kiểm tra, không phải nguyên nhân đã xác nhận. Hai case chưa công bố đủ kiến trúc; không suy rộng thành pattern chắc chắn. | iTutorGroup — safety system giả thuyết (Bùi Quang Hiếu — HR); CNET Money — grounding và safety system giả thuyết (Nguyễn Xuân Hùng — Media). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Cả hai cần kiểm soát trước quyết định: xem lại hồ sơ trước từ chối, kiểm nguồn trước đăng. Cần chọn mức kiểm soát theo hậu quả và khả năng khắc phục, chưa đủ căn cứ xếp hạng chung cho cả ngành. | iTutorGroup (Bùi Quang Hiếu — HR); CNET Money (Nguyễn Xuân Hùng — Media). |

## Căn cứ và giới hạn

- Media: [case 1 CNET](3-case-1.md), [Snapshot](2-industry-snapshot.md). Phần A theo case 1; [case 2 EBU/BBC](4-case-2.md) là bổ sung cá nhân.
- HR: đã đọc trực tiếp [Snapshot của Bùi Quang Hiếu](https://github.com/hieuwwww/K5-Track1-Day22-2A202603639-BuiQuangHieu-AI-Ethics-Safety-Responsible-AI-Law/blob/main/ngay-22/2-industry-snapshot.md) và [case 1 iTutorGroup](https://github.com/hieuwwww/K5-Track1-Day22-2A202603639-BuiQuangHieu-AI-Ethics-Safety-Responsible-AI-Law/blob/main/ngay-22/3-case-1.md). Dòng HR giữ đúng opportunity loss, high stakes cao và safety system (giả thuyết). Tại thời điểm đối chiếu, bảng tổng hợp trong repo Hiếu còn để trống; phần B ở đây vẫn cần hai bạn thống nhất.
- Đối chiếu bổ sung: “iTutorGroup to Pay $365,000 to Settle EEOC Discriminatory Hiring Suit” · EEOC · 11/09/2023 · https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit . Phân biệt cáo buộc và khoản dàn xếp; khoản dàn xếp không chứng minh bị đơn thừa nhận vi phạm. Chưa xác định kiến trúc model.
