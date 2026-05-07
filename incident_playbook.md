# Workshop 3: Founder Incident Playbook

**Tình huống:** 9h30 sáng. Một sinh viên Y khoa tweet ảnh chụp màn hình tố cáo AI của Semantic Video Workspace (SVWorkspace) đã bịa ra (hallucinate) một mốc thời gian (timestamp) chứa kiến thức sai lệch hoàn toàn về quy trình cấp cứu hô hấp (CPR). Tweet nhận được 200 retweets trong 30 phút, đang có dấu hiệu viral tạo phốt trên các nhóm sinh viên.

---

## Bước 1: VERIFY (Xác minh sự cố) - 3 Phút
*Mục tiêu: Đừng hoảng loạn. Xác nhận đây là lỗi hệ thống thật hay ảnh Photoshop.*

- **Check log ở đâu:** Truy cập ngay vào **Langfuse Dashboard** (công cụ Tracing LLM đã thiết lập ở phần Rails).
- **Cách verify nhanh (Thật hay Photoshop):**
  1. Nhìn vào screenshot trên Twitter, lấy chính xác câu hỏi (Prompt) mà sinh viên đã nhập.
  2. Dùng chức năng Search trên Langfuse, lọc theo khoảng thời gian 24h qua với từ khóa đó.
  3. Nếu tìm thấy Trace ID có chứa câu hỏi này và Output sinh ra đúng cái Timestamp sai lệch đó $\rightarrow$ **LỖI THẬT**. (Nếu không có log nào khớp $\rightarrow$ Khả năng cao là Photoshop/Troll).

---

## Bước 2: STOP THE BLEEDING (Cầm máu hệ thống) - 5 Phút
*Mục tiêu: Ngăn chặn lỗi tiếp tục xảy ra với những user khác ngay lập tức.*

- **Option lựa chọn:** **TIGHTEN (Siết chặt) kết hợp SOFT (Chuyển mode)**.
- **Hành động cụ thể:**
  1. Vào biến môi trường (Environment Variables) trên server, sửa `CONFIDENCE_THRESHOLD = 0.85` (tăng từ 0.65 lên 0.85).
  2. Bật cờ `FORCE_HEATMAP_ONLY = TRUE` cho tất cả các video thuộc domain của trường Y khoa.
- **Giải thích lý do:** Không được tắt hệ thống (Hard Stop) vì hàng ngàn sinh viên khối ngành khác (IT, Kinh tế) vẫn đang cần tool để ôn thi. Việc tăng độ khó (Tighten) và ép hệ thống chuyển sang chế độ an toàn "Heatmap Fallback" (chỉ khoanh vùng dải màu thời gian thay vì chỉ thẳng một giây cụ thể) giúp cầm máu rủi ro sai kiến thức y khoa ngay lập tức, mà không làm chết toàn bộ dịch vụ.

---

## Bước 3: CUSTOMER COMM (Gắn kết và Xoa dịu Khách hàng) - 5 Phút
*Mục tiêu: Gửi tin nhắn trực tiếp (DM) cho sinh viên đã tweet. Dùng giọng điệu cá nhân của Founder, không dùng văn mẫu công ty.*

**Mẫu tin nhắn DM (Copy & Paste):**

> "Chào @[Tên_Twitter_của_sinh_viên], mình là Thành, founder của công cụ Semantic Video Workspace mà bạn vừa post.
> 
> Đầu tiên, cảm ơn bạn rất nhiều vì đã lên tiếng. Bạn hoàn toàn đúng! Việc AI trỏ sai timestamp cho một quy trình y khoa như CPR là lỗi cực kỳ nghiêm trọng, không thể chấp nhận được. Mình thành thật xin lỗi vì đã gây ra sự hoang mang này trong lúc bạn đang gấp rút ôn thi.
> 
> Mình vừa thức dậy và đã lập tức tung hotfix: Hệ thống hiện tại đã bị vô hiệu hóa khả năng 'đoán mò' timestamp đối với các bài giảng Y khoa, thay vào đó chỉ hiển thị vùng màu cảnh báo để sinh viên tự kiểm chứng. 
> 
> Để tạ lỗi, mình đã nâng cấp email học tập của bạn lên gói Premium Lifetime hoàn toàn miễn phí. Rất mong bạn tha lỗi cho team mình. Nếu bạn thấy bất kỳ điểm nào AI còn ngáo, cứ DM thẳng cho mình nhé. Chúc bạn thi tốt!"

---

## Bước 4: PUBLIC RESPONSE (Phản hồi Công khai) - 2 Phút
*Mục tiêu: Đăng 1 dòng Tweet ngắn gọn, nhận lỗi trực tiếp, minh bạch.*

**Draft Tweet (Đăng ngay dưới post của bạn sinh viên hoặc Quote Tweet):**

> "Sáng nay @[Tên_Customer] đã phát hiện một lỗi nghiêm trọng: SVWorkspace trỏ sai timestamp cho một kiến thức Y khoa. Lỗi 100% thuộc về mình. Mình đã tung hotfix tăng ngưỡng duyệt tự động và bật Heatmap Fallback để không SV nào bị học sai nữa. Chân thành xin lỗi mọi người!" *(273 ký tự)*
