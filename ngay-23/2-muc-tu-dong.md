# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Việc chính: AI đối chiếu từng phân công với lời thoại và đánh dấu trường thiếu căn cứ. Buổi thử mô phỏng Mức 1 trên 5 đầu việc của ngày 19. Trưởng nhóm chỉ duyệt các việc được đánh dấu; sau khi kết thúc, người điều phối chấm cả 5 dòng bằng đáp án để phát hiện cả lỗi bị bỏ qua. Các cổng dưới đây là mục tiêu đề xuất.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | AI trích việc và câu gốc | Trưởng nhóm đọc, sửa và chốt từng dòng | Mốc đối chiếu ban đầu | Dùng lời thoại mô phỏng. Nếu ghi âm cuộc họp thật, mọi người phải đồng ý trước và chỉ trưởng nhóm được xem bản ghi. | 100% | Trưởng nhóm |
| Mức 1 · Hỗ trợ có duyệt | Giữ phân công có căn cứ rõ, đánh dấu người hoặc hạn chưa chắc | Mở câu gốc ở các dòng bị đánh dấu, sửa hoặc để chờ xác minh | Đạt lượt thử mô phỏng khi chuyển đúng 3/3 việc chưa rõ và giữ đúng 2/2 việc đã chốt trên mẫu 5 việc; người điều phối xác nhận theo đáp án | Có câu gốc và đáp án riêng cho người chấm; tỷ lệ 60% là mức dự kiến theo cấu trúc mẫu | 60% | Trưởng nhóm |
| Mức 2 · Tự động một phần | Tự lập danh sách và chuyển ca thiếu hoặc mâu thuẫn bằng chứng vào hàng chờ | Xử lý mọi ca được chuyển; người điều phối kiểm tra mẫu sau phiên | Trên 500 ca mới có đáp án (mỗi ca một đầu việc), ≥ 98% dòng đúng và 0 trường hợp tự chốt sai người; trưởng nhóm xác nhận | Đủ dữ liệu được phép dùng, đã phân loại rủi ro và có nhật ký. Nếu phát hiện tự chốt sai người, quay về Mức 1. | 20% | Trưởng nhóm |
| Mức 3 · Tự động có giám sát | Tự cập nhật danh sách trong phạm vi đã kiểm chứng và báo ngoại lệ | Theo dõi chỉ số và giải quyết ngoại lệ | Trên 1.000 ca mới có đáp án (mỗi ca một đầu việc), ≥ 99% dòng đúng và 0 trường hợp tự chốt sai người hoặc hạn; trưởng nhóm xác nhận | Có cảnh báo, quyền tạm dừng và khả năng quay về Mức 2 khi xuất hiện lỗi tự chốt sai | 10% | Trưởng nhóm |

## B · Số đầu vào để tính chi phí mỗi việc

Đơn vị tính là một đầu việc. Một cuộc họp mẫu có 5 đầu việc. Tỷ lệ duyệt ở Mức 2–3 là giả định lập ngân sách cho các cuộc họp sau; mọi việc bị đánh dấu đều phải được duyệt dù tỷ lệ thực tế cao hơn.

- Chi phí mô hình mỗi việc: 5.500
- Chi phí hạ tầng, công cụ khác mỗi việc: 0
- Số phút mỗi lần duyệt: 2,5
- Chi phí một giờ của người duyệt: 100.000
- Doanh thu hoặc giá trị mỗi việc: 15.000
- Nguồn các số trên: Ước lượng của nhóm cho cuộc họp 60 phút: ASR 0,8 USD và LLM 0,3 USD, quy đổi giả định 25.000 đồng/USD rồi chia đều 5 việc. Dùng hạ tầng prototype sẵn có, tạm tính chi phí hạ tầng tăng thêm bằng 0. Duyệt 3 việc mất khoảng 7,5 phút. Giá trị gộp lấy theo 45 phút làm thủ công × 100.000 đồng/giờ, chia đều 5 việc; công duyệt được trừ ở phần chi phí. Chi phí khắc phục sai sót chưa có số đo.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 9.667 | 36% |
| Mức 1 | 60% | 8.000 | 47% |
| Mức 2 | 20% | 6.333 | 58% |
| Mức 3 | 10% | 5.917 | 61% |

- Kết luận từ bảng C: Ở Mức 1, dự kiến duyệt 3/5 việc, tổng chi phí 40.000 đồng cho cuộc họp mẫu và biên giá trị khoảng 47%. Mức 3 mới đạt mục tiêu 60% theo giả định hiện tại. Quyết định lên mức phụ thuộc kết quả đánh giá trên dữ liệu mới.
