# Product ROI Dashboard — AI Logistics Commander

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253
**Nhóm:** Phạm Đan Kha & Kilo
**Product:** AI Logistics Commander — Hệ điều hành Trí tuệ cho Kho vận FMCG
**Version:** v2 (sau red-team)
**Date:** 2026-05-11

---

## Part A — Adoption Context

### Thông tin Product

| Trường | Nội dung |
|--------|----------|
| **Product** | AI Logistics Commander — Intelligence Layer cho hệ thống ERP/WMS chuỗi FMCG |
| **Người dùng chính** | Nhân viên kho (inventory staff), quản lý kho (warehouse manager), nhân viên bán hàng |
| **Bối cảnh sử dụng** | Nhân viên cần tra cứu tồn kho nhanh, nhận alert khi hàng dưới Safety Stock, tra cứu SOP xử lý hàng hỏng/cận date |
| **Mục tiêu kinh doanh** | Giảm 5% doanh thu thất thoát do stockout, giải phóng 80% thời gian làm báo cáo thủ công |

### Rào cản ADKAR chính

| Rào cản | Mô tả |
|---------|-------|
| **Awareness** | Nhân viên có biết AI giúp được gì cho họ không? (Chiến dịch communicate rõ lợi ích) |
| **Desire** | Nhân viên có MUỐN dùng AI không? (Đặc biệt: sợ AI bịa số liệu làm họ phải đền tiền) |
| **Knowledge** | Nhân viên có BIẾT cách dùng đúng không? (Training trên Zalo, not phức tạp) |
| **Ability** | Nhân viên có THỂ dùng được không? (Cần tích hợp Zalo - công cụ đã dùng hàng ngày) |
| **Reinforcement** | Có gì thúc đẩy tiếp tục dùng? (Dashboard theo dõi, QA feedback loop) |

### 4 Workflow chính

| # | Workflow | AI làm gì? | Con người kiểm tra ở đâu? | Khi AI sai thì xử lý thế nào? |
|---|----------|------------|---------------------------|-------------------------------|
| 1 | **Inventory Query** | Nhân viên hỏi "tồn kho SKU X ở chi nhánh Y?" → AI truy vấn ERP qua Text-to-SQL → trả lời < 3 giây | Khi có dispute (số liệu AI vs thực tế khác nhau), khi khách hàng khiếu nại | AI nhả link ERP để đối chiến. Ghi log error. QA sample hằng tuần. |
| 2 | **End-of-Shift Alert** | AI tự động detect hàng dưới Safety Stock mỗi cuối ca → gửi Zalo notification | Manager xác nhận alert có đúng không, có cần điều chuyển không | Nếu alert sai (false alarm), ghi lại để tuning threshold. Nếu alert miss (không detect được), review ERP data quality. |
| 3 | **SOP Query** | Nhân viên hỏi "xử lý hàng cận date thế nào?" → AI tra cứu RAG → trả lời theo SOP nội bộ | Khi liên quan đến quyết định tài chính (hủy hàng, hoàn tiền), khi có dispute | AI nhả link SOP gốc. Nếu AI sai quy trình, escalate lên manager + ghi vào QA log để retrain RAG. |
| 4 | **Stock Transfer Suggestion** | Khi stockout warning, AI gợi ý điều chuyển từ chi nhánh có tồn kho cao | Manager approve transfer trước khi thực hiện | Nếu suggested transfer không tối ưu, manager reject + ghi reason. AI học từ feedback. |

### 3 Tactic tăng adoption

| Tactic | Nhắm vào rào cản nào? | Áp dụng cho workflow nào? | Người phụ trách |
|--------|----------------------|---------------------------|-----------------|
| **Zero-Change Workflow** — Tích hợp trực tiếp vào Zalo (công cụ nhân viên đã dùng hàng ngày) | Ability | Tất cả 4 workflows | Tech Lead (tích hợp Zalo Mini App) |
| **Human-in-Loop Confirmation** — Nút "Xác nhận đã đọc" trên Zalo Alert, tạo commitment + audit trail | Reinforcement + Desire (giảm sợ sai đền tiền) | Workflow 2 (End-of-Shift Alert) | Ops Lead (theo dõi acknowledgment rate) |
| **QA Feedback Loop** — Dashboard theo dõi AI accuracy, nhân viên feedback khi AI sai | Reinforcement + Knowledge | Tất cả 4 workflows | QA Lead (weekly review + retrain) |

