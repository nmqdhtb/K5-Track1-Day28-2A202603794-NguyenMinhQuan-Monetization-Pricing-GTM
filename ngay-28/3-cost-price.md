# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.812 đ/CV | cost, B40 |
| Giá sàn (3 ×) | 5.436 đ/CV (3.241.215 đ/gói SME/tháng) | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 5.250.000 đ/gói SME/tháng | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 3.300.000 đ/gói SME/tháng (nền 1,8 tr gồm 400 CV + 5.000 đ/CV vượt) | price, B6 |
| Biên lãi gộp | 67,3% | price, B21 |
| Ngưỡng sống còn | 84,0% | price, B34 |
| Eval hiện tại | 90,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0100 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0100 USD | cost, B20 |
| Cache tiết kiệm | 0,0% | cost, B21 |
| Tổng chi phí một tháng | 1.080.405 đ | cost, B38 |
| Chi phí mỗi job thử | 1.631 đ/CV | cost, B39 |

## Biến thể HITL

- Chọn: B
- Lý do (một câu): Tuy chuyên viên HR của SME thao tác nút duyệt 10% ca mơ hồ (4 phút/ca, 90.000 đ/giờ = 397.500 đ/tháng), tôi vẫn chọn biến thể B đưa toàn bộ khoản này vào chi phí đơn vị (tổng HITL 596.250 đ/tháng) giống Day 23–24 để phản ánh đúng chi phí kinh tế thật và tránh ảo biên lãi gộp khi tỷ lệ ca lỗi tăng.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công ra 3,75–5,25 triệu đ/tháng (50–70% của 0,5 FTE HR lương 15 triệu đ/tháng), trần theo giá trị ra 2,0–5,0 triệu đ/tháng (10–25% của 20 triệu đ giá trị tiết kiệm công + tránh mất ứng viên), chênh nhẹ 250.000 đ ở đỉnh nên chọn **Nhân công** vì Giám đốc và Trưởng phòng HR SME tự kiểm chứng ngay được qua bảng lương thực tế.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn containment để giữ biên lãi gộp ≥ 60% là **84,0%**, còn giả định eval Mức 2 hiện tại là **90,0%** (dư +6,0 điểm %), nhưng nếu kẹt ở Mức 1 (70% containment) biên gộp rớt xuống 43,2% nên phải giữ pilot nhỏ 10 SME và chỉ bán thương mại sau khi vượt cổng eval 500 CV.
