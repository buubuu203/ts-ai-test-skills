# 05 — Output UI kit: trình bày output dạng HTML (PRD, chẩn đoán, đề xuất)

Rút từ một PRD mẫu đạt chuẩn. Chỉ giữ pattern trình bày, đã bỏ toàn bộ nội dung gốc. Dùng chung với Output contract trong README.

**Template dựng sẵn:** `templates/prd-template.html`. Mọi component ở mục 2 đã có sẵn. Chỉ cần sửa object `DOC` trong file: layout, TOC, sequence diagram, đếm open decisions và light/dark tự chạy. Section nào không dùng thì xoá.

**Prompt mang theo:** *"Đọc template ở https://raw.githubusercontent.com/buubuu203/ts-ai-test-skills/main/templates/prd-template.html. Giữ nguyên HTML và CSS, chỉ thay object DOC bằng nội dung bài này. Dùng bản rút gọn ở mục 4 của 05-output-ui-kit.md."*

## 1. Khung trang (mọi loại output)

| Phần | Làm gì | Vì sao |
|---|---|---|
| Header | Eyebrow loại tài liệu · chip `version · ngày · status` · title · subtitle 1 dòng | Đọc 3 giây là biết đây là gì, đang ở mức draft hay đã chốt |
| Chip phạm vi | Hàng chip ngay dưới title: `Phase 1 …` · `Phase 2 …` · `Ngoài phạm vi …` | Biết ngay làm gì, không làm gì, trước khi đọc chi tiết |
| **BLUF** | Ngay dưới header: TL;DR 1 câu · Phase 1 gồm gì · N open decisions cần chốt · ask cụ thể cho người đọc | PRD mẫu **thiếu phần này**, mở đầu bằng bối cảnh. Người đọc phải tự tổng hợp |
| Metadata grid | Owner · Reviewer · Status · Target release · Link nguồn | Chỉ dùng cho PRD thật. Trong bài test rút còn Owner · Status · Version |
| TOC | Dính bên trái, highlight mục đang đọc, nút "Mở tất cả". Trên mobile chuyển thành thanh chip cuộn ngang | Tài liệu dài vẫn định vị được |
| Changelog | Để trong `<details>`, mặc định đóng | Có lịch sử mà không chiếm chỗ |

## 2. Chọn component theo nội dung cần thể hiện

| Cần thể hiện | Component | Luật |
|---|---|---|
| Value cho từng bên | Bảng `Bên · Hôm nay · Sau khi có tính năng` | Mỗi bên 1 dòng, viết bằng outcome |
| Outcome | Bảng `ID (G1…) · Outcome · Metric · Baseline · Target · Owner` | Bắt buộc **≥1 dòng guardrail**. Ô "TBD" phải kèm owner và ngày chốt (PRD mẫu để Target toàn TBD, không có ai chịu trách nhiệm) |
| Luồng nhiều bên | Sequence diagram: mỗi actor 1 lane có màu riêng · badge mã bước (B1, B2…) · nhánh lỗi là khung đỏ nét đứt · lời gọi async là mũi tên chấm · có legend | Mỗi bước có mã để bảng rule và bảng trạng thái tham chiếu lại |
| Khác biệt giữa các nhóm user | Bảng so sánh theo từng bước, mỗi cột 1 nhóm. Ô "Giống nhau" để chữ nhạt | Chỉ viết chi tiết ở chỗ khác nhau |
| Scope | Bảng theo module: `số module · Xong khi (DoD) · Việc · Bên làm · Hiện trạng · Phase`. Phía trên có hàng pill đếm tổng theo hiện trạng | "Xong khi" viết bằng outcome. Từ vựng hiện trạng cố định: Làm mới / Có sẵn, cần chỉnh / Dùng lại / Chưa chốt |
| Trạng thái | State diagram, kèm bảng `Bước → trạng thái · Điều kiện phải đạt · Không đạt thì · Nguồn` | Luôn có cột "Không đạt thì" |
| Business rules | Bảng `ID (BR-xx) · Rule · Kết quả · Nguồn`, gom theo bước của luồng | Mỗi rule 1 dòng và có nguồn |
| Quy trình nền / async | Thẻ bước đánh số, viền trên màu theo actor, có mũi tên giữa các thẻ. Ngay dưới là 1 dòng "Khi lỗi: …" | Không để quy trình chỉ có happy path |
| Risks | Bảng `Risk · Impact · Mitigation · Owner` | Không dùng bullet tự do. PRD mẫu viết bullet nên vài risk thiếu Impact |
| Open decisions | Bảng `ID · Câu hỏi · Owner · Hạn chốt · Ảnh hưởng nếu trễ`. Số lượng hiện trên header và trong BLUF | PRD mẫu để "Tech xác nhận", "Chưa chốt", "TBU" rải rác khắp tài liệu. Gom hết về 1 chỗ |
| Chi tiết dài | `<details>` có nhãn "Xem chi tiết (N trường hợp)" | Nhãn luôn ghi số lượng để người đọc biết bên trong có gì |
| Nguồn | Footnote `[n]` dẫn về mục References có đánh số | Mọi con số và rule đều truy được nguồn |