---

## Part B — ROI Dashboard

### B.1 Metric toàn Product

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | % eligible staff actively using AI | 0% (chưa deploy) | >70% active users sau 3 tháng | Zalo Mini App log | Product Owner | Adoption cao nhưng không đo quality → vẫn có thể dùng sai | Thêm quality metrics bên dưới |
| **Engagement** | Median response time | N/A | < 3 giây | API log (Helicone) | Tech Lead | Response nhanh nhưng trả lời sai | Thêm accuracy metric |
| **Trust** | CSAT overall | N/A | > 4.0/5.0 | Post-interaction survey | CX Lead | Average CSAT che mất complex queries có CSAT thấp | Tách CSAT theo query complexity |
| **Value** | $ Inventory saved (tránh stockout) | 0 | Giảm 5% stockout-related loss | ERP + Finance system | Finance BP | Tiết kiệm được tiền nhưng có thể do factor khác | Baseline cần có regression control |

### B.2 Metric theo Workflow

#### Workflow 1 — Inventory Query

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | % users tra cứu thành công | 0% | > 85% success rate | Zalo/ERP log | Product Owner | Success rate cao nhưng không biết đúng/sai | Thêm accuracy check |
| **Engagement** | Query volume per user per week | 0 | > 5 queries/user/week | Zalo Mini App log | Ops Lead | Volume cao nhưng không chứng minh value | Thêm task completion metric |
| **Productivity** | Time saved vs Excel manual lookup | Baseline: 5 phút/query | Giảm 60% → < 2 phút/query | User feedback survey | Product Owner | Nhanh hơn nhưng có thể không chính xác | Ghép với accuracy metric |
| **Quality** | Accuracy rate (AI answer vs ERP source of truth) | N/A | > 95% accuracy | QA sampling (weekly 50 random queries) | QA Lead | Không đo this → AI có thể hallucinate mà không biết | BẮT BUỘC thêm QA sampling |
| **Trust** | CSAT by query type (simple/complex) | N/A | Simple: >4.2, Complex: >3.5 | Post-query survey | CX Lead | Average CSAT 4.0 che complex queries có 2.5 | Tách theo query complexity |
| **Value** | $ Cost saved (giờ công admin) | 0 | 80% thời gian báo cáo được giảm | Time tracking survey + Finance | Finance BP | Cost saved không đo được nếu không baseline | Baseline cần measure trước |

#### Workflow 2 — End-of-Shift Alert

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | Alert acknowledgment rate | 0% | > 90% acknowledged within 30 min | Zalo message log | Ops Lead | Acknowledged nhưng không action | Thêm action completion metric |
| **Engagement** | # actionable alerts per shift | N/A (baseline) | Tăng 20% actionable alerts detection | ERP inventory log | Product Owner | Nhiều alert hơn có thể là false alarm tăng | Monitor false positive rate |
| **Productivity** | Time to identify stock-out issue | Baseline: 30 phút/scan manual | < 5 phút (AI detect + alert) | User feedback | Ops Lead | Nhanh hơn nhưng miss real issues | Thêm detection accuracy |
| **Quality** | Alert precision (true positive rate) | N/A | > 85% precision | QA verification | QA Lead | Precision thấp → nhân viên ignore alerts | BẮT BUỘC monitor precision |
| **Quality** | False positive rate | N/A | < 15% | QA verification | QA Lead | False alarm cao → alert fatigue | Tuning Safety Stock threshold |
| **Trust** | CSAT với alert frequency & relevance | N/A | > 4.0/5.0 | Post-shift survey | CX Lead | CSAT tổng cao nhưng alert fatigue hidden | Separate CSAT for frequency vs relevance |

