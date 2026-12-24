# AI Workflow Skills — Trusting Social PO Test Prep

Bộ skill cá nhân dùng cho bài test AI 30 phút (live, Claude chưa setup gì) khi phỏng vấn Product Owner tại Trusting Social.

**Cách dùng khi vào phòng test:** dán link raw của file tương ứng (hoặc link thư mục này) vào prompt đầu tiên, ví dụ:

> "Đọc framework ở đây trước khi làm: https://raw.githubusercontent.com/buubuu203/ts-ai-test-skills/main/T1-prd-skill.md — sau đó áp dụng vào bài: [đề bài LM đưa]."

Nếu môi trường test chặn fetch ngoài, dùng bản rút gọn đã thuộc lòng (xem tab "Bài test AI" trong file chuẩn bị phỏng vấn) — nội dung giống hệt, chỉ khác là gõ tay thay vì AI tự đọc.

## 4 skill, theo đúng 4 dạng đề khả năng cao nhất

| File | Dạng đề | Ý chính |
|---|---|---|
| `T1-prd-skill.md` | Viết PRD/user stories cho feature mơ hồ | Ép AI hỏi lại giả định trước khi viết; brief đủ Role+Context+Constraint; tự thêm edge case thật |
| `T2-prioritization-skill.md` | Phân tích funnel/data → rank initiative | Hypothesis trước khi rank; rank theo Value(EBM, risk-adjusted)–Effort–Timeline, không dùng impact×effort tĩnh |
| `T3-customer-journey-skill.md` | Map customer journey/channel integration | Actor/Data/Decision-logic/Edge-case mỗi bước; tự đánh dấu bước rủi ro cao nhất |
| `T4-ai-workflow-skill.md` | Biến task lặp lại thành AI workflow tái sử dụng | Template hoá với placeholder rõ; chứng minh bằng case thật, không bịa case mới |

## Nguyên tắc chung cho cả 4 dạng (LM sẽ chấm cái này, không chấm output đẹp)

1. **Đừng xin output ngay.** Luôn có 1 lượt hỏi lại/liệt kê giả định trước khi sinh nội dung đầy đủ — đây là tín hiệu "judgment" rõ nhất với một LM xuất thân Data Analyst/Risk.
2. **Luôn nói ra bạn giữ gì, sửa gì, vì sao** sau khi AI trả lời — không đọc nguyên văn output.
3. **Brief đủ 3 phần:** Role (vai trò đang đóng) + Context (business cụ thể) + Constraint (ràng buộc thật, không chung chung).
4. **Luôn nối về lending/risk** khi có data — đừng chỉ nhìn 1 chỉ số đơn lẻ (conversion mà bỏ qua NPL là lỗi điển hình).
5. **Cuối cùng, nói rõ phần nào tái sử dụng được** cho lần sau — đây chính là câu JD dùng: "turn repetitive tasks into reusable AI workflows."
