# Reflection — Day 23

**Học viên:** Phạm Đan Kha | **Mã số:** 2A202600253
**Ngày:** 2026-05-11

---

## Một metric hoặc giả định tôi sẽ sửa

Trước buổi học, tôi nghĩ rằng đo "số lần nhân viên hỏi AI" là đủ để đánh giá adoption. Sau buổi học và làm case study, tôi nhận ra đây là một **measurement trap** phổ biến.

**Giả định cũ của tôi:**
> "Nhân viên dùng AI nhiều = AI có giá trị"

**Sau red-team, tôi sẽ sửa thành:**
> "AI có giá trị = nhân viên dùng AI nhiều + AI trả lời đúng + nhân viên tin tưởng + công việc nhanh hơn hoặc ít lỗi hơn"

Cụ thể, tôi sẽ thay **"Query Volume"** (số lần hỏi AI) bằng **"Task Completion Rate"** (tỷ lệ query dẫn đến task hoàn thành).

Ví dụ với AI Logistics Commander: một nhân viên hỏi AI "tồn kho SKU X ở chi nhánh Y?" — query volume tăng. Nhưng nếu nhân viên hỏi xong rồi vẫn phải mở Excel kiểm tra lại vì không tin AI → task chưa completion. Task Completion Rate sẽ thấp, cho thấy vấn đề trust thật sự.

Metric mới này gắn với outcome thật (work được hoàn thành không?), không chỉ activity (có hỏi không?). Nó buộc chúng ta đo cả quality và trust, không chỉ usage.

---

**Total: ~180 words**