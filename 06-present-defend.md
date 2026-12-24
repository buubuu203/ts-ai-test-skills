# 06 — Trình bày và bảo vệ quyết định (sau phần làm bài)

**Người nghe không chấm việc bạn biết domain sâu tới đâu. Họ chấm cách bạn suy nghĩ khi gặp domain lạ.**
Câu neo: *"Em không cần biết nhiều hơn anh/chị. Em cần biết mình chưa biết gì và kiểm nó bằng cách nào."*

## 1. Khung trình bày 3 phút
| Thời gian | Nội dung | Mẫu câu |
|---|---|---|
| 15s | Kết luận | "Em đề xuất [A + B], chưa làm [đề xuất của stakeholder] vì [1 lý do]." |
| 30s | Vấn đề thật | "[Metric trong đề] là triệu chứng. Thứ cần giảm là [metric gần giá trị thật], vì [lý do]." |
| 45s | Root cause, 3 con số | "Ba bằng chứng: [số 1], [số 2], [số 3]." |
| 45s | Quyết định và trade-off | "Em chọn [A + B] vì rẻ và đảo ngược được. Chấp nhận [trade-off]. [C] mở lại khi [gate]." |
| 30s | Đo lường | "Leading: [..]. Lagging: [..]. Guardrail: [..], chạm ngưỡng là dừng." |
| 15s | Điều chưa biết | "Em chưa có [baseline/dữ liệu X]. Em sẽ kiểm bằng [Y]. Nếu ra [Z] thì em đổi sang [W]." |

Không đọc lại màn hình. Nói kết luận trước, chi tiết khi được hỏi.

## 2. Khuôn trả lời khi không biết
> "Em chưa chắc về **X**. Em sẽ kiểm bằng **Y**. Nếu Y ra **Z** thì quyết định của em đổi thành **W**."

Khuôn này biến chỗ hổng kiến thức thành bằng chứng bạn làm việc theo empiricism. Không gật đầu với thuật ngữ mình không hiểu. Hỏi lại vẫn tốt hơn: "Ý anh/chị là roll rate theo cohort hay theo tháng?"

## 3. 8 câu hỏi xoáy hay gặp và hướng trả lời
| Câu hỏi | Hướng trả lời |
|---|---|
| "Sao em chắc đó là root cause?" | Không khẳng định chắc. Đây là giả thuyết có nhiều bằng chứng nhất. Nêu cách kiểm và kết quả nào sẽ làm em đổi hướng. |
| "Số liệu này có bị selection bias không?" | Thừa nhận có thể. Nêu cách kiểm soát: so trong cùng segment hoặc cohort, rồi A/B để đo tác động thật. |
| "Sao không làm theo đề xuất của [stakeholder]?" | Không bác bỏ. Nói nó giải quyết phần nào, không giải quyết phần nào, rủi ro gì, và điều kiện để làm (gate). |
| "Target này lấy từ đâu?" | Là đề xuất, chốt sau khi có baseline, có owner và hạn chốt. Không bịa benchmark. |
| "Nếu chỉ được làm 1 việc?" | Chọn 1, kèm lý do: rẻ nhất, nhanh nhất, đảo ngược được. Không trả lời "tùy". |
| "Nếu kết quả không như kỳ vọng?" | Đọc ngưỡng rollback / iterate đã đặt, và tín hiệu cho thấy root cause sai. |
| "Làm sao thuyết phục [stakeholder] chấp nhận?" | Đưa evidence và một thử nghiệm nhỏ có thời hạn, không tranh luận quan điểm. Giữ đường lui cho đề xuất của họ. |
| "AI làm phần nào, em làm phần nào?" | AI dựng khung, tính toán, soạn trình bày. Em chọn metric cần tối ưu, loại giả thuyết, chọn option, đặt guardrail, và sửa chỗ AI kết luận khi thiếu baseline. |

## 4. Không nên
- Nói "AI đề xuất là…". Hãy nói "em chọn…".
- Liệt kê option mà không chọn.
- Bảo vệ con số mình không chắc. Nói rõ đó là giả định.
- Kéo dài câu trả lời quá 45 giây khi chưa được hỏi thêm.

## Phụ lục: thuật ngữ lending tối thiểu (khi đề thuộc cho vay / thẻ tín dụng)
| Thuật ngữ | Nghĩa ngắn |
|---|---|
| DPD | Days past due, số ngày quá hạn |
| Bucket | Nhóm theo số ngày trễ: 1–30, 31–60, 61–90, 90+ |
| Roll rate | % khoản chuyển từ bucket này sang bucket tệ hơn |
| Cure rate / self-cure | % khoản quay lại trả đúng hạn; nhóm trễ 1–3 ngày thường tự trả |
| NPL | Nợ xấu; ở VN là nhóm 3–5, quá hạn trên 90 ngày |
| Nhóm nợ CIC | Nhóm 1–5 theo số ngày quá hạn, báo lên trung tâm thông tin tín dụng |
| Provisioning | Trích lập dự phòng rủi ro theo nhóm nợ |
| Vintage / cohort | Phân tích theo tháng giải ngân, để so sánh công bằng giữa các nhóm |
| Score band | Nhóm điểm tín dụng; dùng để kiểm soát selection bias |
| Approval rate / acceptance rate | % hồ sơ được duyệt / % khách nhận khoản vay sau khi được duyệt |
| Evergreening | Dùng gia hạn hoặc khoản vay mới để che nợ xấu |
| Collections (early / late) | Thu nợ giai đoạn sớm (nhắc, tự động) và giai đoạn muộn (gọi, xử lý) |
