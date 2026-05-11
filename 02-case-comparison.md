# Case Comparison

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253
**Nhóm:** Phạm Đan Kha & Kilo

---

## Bảng so sánh Case Thành công vs Thất bại

| Tiêu chí | Stripe (Thành công) | IBM Watson/MD Anderson (Thất bại) | Klarna (Cảnh báo) |
|----------|---------------------|----------------------------------|-------------------|
| **Product** | AI fraud detection | Clinical decision support | AI customer support chatbot |
| **AI trong workflow nào?** | Real-time checkout fraud screening | Treatment recommendation cho oncologist | Phân loại & trả lời customer chat |
| **Ai dùng?** | Merchant + Stripe platform | Bác sĩ ung thư | Customer + support agent |
| **Metric chính đo gì?** | Fraud rate, false positive rate, revenue protected | Adoption rate (số lần采纳 AI) | Volume, resolution time, FTE equivalent |
| **Metric đó chứng minh được?** | Rõ ràng: ít fraud hơn, ít false positive | Mờ nhạt: không rõ outcome improvement | Được: nhanh hơn, nhiều hơn |
| **Metric còn thiếu?** | Long-term trust, CSAT theo segment | Patient outcome, recommendation quality, trust | CSAT theo complexity, repeat inquiry, trust |
| **Quality đo chưa?** | Có - false positive rate | Không hoặc rất yếu | Không đầy đủ |
| **Trust đo chưa?** | Gián tiếp qua retention | Không | Không |
| **Value đo chưa?** | Có - revenue protected | Không | Phần nào - cost savings |
| **Có baseline không?** | Có, trước khi deploy | Không rõ ràng | Có (resolution time baseline 11 phút) |
| **Có failure path không?** | Có - dispute resolution | Không rõ | Có - escalate to human |

---

## Bài học rút ra cho AI Logistics Commander Dashboard

### TỪ CASE THÀNH CÔNG (Stripe)

1. **Đo cả hai mặt**: vừa đo "AI làm tốt gì" (fraud detected) vừa đo "AI làm sai gì" (false positive). Với AI Logistics Commander: vừa đo "AI trả lời đúng", vừa đo "AI trả lời sai/hallucinate".

2. **Tách theo segment**: không gộp chung tất cả queries. Với AI Logistics Commander: tách theo query complexity (simple: "tồn kho SKU X?" vs complex: "nên điều chuyển hàng từ đâu?")

3. **Đo value bằng tiền**: Stripe đo "$ revenue protected". AI Logistics Commander nên đo: "$ inventory saved nhờ tránh stockout", "giờ công tiết kiệm được"

### TỪ CASE THẤT BẠI (IBM Watson)

1. **KHÔNG BAO GIỜ deploy mà không có baseline**: MD Anderson không có baseline rõ ràng cho patient outcome trước khi deploy. AI Logistics Commander phải có baseline cho: current inventory accuracy, current report time, current stockout rate.

2. **KHÔNG BAO GIỜ đo "số lần dùng" làm metric chính**: Việc bác sĩ "dùng" AI không có nghĩa là AI giúp được bệnh nhân. Tương tự, nhân viên kho "hỏi AI" không có nghĩa là họ tin vào câu trả lời.

3. **Quality phải là metric bắt buộc**: đặc biệt trong healthcare, sai một cái chết người. Với FMCG logistics, sai tồn kho → điều chuyển nhầm → mất tiền.

### TỪ CASE CẢNH BÁO (Klarna)

1. **Volume không bảo đảm quality**: Klarna xử lý 2.3 triệu chat nhưng đến 2025 phải bổ sung human-in-loop vì complex cases không xử lý tốt. AI Logistics Commander: dù AI trả lời được nhiều query nhưng vẫn cần human review cho cases liên quan đến stockout, khiếu nại, hàng hỏng.

2. **Trust phải được đo liên tục**: CSAT không chỉ là average mà phải theo complexity. AI Logistics Commander: CSAT cho simple queries (tra tồn kho) vs complex queries (xử lý hàng cận date).

3. **Pivot khi cần**: Klarna thấy AI-only không ổn thì pivot sang human-in-loop cho complex cases. Sẵn sàng pivot/change tactics khi data shows problem.

---

## Áp dụng vào AI Logistics Commander

### Những gì CHẮC CHẮN sẽ làm trong dashboard:

| Bài học | Áp dụng vào dashboard |
|---------|----------------------|
| Đo cả quality + trust + value | Thêm metrics: accuracy rate, CSAT, cost savings |
| Baseline trước khi deploy | Ghi rõ: baseline = current inventory accuracy %, current report time |
| Failure path rõ ràng | Mỗi workflow có "Khi AI sai thì xử lý thế nào" |
| Tách theo segment | Simple query (tra tồn kho) vs Complex query (điều chuyển, xử lý exception) |
| Đo value bằng tiền | $ inventory saved, giờ công tiết kiệm |

### Những gì KHÔNG BAO GIỜ làm:

- Không đo "số lần chat với AI" làm metric chính
- Không để "average CSAT" che mất vấn đề ở complex queries
- Không deploy khi chưa có baseline rõ