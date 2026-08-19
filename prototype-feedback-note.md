# Prototype Feedback Note — Phiên Facilitate Cá nhân

> **Người thực hiện facilitate & ghi chép:** Nguyễn Thị Hải Yến
> **Phiên kiểm thử trọng tâm:** Option B — Smart Tooltip / Contextual Concept Note (kết hợp đối chiếu phản hồi phiên A & C)
> **Nguyên tắc ghi chép:** Ghi nhận trung thực hành vi và lời nói thực tế của Tester; tách bạch rõ ràng giữa quan sát thực tế và suy luận cá nhân.

---

## 1. Thông tin phiên kiểm thử (Test Session Info)

| Mục                                         | Chi tiết                                                                                                                                                                                               |
| :------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Người điều phối (Facilitator)** | **Nguyễn Thị Hải Yến**                                                                                                                                                                        |
| **Đối tượng kiểm thử (Tester)**  | Học viên đang tham gia lớp học AI / Data Science trực tuyến                                                                                                                                      |
| **Ngày kiểm thử**                   | 19/08/2026                                                                                                                                                                                              |
| **Môi trường / Thiết bị**         | Laptop / Trình duyệt Google Chrome trên Desktop                                                                                                                                                      |
| **Bối cảnh kiểm thử (Context)**    | Đang nghe bài giảng trực tuyến có tốc độ nhanh, xuất hiện thuật ngữ phức tạp (*Machine Learning, Reinforcement Learning*) trên slide.                                                 |
| **Nhiệm vụ giao cho Tester (Task)**  | "Bạn đang nghe giảng và gặp một thuật ngữ chưa rõ trên slide. Hãy sử dụng công cụ hỗ trợ trên màn hình để hiểu khái niệm và tiếp tục nghe giảng mà không bị lỡ bài." |
| **Phương án kiểm thử chính**     | **Option B — Smart Tooltip / Contextual Concept Note**                                                                                                                                           |

---

## 2. Ghi chép quan sát chi tiết (Observation Log)

| Tiêu chí quan sát                                    | Ghi nhận thực tế từ Tester                                                                                                                                                                                                               |
| :------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. First action (Hành động đầu tiên)**    | Tester nhìn thấy ngay biểu tượng chấm hỏi`[ ? ]` màu tím nổi bật đặt sát cạnh thuật ngữ và lập tức rê chuột/click vào biểu tượng trong vòng 2–3 giây đầu tiên.                                             |
| **2. Chỗ dừng, do dự hoặc bối rối**         | - Ban đầu tester băn khoăn liệu chỉ cần rê chuột (hover) hay phải click chuột để giữ popup mở cố định.                                                                                                                     |
| **3. Evidence nào được đọc kỹ?**           | Tester đọc rất kỹ câu**định nghĩa cốt lõi (1 câu)** và **ví dụ minh họa thực tế (1 câu)** hiển thị trong khung popup.                                                                                        |
| **4. Evidence nào bị bỏ qua?**                 | Tester bỏ qua phần trích dẫn nguồn chi tiết slide/chương giáo trình ở chân popup vì ưu tiên tốc độ đọc nhanh.                                                                                                            |
| **5. Cách xử lý lỗi / Lấy lại kiểm soát** | Tester bấm nút`[ ✕ ]` hoặc click ra ngoài vùng popup để đóng ngay lập tức khi đã nắm được ý chính, sau đó tiếp tục nhìn vào nội dung slide chính.                                                              |
| **6. Mức độ hoàn thành nhiệm vụ**          | **Hoàn thành xuất sắc:** Tester sau khi được giải thích về luồng hoạt động chỉ mất thời gian ngắn để hiểu nghĩa của thuật ngữ và quay lại trạng thái sẵn sàng nghe giảng tiếp.        |
| **7. Đánh giá lựa chọn của Tester**         | Tester đánh giá cao**Option B** cho tình huống đang ngồi trong lớp học vì tính tức thì và không làm gián đoạn bài giảng.                                                                                          |
| **8. Trade-off mà Tester nhận thấy**           | "Nếu gặp một khái niệm quá khó hoặc muốn hỏi sâu về cách áp dụng cụ thể vào bài tập của mình thì phần giải thích sẵn này chưa đủ, lúc đó vẫn cần hỏi thêm trợ giảng hoặc AI phân tích sâu hơn." |

---

### 3. Điều gì chưa thể kết luận từ phiên kiểm thử này?

- Liệu học viên có nhớ được kiến thức sau 24h chỉ nhờ đọc lướt qua tooltip 5 giây hay không?
- Khi slide có quá nhiều thuật ngữ được gắn icon chú thích, liệu giao diện có bị rối và gây phân tâm thị giác cho học viên hay không?
- Chi phí thời gian và công sức để giảng viên/trợ giảng chuẩn bị bộ tooltip chất lượng cho toàn bộ khóa học có khả thi trên thực tế hay không?

---

## 4. Quyết định cải tiến (Next Change Matrix)

| Hạng mục quyết định                                |    Lựa chọn    | Chi tiết thực hiện                                                                                                                                  |
| :------------------------------------------------------ | :--------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Giữ một option và tinh chỉnh tương tác** |  **CÓ**  | Giữ Option B làm giải pháp in-class chủ đạo; tối ưu hóa kích thước tooltip, bổ sung nút Bookmark và phím tắt đóng nhanh (`Esc`). |
| **Kết hợp các option theo mô hình Hybrid**   |  **CÓ**  | Tích hợp nút chuyển tiếp ngữ cảnh từ Option B sang Option C (Hỏi Lab Coach) hoặc Option A (Tự ôn tập sau giờ học).                      |
| **Loại bỏ một option hoàn toàn**             | **KHÔNG** | Mỗi option phục vụ một thời điểm khác nhau (B: trong giờ học; A: tự ôn sau giờ; C: thắc mắc phức tạp cần trợ giảng).               |
| **Sửa toàn bộ và test lại ngay**             | **KHÔNG** | Giữ nguyên bản thử nghiệm chuẩn để tổng hợp kết quả chung của cả nhóm trước khi bước sang vòng lặp tiếp theo.                    |
