# Case Comparison

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253

---

## So sánh Case Thành công vs Thất bại

| Tiêu chí | Stripe (Thành công) | IBM Watson (Thất bại) | Klarna (Cảnh báo) |
|----------|---------------------|----------------------|-------------------|
| **Product** | AI fraud detection | Clinical decision support | AI customer support chatbot |
| **AI trong workflow nào?** | Real-time checkout fraud screening | Treatment recommendation | Phân loại & trả lời customer chat |
| **Ai dùng?** | Merchant + Stripe | Bác sĩ ung thư | Customer + support agent |
| **Metric chính đo gì?** | Fraud rate, false positive, revenue protected | Số lần采纳 AI | Volume, resolution time, FTE |
| **Metric đó chứng minh được?** | Rõ ràng: ít fraud hơn, ít false positive | Mờ nhạt: không rõ outcome | Được: nhanh hơn, nhiều hơn |
| **Metric còn thiếu?** | Long-term trust, CSAT theo segment | Patient outcome, trust | CSAT theo complexity, trust |
| **Quality đo chưa?** | Có - false positive rate | Không hoặc rất yếu | Không đầy đủ |
| **Trust đo chưa?** | Gián tiếp qua retention | Không | Không |
| **Value đo chưa?** | Có - revenue protected | Không | Phần nào - cost savings |
| **Có baseline không?** | Có, trước khi deploy | Không rõ ràng | Có (11 phút baseline) |
| **Có failure path không?** | Có - dispute resolution | Không rõ | Có - escalate to human |

---

## Bài học rút ra

### TỪ CASE THÀNH CÔNG (Stripe)

1. **Đo cả hai mặt**: vừa đo "AI làm tốt gì" vừa đo "AI làm sai gì". Với AI Logistics Commander: vừa đo "AI trả lời đúng", vừa đo "AI trả lời sai".

2. **Tách theo segment**: không gộp chung tất cả queries. Với: tách theo query complexity (simple vs complex).

3. **Đo value bằng tiền**: Stripe đo "$ revenue protected". AI Logistics Commander nên đo: "$ inventory saved", "giờ công tiết kiệm được".

### TỪ CASE THẤT BẠI (IBM Watson)

1. **KHÔNG deploy mà không có baseline**: MD Anderson không có baseline rõ ràng. AI Logistics Commander phải có baseline cho: current inventory accuracy, current report time, current stockout rate.

2. **KHÔNG đo "số lần dùng" làm metric chính**: Bác sĩ "dùng" AI không có nghĩa là AI giúp được bệnh nhân. Tương tự, nhân viên kho "hỏi AI" không có nghĩa là họ tin vào câu trả lời.

3. **Quality phải là metric bắt buộc**: Sai một cái thì mất tiền, không phải chỉ là tiện hay không tiện.

### TỪ CASE CẢNH BÁO (Klarna)

1. **Volume không bảo đảm quality**: Klarna xử lý 2.3 triệu chat nhưng đến 2025 phải bổ sung human-in-loop vì complex cases không xử lý tốt.

2. **Trust phải được đo liên tục**: CSAT không chỉ là average mà phải theo complexity.

3. **Pivot khi cần**: Klarna thấy AI-only không ổn thì pivot sang human-in-loop cho complex cases.

---

## Áp dụng vào AI Logistics Commander

### Những gì CHẮC CHẮN sẽ làm trong dashboard:

| Bài học | Áp dụng vào dashboard |
|---------|----------------------|
| Đo cả quality + trust + value | Thêm metrics: accuracy rate, CSAT, cost savings |
| Baseline trước khi deploy | Ghi rõ: baseline = current inventory accuracy %, current report time |
| Failure path rõ ràng | Mỗi workflow có "Khi AI sai thì xử lý thế nào" |
| Tách theo segment | Simple query vs Complex query |
| Đo value bằng tiền | $ inventory saved, giờ công tiết kiệm |

### Những gì KHÔNG BAO GIỜ làm:

- Không đo "số lần chat với AI" làm metric chính
- Không để "average CSAT" che mất vấn đề ở complex queries
- Không deploy khi chưa có baseline rõ