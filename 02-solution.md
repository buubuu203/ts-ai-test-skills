# 02 — Solution: làm gì, và vì sao chọn cái đó?

**PO rule neo bước này:** PO sở hữu What & Why; Developers sở hữu How. Mọi option phải trace về 1 Product Goal.

## Cách làm thường gặp và cách nên làm
- Thường gặp: hỏi AI "nên làm gì?" → nhận 1 đáp án → nộp.
- Nên làm: nói rõ outcome + ràng buộc, bắt AI sinh 2-3 options, rồi TỰ chọn kèm trade-off. Quyết định là của bạn, không giao cho AI.

## Prompt mang theo
```
"Đóng vai thought partner. Đề xuất 2-3 option giải quyết [nguyên nhân gốc đã chốt].
Mỗi option ghi: ý tưởng cốt lõi, nó phục vụ Product Goal/outcome nào,
trade-off chính, và mức độ đảo ngược (dễ/khó undo).
Đừng recommend — em sẽ tự chọn."
```
Sau khi chọn, tuỳ loại đề:
- **Nếu là feature** → xin mini-PRD cho option đã chọn: Problem & evidence · liên kết Product Goal · Outcome + success measure (leading+lagging) · Scope/Non-scope · Business rules · Risks/Open decisions · AC dạng Given-When-Then.
- **Nếu là ưu tiên nhiều lựa chọn** → rank theo **Value (EBM, risk-adjusted) – Effort (dev chấm, không phải bạn đoán) – Timeline (cost of delay)**, không dùng impact×effort tĩnh.

## Sau khi AI trả lời: giữ, sửa, bỏ
- Ghi quyết định: chọn [A] thay vì [B] vì [đảo ngược dễ hơn / đẩy đúng Product Goal], trade-off chấp nhận [T], điều kiện để xem lại [B].
- Yêu cầu lệch Goal: từ chối bằng trade-off ("làm cái này nghĩa là hoãn [Y] đang phục vụ Goal"), kèm hướng khác.
- AC: phải đo được hành vi, không mô tả cách implement.
- Option có đổi màn hình: mô tả 4–6 phần tử của màn trước và sau, đánh dấu phần mới. Phần này dùng cho `mockup` khi trình bày.

## Lưu ý domain lending
Ở bước chọn option, bất kỳ con số growth nào (conversion, approval rate) phải đặt cạnh rủi ro danh mục (NPL): 1 option tăng conversion nhưng kéo NPL lên không tự động được xếp cao — dùng risk-adjusted return làm thước đo Value cuối.

## Bản rút gọn
Bắt AI sinh 2-3 options (mỗi cái: ý tưởng / phục vụ Goal nào / trade-off / reversibility), tự chọn + nêu lý do. Feature → mini-PRD (Problem, Outcome+measure, Scope/Non-scope, Rules, Risks, AC Given-When-Then). Nhiều lựa chọn → Value(EBM, risk-adjusted)–Effort–Timeline.
