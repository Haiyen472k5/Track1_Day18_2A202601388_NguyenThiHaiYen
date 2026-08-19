# Three-Option Design Sheet & Human–AI Decision Matrix

**Nhóm:** Nhóm D304 — Track 1
**Thành viên:** Đồng Đại Huy, Lê Đình Việt, Nguyễn Thị Hải Yến
**Case Study:** Case A — AI Tutor: Diagnostic Refresher
**Chặng thực hiện:** Chặng 2 (Gate 2 — Meaningful Options) & Chặng 3 (Gate 3 — Human–AI Design Pass)

---

## 1. Hypothesis Problem & Evidence nền tảng

### 1.1. Hypothesis Problem

> *Khi đang học một lớp có nhịp độ nhanh, học viên gặp khó khăn trong việc hiểu khái niệm chưa rõ và tiếp tục theo dõi bài giảng vì phải dừng lại để tự tìm kiếm hoặc hỏi người khác nhưng thường ngại hỏi, dẫn đến mất mạch học và bỏ lỡ nội dung giảng tiếp theo.*

### 1.2. Evidence nền tảng từ thực tế

- Người học gặp khái niệm khó/mới trong lớp học có tốc độ giảng nhanh.
- Người học phải copy thuật ngữ, chuyển sang ứng dụng ChatGPT/Google để tìm hiểu, mất trung bình **3–5 phút** (thậm chí 15–20 phút nếu phải nạp thêm ngữ cảnh).
- Quá trình này khiến người học bị lỡ mất 1–2 slide tiếp theo của giảng viên, dẫn đến đứt gãy kiến thức tích lũy.
- Người học ngại giơ tay hỏi trực tiếp vì sợ làm mất thời gian chung hoặc ngại hỏi những câu hỏi "đơn giản".

---

## 2. Comparison Contract (Ràng buộc so sánh công bằng giữa 3 Options)

Để đảm bảo kết quả kiểm thử giữa 3 Options là khách quan và có ý nghĩa, nhóm thiết lập Comparison Contract cố định:

| Thành phần                       | Quyết định chuẩn hóa chung cho A / B / C                                                                                 |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **Target User**              | Học viên đang tham gia một lớp học trực tuyến/trực tiếp có nhịp độ nhanh                                        |
| **Situation (Tình huống)** | Học viên gặp một thuật ngữ/khái niệm chưa hiểu trên slide trong khi giảng viên vẫn đang tiếp tục giảng bài |
| **Task giao cho User**       | Sử dụng phương án trên màn hình để giải quyết phần chưa hiểu và tiếp tục theo dõi bài học                |
| **Desired Outcome**          | Hiểu đủ nội dung cần thiết hoặc có đường phục hồi (recovery path) rõ ràng để không mất mạch học          |
| **Content Fixture**          | Cùng 1 bài giảng (*Machine Learning / LLM / Reinforcement Learning*), cùng slide, cùng thuật ngữ kiểm thử          |
| **Thời lượng kiểm thử** | Tối đa 3–5 phút cho mỗi phương án                                                                                     |

---

## 3. Ba Solution Options 

### Option A — AI Diagnostic Refresher

- **Người phụ trách:** Lê Đình Việt
- **Cơ chế:** AI chủ động phân tích slide và đặt 1–2 câu hỏi chẩn đoán để xác định lỗ hổng kiến thức nền tảng của học viên, sau đó tạo nội dung ôn tập cá nhân hóa ngắn gọn trước khi đưa học viên quay lại bài.
- **Phân vai:** User kích hoạt "Tôi vẫn chưa hiểu", trả lời câu hỏi trắc nghiệm ngắn. AI đảm nhận chẩn đoán và tạo bài ôn tập.
- **Trade-off:** Khả năng cá nhân hóa cao, giúp hiểu sâu gốc rễ; nhưng tốn thời gian tương tác (nhiều bước), có nguy cơ làm đứt mạch bài giảng nếu AI chẩn đoán sai.

### Option B — Smart Tooltip 

- **Người phụ trách:** Nguyễn Thị Hải Yến
- **Cơ chế:** Các thuật ngữ khó được đính kèm sẵn icon chú thích `[ ? ]` trên slide. Khi học viên click/hover, hệ thống hiển thị popover chứa định nghĩa cô đọng và ví dụ trực quan được biên soạn sẵn (đọc dưới 5–10 giây).
- **Phân vai:** User hoàn toàn chủ động click/đóng; AI chỉ đóng vai trò hỗ trợ người biên tập chuẩn bị nội dung trước buổi học. Hệ thống không can thiệp tự động khi đang học.
- **Trade-off:** Thao tác cực nhanh, giữ trọn vẹn mạch nghe giảng; nhưng nội dung tĩnh chỉ giải quyết được các thuật ngữ đã chuẩn bị trước, không giải đáp được các thắc mắc phát sinh phức tạp.

### Option C — Anonymous Question Queue 

- **Người phụ trách:** Đồng Đại Huy
- **Cơ chế (Mechanism):** Khi học viên gặp khúc mắc, AI hỗ trợ thu thập ngữ cảnh (slide hiện tại, vị trí, thuật ngữ) và soạn thảo bản nháp câu hỏi. Học viên duyệt/chỉnh sửa rồi gửi ẩn danh tới Lab Coach.
- **Phân vai:** AI đóng gói câu hỏi; User duyệt gửi ẩn danh; Con người giữ quyền đưa ra câu trả lời chính xác theo chuẩn khóa học.
- **Trade-off:** Câu trả lời có độ tin cậy và chiều sâu cao nhất; tuy nhiên có độ trễ thời gian phản hồi (phải chờ người hỗ trợ) và không có kết quả tức thì trong giờ.

