# Risk Register V2 (AI CRO Audit Output)

*Báo cáo bởi AI CRO (dựa trên Prompt Slide 31) dành cho Semantic Video Workspace (Seed Stage, 12 months runway).*

---

## Danh sách 10 Risks (Kết hợp Workshop 2 & AI Audit)

### RISK 1: AI Hallucinated Timestamp [🚨 KILL ZONE]
- **Type:** Customer-facing / Reputational
- **If:** AI "ảo giác" và trỏ sai timestamp cho một khái niệm Y khoa cực kỳ quan trọng / **Then:** Sinh viên học sai, thi rớt, tẩy chay và đăng phốt trên các group đại học.
- **Leading to:** Mất 2.5 tháng runway (doanh thu về 0, hoàn tiền, tốn ngân sách marketing lấy lại uy tín).
- **Likelihood:** 4/5 | **Impact:** 4/5 (Mất >2 tháng runway) | **Score:** 16
- **Mitigation (Pick best):** 
  - *Option 1:* Dùng team labeler review tay (Đắt, chậm).
  - *Option 2:* Bật "Heatmap Fallback" tự động nếu AI confidence < 0.85 (Rẻ, hiệu quả). **[🔥 BEST PICK]**
  - *Option 3:* Thuê luật sư viết Disclaimer chặn kiện cáo (Tốn >$500).

### RISK 2: University LMS CSP Pushback [🚨 KILL ZONE]
- **Type:** Regulatory / Reputational
- **If:** Đội ngũ IT các trường phát hiện extension đọc lén dữ liệu Canvas/Blackboard / **Then:** Họ cập nhật Content Security Policy (CSP) chặn đứng extension.
- **Leading to:** Mất 2 tháng runway (Mất tập user nòng cốt, phải chuyển hướng 100% sang YouTube).
- **Likelihood:** 4/5 | **Impact:** 4/5 (Mất 2 tháng) | **Score:** 16
- **Mitigation (Pick best):**
  - *Option 1:* Cố gắng bypass CSP bằng mọi cách (Dễ bị kiện).
  - *Option 2:* Viết sẵn mã dự phòng Userscript (Tampermonkey) khó bị block hơn extension. **[🔥 BEST PICK]**
  - *Option 3:* Liên hệ đàm phán B2B với trường học (Tốn quá nhiều thời gian).

### RISK 3: Chrome Web Store Ban [🚨 KILL ZONE]
- **Type:** Vendor / Regulatory
- **If:** Google cập nhật thuật toán quét Manifest V3 / **Then:** Extension bị gỡ khỏi store vì nghi ngờ "scraping trái phép".
- **Leading to:** Mất 3 tháng runway (Đứt hoàn toàn kênh phân phối, mất sạch user mới).
- **Likelihood:** 3/5 | **Impact:** 5/5 (Mất 3 tháng) | **Score:** 15
- **Mitigation (Pick best):**
  - *Option 1:* Chuẩn bị sẵn file `.crx` và hướng dẫn cài thủ công qua Developer Mode (Nhanh, không tốn phí). **[🔥 BEST PICK]**
  - *Option 2:* Build lại app dưới dạng Desktop App (Tốn 3 tháng dev).
  - *Option 3:* Mua tài khoản Developer dự phòng (Rủi ro bị khóa chùm).

### RISK 4: API Provider Rate Limit Spike [🚨 KILL ZONE]
- **Type:** Vendor
- **If:** Anthropic/OpenAI bất ngờ siết rate-limit hoặc bị sập server đúng mùa thi / **Then:** Extension lỗi timeout liên tục, sinh viên không tra cứu được.
- **Leading to:** Mất 1.5 tháng runway (Lỗ do server treo, phải dev lại luồng gọi API mới).
- **Likelihood:** 4/5 | **Impact:** 3/5 (Mất 1.5 tháng) | **Score:** 12
- **Mitigation (Pick best):**
  - *Option 1:* Viết Abstraction Layer bằng LiteLLM để tự động switch sang Gemini Flash khi Claude sập (Chỉ tốn công dev). **[🔥 BEST PICK]**
  - *Option 2:* Mua gói Enterprise API (Quá đắt, >$500/tháng).
  - *Option 3:* Tự host Llama 3 (Chi phí GPU cao, chậm).

