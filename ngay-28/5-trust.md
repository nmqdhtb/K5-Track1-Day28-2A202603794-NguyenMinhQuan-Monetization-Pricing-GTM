# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Mọi điểm số đánh giá CV bắt buộc đi kèm đoạn trích dẫn nguyên văn từ hồ sơ ứng viên, không cho phép AI tự suy diễn ngoài văn bản CV. Sản phẩm vận hành theo chế độ Mức 2 (có người duyệt): toàn bộ ~10% hồ sơ nằm ở vùng ranh giới mơ hồ và 5% mẫu kiểm tra ngẫu nhiên đều đi qua hàng chờ để chuyên viên nhân sự xác nhận trước khi gửi lời mời hay từ chối ứng viên; đồng thời có nút lùi khẩn cấp về Mức 1 (duyệt 30%) trong dưới 15 phút nếu độ đồng thuận AI–HR tụt dưới 95%.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Hồ sơ CV của ứng viên, thông tin cá nhân (họ tên, số điện thoại, email, địa chỉ) và khung năng lực nội bộ của doanh nghiệp SME được che PII tự động ngay ở tầng tiền xử lý trước khi gọi API mô hình. Chúng tôi sử dụng gói API thương mại có cam kết không lưu và không dùng dữ liệu đầu vào/đầu ra để huấn luyện mô hình nền; toàn bộ nhật ký kiểm toán quyết định chỉ lưu riêng trên cơ sở dữ liệu tách biệt theo từng doanh nghiệp trong 12 tháng.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ bảng điểm, bộ câu hỏi phỏng vấn và nhật ký duyệt hồ sơ được đồng bộ trực tiếp về tệp Google Sheets/Excel trên chính Google Drive của doanh nghiệp SME ngay sau mỗi đợt xử lý, nên khách hàng luôn giữ bản sao làm việc độc lập. Khi chấm dứt hợp đồng hoặc công ty ngừng hoạt động, SME có thể tự xuất toàn bộ dữ liệu lịch sử định dạng CSV/JSON cùng file PDF gốc chỉ với một cú bấm trong vòng 7 ngày và nhận biên bản xóa vĩnh viễn dữ liệu trên máy chủ sau 30 ngày.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Kỹ sư AI và 2 chuyên viên HR xây bộ đề 200–500 CV và chạy eval chính thức cho bài toán CV, hạn 15/01/2027 (Day 21 mới làm bài mẫu nhà xe) |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Phụ trách tuân thủ và Quản lý sản phẩm lập hồ sơ phân loại rủi ro tuyển dụng AI (Luật AI Điều 9) và kiểm tra thiên vị < 3%, hạn 20/01/2027 (Day 22 làm ngành xe tự hành) |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | `ngay-23/2-muc-tu-dong.md` và `4-ra-soat.md`: 4 mức tự động (Mức 0→3), cổng ≥ 500 CV (0% lọt PII, < 0,3% loại nhầm), nút lùi về Mức 1 trong 15 phút |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | `CS9_Workshop.xlsx` (Day 24) và `3-cost-price.xlsx` hôm nay: chi phí 1.812 đ/job hoàn thành, biên gộp 67,3%, LTV/CAC = 11,1 lần, tiền mặt 2,2 tỷ đ, cổng 90 ngày bảo toàn vốn |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Đã có | `ngay-27/3-thresholds.md` và `5-dashboard.md`: 8 chỉ số 3 tầng (đèn bật trước L1, L2, L3), 5 luật xử lý kèm Guardrail và 3 cổng FIX/PIVOT/KILL ngày 30/60/90 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bảng báo cáo tháng 4 chỉ số bên dưới: số CV đã sàng lọc, số giờ HR tiết kiệm quy ra tiền, thời gian phản hồi ứng viên và bảng so chi phí với tuyển thủ công |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số hồ sơ CV đã sàng lọc trọn quy trình | 662 CV bình quân (596 CV tự động, 66 ca HR duyệt nhanh) | Thấy ngay khối lượng tuyển dụng thực tế được xử lý mà không cần tăng biên chế HR |
| Giờ công HR tiết kiệm và giá trị quy đổi | Tiết kiệm ~40 giờ công ≈ 3.600.000 đ (tính ở 90.000 đ/giờ) | Đổi trực tiếp công việc AI thành tiền lương tiết kiệm được để so với hóa đơn 3.300.000 đ/tháng |
| Thời gian từ lúc nhận CV đến khi gửi mời/từ chối | Giảm từ 48 giờ xuống còn 4,5 giờ | Giảm tỷ lệ mất ứng viên giỏi vào tay đối thủ trong các đợt tuyển gấp |
| Chi phí thực tế mỗi CV so với HR đọc tay | 4.981 đ/CV (3,3 triệu đ ÷ 662,5 CV, rẻ hơn 17% so với 6.000 đ/CV thủ công) | Chứng minh trực tiếp với Giám đốc rằng khoản chi từ túi nhân sự đang có lãi ròng hằng tháng |
