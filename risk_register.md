# Workshop 2: Risk Register cho Semantic Video Workspace

Dựa trên PRD Day 17 và Burn Rate Day 18 (khoảng 60 triệu VND/tháng cho Fixed Costs), dưới đây là 3 Risks lớn nhất của startup:

## Bước 1 & 2: Xác định và viết Risk theo công thức (If - Then - Leading to)

### 1. Vendor Risk (Rủi ro nền tảng / API)
- **If** [Anthropic hoặc Google bất ngờ siết rate-limit API (từ 500 req/min xuống còn 50 req/min) hoặc tăng giá API đột ngột ngay giữa cao điểm mùa thi]
- **Then** [Hệ thống không thể xử lý kịp lượng truy vấn của sinh viên, sinh ra lỗi timeout liên tục, hoặc startup phải chịu lỗ trên mỗi query của khách hàng]
- **Leading to** [Mất **1.5 tháng runway** để xây dựng lại hạ tầng chuyển sang model khác (như Llama 3 tự host) và phải bù đắp chi phí refund cho người dùng]

### 2. Customer-facing AI Risk (Rủi ro AI ảo giác với khách hàng)
- **If** [Mô hình AI bị "ảo giác" (hallucinate) trỏ sai timestamp hoặc bịa ra kiến thức sai lệch khi sinh viên (đặc biệt là ngành Y khoa) đang tra cứu để đi thi]
- **Then** [Sinh viên học sai kiến thức, phẫn nộ đánh giá 1 sao hàng loạt trên Chrome Web Store và đăng bài "bóc phốt" tẩy chay extension trên các group sinh viên]
- **Leading to** [Mất **2.5 tháng runway** (doanh thu về 0, mất trắng tệp khách hàng đầu tiên, phải tốn ngân sách marketing gấp đôi để lấy lại uy tín và fix lại fallback mechanism)]

### 3. Founder Bandwidth Risk (Rủi ro vận hành / Nguồn lực Founder)
- **If** [Founder (đồng thời là developer duy nhất) bị ốm nặng hoặc kiệt sức trong 5 ngày đúng vào tuần đầu tiên Launch sản phẩm]
- **Then** [Các critical bugs (như lỗi không thanh toán được qua cổng payment, hoặc trường đại học bất ngờ đổi code LMS làm crash extension) không ai fix kịp]
- **Leading to** [Mất **1 tháng runway** do lỡ mất "thời điểm vàng" mùa thi, người dùng gỡ cài đặt và phải đợi đến kỳ thi học kỳ tiếp theo (nửa năm sau) mới có thể tái khởi động chiến dịch]

---

## Bước 3: Chấm điểm (Likelihood & Impact)

| Risk | Likelihood (1-5) | Impact (1-5) | Score (L x I) | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| **1. Vendor Risk** | 3 | 3 | **9** | Các hãng AI thỉnh thoảng có update policy, tác động ở mức trung bình (mất 1.5 tháng runway). |
| **2. Customer-facing AI** | **4** | **4** | **16** | AI Hallucination rất dễ xảy ra ở version đầu tiên. Hậu quả cực kỳ nghiêm trọng (mất 2.5 tháng runway và uy tín). |
| **3. Founder Bandwidth** | 3 | 2 | **6** | Founder có thể ốm, nhưng rủi ro chỉ mất 1 tháng runway. |

*(Lưu ý: Impact được scale theo số tháng runway bị mất. Ví dụ mất 1 tháng = 2 điểm, mất 2.5 tháng = 4 điểm).*

---

## Bước 4: Ma trận 2x2 & Xác định KILL ZONE

| Impact \ Likelihood | Thấp (1-2) | Trung bình (3) | Cao (4-5) |
| :--- | :--- | :--- | :--- |
| **Cao (4-5)** | | | 🚨 **Risk 2 (Customer-facing AI)** - **KILL ZONE** |
| **Trung bình (3)** | | **Risk 1 (Vendor Risk)** | |
| **Thấp (1-2)** | | **Risk 3 (Founder Bandwidth)** | |

**Kết luận:** 
Risk số 2 là **Customer-facing AI Risk (Lỗi AI ảo giác, trỏ sai mốc thời gian dẫn đến bị tẩy chay)** với **Score 16** nằm trong vùng **KILL ZONE**. Đây sẽ là ưu tiên hàng đầu cần giải quyết (priority cho Block 3).
