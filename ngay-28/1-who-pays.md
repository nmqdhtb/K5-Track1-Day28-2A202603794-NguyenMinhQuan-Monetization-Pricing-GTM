# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được. Xoá các dòng `<!-- … -->` khi đã viết xong cũng được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng AI quản trị tuyển dụng thông minh cho doanh nghiệp SME | Phần mềm | Trưởng phòng IT hoặc Giám đốc vận hành | Phần mềm ATS/HR SaaS giá 500.000–1.500.000 đ/tháng hoặc gói ChatGPT Plus 20 USD |
| Câu B · nhận một phần việc đang có người làm | Trợ lý AI trực tiếp ẩn danh PII, sàng lọc CV theo khung năng lực riêng và soạn bộ câu hỏi phỏng vấn sơ bộ cho phòng nhân sự SME | Nhân sự | Trưởng phòng Nhân sự đề xuất, Giám đốc SME ký duyệt | Lương chuyên viên nhân sự SME 15.000.000 đ/tháng (~90.000 đ/giờ, tương đương 6.000 đ/CV đọc thủ công) |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Chọn túi **Nhân sự** thay vì túi phần mềm vì SME đang chi thật ~15.000.000 đ/tháng cho một chuyên viên HR, trong đó ~50% thời gian (~7.500.000 đ/tháng) bị ngốn vào việc đọc CV lặp lại và soạn câu hỏi sơ bộ; Trưởng phòng Nhân sự và Giám đốc SME dễ duyệt chi mức 1.800.000–3.300.000 đ/tháng khi thấy ngay mức tiết kiệm so với 6.000 đ/CV làm thủ công hoặc tuyển thêm người, thay vì bị ép giá theo phần mềm tiện ích 20 USD.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Ẩn danh dữ liệu cá nhân (PII), đọc và chấm điểm CV theo khung năng lực riêng của SME, phân giỏ Đạt/Cần xem/Loại kèm trích dẫn minh chứng và gợi ý 5 câu hỏi phỏng vấn sơ bộ. |
| 2. Hôm nay ai làm | Chuyên viên tuyển dụng/nhân sự (HR) của doanh nghiệp SME tự tải file từ email/cổng tuyển dụng và đọc thủ công từng CV trên Excel/Google Sheets. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Trung bình 662,5 CV/tháng (tệp 75% SME thường 350 CV + 25% SME tuyển nhiều 1.600 CV; 10% mơ hồ/kiểm tra lại), mất ~83 giờ công HR/tháng ≈ 7.500.000 đ/tháng (tính ở 90.000 đ/giờ), cộng chi phí mất ứng viên giỏi vì phản hồi chậm quá 48 giờ. |
| 4. Ai duyệt khoản đó | Trưởng phòng Nhân sự (HR Manager) đánh giá nhu cầu và đề xuất, Giám đốc SME (CEO/Founder) phê duyệt chi ngân sách nhân sự hằng tháng. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Che thông tin cá nhân (PII) và trích xuất dữ liệu từ CV PDF/Word | Sản phẩm nhận | Tự động 100% trước khi đưa vào mô hình chấm điểm |
| Chấm điểm CV theo khung năng lực riêng, trích dẫn minh chứng và phân 3 giỏ | Sản phẩm nhận | Tự động phân loại hoàn thành 90% hồ sơ (Mức 2); lưu vết 100% |
| Gợi ý 5 câu hỏi phỏng vấn sơ bộ bám sát lỗ hổng CV | Sản phẩm nhận | Sinh kèm cho mọi hồ sơ Đạt và Cần xem |
| Kiểm tra và chốt các ca ranh giới/mơ hồ (10% hồ sơ) + QA ngẫu nhiên 5% | Vẫn để người | Chuyên viên HR duyệt trong 4 phút/ca; xử lý khiếu nại ứng viên |
| Phỏng vấn chuyên sâu, đánh giá văn hóa và ra quyết định tuyển dụng cuối cùng | Vẫn để người | HR và Trưởng bộ phận trực tiếp phỏng vấn và chốt offer |
| Thiết lập và hiệu chỉnh khung năng lực chuẩn của từng vị trí | Vẫn để người | HR SME cung cấp tiêu chí ban đầu; đội triển khai hỗ trợ cài ở tháng 1 |

## Định nghĩa một job

- Một job là: Sau khi một hồ sơ CV được che PII, chấm điểm theo khung năng lực riêng kèm trích dẫn minh chứng, soạn 5 câu hỏi phỏng vấn sơ bộ và phân loại xong vào giỏ Đạt hoặc Không đạt mà chuyên viên nhân sự không phải chuyển xử lý thủ công (hoặc duyệt lại).

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: HR nhận trọn vẹn bảng điểm có dẫn chứng, phân loại rõ ràng và bộ câu hỏi phỏng vấn dùng ngay để mời hoặc từ chối ứng viên, thay thế trực tiếp 4 phút đọc CV thủ công. |
| Đếm tự động được không? Đếm bằng gì? | Đếm tự động được 100% qua nhật ký hệ thống (`job_id`): đếm mỗi CV đi hết pipeline và rời khỏi hệ thống ở trạng thái tự phân loại hoàn tất (không rơi vào hàng chờ chuyển người). |
| Viết thành câu chặt được không? | Chặt: phân biệt rõ job thử (mọi CV tải lên, kể cả ca chuyển HR 10%) với job hoàn thành (90% CV AI tự phân loại xong không cần người xử lý ca). |
