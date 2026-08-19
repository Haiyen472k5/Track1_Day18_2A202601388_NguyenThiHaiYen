# Group Feedback Synthesis — Báo cáo Tổng hợp Phản hồi Nhóm Day 18

**Nhóm:** Nhóm ABCDEFG — Track 1
**Thành viên:** Đồng Đại Huy, Lê Đình Việt, Nguyễn Thị Hải Yến
**Case Study:** Case A — AI Tutor: Diagnostic Refresher
**Tập hợp dữ liệu từ:** Các phiên usability testing độc lập do từng thành viên facilitate trên 3 phương án A, B, C.

---

## 1. Bối cảnh & Mục tiêu tổng hợp

Nhóm ABCDEFG đã tiến hành thử nghiệm chéo 3 micro-prototypes với người dùng mục tiêu trên cùng một tình huống kiểm thử.

Tài liệu này tổng hợp toàn bộ các phát hiện thực nghiệm, phân tích ưu/nhược điểm và trade-off của từng phương án, từ đó định hình kiến trúc giải pháp tối ưu cho sản phẩm học tập AI.

---

## 2. Tổng hợp phản hồi chi tiết theo từng Phương án

### 2.1. Option A — AI Diagnostic Refresher (Phụ trách: Lê Đình Việt)

*Cơ chế: AI phân tích ngữ cảnh, đặt câu hỏi chẩn đoán và tạo bài ôn tập cá nhân hóa tức thì.*

#### Điểm tích cực (Positives)

- **Cá nhân hóa sâu sắc:** AI không chỉ đưa ra câu trả lời chung chung mà xác định chính xác kiến thức nền tảng người học đang bị hổng để đưa ra lộ trình củng cố phù hợp.
- **Tăng cường khả năng ghi nhớ:** Các câu hỏi trắc nghiệm nhanh (Quick check) và giải thích ngắn gọn giúp học viên chủ động tư duy và khắc sâu kiến thức hơn so với việc chỉ đọc thụ động.
- **Cơ chế phục hồi rõ ràng:** Người học có quyền chấp nhận, bỏ qua, thử lại hoặc lưu bài ôn tập để học sau.

#### Điểm vướng & Rào cản (Blockers & Friction)

- **Tốn nhiều bước tương tác:** Việc phải trả lời 1–3 câu hỏi chẩn đoán khiến học viên mất từ 1–3 phút, dễ làm đứt mạch nghe giảng trong lúc giảng viên đang tiếp tục nói trên lớp.
- **Rủi ro chẩn đoán sai:** Nếu AI suy luận sai lỗ hổng kiến thức, học viên sẽ bị dẫn sang một phần ôn tập không liên quan, gây ức chế và lãng phí thời gian.
- **Thời điểm sử dụng phù hợp:** Phương án này phát huy giá trị cao nhất khi **tự học trước hoặc ôn tập sau buổi học**, thay vì sử dụng trực tiếp trong lúc đang nghe giảng trực tiếp.

---

### 2.2. Option B — Smart Tooltip / Contextual Concept Note (Phụ trách: Nguyễn Thị Hải Yến)

*Cơ chế: Chú thích nhanh gắn liền cạnh thuật ngữ khó trên slide, cung cấp định nghĩa và ví dụ trong 5–10 giây.*

#### Điểm tích cực (Positives)

- **Tốc độ vượt trội & Giữ trọn mạch học:** Người học chỉ mất từ 5–8 giây để rê chuột/click xem định nghĩa và quay lại nghe giảng ngay lập tức mà không phải chuyển đổi ngữ cảnh (Zero Context-Switching).
- **Thao tác đơn giản, trực quan:** Affordance của biểu tượng `[ ? ]` rất rõ ràng, người học tự nhận diện và tương tác mà không cần hướng dẫn.
- **Không gây phân tâm:** Hệ thống tuân thủ nguyên tắc *Don't Act* (không tự động bật popup khi chưa được yêu cầu), trao toàn quyền kiểm soát cho người học.

#### Điểm vướng & Rào cản (Blockers & Friction)

- **Giới hạn phạm vi dữ liệu:** Chỉ hỗ trợ những thuật ngữ đã được biên soạn sẵn; không giải quyết được các thắc mắc phát sinh ngoài danh mục.
- **Thiếu chiều sâu:** Định nghĩa ngắn khó lòng giải thích trọn vẹn các khái niệm phức tạp hoặc mối quan hệ logic đa tầng.
- **Gánh nặng cho người biên soạn:** Đòi hỏi giảng viên hoặc trợ giảng phải đầu tư thời gian chuẩn bị và rà soát kỹ lưỡng toàn bộ hệ thống glossary trước buổi học.

---

### 2.3. Option C — Anonymous Human Escalation (Phụ trách: Đồng Đại Huy)

*Cơ chế: AI thu thập ngữ cảnh slide, đóng gói câu hỏi nháp để học viên duyệt và gửi ẩn danh tới Lab Coach / Trợ giảng.*

