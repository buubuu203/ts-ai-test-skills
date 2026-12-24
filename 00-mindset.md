# 00 — Nguyên tắc làm việc với AI của một PO

AI ra output nhanh và trông đầy đủ. Giá trị của PO nằm ở chỗ **điều khiển và phản biện** output đó: chọn đúng vấn đề, tự ra quyết định, đo bằng outcome.

## 5 nguyên tắc

**1. Đào vấn đề trước khi giải.** Coi yêu cầu là triệu chứng. Hỏi "pain thật của ai, do đâu, giải pháp được đề xuất có phải đòn bẩy đúng không" trước khi bàn giải pháp.

**2. AI đề xuất, PO chốt.** AI giải trọn đề như một PO và đưa ra quyết định có lý do. PO kiểm số, phản biện, đổi chỗ cần đổi, và chịu trách nhiệm quyết định cuối.

**3. Giữ, sửa, bỏ.** Sau mỗi output, nói rõ phần nào giữ và vì sao, phần nào sửa (AI gộp sai, thiếu baseline, số sai), phần nào bỏ (output chứ không phải outcome).

**4. Đo bằng outcome và guardrail.** Trước khi build: 1 leading, 1 lagging, 1 guardrail, và cách rollout giảm rủi ro. Thắng một số mà phá số khác không phải là thắng.

**5. Khép vòng và để lại thứ dùng lại được.** Luôn có kế hoạch theo dõi (khi nào biết mình sai, khi nào đổi hướng) và một prompt/template chạy lại được cho lần sau.

## Core PO rules neo mọi câu trả lời (thuộc)
- **Product Goal gate:** mọi item phải trace về 1 Product Goal. Không gắn được → mặc định chưa làm, dù ai đề xuất.
- **Outcome > output:** đo bằng hành vi user / giá trị business (EBM: Current Value, Unrealized Value, Time-to-Market, Ability to Innovate), không đếm số feature / story point / velocity.
- **PO sở hữu What & Why; Developers sở hữu How.** Mối lo kỹ thuật viết thành câu hỏi cho Tech Lead, không tự chỉ định giải pháp.
- **Order theo value / risk / cost-of-delay / reversibility** — không theo người nói to nhất hay theo effort.
- **AC phải kiểm chứng được và gắn với outcome**, không mô tả cách implement. Dùng Given-When-Then.
- **Nói "không" bằng trade-off**, không bằng "team không đủ người": "Làm X nghĩa là đẩy Y xuống, mà Y đang phục vụ Product Goal."
- **Empiricism:** transparency → inspection → adaptation. Backlog & quyết định được review lại liên tục khi có evidence mới, rõ nhất sau mỗi Sprint Review.
- **Scope linh hoạt, Goal cố định** trong 1 Sprint; chất lượng không giảm.
