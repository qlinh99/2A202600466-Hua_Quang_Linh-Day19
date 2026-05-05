# 🧠 Project: AI Second Brain for Students
## Mục tiêu: Tăng hiệu suất học tập, vá lỗ hổng kiến thức và tối ưu hóa ôn thi thông qua hệ thống AI Agent thông minh.
### 1. Problem ➔ MVP Canvas (Student-Centric)

| # | Aspect | Description |
|---|--------|-------------|
| 1 | **Target User** | Sinh viên: Nhóm bỏ lỡ ≥ 3 buổi học/kỳ hoặc đang bị ngợp trước khối lượng tài liệu khổng lồ khi kỳ thi cận kề. |
| 2 | **Job-to-be-done** | Hệ thống hóa lại toàn bộ kiến thức bị hổng nhanh nhất và xây dựng chiến lược ôn thi trọng tâm dựa trên năng lực thực tế. |
| 3 | **Pain point** | Mất kết nối: Không theo kịp tiến độ lớp.<br>Quá tải: Tài liệu thô quá dài (2-3h/video).<br>Mơ hồ: Ôn tập tràn lan vì không biết mình đang yếu ở đâu. |
| 4 | **Current workaround** | Xem video x2 tốc độ (vẫn chậm).<br>Mượn ghi chép (thiếu chính xác).<br>Hỏi ChatGPT chung chung (không sát nội dung bài giảng cụ thể). |
| 5 | **Problem statement** | "40% SV bỏ lỡ ≥ 3 buổi học/kỳ, dẫn đến ôn thi không chiến lược và bị ngợp tài liệu, trong khi chưa có công cụ nào giúp cá nhân hóa lộ trình dựa trên nội dung thực tế trên lớp." |
| 6 | **Core outcome** | Tốc độ: Nắm bắt bài học 2h trong 10 phút.<br>Chính xác: Chatbot trả lời kèm Deep-link nguồn.<br>Hiệu quả: Tự tin nhờ lộ trình ôn tập tập trung vào lỗ hổng kiến thức. |
| 7 | **MVP Features** | **What to build:**<br>1. Smart-Contextual Ingestion (Deep-link & Mapping).<br>2. Adaptive Gap-Filler Roadmap (Confidence-based).<br>3. Active-Recall Flashcard Engine.<br><br>**What NOT to build:**<br>Dashboard giảng viên, quản lý điểm số, MXH học tập. |
| 8 | **Validation metric** | Retention: % SV quay lại làm Quiz mỗi ngày.<br>Accuracy: Tỷ lệ đánh giá phản hồi AI sát với bài giảng.<br>Success Rate: Sự cải thiện điểm số tự đánh giá trước và sau khi dùng Roadmap. |

### 2. Ba Tính năng Cốt lõi (6-Week Roadmap)
Tính năng 1: Smart-Contextual Ingestion & Mapping
Mô tả: Hệ thống xử lý đa phương thức (Slide, Audio, Video) và xây dựng bản đồ liên kết.

Tech: RAG, Metadata Filtering, OpenAI Whisper (cho audio).

Giá trị: Cung cấp câu trả lời kèm Deep-link (Số trang slide hoặc Timestamp video).

**✅ Đã triển khai:** 
- 📚 Deep-link gọn gàng hơn - không còn lặp lại tên file
- 👁️ Dễ đọc hơn trong sáng - độ tương phản cao hơn đáng kể
- 🔢 Thông tin rõ ràng - trang/slide được sort và gộp nhóm

Tính năng 2: Adaptive "Gap-Filler" Roadmap
Mô tả: Lộ trình học động dựa trên mức độ tự tin.

Tech: LangGraph (State Management), OpenAI GPT-4o.

Cơ chế: Quiz tích hợp nút chọn độ tự tin (Chắc chắn/Đoán). Nếu trả lời sai hoặc "Đoán", kiến thức đó tự động được đẩy vào ưu tiên học tập ngày tiếp theo.

**✅ Đã triển khai:** 
- Nút chọn độ tự tin (Chắc chắn/Đoán) sau mỗi câu trả lời
- Backend tracking: `knowledge_gaps_service.py` lưu quiz results với confidence levels
- Endpoint `/api/quiz/submit` ghi nhận quiz results và confidence
- Endpoint `/api/learning-priority` trả về danh sách ưu tiên học tập
- Frontend hiển thị "Lỗ hổng kiến thức phát hiện" sau khi nộp bài
- Gaps được sorted by priority (sai trước, đoán sau)

Tính năng 3: Active-Recall Flashcard Engine
Mô tả: Tự động chuyển hóa tri thức thành thẻ ghi nhớ.

Tech: LLM JSON Extraction, Spaced Repetition Algorithm.

Giá trị: Giúp ghi nhớ dài hạn thông qua việc nhắc nhở ôn lại các "lỗ hổng" đã phát hiện ở Tính năng 2.

### 3. Lộ trình thực hiện chi tiết
Giai đoạn 1: Nền tảng tri thức (Tuần 1-2)
Tuần 1: Thiết lập môi trường (Python, OpenAI API, LangChain). Code module xử lý file (PDF, PPTX, MP3).

Tuần 2: Xây dựng RAG Pipeline. Thực hiện trích xuất Metadata để làm Deep-link Source. SV có thể chat và nhận nguồn trích dẫn chính xác.

Giai đoạn 2: Logic Agentic (Tuần 3-4)
Tuần 3: Xây dựng Graph bằng LangGraph. Định nghĩa các Node: Summarize, Quiz_Gen, Roadmap_Manager.

Tuần 4: Triển khai Confidence-based Scoring. Thu thập dữ liệu từ Quiz để AI nhận diện "Knowledge Gaps" và cập nhật vào Roadmap.

Giai đoạn 3: Ghi nhớ & Hoàn thiện (Tuần 5-6)
Tuần 5: Xây dựng module tự động tạo Flashcard từ các Knowledge Gaps. Thiết lập logic lặp lại ngắt quãng (Spaced Repetition).

Tuần 6: Phát triển giao diện Web (Streamlit). Kết nối toàn bộ luồng dữ liệu và đóng gói MVP.