### RISK 5: Payment Gateway Freeze [🚨 KILL ZONE]
- **Type:** Vendor / Financial
- **If:** Stripe/Paddle khóa tài khoản vì nghi ngờ gian lận (do sinh viên có tỷ lệ chargeback cao hoặc dùng thẻ bố mẹ) / **Then:** Kẹt toàn bộ dòng tiền thu về.
- **Leading to:** Mất 1.5 tháng runway (Không có tiền trả lương/chi phí server API tháng tiếp theo).
- **Likelihood:** 3/5 | **Impact:** 3/5 (Mất 1.5 tháng) | **Score:** 9
- **Mitigation (Pick best):**
  - *Option 1:* Chỉ dùng cổng thanh toán nội địa MoMo/VNPay (Rườm rà).
  - *Option 2:* Tích hợp song song 2 cổng Paddle và Lemonsqueezy, cấu hình switch nếu 1 bên lỗi. **[🔥 BEST PICK]**
  - *Option 3:* Đăng ký công ty ở Mỹ để dùng Stripe (Tốn phí thành lập).

### RISK 6: Prompt Injection Attack
- **Type:** Customer-facing
- **If:** Sinh viên ngành IT cố tình viết prompt injection / **Then:** Bắt AI lộ base prompt hoặc sinh ra kết quả vô nghĩa để làm trò cười trên mạng.
- **Leading to:** Mất 1 tháng runway (Tốn công vá lỗ hổng thay vì build tính năng).
- **Likelihood:** 4/5 | **Impact:** 2/5 | **Score:** 8

### RISK 7: Copyright Infringement Claim (DMCA)
- **Type:** Regulatory
- **If:** Giảng viên đại học phát hiện AI "đọc" bài giảng nội bộ của họ / **Then:** Họ gửi thư cảnh cáo DMCA yêu cầu gỡ app.
- **Leading to:** Mất 1 tháng runway (Khủng hoảng truyền thông với định chế giáo dục).
- **Likelihood:** 2/5 | **Impact:** 4/5 | **Score:** 8

### RISK 8: Whisper API Latency Bottleneck
- **Type:** Vendor / Customer-facing
- **If:** Video kéo dài quá 2 tiếng làm Whisper API nghẽn cổ chai / **Then:** Trả kết quả tốn >30 giây, user tưởng app bị treo nên thoát ra.
- **Leading to:** Mất 1 tháng runway (User refund vì UX tệ).
- **Likelihood:** 4/5 | **Impact:** 2/5 | **Score:** 8

### RISK 9: Vector Database Outage
- **Type:** Vendor
- **If:** Pinecone/Chroma free-tier gặp sự cố / **Then:** Hệ thống RAG tê liệt, không thể tìm ngữ nghĩa.
- **Leading to:** Mất 0.5 tháng runway.
- **Likelihood:** 2/5 | **Impact:** 2/5 | **Score:** 4

### RISK 10: Founder Burnout (Single Point of Failure)
- **Type:** Founder-bandwidth
- **If:** Founder kiêm coder duy nhất bị ốm/kiệt sức 1 tuần dịp launch / **Then:** Critical bugs bị ùn ứ không ai sửa.
- **Leading to:** Mất 1 tháng runway (Lỡ mùa thi, khách churn).
- **Likelihood:** 3/5 | **Impact:** 2/5 | **Score:** 6

---
*Lưu ý từ AI CRO: Startups seed-stage chết vì hết tiền trước khi chết vì drama. Các mitigation được chọn (BEST PICK) đều thỏa mãn tiêu chí: Chi phí <$500/tháng và Founder có thể tự implement ngay trong tuần.*
