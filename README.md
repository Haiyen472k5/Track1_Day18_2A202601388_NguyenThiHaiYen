# Báo cáo Thực hành Day 18 — Track 1: Multi-Option Prototyping & User Testing

---

## 1. Thông tin cá nhân và nhóm

| Mục                              | Chi tiết                                                                                                                                             |
| :-------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Họ và tên học viên** | Nguyễn Thị Hải Yến                                                                                                                                |
| **Mã học viên (MHV)**    | 2A202601388                                                                                                                                           |
| **Tên nhóm**              | Nhóm D304 — Track 1                                                                                                                                 |
| **Thành viên nhóm**      | 1.**Nguyễn Thị Hải Yến** - 2A202601388<br />2. **Lê Đình Việt** - 2A202601528<br />3. **Đồng Đại Huy** - 2A202601901 |
| **Case Study**              | **Case A — AI Tutor: Diagnostic Refresher** (Hỗ trợ học viên xử lý khái niệm chưa hiểu trong lớp học có nhịp độ nhanh)         |

---

## 2. Hypothesis Problem

> **Hypothesis Problem:**
> *"Khi đang học một lớp có nhịp độ nhanh, học viên gặp khó khăn trong việc hiểu khái niệm chưa rõ và tiếp tục theo dõi bài giảng vì phải dừng lại để tự tìm kiếm hoặc hỏi người khác nhưng thường ngại hỏi, dẫn đến mất mạch học và bỏ lỡ nội dung giảng tiếp theo."*

### Evidence nền tảng:

- Người học gặp khái niệm khó/mới trong lớp học có thời lượng và tốc độ truyền tải nhanh.
- Người học phải sao chép thuật ngữ, chuyển sang chatbot bên ngoài để tìm hiểu, mất trung bình **3–5 phút.**
- Hệ quả: Bị ngắt quãng mạch nghe giảng, bỏ lỡ bài giảng của giảng viên.
- Rào cản tâm lý: Người học thường có tâm lý e ngại giơ tay hỏi trực tiếp trong giờ vì sợ câu hỏi quá cơ bản hoặc làm gián đoạn lớp học.

---

## 3. Three Solution Options (Ba phương án giải pháp)

|   Option   | Tên giải pháp                     | Cơ chế giải pháp                                                                                                                                                   |       Người phụ trách       |                  Prototype Link                  |
| :---------: | :----------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------: | :----------------------------------------------: |
| **A** | **AI Diagnostic Refresher**    | AI phân tích slide và câu trả lời chẩn đoán ngắn của học viên để tìm lỗ hổng kiến thức nền, tạo bài ôn tập cá nhân hóa tức thì.          |         Lê Đình Việt         |    [Xem A](Prototype/option-a.html)    |
| **B** | **Smart Tooltip**              | Cung cấp định nghĩa, ví dụ và nguồn tài liệu gắn liền ngay cạnh thuật ngữ khó trên slide (dưới 5–10s đọc), không làm gián đoạn bài giảng. | **Nguyễn Thị Hải Yến** | [Xem Option B](Prototype/option-b.html) |
| **C** | **Anonymous Human Escalation** | AI đóng gói ngữ cảnh slide + câu hỏi nháp để học viên duyệt và gửi ẩn danh tới Lab Coach / Trợ giảng / Giảng viên.                                |         Đồng Đại Huy         | [Xem Option C](Prototype/option-c.html) |

---

## 4. Đóng góp trong nhóm

Trong buổi thực hành Day 18, tôi đã tham gia và đóng góp trực tiếp vào các hạng mục sau:

1. **Đề xuất và phụ trách Option B (Smart Tooltip / Contextual Concept Note):**

   - Đề xuất cơ chế giải thích tức thì (tooltip) tối ưu cho việc giữ mạch học trong giờ giảng.
   - Thiết kế luồng tương tác: Click/hover icon `[ ? ]` $\rightarrow$ Đọc định nghĩa/ví dụ ngắn (5–10s) $\rightarrow$ Đóng tooltip $\rightarrow$ Tiếp tục nghe giảng.
2. **Đồng xây dựng Shared Context & Content Fixture:**

   - Thống nhất fixture bài học môn *Machine Learning / LLM / Reinforcement Learning* làm ngữ cảnh chung.
3. **Trực tiếp Facilitate buổi Usability Test cho Option B & Ghi nhận Observation:**

   - Điều phối phiên thử nghiệm thực tế với tester, quan sát hành vi, thời gian thao tác, khả năng nhận diện affordance icon mà không mớm lời hay giải thích trước cơ chế.
4. **Tham gia tổng hợp Group Feedback Synthesis & Định hướng cải tiến:**

   - Tổng hợp dữ liệu kiểm thử chéo từ 3 thành viên, phân tích trade-off giữa 3 cơ chế và đề xuất phương án kết hợp tối ưu.

---

## 5. Prototype Feedback Summary

### 5.1. Observation từ phiên tôi trực tiếp Facilitate (Option B)

