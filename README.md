# PO Problem-Solving Toolkit

Bộ công cụ cá nhân để giải một vấn đề product cùng AI: từ một yêu cầu mơ hồ, một metric xấu đi, hay một đề xuất của stakeholder, tới quyết định có số liệu và một trang trình bày gọn.

## Dùng nhanh
Đưa AI đọc playbook trước. AI giải trọn đề như một PO và đưa ra quyết định; mình kiểm số, phản biện, rồi yêu cầu trang trình bày và brief để present:
> Đọc cách tôi làm việc trước: https://raw.githubusercontent.com/buubuu203/ts-ai-test-skills/main/playbook.md

## Vòng lặp
```
ROOT CAUSE  →  SOLUTION  →  IMPLEMENTATION & MEASUREMENT  →  MONITOR & ITERATE

AI giải trọn  →  PO kiểm số, phản biện, chốt  →  trang HTML  →  brief để present
```

## Các file
| File | Nội dung |
|---|---|
| `playbook.md` | File duy nhất AI cần đọc: vai PO, cách ra quyết định, khung trả lời, bẫy suy luận, kiểm số, trình bày, brief |
| `00-mindset.md` | 5 nguyên tắc làm việc với AI và core PO rules |
| `01-root-cause.md` | Tách triệu chứng khỏi nguyên nhân, kèm câu phản biện |
| `02-solution.md` | Option, trade-off, quyết định, kèm câu phản biện |
| `03-implementation-measurement.md` | Rollout, leading/lagging, guardrail, eval cho model, kèm câu phản biện |
| `04-monitor-iterate.md` | Ngưỡng rollback/iterate/scale, tín hiệu sai, kèm câu phản biện |
| `05-output-ui-kit.md` | Component trình bày và lỗi trình bày hay gặp |
| `templates/decision-template.html` | Trang chẩn đoán / đề xuất, chỉ sửa object `DOC` |
| `templates/prd-template.html` | Trang PRD cho feature mới, chỉ sửa object `DOC` |
| `examples/tang-han-muc.html` | Ví dụ output đạt chuẩn: phản hồi một đề xuất tăng hạn mức |

## Output contract — bắt AI trình bày theo khuôn này
AI mặc định ra báo cáo dài, các mục nặng như nhau, kết luận nằm cuối. Người đọc sẽ không đọc hết. 

1. **Tiêu đề là 1 câu kết luận**, tối đa 15 từ, không phải câu hỏi. Tiêu đề chart/bảng tối đa 8 từ.
2. **Khối BLUF ngay dưới tiêu đề**, 3–4 dòng: Kết luận · Bằng chứng chính (có số) · Làm ngay.
3. **Tối đa 2 chart, và có hình minh hoạ.** Mỗi chart trả lời 1 câu, tiêu đề chart là kết luận của chính nó. Giải pháp đổi UI thì có mockup trước/sau; rollout vẽ bằng timeline; thí nghiệm vẽ bằng flow.
4. **Giả thuyết phải xếp hạng**, mỗi cái 1 dòng: bằng chứng · kiểm bằng gì · khả năng. Gộp các giả thuyết yếu, không cho mỗi cái 1 card.
5. **Bước tiếp theo** sắp từ rẻ đến đắt, mỗi bước có luật rẽ nhánh: "nếu A → …, nếu B → …".
6. **1 dòng guardrail.** Ví dụ ở lending: không đánh đổi NPL.
7. **Số liệu gốc và giả định** để trong phần thu gọn ở cuối.
8. **Wording chuẩn product:** viết tiếng Việt kèm thuật ngữ PM bằng English (acceptance rate, approval rate, drop-off, root cause, guardrail, next step). Không dùng ẩn dụ hay từ dịch máy ("lực", "cú hích"), không dùng từ lóng ("rớt", "lỡ"). Định nghĩa metric một lần rồi dùng nhất quán.
9. **Tự kiểm suy luận và kiểm số:** mọi con số có cách tính; trước khi chốt, bắt AI tính lại từ dữ liệu gốc. Kiểm thêm: có kết luận nào dựa vào so sánh mà thiếu baseline không? Ví dụ: "nhóm A vẫn 88% nên loại ma sát" là sai nếu không biết nhóm A trước đây là bao nhiêu.
10. **Mỗi ý nằm đúng 1 chỗ, tối đa 6 section.** Trước khi gửi, rà theo mục 5 của `05-output-ui-kit.md` (lỗi trình bày hay gặp).

Output dạng HTML dùng template có sẵn, chỉ sửa object `DOC`: chẩn đoán / đề xuất dùng `templates/decision-template.html`, feature mới dùng `templates/prd-template.html`. Danh sách component ở `05-output-ui-kit.md`. Ví dụ đạt chuẩn: `examples/tang-han-muc.html` (có mockup, timeline, flow).
