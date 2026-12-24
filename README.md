# AI Problem-Solving Skill — dùng cho bất kỳ bài test AI live nào (PO/PM)

Skill tổng quát, domain-agnostic. Dùng khi người chấm đưa 1 vấn đề bất kỳ (feature mới, pain point, bug, data anomaly, yêu cầu mơ hồ...) và yêu cầu giải quyết bằng AI, trực tiếp, không được setup trước.

**Mục tiêu không phải "giải xong đề" — mà là nổi bật so với các thí sinh khác.** Ai cũng bắt AI ra được output đẹp trong 30 phút. Cái tách bạn ra là **tư duy PO lộ ra qua cách bạn điều khiển và phản biện AI**. Đọc `00-mindset.md` trước — đó là phần quan trọng nhất.

## 1 vòng lặp, áp được vào mọi đề

```
ROOT CAUSE  →  SOLUTION  →  IMPLEMENTATION & MEASUREMENT  →  MONITOR & ITERATE
  (vì sao)      (làm gì &        (làm thế nào,                    (sau đó thì sao,
                 vì sao chọn)      đo bằng gì, guardrail nào)        khi nào đổi hướng)
```

## Bắt đầu từ đây
- **Người thi:** đọc `RUNBOOK.md` (timeline 30 phút, lệnh cần gõ, câu cần nói) và `06-present-defend.md` (trình bày, trả lời câu hỏi).
- **AI:** chỉ cần 1 link. Prompt đầu tiên:
  > Đọc https://raw.githubusercontent.com/buubuu203/ts-ai-test-skills/main/START.md

  Sau đó gõ lệnh ngắn: `Bước 1` · `Bước 2` · `Bước 3` · `Bước 4` · `Xuất HTML` · `Rà lại` · `Phản biện`.

Các file 00–05 là bản giải thích chi tiết từng bước, dùng để học trước. Không cần nạp hết trong phòng test.

## Các file

| File | Trả lời câu hỏi | Core PO rule neo bên dưới |
|---|---|---|
| `00-mindset.md` | Làm sao để KHÁC thí sinh còn lại? | Toàn bộ core PO rules + 5 hành vi tạo khác biệt |
| `01-root-cause.md` | Vấn đề thật là gì, do đâu? | Problem & evidence trước solution; first-principles |
| `02-solution.md` | Làm gì, vì sao chọn cái đó? | PO sở hữu What/Why, dev sở hữu How; trace về Product Goal |
| `03-implementation-measurement.md` | Triển khai sao, đo thành công bằng gì? | Outcome > output; AC đo được; guardrail metric |
| `04-monitor-iterate.md` | Sau launch thì sao, khi nào đổi hướng? | Empiricism: inspect → adapt; quyết định không bất biến |
| `05-output-ui-kit.md` | Trình bày output HTML thế nào cho chuẩn? | Component theo loại nội dung, BLUF, open decisions gom 1 chỗ |
| `06-present-defend.md` | Trình bày 3 phút và trả lời câu hỏi xoáy thế nào? | Nói kết luận trước; "chưa biết → kiểm bằng gì → đổi quyết định ra sao" |
| `START.md` | (cho AI) Quy trình, lệnh ngắn, output contract trong 1 file | Toàn bộ các file trên, rút gọn |
| `RUNBOOK.md` | (cho người thi) 30 phút làm gì, gõ gì, nói gì | — |
| `templates/decision-template.html` | Template HTML cho bài chẩn đoán / đề xuất | Chỉ sửa object `DOC` |
| `templates/prd-template.html` | Template HTML cho bài feature mới cần spec | Chỉ sửa object `DOC` |

## Tích hợp bộ skill sẵn có của bạn (repo `product-domain`)
Vòng lặp trên là bộ khung tư duy. Khi 1 bước cần output chuyên sâu, **rút skill sẵn có của bạn ra làm công cụ** — trỏ Claude vào raw link:
`https://raw.githubusercontent.com/buubuu203/product-domain/main/skills/<tên-skill>/SKILL.md`

| Bước cần gì | Skill rút ra |
|---|---|
| Nền tư duy PO (neo toàn bộ) | `pspo-product-owner-mindset` |
| Solution là feature → viết PRD/spec | `write-spec` |
| So sánh nhiều hướng / pitch 1 quyết định | `product-proposal-page` |
| Chẻ giải pháp thành ticket giao được | `user-story-splitting-cake` |
| Đề đụng thiết kế API/tích hợp | `api-design-principles` |
| Cần thông báo/căn chỉnh stakeholder | `stakeholder-communication` |

