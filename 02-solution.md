# 02 — Solution: làm gì, và vì sao chọn cái đó?

**PO rule neo bước này:** PO sở hữu What & Why; Developers sở hữu How. Mọi option phải trace về 1 Product Goal.

## Cách làm thường gặp và cách nên làm
- Thường gặp: hỏi AI "nên làm gì?" → nhận 1 đáp án → nộp.
- Nên làm: để AI đề xuất quyết định kèm 2–3 option và trade-off, rồi **phản biện và chốt**. AI đề xuất, PO chịu trách nhiệm quyết định cuối. Đổi ít nhất 1 điểm khi có lý do.

## Câu phản biện mang theo
Dùng để kiểm quyết định AI đưa ra:
- "Option bị loại sẽ thắng trong điều kiện nào?"
- "Nếu bắt buộc giữ target của stakeholder thì chọn gì, và mất gì?"
- "Quyết định này đảo ngược được không? Nếu sai thì mất bao lâu và bao nhiêu tiền mới biết?"
- "Em đổi quyết định: chọn [X] thay vì [Y] vì [lý do]. Cập nhật lại số và cách đo."

Tuỳ loại đề:
- **Nếu là feature** → mini-PRD cho option đã chọn: Problem & evidence · liên kết Product Goal · Outcome + success measure (leading+lagging) · Scope/Non-scope · Business rules · Risks/Open decisions · AC dạng Given-When-Then.
- **Nếu là ưu tiên nhiều lựa chọn** → rank theo **Value (EBM, risk-adjusted) – Effort (dev chấm, không phải bạn đoán) – Timeline (cost of delay)**, không dùng impact×effort tĩnh.

## Sau khi AI trả lời: giữ, sửa, bỏ
- Ghi quyết định: chọn [A] thay vì [B] vì [đảo ngược dễ hơn / đẩy đúng Product Goal], trade-off chấp nhận [T], điều kiện để xem lại [B].
- Yêu cầu lệch Goal: từ chối bằng trade-off ("làm cái này nghĩa là hoãn [Y] đang phục vụ Goal"), kèm hướng khác.
- AC: phải đo được hành vi, không mô tả cách implement.
- Option có đổi màn hình: mô tả 4–6 phần tử của màn trước và sau, đánh dấu phần mới. Phần này dùng cho `mockup` khi trình bày.

## Lưu ý domain lending
Ở bước chọn option, bất kỳ con số growth nào (conversion, approval rate) phải đặt cạnh rủi ro danh mục (NPL): 1 option tăng conversion nhưng kéo NPL lên không tự động được xếp cao — dùng risk-adjusted return làm thước đo Value cuối.

## Bản rút gọn
AI đề xuất quyết định kèm 2–3 option (đạt bao nhiêu so với target / trade-off / đảo ngược được không). PO phản biện, đổi chỗ cần đổi, chốt kèm lý do. Feature → mini-PRD (Problem, Outcome+measure, Scope/Non-scope, Rules, Risks, AC Given-When-Then). Nhiều lựa chọn → Value(EBM, risk-adjusted)–Effort–Timeline.
