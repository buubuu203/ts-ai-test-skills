# 02 — Solution: làm gì, và vì sao chọn cái đó?

**PO rule neo bước này:** PO sở hữu What & Why; Developers sở hữu How. Mọi option phải trace về 1 Product Goal.

## Khác biệt so với thí sinh trung bình
- Trung bình: hỏi AI "nên làm gì?" → nhận 1 đáp án → nộp.
- Bạn: nói rõ outcome + ràng buộc, bắt AI sinh 2-3 options, rồi TỰ chọn kèm trade-off. Quyết định là của bạn, không giao cho AI.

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

## Sau khi AI trả lời — nói ra tiếng
- "Em chọn option [A] thay vì [B] vì nó đảo ngược dễ hơn và đẩy đúng Product Goal [G], chấp nhận trade-off [T]."
- Nếu đề yêu cầu một thứ lệch Goal: nói "không" bằng trade-off — "Làm cái này nghĩa là hoãn [Y] đang phục vụ Goal, nên em đề xuất [cách khác]."
- Giữ/sửa AC: kiểm tra AC có đo được hành vi không, có đang mô tả cách implement không (dấu hiệu PO yếu).

## Skill rút ra ở bước này (repo `product-domain`)
- Solution là feature → `write-spec` (chuẩn PRD đầy đủ của bạn — dùng thay cho mini-PRD ở trên khi có thời gian).
- Cần so sánh nhiều hướng / bảo vệ 1 quyết định → `product-proposal-page`.
- Cần chẻ thành ticket giao được → `user-story-splitting-cake`.
- Đề đụng API/tích hợp partner → `api-design-principles`.

## Lưu ý domain lending
Ở bước chọn option, bất kỳ con số growth nào (conversion, approval rate) phải đặt cạnh rủi ro danh mục (NPL): 1 option tăng conversion nhưng kéo NPL lên không tự động được xếp cao — dùng risk-adjusted return làm thước đo Value cuối.

## Bản thuộc lòng
Bắt AI sinh 2-3 options (mỗi cái: ý tưởng / phục vụ Goal nào / trade-off / reversibility), tự chọn + nêu lý do. Feature → mini-PRD (Problem, Outcome+measure, Scope/Non-scope, Rules, Risks, AC Given-When-Then). Nhiều lựa chọn → Value(EBM, risk-adjusted)–Effort–Timeline.
