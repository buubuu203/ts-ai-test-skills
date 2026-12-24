# 04 — Monitor & Iterate: sau launch thì sao, khi nào đổi hướng?

**PO rule neo bước này:** Empiricism — transparency → inspection → adaptation. Không quyết định nào là bất biến; review lại khi có evidence mới.

## Cách làm thường gặp và cách nên làm
- Thường gặp: coi launch là vạch đích.
- Nên làm: định nghĩa cadence review, ngưỡng kích hoạt hành động, và tín hiệu nào khiến bạn đảo chiều hoặc nhân đôi. Tư duy vòng lặp.

## Prompt mang theo
```
"Thiết kế monitoring plan gọn:
(1) metric nào theo dõi, cadence bao lâu một lần;
(2) ngưỡng nào kích hoạt: (a) rollback, (b) iterate, (c) scale up;
(3) tín hiệu nào cho em biết hypothesis nguyên nhân gốc ban đầu đã SAI."
```

## Sau khi AI trả lời: giữ, sửa, bỏ
- Theo dõi cả 3: metric chính, guardrail, và tín hiệu phủ định hypothesis gốc.
- Ngưỡng rollback là con số cụ thể; chạm là dừng, không chờ "thêm vài ngày xem sao".
- Mỗi chu kỳ review: order lại backlog theo evidence mới.

## Bản rút gọn
Monitoring plan: (1) metric + cadence; (2) ngưỡng rollback / iterate / scale-up; (3) tín hiệu phủ định hypothesis gốc. Inspect & adapt sớm, không "đợi đến".
