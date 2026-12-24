# Skill T2 — Phân tích funnel/data lending để ra initiative ưu tiên

**Khi nào dùng:** đề bài cho data (funnel, approval rate, NPL, conversion...) và yêu cầu đề xuất/ưu tiên initiative.

**Judgment LM muốn thấy:** bạn không rank theo impact×effort tĩnh, và bạn luôn đối chiếu bất kỳ con số growth nào với rủi ro danh mục — đây là khác biệt giữa PO lending và PO product thuần UX. LM xuất thân Risk Manager sẽ soi đúng chỗ này.

## Quy trình 2 bước

### Bước 1 — Ép AI liệt kê hypothesis TRƯỚC khi rank
```
Prompt: "Dựa trên data funnel/NPL này, đừng rank initiative ngay —
liệt kê các hypothesis khả dĩ giải thích pattern này trước."
```
Lý do: rank ngay từ data thô dễ nhảy vào "giải pháp" trước khi hiểu "nguyên nhân" — đúng anti-pattern PO hay mắc.

### Bước 2 — Rank theo đúng khung Value–Effort–Timeline, risk-adjusted cho lending
```
Prompt: "Giờ rank các hypothesis/initiative đó theo:
Value (dùng EBM — Current Value, Unrealized Value, Time-to-Market, Ability to Innovate;
risk-adjusted — đối chiếu với NPL/rủi ro danh mục, đừng chỉ nhìn conversion)
– Effort (Developers chấm, không phải PO đoán)
– Timeline (cost of delay, khác effort)
Không dùng impact×effort tĩnh. Giải thích logic xếp hạng."
```

## Câu nói kèm theo (bắt buộc, đây là chỗ thể hiện domain prep)
"Nếu đề chỉ cho conversion tăng mà không cho NPL, em sẽ hỏi lại NPL/approval rate trước khi kết luận initiative này tốt — 1 initiative tăng conversion nhưng kéo NPL tăng theo không tự động được xếp cao."

## Lỗi cần tránh
- Rank bằng impact×effort như công thức cố định — AI mặc định làm vậy nếu không được yêu cầu khác.
- Chỉ nhìn 1 chỉ số đơn lẻ (conversion) mà bỏ qua rủi ro danh mục (NPL, approval rate theo segment).
- Không hỏi lại hypothesis — nhảy thẳng vào kết luận từ data thô.