|     STT     | Tiêu chí quan sát (Observation Focus)                                   | Quan sát thực tế & Dữ liệu từ Feedback                                                                                                                                                                                                                                                                                                                                                                               | Đánh giá & Hàm ý thiết kế                                                                                                                                                                                                                                                      |
| :---------: | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1** | **First action**                                                    | Tester nhìn lướt qua văn bản slide nhưng**không bấm ngay vào nút `?` ở góc phải trên**; có xu hướng tìm kiếm công cụ hoặc chờ đợi giảng viên nói tiếp.                                                                                                                                                                                                                                | Cần tăng tính trực quan  cho nút`?` hoặc thêm hiệu ứng viền/nhắc nhở nhẹ lần đầu để tester nhận ra ngay điểm tương tác.                                                                                                                                    |
| **2** | **Hesitation & Help needed**                                        | **Người dùng chưa tự hiểu luồng ban đầu:** Phải có người giải thích trước thì tester mới biết nút `?` dùng để mở pop-up giải thích thuật ngữ trong bài.                                                                                                                                                                                                                              | Cần thêm cơ chế Onboarding 1 chạm hoặc Tooltip tự động gợi ý ngắn trong 3 giây đầu để người học tự hiểu mà không cần hướng dẫn thủ công.                                                                                                                |
| **3** | **Evidence read / ignored**                                         | Khi mở pop-up, tester**đọc hiểu rất nhanh phần Định nghĩa (1 câu) và Ví dụ minh họa** trong khoảng thời gian ngắn; hầu như bỏ qua phần nguồn trích dẫn giáo trình.                                                                                                                                                                                                                     | Nội dung cô đọng đạt mục tiêu giúp học viên hiểu nhanh tại chỗ mà không bị phân tâm hay quá tải nhận thức trong lúc nghe giảng.                                                                                                                              |
| **4** | **Correction / recovery**                                            | Tester dễ dàng đóng pop-up (bằng cách click ra ngoài hoặc bấm phím`ESC`) và **lập tức quay lại nghe giảng** mà không bị mất dấu hay chuyển tab.                                                                                                                                                                                                                                               | Cơ chế Pop-up overlay hoàn thành tốt mục tiêu không làm đứt gãy mạch bài học.                                                                                                                                                                                          |
| **5** | **Option được chọn & Trade-off** *(Lựa chọn & Đánh đổi)* | **Tester đánh giá Option B phù hợp nhất với việc nghe giảng** (nhanh, tiện, không bị gián đoạn).👉 **Trade-off cốt lõi:**• *Về phía Học viên:* Trải nghiệm rất mượt mà, tiện lợi.• *Về phía Giảng viên:* **Hơi nặng việc** vì giảng viên phải tốn thêm thời gian vào dashboard để review và phê duyệt các đề xuất của AI trước buổi học. | • Giữ nguyên trải nghiệm On-demand Pop-up cho học viên.• Ở luồng Giảng viên: Cần tối ưu thêm tính năng*"1-Click Phê duyệt hàng loạt"* hoặc AI tự động duyệt trước các khái niệm có độ tin cậy$\ge 95\%$ để giảm tải việc cho giảng viên. |

### 5.2. Tổng hợp phản hồi 3 Phương án (Ba-Feedback Synthesis)

- **Option A (AI Diagnostic):** Cá nhân hóa cao, giúp tìm đúng lỗ hổng gốc rễ; tuy nhiên quy trình trả lời câu hỏi chẩn đoán mất nhiều thời gian, phù hợp hơn cho việc tự học trước/sau giờ giảng thay vì trong lớp học nhịp độ nhanh.
- **Option B (Smart Tooltip):** Tốc độ nhanh nhất, giữ mạch học tốt nhất trong giờ học; tuy nhiên phụ thuộc vào dữ liệu được chuẩn bị trước và chỉ giải quyết tốt câu hỏi định nghĩa đơn lẻ.
- **Option C (Human Escalation):** Đảm bảo tính chính xác và tin cậy tuyệt đối nhờ con người (Lab Coach/Giảng viên); giải quyết tốt câu hỏi phức tạp nhưng có độ trễ phản hồi (phải chờ đợi) và cần giao diện theo dõi trạng thái phản hồi rõ ràng hơn.

### 5.3. Quyết định cải tiến (Next Change)

- **Cải tiến Option B:** Giữ nguyên cơ chế tương tác nhanh in-situ; bổ sung thêm tính năng **"Bookmark / Lưu vào sổ tay ôn tập"** chỉ với 1-click; thêm nút mở rộng **"Cần giải thích sâu hơn?"** để chuyển mượt mà sang cơ chế của Option A hoặc Option C khi nội dung tooltip chưa đủ đáp ứng.
- **Kết hợp kiến trúc Hybrid:** Trong giờ học ưu tiên Option B (giữ mạch) $\rightarrow$ Nếu vẫn chưa hiểu hoặc gặp case phức tạp $\rightarrow$ Chuyển ngữ cảnh sang Option C (gửi ẩn danh Lab Coach) hoặc Option A (ôn tập sau giờ học).

### 5.4. Vấn đề chưa được chứng minh (Still Unproven)

- Liệu việc đọc tooltip 5–10 giây có thực sự giúp người học hiểu bản chất lâu dài hay chỉ là giải pháp "chữa cháy" tức thời?
- Gánh nặng biên soạn nội dung tooltip trước buổi học đối với giảng viên/trợ giảng có quá lớn khi quy mô bài giảng mở rộng hay không?

---

## 6. AI Support Log (Nhật ký tương tác và can thiệp cá nhân)

- **AI đã giúp gì:**

  - Hỗ trợ brainstorm các thuật ngữ và soạn thảo bản nháp định nghĩa, ví dụ ngắn gọn cho content fixture slide.
  - Hỗ trợ đối chiếu tiêu chí Gate 2 để phát hiện sự trùng lặp cơ chế giữa các đề xuất ban đầu của các thành viên.
  - Hỗ trợ xây proptotype.
  - Gợi ý bố cục nộp bài report.
- **AI sai / hời hợt ở đâu:**

  - AI hiểu sai ý tưởng xây dựng prototype.
- **Hành vi tự sửa của tôi (Human Intervention):**

  - Chuyển quyết định AI từ chủ động (Act) sang bị động (**Don't Act** / chỉ hiển thị khi User click).
  - Bổ sung nút đóng `[ ✕ ]` rõ ràng và cơ chế recovery quay lại bài học ngay lập tức.
