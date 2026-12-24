# 01 — Root Cause: vấn đề thật là gì, do đâu?

**PO rule neo bước này:** Problem & evidence TRƯỚC solution. First-principles: coi đề bài là triệu chứng, không phải vấn đề.

## Cách làm thường gặp và cách nên làm
- Thường gặp: được yêu cầu làm X thì làm X. Nhận brief làm vấn đề.
- Nên làm: tách *triệu chứng* khỏi *nguyên nhân*, và tự hỏi "X có phải đòn bẩy đúng cho pain này không, hay chỉ là giải pháp đầu tiên ai đó nghĩ ra."

## Câu phản biện mang theo
Dùng sau khi AI đã giải, để kiểm phần nguyên nhân:
- "Đây là nguyên nhân gốc hay chỉ là cơ chế? Vì sao nó xảy ra **bây giờ**?"
- "Giả thuyết này giải thích được bao nhiêu % mức thay đổi? Phần còn lại do đâu?"
- "Kết luận này so với baseline nào? Nhóm đối chứng là ai?"
- "Dữ liệu này có chỉ đến từ một nhóm đã được chọn (đã duyệt, đã phản hồi khảo sát) không?"

## Sau khi AI trả lời: giữ, sửa, bỏ
- Giữ: hypothesis chính [X], lý do [evidence], cách xác nhận [data] trước khi commit.
- Bỏ: hypothesis chỉ mô tả lại triệu chứng, không giải thích vì sao.
- Thiếu dữ liệu để chọn: ghi rõ đây là giả định đang giữ và cách validate. Không viết như thể đã chắc chắn.

## Bẫy suy luận AI hay mắc — soi lại trước khi nhận
- **Loại giả thuyết khi thiếu baseline.** "Nhóm tốt nhất vẫn nhận 88% nên không phải ma sát" chỉ đúng khi biết trước đây nhóm đó là bao nhiêu. Thiếu baseline thì đánh dấu "chưa loại được".
- **Nhầm cơ chế với nguyên nhân gốc.** "Duyệt thấp hơn số xin" mới là cơ chế. Câu hỏi gốc là vì sao nhóm đó phình ra.
- **Không lượng hoá phần giải thích được.** Luôn hỏi: giả thuyết này giải thích bao nhiêu % mức giảm? Phần còn lại là manh mối cho giả thuyết thứ hai.

Prompt soi lại: *"Kiểm lại: có kết luận nào dựa trên so sánh mà thiếu baseline không? Mỗi giả thuyết giải thích được bao nhiêu % mức giảm?"*

## Lưu ý domain lending (nếu đề rơi vào fintech)
Một "triệu chứng" bên growth có thể có nguyên nhân bên risk: conversion giảm có thể do underwriting siết lại CÓ CHỦ ĐÍCH. Đừng "sửa funnel" nếu nguyên nhân thật là một kiểm soát rủi ro cố ý — hỏi lại approval rate / NPL theo segment trước.

## Bản rút gọn
Kiểm phần nguyên nhân AI đưa: có tách triệu chứng khỏi nguyên nhân không, mỗi giả thuyết có số và cách kiểm không, có thiếu baseline không. Giữ, sửa hoặc bỏ từng giả thuyết, có lý do.