#### Workflow 3 — SOP Query

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | SOP query volume | 0 | > 3 queries/user/week | Zalo log | Product Owner | Volume thấp → nhân viên không trust AI | Improve RAG quality + UX |
| **Quality** | Answer accuracy (AI answer vs SOP document) | N/A | > 90% accurate | QA sampling (weekly) | QA Lead | Không đo → AI có thể bịa SOP sai | BẮT BUỘC QA sampling |
| **Quality** | Escalation rate (query escalated to manager) | N/A | < 20% escalated | Ticket system | Ops Lead | Escalation cao → RAG không đủ tốt | Improve RAG + add more SOPs |
| **Trust** | CSAT for SOP answers | N/A | > 4.0/5.0 | Post-query survey | CX Lead | Trust thấp → nhân viên bỏ qua AI | Feedback loop + retrain |
| **Value** | $ Loss prevented (tránh xử lý sai hàng) | Baseline: avg loss/hàng hỏng | Giảm 30% loss from SOP errors | Finance + incident report | Finance BP | Loss prevented không measure được nếu không track | Log every SOP-related incident |

#### Workflow 4 — Stock Transfer Suggestion

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix |
|-------|--------|----------|--------|-------------|-------|---------------|-----|
| **Activation** | Suggestion acceptance rate | 0% | > 60% accepted by manager | Transfer approval log | Ops Lead | Acceptance cao nhưng không check nếu AI sai mà vẫn accept | Monitor acceptance + quality |
| **Productivity** | Time từ stock-out warning → transfer initiated | Baseline: 2 giờ | < 30 phút | ERP + Transfer log | Ops Lead | Nhanh hơn nhưng có thể transfer nhầm | Add verification step |
| **Quality** | Suggestion accuracy (% transfer đúng tối ưu) | N/A | > 80% accurate | QA post-audit | QA Lead | Không đo → AI suggest sai mà không biết | BẮT BUỘC QA post-audit |
| **Value** | $ Inventory optimized (tránh overstock + stockout) | 0 | Giảm 5% inventory carrying cost | Finance + ERP | Finance BP | Value không đo được nếu không có baseline | Establish baseline before launch |

---

## Part C — Dashboard Mock

```
┌─────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────┐
│ PRODUCT HEALTH — AI Logistics Commander             │ │ WORKFLOW 1: Inventory Query                        │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │ │ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│ Active Users: 75% (Target: 70%) ✅                  │ │ Query Success: 88% (Target: 85%) ✅                │
│ Avg Response Time: 2.1s (Target: <3s) ✅            │ │ Accuracy Rate: 92% (Target: 95%) ⚠️               │
│ CSAT Overall: 4.1/5 (Target: >4.0) ✅               │ │ Time Saved: 65% reduction (Target: 60%) ✅         │
│ $ Inventory Saved: 12M VND/mo                       │ │                                                     │
│ Status: GREEN                                        │ │ Status: AMBER — Need QA improvement                 │
│ Action if red: Review AI accuracy + engage users    │ │ Action if red: Increase QA sampling + retrain      │
└─────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────┐
│ WORKFLOW 2: End-of-Shift Alert                      │ │ WORKFLOW 3: SOP Query                              │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │ │ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│ Alert Ack Rate: 92% (Target: 90%) ✅               │ │ SOP Query Volume: 4.2/user/wk (Target: >3) ✅      │
│ Precision: 87% (Target: 85%) ✅                    │ │ Answer Accuracy: 91% (Target: 90%) ✅              │
│ False Positive: 12% (Target: <15%) ✅              │ │ Escalation Rate: 18% (Target: <20%) ✅            │
│ Alert Fatigue: LOW ✅                               │ │ CSAT: 4.3/5 (Target: >4.0) ✅                     │
│ Status: GREEN                                       │ │ Status: GREEN                                       │
│ Action if red: Tune Safety Stock threshold          │ │ Action if red: Expand SOP coverage + retrain RAG   │
└─────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────┐
│ WORKFLOW 4: Stock Transfer Suggestion              │ │ QUALITY & TRUST SIGNAL                             │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │ │ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│ Acceptance Rate: 55% (Target: 60%) ⚠️              │ │ QA Accuracy (overall): 91% (Target: >90%) ✅       │
│ Avg Time to Transfer: 35min (Target: <30min) ⚠️   │ │ CSAT by Complexity:                               │
│ Suggestion Accuracy: 78% (Target: 80%) ⚠️          │ │   - Simple queries: 4.4/5 ✅                       │
│                                                     │ │   - Complex queries: 3.8/5 ⚠️                     │
│ Status: RED — Below targets                         │ │ Trust Score: 4.0/5 ✅                             │
│ Action if red: Review AI logic + add human verify   │ │ Status: AMBER — Complex queries need improvement   │
└─────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ DECISION MEMO — Continue / Pivot / Kill             │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
│ Recommendation: CONTINUE with GUARDRAILS ⚠️          │
│                                                      │
│ Strongest Metric: Workflow 2 Alert Precision (87%)   │
│   → AI detect stock-out reliably, nhân viên tin     │
│                                                      │
│ Metric changed after red-team:                       │
│   V1: CSAT Overall = single number                  │
│   V2: CSAT by complexity = Simple 4.4, Complex 3.8   │
│   → Tách ra vì average che mất vấn đề complex      │
│                                                      │
│ Metric changed after red-team (2):                   │
│   V1: "Transfer acceptance rate" = 55%              │
│   V2: "Suggestion accuracy" = 78% + "Acceptance"    │
│   → Đo cả AI đúng không, không chỉ người ta accept  │
│                                                      │
│ Before Scale:                                        │
│   1. Improve Workflow 4 AI accuracy (currently 78%) │
│   2. Baseline CSAT by complexity PHẢI có trước      │
│   3. Complex query trust must reach >3.5 before     │
│      expanding to more warehouses                    │
└─────────────────────────────────────────────────────┘
```

