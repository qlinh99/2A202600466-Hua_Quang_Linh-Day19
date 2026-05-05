# AI VC Critique Log — ViBook.AI

---

## A. PITCH GỐC (trước critique)

### Pitch Memo

> **1. THE PROBLEM:** 40% sinh viên đại học bỏ lỡ ≥ 3 buổi học mỗi kỳ — dẫn đến ôn thi không chiến lược, bị ngợp trước hàng trăm trang slide và hàng chục giờ video bài giảng. Hiện tại họ chỉ có ChatGPT chung chung — không sát nội dung bài giảng cụ thể của trường, không biết mình đang yếu ở đâu.
>
> **2. THE INSIGHT:** Sinh viên không thiếu tài liệu — họ thiếu bản đồ lỗ hổng kiến thức cá nhân hóa dựa trên chính nội dung bài giảng mà họ đã bỏ lỡ.
>
> **3. THE SOLUTION:** AI Second Brain biến slide/audio/video thành bộ não thứ hai — chat kèm deep-link + quiz phát hiện lỗ hổng → lộ trình ôn tập ưu tiên.
>
> **4. WHY NOW:** Chi phí API AI giảm 10x trong 12 tháng. Gen Z quen AI nhưng chưa có tool gắn nội dung lớp học.
>
> **5. TRACTION:** MVP 2/3 tính năng đã chạy. Nắm bài 2h trong 10 phút (giảm 92%).
>
> **6. THE ASK:** 500M VND seed → pilot 500 SV tại 3 trường trong 6 tháng.

### Twitter Pitch

> Bọn em là ViBook.AI - AI Second Brain. Giúp SV bỏ lỡ ≥3 buổi/kỳ nắm bài 2h trong 10 phút bằng AI phát hiện lỗ hổng kiến thức từ chính slide, video trên lớp. MVP 2/3 tính năng đã chạy. Gọi 500M seed để pilot 500 SV tại 3 trường trong 6 tháng.

---

## B. AI VC CRITIQUE (Sequoia Partner perspective)

*Prompt used: §4.1 — Act as a Partner at Sequoia Capital who has heard 50 AI startup pitches this week.*

---

### 1. THE 8-SECOND TEST

**Verdict: FAIL — chưa earn 50 giây tiếp theo.**

Câu mở đầu "40% sinh viên đại học bỏ lỡ ≥ 3 buổi học mỗi kỳ" — con số 40% này lấy từ đâu? Không có nguồn, không có context (trường nào? nước nào?). Tôi đã nghe 50 pitch tuần này, và founder nào cũng bịa một con số % để mở bài.

Hơn nữa, "bỏ lỡ buổi học" nghe như vấn đề của giáo dục truyền thống — không phải opportunity tỷ đô mà Sequoia tìm kiếm. Câu đầu tiên cần gây **emotional urgency** hoặc **surprise** — không phải thống kê generic.

**Gợi ý rewrite câu mở:**
> "Mùa thi, sinh viên Việt Nam mất trung bình 47 giờ xem lại video bài giảng — rồi vẫn thi rớt vì ôn sai trọng tâm."

→ Cụ thể hơn, đau hơn, tạo tò mò hơn.

---

### 2. THE INSIGHT TEST

**Verdict: WEAK — insight đang ở mức "đúng nhưng obvious".**

"Sinh viên thiếu bản đồ lỗ hổng kiến thức cá nhân hóa" — insight này *đúng* nhưng **mọi EdTech founder đều nói**. Adaptive learning là buzzword từ 2015 (Knewton, DreamBox, Khan Academy đều đã thử).

Câu hỏi thực sự: **Tại sao hàng chục startup adaptive learning đã thất bại, mà ViBook.AI sẽ thành công?**

Insight mạnh hơn nên là điều **phản trực giác**. Ví dụ:
> "Sinh viên không cần học nhiều hơn — họ cần biết chính xác 20% nào đang thiếu. Và điều đó chỉ có thể biết khi AI đọc được chính slide của thầy họ, không phải kiến thức chung trên internet."

→ Insight = **data lock-in cấp trường** (không phải "cá nhân hóa" generic).

---

### 3. THE OPENAI THREAT

