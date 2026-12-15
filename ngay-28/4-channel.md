# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 8h30 sáng thứ Hai đầu tuần (hoặc 18h sau một ngày nhận hồ sơ dồn từ 2–3 tin tuyển dụng) |
| Khách đang làm gì | Chuyên viên HR SME mở hộp thư nhận 150–250 CV mới dồn sau cuối tuần và cố lọc nhanh ra 10–15 ứng viên đạt chuẩn để gửi trưởng bộ phận trước giờ họp trưa |
| Đang nhìn vào app, kênh nào | Hộp thư Gmail/Outlook nhận file CV từ TopCV/VietnamWorks và bảng Google Sheets/Excel tổng hợp danh sách ứng viên |

## Điểm nhúng

- Sản phẩm nằm ở: Tiện ích (Add-on) gắn thẳng vào Gmail/Outlook và thư mục Google Drive đồng bộ tệp CV xuất từ cổng tuyển dụng, tự động đẩy bảng điểm kèm 5 câu hỏi phỏng vấn về đúng file Google Sheets HR đang mở (không bắt HR rời sang công cụ mới giữa lúc đang lọc hồ sơ).

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 3.300.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 126,9 USD | channel, B14 |
| Ngân sách CAC | 26.635.140 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 5.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 5,3 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 59,1% | channel, B18 |

- Kết luận vùng chết: Doanh thu bình quân 126,9 USD/tháng nằm trong vùng chết (50–1.000 USD/tháng), nghĩa là **không thể** nuôi đội ngũ field-sales đi gặp trực tiếp dài ngày (chu kỳ 3–6 tháng, CAC 25–35 triệu đ); tuy nhiên tại thị trường SME Việt Nam, mô hình bán trực tiếp tinh gọn (founder-led/inside-sales kèm demo 20 CV thật) chỉ tốn CAC 5.000.000 đ/khách — ngân sách CAC 26,64 triệu đ vẫn gấp 5,3 lần chi phí thật (hoàn vốn trong 2,3 tháng như Day 24), còn chia đối tác 20% sẽ kéo biên gộp xuống 59,1% (dưới mục tiêu 60% và vượt trần NPV 19,9% của Day 24).

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Sales-led
- Lý do bằng số: Doanh thu 3.300.000 đ/tháng (126,9 USD) không đủ nuôi field-sales đắt đỏ nhưng ngân sách CAC 26.635.140 đ gấp 5,3 lần CAC bán trực tiếp tinh gọn 5.000.000 đ/SME (hoàn vốn 2,3 tháng); thêm vào đó, HR SME cần cài khung năng lực riêng (~2 ngày công) ngay lúc đau sáng thứ Hai nên demo trực tiếp trên 20 CV thật giúp chốt cao hơn tự phục vụ thuần túy và giữ trọn biên 67,3% (thay vì mất 20% cho đối tác).
- Tên công ty đối tác: Không áp dụng
- Đối tác được gì ngoài hoa hồng: Không áp dụng
- Nếu họ bỏ mình ngày mai, họ mất gì: Không áp dụng

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 10 SME pilot (đo ≥ 500 CV thật), L1 ≤ 14 ngày | Nhà sáng lập + 1 kỹ sư AI | Gặp trực tiếp cài khung năng lực cho từng SME, demo qua Gmail/Google Sheets và chạy bộ đề eval 500 CV; đo containment thật (mục tiêu ≥ 90%) và tỷ lệ sửa của HR |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 14 SME mới/tháng (từ cổng pilot tỷ lệ chốt O1 ≥ 50%) | 2 nhân sự inside-sales + Trưởng nhóm sản phẩm | Gọi/nhắn theo kịch bản pain sáng thứ Hai kèm demo 20 CV thật; theo dõi đèn báo sớm Day 27 hằng tuần: L1 ≤ 14 ngày, L2 ≤ 1.990 đ/CV, L3 phủ phễu ≥ 3,3 lần |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Đạt ≥ 40 SME trả phí ở nhóm chuỗi bán lẻ/dịch vụ, ARPU ≥ 2,95 triệu | Giám đốc sản phẩm + Đội kinh doanh | Chỉ tuyển thêm nhân sự bán hàng và mở sang ngách mới khi giữ được O1 ≥ 50%, G1 ≥ 2,95 triệu đ và biên lãi gộp G2 ≥ 60,0% trong 2 tháng liên tiếp |
