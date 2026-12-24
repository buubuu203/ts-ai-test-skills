# RUNBOOK — 30 phút trong phòng test (dành cho người thi)

Chỉ cần nhớ **1 link**:
`https://raw.githubusercontent.com/buubuu203/ts-ai-test-skills/main/START.md`

Sau khi Claude đọc file này, các lệnh chỉ cần gõ ngắn: **Bước 1 · Bước 2 · Bước 3 · Bước 4 · Xuất HTML · Rà lại · Phản biện**. Phần ăn điểm là **câu bạn tự viết thêm sau mỗi lệnh** và **câu bạn nói ra miệng** sau mỗi output.

## Timeline

| Phút | Bạn gõ | Bạn nói với người chấm |
|---|---|---|
| 0–2 | `Đọc https://raw.githubusercontent.com/buubuu203/ts-ai-test-skills/main/START.md` | "Em nạp trước khung làm việc của em để AI đi đúng quy trình, phần quyết định em giữ." |
| 2–4 | Dán đề (tin nhắn riêng, sau khi Claude báo đã đọc). Claude sẽ tóm đề và liệt kê điểm chưa rõ, chưa phân tích. | Đọc to 1–2 câu hỏi làm rõ quan trọng nhất. Hỏi người chấm nếu được. Chốt: "Em hiểu Product Goal ở đây là …" |
| 4–11 | `Bước 1. Em nghi vấn đề thật là [X], không phải [metric trong đề], vì [lý do].` | **Keep / cut / fix:** "Em giữ H1 vì có bằng chứng … · Em hạ H3 vì thiếu baseline · Em sửa: đây là cơ chế, chưa phải nguyên nhân." |
| 11–16 | `Bước 2` → đọc bảng → `Em chọn [A + B] vì [lý do]. Chấp nhận trade-off [Y]. Option [C] mở lại khi [gate].` | Nói quyết định **trước khi** gõ. Đây là khoảnh khắc quan trọng nhất: bạn quyết, không phải AI. |
| 16–20 | `Bước 3. Guardrail em muốn giữ là [Z].` | "Leading để biết sớm, lagging để biết thật, guardrail để không thắng số này mà thua số khác." |
| 20–23 | `Bước 4` | "Nếu thấy tín hiệu [..] thì root cause em chọn là sai, em sẽ quay lại H2." |
| 23–27 | `Xuất HTML` | Trong lúc chờ: tóm tắt 3 câu kết luận cho người chấm. |
| 27–29 | `Rà lại` | "Em luôn rà output AI trước khi gửi: nó hay lặp ý và hay kết luận khi thiếu baseline." |
| 29–30 | `Prompt tái sử dụng` | Câu chốt: "Toàn bộ quy trình này em dùng lại được cho vấn đề khác, chỉ đổi input." |

Còn dư thời gian: gõ `Phản biện` để tự luyện trước phần Q&A.

## Nếu bị trễ giờ
Cắt theo thứ tự: bỏ `Rà lại` → gộp Bước 3 + 4 trong 1 lệnh (`Bước 3 và 4, gọn`) → bỏ `Xuất HTML`, trình bày ngay trong chat. **Không bao giờ bỏ phần bạn tự quyết ở Bước 2.**

## Nếu Claude không đọc được link
Gõ bản thuộc lòng này (khoảng 1 phút):
```
Làm từng bước, xong bước nào dừng chờ tôi. Ngắn, dùng bảng.
B1: tách triệu chứng/vấn đề thật, định lượng, giả thuyết xếp hạng (tối đa 1 mức Cao), kiểm chứng rẻ→đắt có if/else. Tự kiểm: thiếu baseline, selection bias, giải pháp chỉ làm đẹp metric.
B2: 2-3 option gồm đề xuất của stakeholder, trade-off, đảo ngược được không. Không recommend.
B3: rollout, 1 leading + 1 lagging + 1 guardrail, có baseline/target/owner.
B4: ngưỡng rollback/iterate/scale, tín hiệu root cause sai, open decisions có owner + hạn.
```

## 5 việc không được làm
1. Hỏi AI "nên làm gì?" rồi nhận nguyên văn.
2. Để AI tự chọn option ở Bước 2.
3. Đọc lại output của AI cho người chấm. Hãy nói kết luận bằng lời của mình.
4. Im lặng chờ AI chạy. Dùng lúc chờ để nói suy luận của mình.
5. Bỏ qua câu "em chưa biết…". Với người chấm nền Data/Risk, câu này cộng điểm.

Sau phần làm bài là phần trình bày và trả lời câu hỏi: xem `06-present-defend.md`.
