# Case Evidence Matrix

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253
**Phân tích:** Phạm Đan Kha & Kilo

---

## Case 1: STRIPE (Thành công) - AI Fraud Detection

| Trường | Nội dung |
|--------|----------|
| **AI được dùng trong workflow nào?** | Phát hiện gian lận thanh toán real-time trong quá trình checkout |
| **Người dùng chính là ai?** | Merchant (người bán) + Stripe (nền tảng) |
| **Họ đo metric gì?** | - Fraud rate (tỷ lệ gian lận bị chặn)<br>- False positive rate (tỷ lệ chặn nhầm)<br>- Revenue protected ($)<br>- Chargeback rate |
| **Metric đó chứng minh được gì?** | AI giảm fraud mà không làm ảnh hưởng legitimate customers (low false positive) |
| **Metric đó chưa chứng minh được gì?** | Tác động dài hạn lên customer trust & retention khi bị false positive nhiều lần |
| **Thiếu metric nào?** | - CSAT theo nhóm customer bị false positive<br>- Customer trust score theo thời gian<br>- Long-term retention của merchant sau khi bị chặn nhầm |
| **Bài học cho dashboard** | Cần tách metric theo customer segment (simple/complex case như Klarna). Không chỉ đo "chặn được bao nhiêu fraud" mà phải đo cả "chặn nhầm bao nhiêu legitimate transaction" |

---

## Case 2: IBM Watson / MD Anderson (Thất bại) - Oncology Decision Support

| Trường | Nội dung |
|--------|----------|
| **AI được dùng trong workflow nào?** | Hỗ trợ bác sĩ đưa ra phác đồ điều trị ung thư (clinical decision support) |
| **Người dùng chính là ai?** | Bác sĩ ung thư (oncologist) tại MD Anderson Cancer Center |
| **Họ đo metric gì?** | - Số lần doctor采纳 AI recommendations<br>- Số lần AI recommendations được override<br>(Public case không công bố rõ metrics) |
| **Metric đó chứng minh được gì?** | Gần như KHÔNG chứng minh được gì - đây là lý do thất bại |
| **Metric đó chưa chứng minh được gì?** | - Patient outcome improvement<br>- Doctor productivity improvement<br>- Quality of recommendations<br>- Trust của doctor vào AI |
| **Thiếu metric nào?** | Gần như TẤT CẢ: patient survival rate, treatment effectiveness, doctor satisfaction, recommendation accuracy (so với gold standard), time-to-treatment |
| **Bài học cho dashboard** | 1. KHÔNG ĐỦ chỉ đo "số lần dùng AI". Phải đo outcome thật (patient outcome, quality, trust).<br>2. AI trong healthcare cần quality check chặt chẽ, không thể chỉ measure usage.<br>3. Baseline phải có TRƯỚC KHI deploy, không phải guess sau. |

---

## Case 3: KLARNA (Cảnh báo) - AI Customer Support

| Trường | Nội dung |
|--------|----------|
| **AI được dùng trong workflow nào?** | AI chatbot trả lời customer support (phân loại, gợi ý, trả lời đơn giản) |
| **Người dùng chính là ai?** | Customer cần hỗ trợ + support agent |
| **Họ đo metric gì?** | - Volume: 2.3 triệu conversations<br>- Resolution time: 11 phút → 2 phút<br>- Equivalent: 700 FTE |
| **Metric đó chứng minh được gì?** | AI xử lý được volume lớn, nhanh hơn |
| **Metric đó chưa chứng minh được gì?** | - CSAT theo complexity<br>- Repeat inquiry rate<br>- Complaint rate<br>- Trust của customer vào AI |
| **Thiếu metric nào?** | Quality, trust, value metrics theo segment. Đến 2025 Klarna phải bổ sung human-in-loop cho complex cases |
| **Bài học cho dashboard** | Speed và volume là tín hiệu tốt nhưng CHƯA ĐỦ. Phải có quality + trust + value đi kèm. |

---

## Tổng hợp bài học cho AI Logistics Commander

1. **Đo cả quality + trust + value** - không chỉ usage/volume
2. **Tách metric theo complexity/segment** - đừng để average che mất vấn đề
3. **Baseline phải có trước** - không guess sau
4. **Đo outcome thật** - productivity, cost savings, trust scores
5. **Có failure path rõ** - khi AI sai thì xử lý thế nào, đo lường ra sao