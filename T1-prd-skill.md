# Skill T1 — Viết PRD/user stories cho 1 feature mơ hồ

**Khi nào dùng:** đề bài đưa 1 feature request mơ hồ (1-2 câu, thiếu scope/business rule) và yêu cầu viết PRD hoặc user stories.

**Judgment LM muốn thấy:** bạn không nhảy thẳng vào viết — bạn ép AI (và chính mình) làm rõ giả định trước, rồi mới brief đủ để sinh nội dung, rồi tự sửa bằng kinh nghiệm thật.

## Quy trình 4 bước (10-20-5-5 phút cho bài 30 phút)

### Bước 1 — Viết 1 câu problem statement bằng lời bạn, TRƯỚC khi mở AI
Không để AI tự đoán vấn đề. Ví dụ: "Khách vay muốn tất toán sớm nhưng không biết phí tất toán tính thế nào trước khi bấm xác nhận."

### Bước 2 — Ép AI liệt kê giả định, không xin PRD ngay
```
Prompt: "Trước khi viết PRD, liệt kê giúp tôi:
(1) các giả định đang đặt ra về scope/user/business rule,
(2) câu hỏi cần làm rõ trước khi viết PRD đầy đủ.
Đừng viết PRD ngay."
```
Đây là bước quan trọng nhất để lộ judgment — một PO giỏi không để AI bịa giả định mà không soi lại.

### Bước 3 — Brief đủ Role + Context + Constraint, xin PRD đầy đủ
```
Prompt: "Viết PRD đầy đủ, vai trò Product Owner lending,
context: [điền context thật — vd: sản phẩm cash loan, partner bank X],
ràng buộc: [điền constraint thật — vd: không đổi lại LOS, chỉ sửa UI+business rule].
Cấu trúc: Problem & evidence, liên kết Product Goal, Outcome/success measure
(leading + lagging), Scope/non-scope, Business rules, Risks/open decisions,
Acceptance Criteria dạng Given-When-Then."
```

### Bước 4 — Tự sửa bằng edge case thật, không nhận nguyên văn
```
Prompt: "Thêm 3 edge case tôi biết hay gặp ở lending:
duplicate disbursement request, timeout khi callback từ bank,
race condition giữa 2 request duyệt cùng lúc. Sửa AC cho khớp."
```

## Sau khi AI trả lời — nói ra thành tiếng (LM đang nghe phần này, không phải PRD)
- "Em giữ phần X vì nó đúng với Product Goal, nhưng sửa phần Y vì AI gộp 2 business rule làm 1, dễ gây hiểu nhầm khi dev đọc."
- "Phần giả định ở bước 2 — có 1 giả định sai (AI nghĩ user luôn có đủ limit), em sửa lại dựa trên thực tế TAD/MAD."
- Kết: "Phần template brief (Role+Context+Constraint) này em sẽ tái sử dụng cho mọi PRD mơ hồ sau này — chỉ cần đổi context/constraint."

## Lỗi cần tránh
- Xin PRD ngay từ câu đầu → mất điểm "judgment", LM nghĩ bạn chỉ copy-paste.
- Nhận AC do AI viết mà không kiểm tra có đo được outcome không (AC mô tả cách implement thay vì hành vi mong đợi là dấu hiệu PO yếu).
- Không nói thành tiếng lý do giữ/sửa — LM không đọc được suy nghĩ của bạn qua màn hình.
