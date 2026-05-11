# Product ROI Dashboard — AI Logistics Commander

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253
**Product:** AI Logistics Commander — Hệ điều hành Trí tuệ cho Kho vận FMCG
**Version:** v2 (sau red-team)
**Date:** 2026-05-11

---

## Part A — Adoption Context

### Thông tin Product

- **Product:** AI Logistics Commander — Intelligence Layer cho hệ thống ERP/WMS chuỗi FMCG
- **Người dùng chính:** Nhân viên kho, quản lý kho, nhân viên bán hàng
- **Bối cảnh sử dụng:** Nhân viên cần tra cứu tồn kho nhanh, nhận alert khi hàng dưới Safety Stock, tra cứu SOP xử lý hàng hỏng/cận date
- **Mục tiêu kinh doanh:** Giảm 5% doanh thu thất thoát do stockout, giải phóng 80% thời gian làm báo cáo thủ công

### Rào cản ADKAR chính

| Rào cản | Mô tả |
|---------|-------|
| **Awareness** | Nhân viên có biết AI giúp được gì cho họ không? |
| **Desire** | Nhân viên có MUỐN dùng AI không? (Đặc biệt: sợ AI bịa số liệu làm họ phải đền tiền) |
| **Knowledge** | Nhân viên có BIẾT cách dùng đúng không? |
| **Ability** | Nhân viên có THỂ dùng được không? (Cần tích hợp Zalo) |
| **Reinforcement** | Có gì thúc đẩy tiếp tục dùng? |

### 4 Workflow chính

| # | Workflow | AI làm gì? | Con người kiểm tra ở đâu? | Khi AI sai thì xử lý thế nào? |
|---|----------|------------|---------------------------|-------------------------------|
| 1 | **Inventory Query** | Nhân viên hỏi tồn kho → AI truy vấn ERP → trả lời < 3s | Khi có dispute, khi khách hàng khiếu nại | AI nhả link ERP để đối chiến. Ghi log error. QA sample hằng tuần. |
| 2 | **End-of-Shift Alert** | AI detect hàng dưới Safety Stock → gửi Zalo notification | Manager xác nhận alert có đúng không | Nếu alert sai, ghi lại để tuning. Nếu miss, review ERP data quality. |
| 3 | **SOP Query** | Nhân viên hỏi quy trình → AI tra cứu RAG → trả lời theo SOP | Khi liên quan đến quyết định tài chính | AI nhả link SOP gốc. Nếu sai, escalate lên manager. |
| 4 | **Stock Transfer Suggestion** | Khi stockout warning, AI gợi ý điều chuyển | Manager approve trước khi thực hiện | Nếu suggest không tối ưu, manager reject + ghi reason. |

### 3 Tactic tăng adoption

| Tactic | Nhắm vào rào cản nào? | Áp dụng cho workflow nào? | Người phụ trách |
|--------|----------------------|---------------------------|-----------------|
| **Zero-Change Workflow** — Tích hợp Zalo | Ability | Tất cả | Tech Lead |
| **Human-in-Loop Confirmation** — Nút "Xác nhận đã đọc" | Reinforcement + Desire | Workflow 2 | Ops Lead |
| **QA Feedback Loop** — Dashboard + feedback | Reinforcement + Knowledge | Tất cả | QA Lead |

---

## Part B — ROI Dashboard

### B.1 Metric toàn Product

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | % eligible staff actively using AI | 0% (chưa deploy) | >70% sau 3 tháng | Zalo Mini App log | Product Owner | Adoption cao nhưng không đo quality | Thêm quality metrics |
| **Engagement** | Median response time | N/A | < 3 giây | API log (Helicone) | Tech Lead | Response nhanh nhưng trả lời sai | Thêm accuracy metric |
| **Trust** | CSAT overall | N/A | > 4.0/5.0 | Post-interaction survey | CX Lead | Average CSAT che mất complex queries | Tách CSAT theo complexity |
| **Value** | $ Inventory saved | 0 | Giảm 5% stockout loss | ERP + Finance | Finance BP | Có thể do factor khác | Baseline cần regression control |