---

## Part D — Decision Memo

### Decision Memo — AI Logistics Commander

**1. Nhóm khuyến nghị: CONTINUE with GUARDRAILS**

Sản phẩm có signal tốt ở Workflow 1, 2, 3. Workflow 4 (Stock Transfer) còn yếu, cần cải thiện trước khi scale.

---

**2. Metric mạnh nhất để bảo vệ quyết định là:**

**Workflow 2 Alert Precision (87%)** — vì:
- Đo trực tiếp chất lượng AI: detect đúng stock-out thật, không false alarm quá nhiều
- Có action outcome: nhân viên acknowledged >90%, cho thấy trust
- Gắn với business value: tránh stockout = giảm 5% doanh thu thất thoát

Metric này chứng minh được AI LÀM ĐÚNG VIỆC, không chỉ "được dùng".

---

**3. Metric hoặc giả định nhóm đã sửa sau red-team:**

**Thay đổi 1:**
- **V1:** CSAT Overall = 4.1/5 (một con số duy nhất)
- **V2:** CSAT by complexity = Simple: 4.4/5, Complex: 3.8/5
- **Vì sao tốt hơn:** Average CSAT che mất vấn đề ở complex queries. Tách ra mới thấy complex queries có trust thấp hơn → cần improve trước khi scale.

**Thay đổi 2:**
- **V1:** "Transfer acceptance rate" = 55%
- **V2:** Thêm "Suggestion accuracy" = 78%
- **Vì sao tốt hơn:** Acceptance rate cao chưa chắc AI đúng. Có thể nhân viên accept mà AI sai. Đo cả accuracy mới đánh giá đúng AI quality.

---

**4. Trước khi scale, nhóm phải:**

1. **Cải thiện Workflow 4 AI accuracy** lên >85% (hiện tại 78%)
   - Thêm more training data cho stock transfer use case
   - Thêm human verification step trước khi execute transfer

2. **Establish baseline đầy đủ** cho mọi metric trước khi mở rộng
   - Baseline CSAT by complexity tại 1 warehouse trước
   - Baseline stockout rate, inventory accuracy, report time

3. **Complex query trust phải đạt >3.5/5** trước khi scale sang warehouse khác
   - Đặt threshold rõ: không scale nếu complex CSAT < 3.5
   - Đây là "kill condition" cho việc mở rộng