Prompt mẫu dùng 2 repo cùng lúc:
> "Đọc khung giải quyết ở https://raw.githubusercontent.com/buubuu203/ts-ai-test-skills/main/02-solution.md và chuẩn viết spec ở https://raw.githubusercontent.com/buubuu203/product-domain/main/skills/write-spec/SKILL.md — rồi áp vào bài: [đề]."

## Output contract — bắt AI trình bày theo khuôn này
AI mặc định ra báo cáo dài, các mục nặng như nhau, kết luận nằm cuối. Người chấm sẽ không đọc hết. Thêm câu này vào prompt: *"Trình bày theo Output contract trong README"*.

1. **Tiêu đề là câu kết luận**, không phải câu hỏi.
2. **Khối BLUF ngay dưới tiêu đề**, 3–4 dòng: Kết luận · Bằng chứng chính (có số) · Làm ngay.
3. **Tối đa 2 chart.** Mỗi chart trả lời 1 câu, tiêu đề chart là kết luận của chính nó.
4. **Giả thuyết phải xếp hạng**, mỗi cái 1 dòng: bằng chứng · kiểm bằng gì · khả năng. Gộp các giả thuyết yếu, không cho mỗi cái 1 card.
5. **Bước tiếp theo** sắp từ rẻ đến đắt, mỗi bước có luật rẽ nhánh: "nếu A → …, nếu B → …".
6. **1 dòng guardrail.** Ví dụ ở lending: không đánh đổi NPL.
7. **Số liệu gốc và giả định** để trong phần thu gọn ở cuối.
8. **Wording chuẩn product:** viết tiếng Việt kèm thuật ngữ PM bằng English (acceptance rate, approval rate, drop-off, root cause, guardrail, next step). Không dùng ẩn dụ hay từ dịch máy ("lực", "cú hích"), không dùng từ lóng ("rớt", "lỡ"). Định nghĩa metric một lần rồi dùng nhất quán.
9. **Tự kiểm suy luận:** có kết luận nào dựa vào so sánh mà thiếu baseline không? Ví dụ: "nhóm A vẫn 88% nên loại ma sát" là sai nếu không biết nhóm A trước đây là bao nhiêu.
10. **Mỗi ý nằm đúng 1 chỗ, tối đa 6 section.** Trước khi gửi, rà theo mục 5 của `05-output-ui-kit.md` (lỗi trình bày hay gặp).

Output dạng HTML dùng template có sẵn, chỉ sửa object `DOC`: chẩn đoán / đề xuất dùng `templates/decision-template.html`, feature mới dùng `templates/prd-template.html`. Danh sách component ở `05-output-ui-kit.md`. Ví dụ đạt chuẩn: `examples/chan-doan-giai-ngan.html`.

## 6 nguyên tắc neo mọi bước (đây là cái người chấm thực sự nhìn)
1. **Vấn đề trước giải pháp.** Những phút đầu để đào "vì sao", không để "làm gì". Coi đề bài là triệu chứng, không phải vấn đề.
2. **Sở hữu quyết định, không giao cho AI.** Bạn nói outcome + ràng buộc, bắt AI sinh options, rồi BẠN chọn + nêu trade-off. Hỏi AI "nên làm gì?" rồi nhận nguyên văn = mất điểm nặng nhất.
3. **Đo bằng outcome, không bằng output.** Thành công = hành vi user / chỉ số business + 1 guardrail, định nghĩa TRƯỚC khi build. Không dừng ở "ship xong feature".
4. **Judgment phải lộ ra.** Sau mỗi output của AI, nói thành tiếng: giữ gì, sửa gì, bỏ gì, vì sao. Đây là tín hiệu "hiểu thật" rõ nhất.
5. **Khép vòng + để lại thứ tái sử dụng.** Luôn có bước Monitor; luôn để lại 1 prompt/template chạy lại được lần sau — đúng ý JD "reusable workflow".
6. **Mọi item trace về Product Goal.** Nếu 1 việc không gắn được với mục tiêu sản phẩm, mặc định là chưa làm — kể cả khi nghe hấp dẫn.