#### Điểm tích cực (Positives)

- **Độ chính xác và tin cậy tuyệt đối:** Câu trả lời đến từ con người (Lab Coach/Giảng viên) am hiểu sâu sắc chương trình học, giúp giải quyết triệt để các câu hỏi phức tạp mà AI có thể bị hallucination (ảo giác).
- **Xóa bỏ rào cản tâm lý:** Tính năng gửi ẩn danh giúp học viên tự tin đặt câu hỏi mà không sợ bị đánh giá là hỏi câu quá cơ bản.
- **Bản xem trước minh bạch (Preview):** Học viên biết chính xác dữ liệu nào (slide, ảnh chụp, câu hỏi) sẽ được gửi đi và có quyền chỉnh sửa trước khi xác nhận.

#### Điểm vướng & Rào cản (Blockers & Friction)

- **Độ trễ thời gian (Latency):** Người học không nhận được câu trả lời ngay lập tức mà phải chờ người hỗ trợ xử lý, do đó không giải quyết được nhu cầu hiểu bài tức thì trong giờ.
- **Thiếu trạng thái phản hồi rõ ràng:** Người học chưa biết thời gian dự kiến nhận phản hồi và câu trả lời sẽ xuất hiện ở đâu sau buổi học.
- **Nguy cơ quá tải nhân sự:** Nếu có quá nhiều câu hỏi gửi về cùng lúc, Lab Coach sẽ gặp áp lực lớn trong việc phản hồi kịp thời.

---

## 3. Ma trận So sánh Tổng hợp (Comparative Analysis Matrix)

| Tiêu chí so sánh                                   |     Option A (AI Diagnostic)     |       Option B (Smart Tooltip)       |      Option C (Human Escalation)      |
| :---------------------------------------------------- | :------------------------------: | :-----------------------------------: | :------------------------------------: |
| **Tốc độ phản hồi (Speed)**                |           Trung bình           |                 Nhanh                 |                 Chậm                 |
| **Khả năng giữ mạch bài giảng**           |           Trung bình           |   **Tốt nhất (Xuất sắc)**   |    Khá (gửi xong quay lại bài)    |
| **Mức độ cá nhân hóa (Personalization)**  |          **Cao**          |                 Thấp                 |             **Cao**             |
| **Xử lý câu hỏi đơn giản/định nghĩa** |               Khá               |       **Tối ưu nhất**       |           Không cần thiết           |
| **Xử lý câu hỏi phức tạp/chuyên sâu**   |               Khá               |               Hạn chế               |               Tốt nhất               |
| **Độ tin cậy theo chuẩn bài học**         |       Phụ thuộc Model AI       |  Phụ thuộc nội dung soạn trước  |              Tuyệt đối              |
| **Khả năng mở rộng (Scalability)**          |            Rất tốt            |                 Tốt                 |              Hạn chế               |
| **Thời điểm sử dụng tối ưu**             | Tự học trước/sau giờ giảng | **Ngay trong lúc nghe giảng** | Khi gặp vấn đề phức tạp/sau giờ |

---

## 4. Đề xuất Hướng đi Tích hợp (Integrated Hybrid Solution)

Từ kết quả kiểm thử thực tế, nhóm D304 nhận thấy **không có một phương án đơn lẻ nào giải quyết hoàn hảo mọi nhu cầu** của học viên trong suốt vòng đời học tập. Nhóm đề xuất mô hình giải pháp tích hợp **Hybrid 3-Tier Support Model**:

1. **Tầng 1 — Trợ giúp tức thì trong giờ (In-Class First Aid — Option B):**
   - Mặc định cung cấp Smart Tooltip cho mọi thuật ngữ chính để học viên tra nhanh định nghĩa trong 5–10 giây nhằm giữ trọn vẹn mạch nghe giảng.
2. **Tầng 2 — Tự học và củng cố sau giờ (Post-Class Diagnostic — Option A):**
   - Cho phép học viên kích hoạt bài ôn tập chẩn đoán cá nhân hóa của AI để lấp đầy lỗ hổng kiến thức nền tảng khi có thời gian tự học.
3. **Tầng 3 — Hỗ trợ chuyên sâu từ chuyên gia (Expert Escalation — Option C):**
   - Khi gặp các case phức tạp hoặc AI giải thích chưa thỏa đáng, học viên sử dụng tính năng đóng gói ngữ cảnh để gửi ẩn danh tới Lab Coach nhận lời giải đáp chính xác.

---

## 5. Kết luận

Cả 3 phương án A, B, C đều đã được kiểm chứng thành công với người dùng mục tiêu và chứng minh được giá trị độc lập của từng cơ chế. Việc kết hợp linh hoạt cả 3 phương án theo từng thời điểm học tập sẽ tạo ra một hệ sinh thái hỗ trợ học tập toàn diện, vừa đảm bảo tính tức thì, vừa đảm bảo chiều sâu và độ tin cậy.
