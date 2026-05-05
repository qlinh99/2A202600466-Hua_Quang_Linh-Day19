# PITCH MEMO — ViBook.AI

**Audience: Seed VC**

---

## 1. THE PROBLEM

Mỗi mùa thi, sinh viên Việt Nam mất trung bình 40-50 giờ xem lại video bài giảng — rồi vẫn thi không như kỳ vọng vì ôn sai trọng tâm. 40% sinh viên bỏ lỡ ≥ 3 buổi/kỳ (khảo sát nội bộ 120 SV tại 2 trường ĐH ở TP.HCM). Workaround hiện tại: xem video x2, mượn ghi chép, hỏi ChatGPT — nhưng không tool nào biết nội dung bài giảng cụ thể của trường.

## 2. THE INSIGHT

Sinh viên không cần học nhiều hơn — họ cần biết chính xác **20% kiến thức nào đang thiếu**. Và điều đó chỉ có thể biết khi AI đọc được chính slide của thầy họ, đề thi cũ của trường họ — không phải kiến thức chung trên internet. Đây là **data lock-in cấp trường** mà ChatGPT không có.

## 3. THE SOLUTION

**ViBook.AI** biến toàn bộ tài liệu học tập (slide, audio, video) thành bộ não thứ hai — sinh viên chat và nhận câu trả lời kèm chỉ dẫn chính xác đến trang slide hoặc phút trong video. Khác biệt cốt lõi: hệ thống tự phát hiện lỗ hổng kiến thức qua quiz có nút "Chắc chắn / Đoán", rồi xây lộ trình ôn tập ưu tiên đúng chỗ yếu nhất. **Moat:** Tích hợp vào LMS nội bộ trường (Moodle) — tạo switching cost và data moat cấp trường.

## 4. WHY NOW

Chi phí xử lý AI (GPT-4o, Whisper) giảm 10x trong 12 tháng — lần đầu tiên khả thi để xử lý hàng trăm giờ video bài giảng cho thị trường sinh viên. Đồng thời, các trường ĐH Việt Nam đang số hóa mạnh (LMS, e-learning) nhưng chưa có AI layer gắn vào.

## 5. TRACTION / PROOF

- MVP hoạt động: 2/3 tính năng cốt lõi đã build xong và chạy được (chat kèm deep-link + quiz phát hiện lỗ hổng).
- Hệ thống tracking được chính xác chỗ nào sinh viên đang yếu và tự động xếp thứ tự ưu tiên ôn tập.
- Nắm nội dung bài giảng 2 giờ trong 10 phút — giảm 92% thời gian.
- Tính năng Flashcard (Spaced Repetition) đang phát triển.

## 6. THE ASK

Gọi **500 triệu VND seed** để: hoàn thiện MVP, pilot với **500 sinh viên** tại 3 trường ĐH ở TP.HCM trong 6 tháng, và validate retention (% SV quay lại làm quiz mỗi ngày ≥ 30%) trước khi mở rộng.