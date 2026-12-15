# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Đo được trực tiếp ở bước sàng lọc hồ sơ (nhật ký độ đồng thuận AI–HR và giảm giờ đọc CV từ 4 phút xuống duyệt 10% ca mơ hồ), nhưng chưa chứng minh độc lập việc AI giúp tuyển đúng người cuối cùng vì còn phụ thuộc vòng phỏng vấn trực tiếp và thương hiệu SME (chưa có eval 500 CV chính thức từ Day 21). |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Theo thiết kế Mức 2 ở Day 23–24, AI tự động hoàn thành ~90% CV rõ ràng nhưng vẫn bắt buộc chuyên viên HR duyệt 10% ca mơ hồ, kiểm tra ngẫu nhiên 5% và tự phỏng vấn/ra quyết định tuyển dụng cuối cùng. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Manatal | ATS tích hợp AI đọc, phân tích, chấm điểm mức phù hợp CV và gợi ý câu hỏi chuẩn bị phỏng vấn | Seat (mỗi tài khoản recruiter/tháng) | $15–$55/user/tháng (trả năm; $19–$59 trả tháng; giới hạn 15 job và 10.000 ứng viên ở gói Professional) | https://www.manatal.com/pricing | 15/12/2026 |
| Workable | ATS tích hợp Workable Agent tự động sàng lọc ứng viên theo tiêu chí công việc | Hybrid (gói nền theo quy mô nhân sự + AI credits theo lượt sàng lọc) | Từ $299/tháng (1–20 nhân sự, trả năm, kèm 3.000 AI credits; 1 credit/lượt sàng lọc, mua thêm $600 cho 5.000 credits ≈ $0,12/credit) | https://www.workable.com/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Hybrid (gói thuê bao nền 1.800.000 đ/tháng cho mỗi doanh nghiệp SME kèm hạn mức 400 CV, cộng phí vượt 5.000 đ/CV), tính bình quân 3.300.000 đ/gói SME/tháng.
2. Attribution và autonomy, bằng chứng: Cả hai trục đều ở mức Trung bình theo thực tế Day 23–24 (đo được số CV AI phân loại và giờ HR tiết kiệm qua nhật ký pipeline, nhưng chưa chứng minh được tỷ lệ trúng tuyển cuối cùng và HR vẫn duyệt 10% ca mơ hồ + 5% QA).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch khỏi ma trận Attribution × Autonomy — chọn Hybrid (thay vì Seat hay không giới hạn) vì nếu thu trọn gói không giới hạn 1,8 triệu/tháng, 25% SME tuyển đợt lớn (1.600 CV/tháng) sẽ làm biên lãi gộp rơi xuống -45,1% (Day 24, Sheet 2 H16), trong khi thu 100% theo lượt lại làm SME ngại thử nghiệm trước mùa tuyển.

## Nếu chọn hybrid

- Phần nền cố định mua được: 1.800.000 đ/tháng mua được quyền sử dụng trọn hệ thống cho 1 doanh nghiệp SME (tối đa 3 tài khoản HR), cài đặt khung năng lực riêng, lớp che PII, lưu nhật ký kiểm toán 12 tháng và hạn mức xử lý 400 hồ sơ CV đầu tiên mỗi tháng.