## 3. Màu, chữ, responsive

- **Mỗi actor có 1 màu**, dùng nhất quán ở sequence diagram, bảng scope và thẻ quy trình. Tối đa 4 actor. Đây là điểm mạnh nhất của PRD mẫu: nhìn màu là biết việc thuộc bên nào.
- Status pill dùng từ vựng cố định. Màu đỏ chỉ dành cho lỗi và rủi ro.
- **Contrast:** chữ link và chữ accent phải đạt ≥ 4.5:1 so với nền. PRD mẫu dùng hồng `#ff37a5` trên nền trắng, chỉ khoảng 3.3:1. Nên dùng tông đậm hơn cho chữ, giữ tông sáng cho nền chip.
- Tên enum, API và field dùng monospace inline.
- Có toggle light/dark.
- **Mobile:** trang không được tràn ngang. Bảng rộng cuộn ngang bên trong khung riêng. Metadata grid giảm về 2 cột.

## 4. Bản rút gọn cho bài test 30 phút

**Chọn template trước:** bài chẩn đoán, đề xuất, phản hồi stakeholder dùng `templates/decision-template.html` (component: kpis, bars, hypotheses, options, steps, monitor, callout, outcomes, decisions, details). Bài feature mới dùng `templates/prd-template.html`. Cả hai cùng engine, component nào cũng dùng được ở cả hai file.

Với PRD:

Không làm hết. Thứ tự ưu tiên:
1. Header + chip phạm vi + **BLUF**
2. Outcome (có guardrail)
3. Một luồng chính: sequence diagram nếu có ≥3 bên, ngược lại dùng thẻ bước
4. Scope / Non-scope
5. Business rules hoặc AC (Given-When-Then)
6. Risks + Open decisions

Bỏ: metadata grid, changelog, References dài, panel mở UI theo từng bước.

## 5. Lỗi trình bày hay gặp: kiểm trước khi gửi

Rút từ các output thật bị chê "xấu". Mỗi dòng là một lỗi đã xảy ra.

| Lỗi | Hậu quả | Sửa |
|---|---|---|
| Cột số (`text-align:right; white-space:nowrap`) chứa cả câu hoặc nhiều metric | Bảng tràn ngang, cột chữ bị bóp còn 1 từ/dòng, cột cuối bị cắt | Mỗi ô số chỉ chứa 1 số. Ghi chú đưa sang cột riêng hoặc footnote |
| Một dòng guardrail nhồi 3 metric | Dòng cao 300px, không đọc được | Mỗi guardrail metric là 1 dòng riêng |
| Công thức tiếng Việt đặt trong `<code>` (font monospace) | Dấu tiếng Việt vỡ ("sô´ khoản") | Công thức viết chữ thường, chỉ dùng `<code>` cho tên field/event tiếng Anh |
| Mọi khối đều là card có viền | Không còn thứ bậc, trang thành "tường hộp" | Chỉ BLUF, chart và bảng có khung. Đoạn giải thích để chữ trơn |
| Một ý xuất hiện ở 3 chỗ (ví dụ: "vì sao chưa làm X" + "giữ/bỏ/sửa X" + dòng X trong bảng option) | Trang dài gấp đôi, người đọc thấy lặp | Mỗi ý nằm đúng 1 chỗ. Chỗ khác chỉ dẫn link |
| 3 giả thuyết cùng mức "Cao" | Xếp hạng không còn ý nghĩa | Tối đa 1 "Cao". Còn lại phải chọn thứ tự |
| Pill trong cột hẹp bị xuống dòng ("Trung / bình") | Trông lỗi | Pill có `white-space:nowrap`, cột đủ rộng |
| Một màu đỏ dùng cho 3 nghĩa (số xấu, guardrail, "chờ") | Người đọc không biết đỏ nghĩa là gì | Mỗi màu 1 nghĩa. Đỏ chỉ cho cảnh báo |
| Văn ngôi thứ nhất ("em chọn", "em chưa dám") trong tài liệu | Giống bài nói, không giống deliverable | Tài liệu viết trung tính ("Đề xuất: A + B"). Ngôi thứ nhất để dành cho lúc trình bày miệng |

**Ngân sách độ dài:** tối đa 6 section, khoảng 3.500px ở desktop. Vượt thì gộp hoặc đưa vào phần thu gọn.

**Prompt kiểm cuối:** *"Rà output theo mục 5 của 05-output-ui-kit.md. Liệt kê lỗi tìm thấy rồi sửa, không thêm nội dung mới."*

