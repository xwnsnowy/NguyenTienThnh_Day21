# Workshop 1: Build 3R's cho Semantic Video Workspace

**Risk lớn nhất:** AI bị ảo giác (hallucination), trỏ sai timestamp hoặc bịa ra mốc thời gian không có thực, khiến sinh viên đang gấp rút ôn thi cảm thấy lãng phí thời gian, mất niềm tin và gỡ cài đặt tiện ích.

## R1 — RULES
- **Cấm cụ thể:** Cấm team Dev tự ý push code thay đổi prompt hoặc hạ chuẩn LLM model để tiết kiệm chi phí, tuyệt đối không trả về chính xác timestamp khi độ tương đồng (similarity) của vector search < 0.65.
- **Allowed alternative:** Bắt buộc sử dụng API ổn định như Claude-3-Haiku hoặc Gemini 1.5 Flash (cost: ~$0.25/1M token) và kích hoạt cơ chế "Heatmap Fallback" (chỉ khoanh vùng thời gian) khi AI có độ tự tin thấp.
- **Hậu quả vi phạm:** Deploy lỗi logic timestamp khiến user bực mình -> Founder 1-on-1 talk cảnh cáo -> Tái phạm sẽ let go.
- **Update mechanism:** Các bộ test cases và rule xử lý Hallucination được cập nhật liên tục tại [Notion: AI Quality & Prompt Guidelines].

## R2 — RAILS
- **Tool 1: Langfuse (LLM Observability)** — Tự động theo dõi (tracing) và đánh giá các lượt gọi API, thiết lập rules để tự động cảnh báo/chặn các response sinh ra timestamp sai định dạng (ví dụ: số phút vượt quá độ dài video). Cost: **$59/tháng**.
- **Tool 2: Sentry (Error Tracking)** — Bắt lỗi tự động phía Frontend, ngay lập tức gửi alert qua Slack nếu người dùng click vào timestamp nhưng video player không hoạt động hoặc không nhảy đến đúng thời gian. Cost: **$29/tháng**.
- *(Self-check: Tổng cost Rails = $88/tháng, thỏa mãn điều kiện < $500/tháng).*

## R3 — RITUAL
- **Ritual hàng tuần:** Buổi "Timestamp Quality Sync" (15 phút) vào sáng thứ Hai. Cả team cùng ngồi xem lại 5 queries bị user đánh giá thấp nhất hoặc AI có độ tự tin thấp nhất để tinh chỉnh lại Prompt/RAG.
- **Founder's Question:**
  - *Hỏi Customer:* "Trong tuần qua, có lần nào extension chỉ bạn đến một đoạn video mà nội dung hoàn toàn không liên quan đến khái niệm bạn muốn tìm không?"
  - *Hỏi Team:* "Tỷ lệ Click-Through Rate (CTR) của nút Timestamp tuần này có bị tụt xuống dưới ngưỡng 40% không?"
