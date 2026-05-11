# Case Evidence Matrix

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253

---

## Case 1: Stripe - AI Fraud Detection (Thành công)

- **AI được dùng trong workflow nào?**
  Dùng để phát hiện gian lận thanh toán lúc khách checkout. Mỗi khi có giao dịch, AI sẽ check xem có fraud không.

- **Người dùng chính là ai?**
  Merchant (người bán hàng online) và cả Stripe luôn. Nhưng mà merchant là người thụ hưởng chính.

- **Họ đo metric gì?**
  Họ đo mấy cái chính: fraud rate (bao nhiêu fraud bị chặn), false positive rate (bao nhiêu lần chặn nhầm khách tốt), revenue protected (bao nhiêu tiền không bị mất), và chargeback rate.

- **Metric đó chứng minh được gì?**
  AI它 có thể giảm được fraud mà không ảnh hưởng đến khách hàng bình thường (cái này quan trọng, vì nếu chặn nhầm nhiều thì khách sẽ không mua nữa).

- **Metric đó chưa chứng minh được gì?**
  Cái em chưa thấy rõ là: sau này khách hàng có tin và tiếp tục mua không, có bị mất khách vì bị chặn nhầm vài lần không.

- **Thiếu metric nào?**
  - CSAT của nhóm khách bị false positive (bị chặn nhầm)
  - Customer retention sau khi bị chặn nhầm
  - Trust score theo thời gian

- **Bài học cho dashboard**
  Cần tách metric theo segment, không nên gộp chung. Ví dụ như simple transaction vs complex transaction. Cái average nó che mất vấn đề ở nhóm nhỏ.

---

## Case 2: IBM Watson / MD Anderson (Thất bại)

Đây là case khá nổi tiếng về thất bại của AI trong y tế.

- **AI được dùng trong workflow nào?**
  Dùng để hỗ trợ bác sĩ ung thư đưa ra phác đồ điều trị. Tưởng tượng bác sĩ hỏi AI "theo em thì nên điều trị thế nào".

- **Người dùng chính là ai?**
  Bác sĩ ung thư tại MD Anderson Cancer Center.

- **Họ đo metric gì?**
  Có đo cái gì đó kiểu như "số lần bác sĩ采纳 AI recommendations", "số lần AI bị override". Nhưng mà không công bố rõ ràng gì nhiều.

- **Metric đó chứng minh được gì?**
  Gần như KHÔNG chứng minh được gì cả. Đây là lý do nó được coi là thất bại.

- **Metric đó chưa chứng minh được gì?**
  Hầu như tất cả: patient outcome có cải thiện không, bác sĩ có làm việc nhanh hơn không, AI recommendations có chính xác không, bác sĩ có tin AI không.

- **Thiếu metric nào?**
  Hầu như mọi thứ quan trọng: patient survival rate, treatment effectiveness, doctor satisfaction, recommendation accuracy so với gold standard.

- **Bài học cho dashboard**
  1. KHÔNG ĐỦ chỉ đo "số lần dùng AI". Phải đo outcome thật.
  2. Baseline phải có TRƯỚC KHI deploy, không phải guess sau.
  3. Healthcare cần quality check rất chặt chẽ, không thể chỉ measure usage.

---

## Case 3: Klarna - AI Customer Support (Cảnh báo)

- **AI được dùng trong workflow nào?**
  AI chatbot trả lời customer support, phân loại chat, gợi ý câu trả lời, trả lời đơn giản.

- **Người dùng chính là ai?**
  Customer cần hỗ trợ + support agent.

- **Họ đo metric gì?**
  Volume: 2.3 triệu conversations, Resolution time: từ 11 phút xuống 2 phút, Equivalent: 700 FTE.

- **Metric đó chứng minh được gì?**
  AI xử lý được volume lớn, nhanh hơn nhiều.

- **Metric đó chưa chứng minh được gì?**
  CSAT theo complexity, repeat inquiry rate, complaint rate, trust của customer vào AI.

- **Thiếu metric nào?**
  Quality, trust, value theo segment. Đến 2025 Klarna phải bổ sung human-in-loop cho complex cases.

- **Bài học cho dashboard**
  Speed và volume là tín hiệu tốt nhưng CHƯA ĐỦ. Phải có quality + trust + value đi kèm.

---

## Tổng hợp bài học cho AI Logistics Commander

1. **Đo cả quality + trust + value** - không chỉ usage/volume
2. **Tách metric theo complexity/segment** - đừng để average che mất vấn đề
3. **Baseline phải có trước** - không guess sau
4. **Đo outcome thật** - productivity, cost savings, trust scores
5. **Có failure path rõ** - khi AI sai thì xử lý thế nào, đo lường ra sao