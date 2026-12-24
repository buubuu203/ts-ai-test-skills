# 03 — Implementation & Measurement: triển khai sao, đo bằng gì?

**PO rule neo bước này:** Outcome > output. AC gắn với hành vi, không mô tả implement. Scope linh hoạt, Goal cố định.

## Khác biệt so với thí sinh trung bình
- Trung bình: giải pháp xong → "ship feature" → hết.
- Bạn: định nghĩa TRƯỚC khi build — rollout giảm rủi ro, metric đo thành công (leading+lagging), và 1 guardrail không được xấu đi. Thắng 1 số mà phá số khác không phải thắng.

## Prompt mang theo
```
"Cho giải pháp đã chọn, soạn giúp em:
(1) rollout theo pha để de-risk — ship gì trước, sau gate/điều kiện nào, cái gì đảo ngược được trước;
(2) metric thành công — 1 leading + 1 lagging, kèm target cụ thể;
(3) 1 guardrail metric BẮT BUỘC không được xấu đi.
Metric phải là outcome quan sát được của user/business, không phải số đếm output."
```

## Sau khi AI trả lời — nói ra tiếng
- "Leading metric em chọn [L] vì nó phản hồi sớm; lagging [G] để xác nhận giá trị thật. Nếu L tăng mà G không theo sau thì đó là tín hiệu sai."
- "Guardrail của em là [guardrail] — nếu cái này xấu đi thì dừng, dù metric chính có đẹp."
- Rollout: nêu rõ phần nào ship trước vì đảo ngược dễ, phần khó-undo để sau khi có evidence.

## Skill rút ra ở bước này (repo `product-domain`)
- AC + success measure chuẩn → phần Outcome/AC trong `write-spec`.
- Chẻ rollout thành các lát ship được, reversible trước → `user-story-splitting-cake`.
- Cần thông báo pilot/launch cho stakeholder → `stakeholder-communication`.

## Lưu ý domain lending
Guardrail kinh điển: ship để tăng conversion/approval → guardrail = NPL / chất lượng duyệt KHÔNG được xấu đi. Đây là chỗ thể hiện rõ nhất tư duy risk-adjusted mà người chấm (ex-Risk) muốn thấy.

## Bản thuộc lòng
Trước khi build định nghĩa: (1) rollout theo pha, reversible trước; (2) 1 leading + 1 lagging + target; (3) 1 guardrail không được xấu đi. Metric = outcome, không phải output. Lending: guardrail luôn có NPL.
