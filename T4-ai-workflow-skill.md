# Skill T4 — Biến 1 task lặp lại thành AI workflow tái sử dụng

**Khi nào dùng:** đề bài hỏi trực tiếp "kể 1 ví dụ bạn dùng AI biến việc lặp lại thành workflow" — JD nhấn mạnh dạng này nhiều nhất ("turn repetitive tasks into reusable AI workflows that make you faster").

**Judgment LM muốn thấy:** bạn nghĩ ở mức "workflow tái sử dụng" (template có placeholder, chạy lại được nhiều lần), không phải "trả lời 1 lần cho xong".

## Quy trình 2 bước

### Bước 1 — Ép AI thiết kế template có placeholder rõ
```
Prompt: "Thiết kế prompt template có placeholder rõ cho [task lặp lại — điền cụ thể],
input thay đổi/output cố định format, để tôi tái sử dụng được nhiều lần
không phải viết lại từ đầu."
```

### Bước 2 — Chứng minh bằng case thật, không bịa case mới tại chỗ
Nếu bị hỏi ví dụ cụ thể, kể thẳng 1 trong 2 case đã làm thật:

**Case A — Health-check tool (Jira → Teams):** tự động hoá theo dõi tiến độ sprint hàng tuần, giảm từ 10 phút thủ công xuống gần như 0, nhưng chủ động giữ bước "bấm gửi" cho con người.

**Case B — Social-listening digest:** chuyển 1 luồng thông tin real-time ngắt quãng liên tục thành 1 luồng batch định kỳ có chủ đích — giảm context-switching mà không giảm chất lượng thông tin.

(Chi tiết đầy đủ 2 case này nằm ở tab "2 AI Workflow" trong tài liệu chuẩn bị phỏng vấn — thuộc lòng trước khi vào phòng test.)

## Câu nói kèm theo (điểm chung cần nhấn mạnh)
"Cả 2 lần em đều phân định rõ phần nào giao hẳn cho tự động hoá (thu thập, phân loại, tổng hợp) và phần nào giữ lại cho con người quyết định (thời điểm gửi, review trước khi gửi ra ngoài) — đây là judgment, không phải tự động hoá mù quáng."

## Lỗi cần tránh
- Bịa ví dụ mới ngay tại chỗ thay vì dùng case thật đã chuẩn bị — dễ lộ thiếu chi tiết khi LM hỏi sâu.
- Mô tả workflow như 1 script chạy 1 lần, không có placeholder/khả năng tái sử dụng.
- Không nói về phần "giữ lại cho con người" — để LM nghĩ bạn tự động hoá mù quáng, không có judgment.