---

## 4. Distance Check & Phân biệt cơ chế (Gate 2 Check)

| Tiêu chí so sánh                         | Option A (Lê Đình Việt)                      | Option B (Nguyễn Thị Hải Yến)     | Option C (Đồng Đại Huy)                    |
| :------------------------------------------ | :----------------------------------------------- | :------------------------------------ | :--------------------------------------------- |
| **Cơ chế cốt lõi**                | AI suy luận chẩn đoán và tạo bài ôn tập | Tooltip tức thì                     | Human-in-the-loop: Escalation ẩn danh         |
| **Chủ thể quyết định nội dung** | AI đề xuất dựa trên câu trả lời          | User tự chọn thuật ngữ cần đọc | User và Lab Coach                             |
| **Hành vi của AI trong phiên**     | Hoạt động động                              | Bị động / Không can thiệp        | Soạn thảo ngữ cảnh                         |
| **Sự tham gia của con người**     | Không bắt buộc                                | Không                                | Có (Lab Coach / Giảng viên trả lời)       |
| **Tốc độ phản hồi**              | Trung bình                                      | Nhanh                                 | Chậm                                          |
| **Rủi ro lớn nhất**                | AI chẩn đoán sai lệch                        | Không có thuật ngữ cần tìm      | Phải chờ đợi lâu, gây nghẽn hàng đợi |

**Khoảng cách cơ chế:**

- **A khác B:** Option A để AI chủ động chẩn đoán và suy luận lỗ hổng; Option B là tra cứu thụ động tức thì do người dùng tự kích hoạt.
- **B khác C:** Option B xử lý tự động tại chỗ bằng tài liệu có sẵn; Option C chuyển giao thắc mắc cho người hỗ trợ chuyên trách.
- **A khác C:** Option A giải quyết bằng AI model; Option C dùng AI làm cầu nối nhưng con người mới là người giải quyết vấn đề.

---

## 5. Human–AI Decision Table 

Bảng phân định quyền hạn, mức độ tự động hóa và cơ chế kiểm soát cho từng phương án:

| Tiêu chí thiết kế                                      | Option A — AI Diagnostic Refresher                                                                                                                                                | Option B — Smart Tooltip                                                                                                                                                                         | Option C — Anonymous Human Escalation                                                                                                                                       |
| :--------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. User làm gì? AI làm gì?**                   | **User:** Chọn "Chưa hiểu", chọn đáp án chẩn đoán, xem bài ôn tập.<br />**AI:** Phân tích slide, đặt câu hỏi, đưa ra giải thích cá nhân hóa. | **User:** Nhìn icon `[ ? ]`, click xem định nghĩa/ví dụ, đóng popup. <br />**AI:** Hỗ trợ giảng viên soạn nội dung trước, không tự động can thiệp trong giờ. | **User:** Chọn hỏi trợ giảng, kiểm tra context được AI gói sẵn, xác nhận gửi.<br />**AI:** Thu thập slide/thuật ngữ, đề xuất câu hỏi nháp. |
| **2. AI Act / Ask / Don't Act?**                     | **Ask** (Hỏi trước khi chẩn đoán, không tự ngắt bài giảng của người học).                                                                                     | **Don't Act** (Chỉ hiện tooltip khi user chủ động click; không tự động pop-up).                                                                                                    | **Ask** (AI yêu cầu user xác nhận/duyệt nội dung trước khi gửi đi).                                                                                          |
| **3. Thể hiện Giới hạn & Năng lực**            | Màn hình ghi rõ:*"AI đề xuất dựa trên slide hiện tại, câu trả lời có thể chưa hoàn toàn chính xác"*.                                                         | Chú thích rõ:*"Định nghĩa & ví dụ tóm tắt nhanh, không thay thế toàn bộ bài giảng"*.                                                                                            | Màn hình nêu rõ:*"AI chỉ đóng gói ngữ cảnh, câu trả lời sẽ do Lab Coach phản hồi"*.                                                                        |
| **4. Thể hiện Evidence & Uncertainty**             | Hiển thị rõ: Slide tham chiếu, khái niệm giả định và các phương án thay thế nếu AI không chắc.                                                                   | Hiển thị nguồn bài giảng/glossary chuẩn của khóa học.                                                                                                                                    | Hiển thị đầy đủ bản xem trước (Preview) chính xác những gì sẽ được gửi tới người hỗ trợ.                                                              |
| **5. Control & Recovery (Kiểm soát & Phục hồi)** | Cho phép bấm**Bỏ qua (Skip)**, **Thử lại (Retry)**, **Lưu xem sau** và **Quay lại slide** bất kỳ lúc nào.                                      | Cho phép**Đóng tức thì `[ ✕ ]`**, chỉ bằng 1 thao tác.                                                                                                                          | Cho phép **Chỉnh sửa câu hỏi**, **Hủy gửi**, **Gửi ẩn danh** và **Quay lại bài** trong lúc chờ phản hồi.                            |
