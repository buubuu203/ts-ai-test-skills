# 01 — Root Cause: vấn đề thật là gì, do đâu?

**PO rule neo bước này:** Problem & evidence TRƯỚC solution. First-principles: coi đề bài là triệu chứng, không phải vấn đề.

## Khác biệt so với thí sinh trung bình
- Trung bình: "Họ bảo làm X → em làm X." Nhận brief làm vấn đề.
- Bạn: tách *triệu chứng* khỏi *nguyên nhân*, và tự hỏi "X có phải đòn bẩy đúng cho pain này không, hay chỉ là giải pháp đầu tiên ai đó nghĩ ra."

## Prompt mang theo
```
"Trước khi đề xuất bất cứ gì, giúp em tách triệu chứng khỏi nguyên nhân gốc cho vấn đề này:
(1) triệu chứng đang quan sát được là gì,
(2) 3-5 hypothesis nguyên nhân gốc khả dĩ,
(3) với mỗi hypothesis, em cần data/bằng chứng gì để xác nhận.
Đừng đề xuất giải pháp vội."
```

## Sau khi AI trả lời — nói ra tiếng
- "Em đặt cược vào hypothesis [X] vì [evidence/logic], nhưng em sẽ xác nhận bằng [data cụ thể] trước khi commit."
- "Hypothesis [Y] AI nêu em loại, vì nó mô tả lại triệu chứng chứ không phải nguyên nhân."
- Nếu thiếu dữ liệu để chọn: nói rõ "đây là giả định em đang giữ, cần validate" — không giả vờ chắc chắn.

## Lưu ý domain lending (nếu đề rơi vào fintech)
Một "triệu chứng" bên growth có thể có nguyên nhân bên risk: conversion giảm có thể do underwriting siết lại CÓ CHỦ ĐÍCH. Đừng "sửa funnel" nếu nguyên nhân thật là một kiểm soát rủi ro cố ý — hỏi lại approval rate / NPL theo segment trước.

## Bản thuộc lòng (nếu fetch bị chặn)
Ép AI: liệt kê (1) triệu chứng, (2) 3-5 hypothesis nguyên nhân gốc, (3) data cần để xác nhận từng cái — chưa cho giải pháp. Rồi tự chọn hypothesis + nêu cách validate.
