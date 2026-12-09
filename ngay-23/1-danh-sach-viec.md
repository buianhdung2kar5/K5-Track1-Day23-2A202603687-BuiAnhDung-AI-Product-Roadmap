# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Phạm vi dùng thử: 1 cuộc họp mẫu, 5 đầu việc trên prototype B hiện có. Các ngưỡng, mốc ngày và hệ số là đề xuất. Người điều phối chỉ mở đáp án để chấm sau lượt thử.

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Trích đầu việc từ lời thoại cho trưởng nhóm | Giảm số việc đã chốt bị bỏ sót | Ta tin rằng soạn danh sách việc từ lời thoại sẽ giúp trưởng nhóm rà đủ các cam kết trong họp. | Trước ngày 30, bản nháp có đủ 5/5 (100%) đầu việc trong đáp án, kể cả việc còn cần hỏi lại. |
| 2 | Đánh dấu thông tin chưa chốt cho trưởng nhóm | Tránh giao nhầm người hoặc tự đặt hạn | Ta tin rằng giữ trống trường chưa chốt và nêu rõ phần cần hỏi lại sẽ giúp trưởng nhóm phân biệt cam kết với lời gợi ý. | Trước ngày 30, đánh dấu đúng thông tin chưa chốt ở 3/3 (100%) việc gồm kết nối API, kiểm thử và sửa lỗi upload ảnh. |
| 3 | Đối chiếu phân công AI chưa chắc với câu gốc trong prototype B | Phát hiện thông tin sai trước khi xác nhận | Ta tin rằng xem được câu gốc ngay cạnh phân công sẽ giúp trưởng nhóm phát hiện khi bản nháp ghi sai người hoặc hạn. | Trước ngày 30, trong lượt rà đầu tiên và trước khi sửa, trưởng nhóm phát hiện phần AI đoán ở 3/3 (100%) việc chưa chắc; người điều phối kiểm tra sau lượt thử rằng 2/2 việc còn lại khớp đáp án. |
| 4 | Cho trưởng nhóm sửa và duyệt các việc AI đánh dấu ngay trên bản nháp | Rút ngắn thời gian chốt danh sách sau họp | Ta tin rằng sửa trực tiếp các dòng cần làm rõ sẽ giúp trưởng nhóm xác nhận danh sách trong vòng 30 phút sau họp. | Trước ngày 60, trưởng nhóm rà và xác nhận danh sách trong vòng 30 phút kể từ lúc kết thúc họp mô phỏng; 5/5 (100%) dòng khớp đáp án, kể cả trường còn thiếu. |
| 5 | Lập bảng theo dõi đợt thử cho trưởng nhóm | Có đủ dữ liệu để quyết định tiếp tục hay sửa quy trình | Ta tin rằng ghi giờ kết thúc họp, giờ mở bản nháp, giờ xác nhận và lỗi phát hiện khi duyệt sẽ giúp trưởng nhóm quyết định dựa trên từng cuộc họp. | Trước ngày 30, phiếu thử ghi đủ 3 mốc giờ của cuộc họp mẫu và kết quả đối chiếu trước và sau sửa cho 5/5 (100%) việc. |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 3 | 0,5 | 1 | 0,7 | 0,6 | 0,9 | 3,40 | 4 | Tự làm | Đối chiếu bản nháp hiện có với 5 việc. Trích danh sách từ lời thoại là tác vụ mô hình phổ thông dễ thay thế. |
| 2 | 3 | 4 | 0,5 | 1 | 0,7 | 0,6 | 0,5 | 3,71 | 3 | Tự làm | Ba việc thiếu căn cứ đã có đáp án để kiểm tra trường nào cần hỏi lại. |
| 3 | 5 | 5 | 0,5 | 1 | 0,7 | 0,7 | 0,3 | 9,03 | 1 | Tự làm | AI xét cả 5 phân công và trưởng nhóm chỉ đối chiếu những việc AI chưa chắc. Phát hiện sai ở bước này quyết định trưởng nhóm cần sửa gì. |
| 4 | 3 | 4 | 0,5 | 1 | 0,7 | 0,6 | 0,4 | 3,96 | 2 | Tự làm | Dùng thao tác sửa của prototype sau khi đã ghi nhận lỗi, giữ trường chưa chốt để hỏi lại. |
| 5 | 5 | 2 | 0,5 | 1 | 0,7 | 0,5 | 0,3 | 3,40 | 4 | Tự làm | Ghi thủ công kết quả từng việc để so trước và sau sửa. |
| 6 | | | | | | | | | | | |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 3 bao phủ cả 5 phân công và tác động trực tiếp đến quyết định giữ, sửa hay hỏi lại. Lời thoại và đáp án đã có sẵn nên công sức chuẩn bị thấp; mức tự tin là 0,5 vì chưa có kết quả từ người thử.
