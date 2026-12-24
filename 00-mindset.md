# 00 — Mindset: làm sao để KHÁC các thí sinh còn lại

Đọc file này trước. Đây là phần quyết định bạn vào top hay chỉ "pass".

## Điều người chấm thật sự đánh giá
Không phải "AI ra được gì" — AI ra output đẹp cho mọi thí sinh. Người chấm nhìn: **bạn có tư duy như một PO đang dùng AI làm đòn bẩy, hay chỉ là người copy-paste câu trả lời của AI.** Màn hình của bạn (prompt bạn gõ, cách bạn phản biện output) chính là bài thi, không phải sản phẩm cuối.

## 5 hành vi tách bạn khỏi phần còn lại

**1. Đào vấn đề trước khi giải (first-principles).**
Thí sinh trung bình: đọc "làm feature X" → bảo AI viết PRD cho X.
Bạn: coi đề là *triệu chứng*, hỏi "pain thật của ai, do đâu, X có phải đòn bẩy đúng không" trước khi chạm vào giải pháp. Dành những phút đầu cho việc này một cách có chủ đích.

**2. Sở hữu What & Why — giao How cho AI, không giao quyết định.**
Thí sinh trung bình: hỏi AI "nên làm gì?" rồi nhận nguyên văn.
Bạn: nói rõ outcome mong muốn + ràng buộc, bắt AI sinh 2-3 options, rồi TỰ chọn và nêu trade-off. AI là junior analyst bạn điều hướng, không phải oracle quyết hộ. (Đây đúng là anti-pattern "PO làm proxy / PO nhập Jira" — tránh bằng mọi giá.)

**3. Phản biện output ra tiếng — keep / cut / fix.**
Thí sinh trung bình: AI trả lời xong, đọc lại, nộp.
Bạn: sau mỗi output nói "em giữ phần này vì…, sửa phần này vì AI gộp 2 rule làm 1…, bỏ phần này vì nó là output chứ không phải outcome." Đây là tín hiệu "hiểu thật" mạnh nhất — nhất là với người chấm xuất thân Data/Risk.

**4. Đo bằng outcome + guardrail, không dừng ở "ship xong".**
Thí sinh trung bình: giải pháp → hết.
Bạn: định nghĩa trước 1 leading + 1 lagging metric, 1 guardrail (chỉ số KHÔNG được xấu đi), và cách rollout giảm rủi ro. Thắng 1 số mà phá số khác không phải thắng.

**5. Khép vòng + để lại thứ tái sử dụng.**
Thí sinh trung bình: trả lời 1 lần cho xong.
Bạn: luôn có bước Monitor (khi nào biết mình sai, khi nào đổi hướng) và để lại 1 prompt/template chạy lại được — đúng ý "turn tasks into reusable workflows".

## Core PO rules neo mọi câu trả lời (thuộc)
- **Product Goal gate:** mọi item phải trace về 1 Product Goal. Không gắn được → mặc định chưa làm, dù ai đề xuất.
- **Outcome > output:** đo bằng hành vi user / giá trị business (EBM: Current Value, Unrealized Value, Time-to-Market, Ability to Innovate), không đếm số feature / story point / velocity.
- **PO sở hữu What & Why; Developers sở hữu How.** Mối lo kỹ thuật viết thành câu hỏi cho Tech Lead, không tự chỉ định giải pháp.
- **Order theo value / risk / cost-of-delay / reversibility** — không theo người nói to nhất hay theo effort.
- **AC phải kiểm chứng được và gắn với outcome**, không mô tả cách implement. Dùng Given-When-Then.
- **Nói "không" bằng trade-off**, không bằng "team không đủ người": "Làm X nghĩa là đẩy Y xuống, mà Y đang phục vụ Product Goal."
- **Empiricism:** transparency → inspection → adaptation. Backlog & quyết định được review lại liên tục khi có evidence mới, rõ nhất sau mỗi Sprint Review.
- **Scope linh hoạt, Goal cố định** trong 1 Sprint; chất lượng không giảm.

## Skill rút ra ở bước này
`pspo-product-owner-mindset` (repo `product-domain`) — nền tư duy PO neo toàn bộ câu trả lời. Trong phòng test có thể trỏ Claude vào raw link của nó để giữ mọi output đúng chuẩn PO.

## Câu mở màn nên nói với người chấm (set tông ngay từ đầu)
"Trước khi em nhờ AI sinh gì, em muốn làm rõ vấn đề và outcome mong muốn đã — vì em coi AI là người làm cùng để em phản biện, không phải chỗ để em hỏi nên làm gì."