### B.2 Metric theo Workflow

#### Workflow 1 — Inventory Query

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | % users tra cứu thành công | 0% | > 85% | Zalo/ERP log | Product Owner | Success cao nhưng không biết đúng/sai | Thêm accuracy check |
| **Engagement** | Query volume per user per week | 0 | > 5 queries/user/week | Zalo log | Ops Lead | Volume cao nhưng không chứng minh value | Thêm task completion |
| **Productivity** | Time saved vs Excel | 5 phút/query | Giảm 60% | User feedback survey | Product Owner | Nhanh hơn nhưng không chính xác | Ghép với accuracy |
| **Quality** | Accuracy rate | N/A | > 95% | QA sampling (weekly 50) | QA Lead | Không đo → AI hallucinate mà không biết | BẮT BUỘC QA sampling |
| **Trust** | CSAT by query type | N/A | Simple: >4.2, Complex: >3.5 | Post-query survey | CX Lead | Average che complex | Tách theo complexity |
| **Value** | $ Cost saved | 0 | 80% thời gian báo cáo giảm | Time tracking + Finance | Finance BP | Không baseline | Baseline trước |

#### Workflow 2 — End-of-Shift Alert

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | Alert acknowledgment rate | 0% | > 90% trong 30 min | Zalo message log | Ops Lead | Acknowledged nhưng không action | Thêm action metric |
| **Engagement** | # actionable alerts per shift | N/A | Tăng 20% | ERP inventory log | Product Owner | Nhiều alert hơn có thể false alarm tăng | Monitor false positive |
| **Productivity** | Time to identify stock-out | 30 phút/scan manual | < 5 phút | User feedback | Ops Lead | Nhanh hơn nhưng miss real issues | Thêm detection accuracy |
| **Quality** | Alert precision | N/A | > 85% | QA verification | QA Lead | Thấp → nhân viên ignore | BẮT BUỘC monitor |
| **Quality** | False positive rate | N/A | < 15% | QA verification | QA Lead | Alert fatigue | Tune threshold |
| **Trust** | CSAT với alert | N/A | > 4.0/5.0 | Post-shift survey | CX Lead | Alert fatigue hidden | Separate CSAT |

#### Workflow 3 — SOP Query

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | SOP query volume | 0 | > 3 queries/user/week | Zalo log | Product Owner | Volume thấp | Improve RAG + UX |
| **Quality** | Answer accuracy | N/A | > 90% | QA sampling (weekly) | QA Lead | AI bịa SOP sai | BẮT BUỘC QA sampling |
| **Quality** | Escalation rate | N/A | < 20% | Ticket system | Ops Lead | RAG không đủ tốt | Improve RAG |
| **Trust** | CSAT for SOP answers | N/A | > 4.0/5.0 | Post-query survey | CX Lead | Nhân viên bỏ qua AI | Feedback loop |
| **Value** | $ Loss prevented | Baseline: avg loss | Giảm 30% loss | Finance + incident | Finance BP | Không track | Log incident |

#### Workflow 4 — Stock Transfer Suggestion

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | Suggestion acceptance rate | 0% | > 60% | Transfer approval log | Ops Lead | Accept mà AI sai | Monitor quality |
| **Productivity** | Time stock-out → transfer | 2 giờ | < 30 phút | ERP + Transfer log | Ops Lead | Transfer nhầm | Add verification |
| **Quality** | Suggestion accuracy | N/A | > 80% | QA post-audit | QA Lead | AI suggest sai mà không biết | BẮT BUỘC QA audit |
| **Value** | $ Inventory optimized | 0 | Giảm 5% carrying cost | Finance + ERP | Finance BP | Không baseline | Establish baseline |

---

## Part C — Dashboard Mock

