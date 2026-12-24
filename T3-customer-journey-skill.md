# Skill T3 — Map customer journey / channel integration flow với lending partner

**Khi nào dùng:** đề bài yêu cầu vẽ/mô tả luồng khách hàng hoặc luồng tích hợp với ngân hàng/lending partner.

**Judgment LM muốn thấy:** JD dùng đúng chữ "most people miss edge cases" — nên phần ăn điểm không phải vẽ journey đẹp, mà là tự đào ra bước rủi ro cao nhất.

## Quy trình 2 bước

### Bước 1 — Ép AI map theo đúng 4 trường mỗi bước
```
Prompt: "Vẽ customer journey cho [flow với lending partner — điền cụ thể,
vd: khách xin duyệt khoản vay qua app đối tác, engine Trusting Social chấm điểm],
mỗi bước ghi rõ: actor / data trao đổi / decision logic / 1 edge case."
```

### Bước 2 — Tự đánh giá, không nhận nguyên văn
```
Prompt: "Tự đánh giá: bước nào nếu lỗi sẽ khiến khách bị từ chối oan,
hoặc ngân hàng đối tác bị duyệt nhầm rủi ro — đánh dấu rõ bước đó."
```

## Câu nói kèm theo
"Bước [X] là bước rủi ro cao nhất vì nó quyết định dựa trên data chưa đối soát đầy đủ (vd: dùng score cũ trong khi hồ sơ đã update) — đây là chỗ nếu sai, hậu quả không đối xứng: từ chối oan 1 khách chỉ mất 1 khách hàng, nhưng duyệt nhầm rủi ro cao ảnh hưởng cả danh mục."

## Lỗi cần tránh
- Vẽ journey chỉ có action, thiếu decision logic (vd bỏ qua "nếu score < X thì sao") — AI mặc định làm vậy nếu không ép rõ.
- Không tự đánh dấu bước rủi ro cao nhất — để journey trông đều nhau, LM sẽ hỏi lại và bạn bị động.
- Dùng ngôn ngữ UX thuần ("khách thấy màn hình...") mà thiếu ngôn ngữ risk ("hệ thống approve/decline dựa trên...").