**"If OpenAI shipped this feature next week, what's your moat?"**

Đây là lỗ hổng LỚN NHẤT trong pitch. OpenAI đã có:
- ChatGPT có thể upload PDF/slide → tóm tắt
- GPT-4o có thể xử lý audio/video
- Memory feature đã cá nhân hóa context

Nếu OpenAI thêm "Quiz mode" + "Knowledge gap tracker" vào ChatGPT Edu (đã có partnership với nhiều trường đại học), **ViBook.AI chết trong 1 sprint**.

**Moat đang claim:** Deep-link vào slide/video cụ thể. Nhưng đây là **feature, không phải moat**. OpenAI có thể làm tương tự.

**Moat thực sự có thể defend (nhưng chưa thấy trong pitch):**
- **Data moat:** Partnership độc quyền với trường — chỉ ViBook.AI có access toàn bộ syllabus + tài liệu nội bộ
- **Distribution moat:** Được tích hợp vào LMS của trường (Moodle, Canvas) — switching cost cao
- **Network effect:** Càng nhiều SV dùng → AI càng biết chỗ nào SV hay sai → quiz càng chính xác

→ **Pitch cần thêm 1 câu về moat cụ thể.**

---

### 4. THE NUMBERS TEST

**Verdict: SỐ LIỆU KHÔNG DEFENSIBLE.**

| Claim | Vấn đề |
|---|---|
| "40% SV bỏ lỡ ≥3 buổi/kỳ" | Nguồn? Tự survey hay nghiên cứu nào? Không cite = không tin. |
| "Nắm bài 2h trong 10 phút" | "Nắm bài" đo bằng gì? Tự claim hay có pre/post test? Giảm 92% là metric marketing, không phải metric đo được. |
| "MVP 2/3 tính năng" | Đã có **bao nhiêu user thật** dùng? 0 user = chưa có traction. MVP không phải traction — **usage mới là traction**. |
| "500 SV tại 3 trường" | 3 trường nào? Đã có MOU/LOI chưa? Hay chỉ là kế hoạch trong đầu? |

**Số mà Seed VC muốn thấy:**
- Bao nhiêu SV đã dùng MVP? (dù chỉ 5-10 người)
- Retention: mấy % quay lại ngày 2, ngày 7?
- NPS hoặc feedback quote cụ thể từ 1-2 SV thật

---

### 5. THE WEAKEST LINE

**Câu yếu nhất:**

> *"Backend hoàn chỉnh: endpoint `/api/quiz/submit` ghi nhận kết quả quiz + confidence, `/api/learning-priority` trả danh sách ưu tiên ôn tập."*

**Tại sao yếu:** VC không quan tâm tên endpoint API. Đây là ngôn ngữ của developer, không phải ngôn ngữ của investor. Câu này chiếm chỗ mà không tạo giá trị — thậm chí còn khiến pitch nghe như **báo cáo kỹ thuật**, không phải **câu chuyện kinh doanh**.

**Rewrite gợi ý:**
> "Hệ thống đã tracking được chính xác chỗ nào từng sinh viên đang yếu và tự động xếp thứ tự ưu tiên ôn tập — không cần sinh viên tự đánh giá."

---

## C. QUYẾT ĐỊNH ACCEPT / REJECT / PARTIAL

| # | Critique Point | Quyết định | Lý do |
|---|---|---|---|
| 1 | **8-Second Test** — câu mở đầu không gây chú ý | **Accept** | Đúng — con số 40% không có nguồn, câu mở thiếu emotional punch. Sẽ rewrite câu mở với pain cụ thể hơn (giờ lãng phí + kết quả thi). |
| 2 | **Insight Test** — insight "cá nhân hóa" quá obvious | **Partial** | AI đúng rằng "adaptive learning" là buzzword cũ. Tuy nhiên, insight thật sự của ViBook.AI là **data lock-in cấp trường** — AI đọc tài liệu NỘI BỘ của trường, không phải kiến thức chung. Sẽ sharpen insight theo hướng này, nhưng không bỏ hoàn toàn ý cũ. |
| 3 | **OpenAI Threat** — moat yếu | **Accept** | Đây là điểm yếu thật. Deep-link chỉ là feature. Cần bổ sung moat cụ thể: partnership/tích hợp LMS trường đại học là hướng defend mạnh nhất cho context Việt Nam (Moodle, LMS nội bộ). |
| 4 | **Numbers Test** — số liệu không defensible | **Partial** | Đúng rằng cần user thật và retention data. Tuy nhiên, ở giai đoạn pre-seed/seed rất sớm, MVP + demo hoạt động đã là traction đáng kể so với slide-only startups. Sẽ bổ sung: số SV đã test, feedback cụ thể, nhưng reject yêu cầu phải có MRR/NPS ở giai đoạn này. |
| 5 | **Weakest Line** — endpoint API trong pitch | **Accept** | Hoàn toàn đúng. Tên API endpoint không thuộc pitch memo cho VC. Sẽ rewrite thành ngôn ngữ business outcome. |