```
+------------------------------------------+    +------------------------------------------+
| PRODUCT HEALTH                           |    | WORKFLOW 1: Inventory Query             |
| Active Users: 75% (Target: 70%) OK       |    | Query Success: 88% (Target: 85%) OK     |
| Avg Response Time: 2.1s (Target: <3s)   |    | Accuracy Rate: 92% (Target: 95%) CHUA OK |
| CSAT Overall: 4.1/5 (Target: >4.0) OK    |    | Time Saved: 65% (Target: 60%) OK        |
| Status: GREEN                            |    | Status: AMBER                            |
| Action: Review AI accuracy if red        |    | Action: Increase QA + retrain            |
+------------------------------------------+    +------------------------------------------+

+------------------------------------------+    +------------------------------------------+
| WORKFLOW 2: End-of-Shift Alert           |    | WORKFLOW 3: SOP Query                    |
| Ack Rate: 92% (Target: 90%) OK           |    | Query Volume: 4.2/user/wk OK            |
| Precision: 87% (Target: 85%) OK         |    | Accuracy: 91% (Target: 90%) OK          |
| False Positive: 12% (Target: <15%) OK    |    | Escalation Rate: 18% (Target: <20%) OK  |
| Status: GREEN                            |    | CSAT: 4.3/5 OK                          |
| Action: Tune threshold if red            |    | Status: GREEN                            |
+------------------------------------------+    +------------------------------------------+

+------------------------------------------+    +------------------------------------------+
| WORKFLOW 4: Stock Transfer               |    | QUALITY & TRUST                         |
| Acceptance Rate: 55% (Target: 60%) CHUA  |    | QA Accuracy: 91% OK                     |
| Avg Time: 35min (Target: <30min) CHUA    |    | CSAT Simple: 4.4/5 OK                   |
| Suggestion Accuracy: 78% (Target: 80%)   |    | CSAT Complex: 3.8/5 CHUA OK             |
| Status: RED                               |    | Status: AMBER                            |
| Action: Review AI + add human verify     |    | Action: Improve complex query quality   |
+------------------------------------------+    +------------------------------------------+

+------------------------------------------+
| DECISION MEMO                            |
| Recommendation: CONTINUE with GUARDRAILS |
| Strongest: Workflow 2 Alert Precision   |
| (87%) - AI detect stock-out đúng       |
|                                       |
| Changes after red-team:                 |
| 1. CSAT: average -> by complexity      |
| 2. Added Suggestion Accuracy (78%)    |
|                                       |
| Before Scale:                           |
| 1. Improve Workflow 4 accuracy (>85%)  |
| 2. Establish baseline đầy đủ          |
| 3. Complex trust >3.5 before expand   |
+------------------------------------------+
```

---

## Part D — Decision Memo

### Decision Memo — AI Logistics Commander

**1. Tôi khuyến nghị: CONTINUE with GUARDRAILS**

Sản phẩm có signal tốt ở Workflow 1, 2, 3. Workflow 4 còn yếu, cần cải thiện trước khi scale.

---

**2. Metric mạnh nhất để bảo vệ quyết định:**

**Workflow 2 Alert Precision (87%)** — vì:
- Đo trực tiếp chất lượng AI: detect đúng stock-out thật
- Có action outcome: nhân viên acknowledged >90%
- Gắn với business value: tránh stockout = giảm 5% doanh thu thất thoát

---

**3. Metric hoặc giả định đã sửa sau red-team:**

**Thay đổi 1:**
- **V1:** CSAT Overall = 4.1/5
- **V2:** CSAT by complexity = Simple: 4.4/5, Complex: 3.8/5
- **Vì sao:** Average che mất vấn đề ở complex queries.

**Thay đổi 2:**
- **V1:** "Transfer acceptance rate" = 55%
- **V2:** Thêm "Suggestion accuracy" = 78%
- **Vì sao:** Acceptance cao chưa chắc AI đúng.

---

**4. Trước khi scale, phải:**

1. Cải thiện Workflow 4 accuracy lên >85%
2. Establish baseline đầy đủ trước khi mở rộng
3. Complex query trust phải đạt >3.5/5 trước khi scale