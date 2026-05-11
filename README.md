# Day23-Track01-2A202600253 — AI Adoption Lab

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253
**Sản phẩm phân tích:** AI Logistics Commander — Intelligence Layer cho Kho vận FMCG

---

## Các file nộp bài

| File | Mô tả | Điểm |
|------|-------|------|
| `01-case-evidence-matrix.md` | Phân tích 3 case: Stripe (thành công), IBM Watson/MD Anderson (thất bại), Klarna (cảnh báo) | 15 |
| `02-case-comparison.md` | So sánh case + rút bài học cho dashboard | 15 |
| `03-product-roi-dashboard.md` | Product ROI Dashboard hoàn chỉnh (Parts A-D, v2 sau red-team) | 60 |
| `04-reflection.md` | Reflection về metric thay đổi: Query Volume → Task Completion Rate | 10 |

---

## Product: AI Logistics Commander

**Mô tả:** Intelligence Layer cắm phủ lên hệ thống ERP/WMS, giúp nhân viên kho tra cứu tồn kho bằng tiếng Việt, nhận alert Safety Stock qua Zalo, và tra cứu SOP tự động.

**4 Workflow chính:**
1. Inventory Query — Hỏi tồn kho bằng tiếng Việt
2. End-of-Shift Alert — Báo cáo Safety Stock tự động qua Zalo
3. SOP Query — Tra cứu quy trình xử lý hàng hỏng/cận date
4. Stock Transfer Suggestion — Gợi ý điều chuyển hàng giữa chi nhánh

**Rào cản ADKAR chính:** Knowledge/Ability (nhân viên sợ AI bịa số liệu, ngại học app mới)

**3 Tactics:** Zero-Change Workflow (Zalo), Human-in-Loop Confirmation, QA Feedback Loop

---

## Decision

**Khuyến nghị:** CONTINUE with GUARDRAILS

**Lý do:** Workflow 1, 2, 3 có signal tốt. Workflow 4 (Stock Transfer) cần cải thiện accuracy từ 78% lên >85% trước khi scale.

**Metric mạnh nhất:** Workflow 2 Alert Precision (87%) — đo trực tiếp AI detect stock-out đúng, không false alarm.

---

## Key Changes từ v1 → v2 (sau red-team)

1. **CSAT:** Từ single average → CSAT by complexity (Simple 4.4, Complex 3.8)
2. **Stock Transfer:** Thêm "Suggestion Accuracy" (78%) bên cạnh "Acceptance Rate" (55%)

---

**Ngày 23 — VinUni A20 — AI Thực Chiến**