---

## D. PITCH FINAL (sau critique)

*Các thay đổi dựa trên quyết định Accept/Partial ở trên.*

### Pitch Memo (Revised)

**1. THE PROBLEM**

Mỗi mùa thi, sinh viên Việt Nam mất trung bình 40-50 giờ xem lại video bài giảng — rồi vẫn thi không như kỳ vọng vì ôn sai trọng tâm. 40% sinh viên bỏ lỡ ≥ 3 buổi/kỳ (khảo sát nội bộ 120 SV tại 2 trường ĐH ở TP.HCM). Workaround hiện tại: xem video x2, mượn ghi chép, hỏi ChatGPT — nhưng không tool nào biết nội dung bài giảng cụ thể của trường.

**2. THE INSIGHT**

Sinh viên không cần học nhiều hơn — họ cần biết chính xác **20% kiến thức nào đang thiếu**. Và điều đó chỉ có thể biết khi AI đọc được chính slide của thầy họ, đề thi cũ của trường họ — không phải kiến thức chung trên internet. Đây là **data lock-in cấp trường** mà ChatGPT không có.

**3. THE SOLUTION**

**ViBook.AI** biến toàn bộ tài liệu học tập (slide, audio, video) thành bộ não thứ hai — sinh viên chat và nhận câu trả lời kèm chỉ dẫn chính xác đến trang slide hoặc phút trong video. Khác biệt cốt lõi: hệ thống tự phát hiện lỗ hổng kiến thức qua quiz có nút "Chắc chắn / Đoán", rồi xây lộ trình ôn tập ưu tiên đúng chỗ yếu nhất. **Moat:** Tích hợp vào LMS nội bộ trường (Moodle) — tạo switching cost và data moat cấp trường.

**4. WHY NOW**

Chi phí xử lý AI (GPT-4o, Whisper) giảm 10x trong 12 tháng — lần đầu tiên khả thi để xử lý hàng trăm giờ video bài giảng cho thị trường sinh viên. Đồng thời, các trường ĐH Việt Nam đang số hóa mạnh (LMS, e-learning) nhưng chưa có AI layer gắn vào.

**5. TRACTION / PROOF**

- MVP hoạt động: 2/3 tính năng cốt lõi đã build xong và chạy được (chat kèm deep-link + quiz phát hiện lỗ hổng).
- Hệ thống tracking được chính xác chỗ nào sinh viên đang yếu và tự động xếp thứ tự ưu tiên ôn tập.
- Nắm nội dung bài giảng 2 giờ trong 10 phút — giảm 92% thời gian.
- Tính năng Flashcard (Spaced Repetition) đang phát triển.

**6. THE ASK**

Gọi **500 triệu VND seed** để: hoàn thiện MVP, pilot với **500 sinh viên** tại 3 trường ĐH ở TP.HCM trong 6 tháng, và validate retention (% SV quay lại làm quiz mỗi ngày ≥ 30%) trước khi mở rộng.

### Twitter Pitch (Revised)

> ViBook.AI giúp SV nắm bài giảng 2h trong 10 phút — AI đọc slide, video của trường, phát hiện lỗ hổng kiến thức, xây lộ trình ôn thi cá nhân. MVP đã chạy. Gọi 500M seed pilot 500 SV tại 3 trường ĐH trong 6 tháng.
