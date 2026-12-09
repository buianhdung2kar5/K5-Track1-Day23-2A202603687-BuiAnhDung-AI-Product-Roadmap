# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Thử việc 3 và ghi kết quả từng dòng theo việc 5 trên prototype B. | Nếu đủ dữ liệu, thử quy trình sửa và duyệt ngoại lệ (việc 4) trên mẫu mới. | Khảo sát khả năng giám sát ngoại lệ bằng bảng theo dõi (việc 5). |
| 2. Giả thuyết | Xem câu gốc giúp trưởng nhóm phát hiện người nhận hoặc hạn do AI đoán trước khi sửa. | Chuyển đúng ngoại lệ giúp giữ chất lượng khi tỷ lệ duyệt giảm. | Nhật ký lỗi giúp trưởng nhóm phát hiện lúc cần lùi mức. |
| 3. Chỉ số và ngưỡng | Chuyển đủ 3/3 việc chưa chắc, giữ đúng 2/2 việc đã chốt. Sau duyệt, 5/5 dòng khớp đáp án trong 30 phút kể từ lúc kết thúc họp mô phỏng. | ≥ 98% dòng đúng và 0 ca tự chốt sai người trên 500 ca mới. | ≥ 99% dòng đúng và 0 ca tự chốt sai người hoặc hạn trên 1.000 ca mới. |
| 4. Mức tự động | Mô phỏng Mức 1; trưởng nhóm chỉ rà các việc AI đánh dấu. | Xét từ Mức 1 lên Mức 2. | Xét từ Mức 2 lên Mức 3. |
| 5. Cổng đánh giá | Người điều phối đối chiếu đủ 5 dòng sau lượt thử, xác nhận 3 việc cần hỏi lại đều được đánh dấu và 2 việc đã chốt đều được giữ đúng. | Trưởng nhóm xác nhận kết quả trên bộ 500 ca có đáp án. | Trưởng nhóm xác nhận kết quả trên bộ 1.000 ca có đáp án. |
| 6. Điều kiện cần | Lời thoại mô phỏng, bản nháp và đáp án riêng cho người chấm. Ghi kết quả trước và sau sửa. | Có dữ liệu được phép dùng, phân loại rủi ro, nhật ký và người trực hàng chờ. Nếu ghi âm thật, mọi người đồng ý và chỉ trưởng nhóm được xem bản ghi. | Có cảnh báo và người có quyền tạm dừng. |
| 7. Căn cứ kinh tế | Ước tính duyệt 3 việc mất 7,5 phút. Với 100.000 đồng/giờ, tổng chi phí máy và người là 40.000 đồng/cuộc họp, biên giá trị 47%. | Mô hình chi phí dự kiến 6.333 đồng/việc, biên 58% nếu duyệt 20%. | Biên dự kiến 61% nếu duyệt 10%; đo lại tỷ lệ thực khi đủ dữ liệu. |
| 8. Điều kiện dừng | Nếu vào ngày 30 có ≥ 1 việc thiếu căn cứ lọt qua mà AI vẫn chốt người hoặc hạn, thì dừng thử duyệt theo ngoại lệ, lùi về Mức 0 và xác định câu gốc bị hiểu sai. | Nếu chưa đủ mẫu hoặc chưa đạt cổng, giữ Mức 1. | Nếu phát hiện tự chốt sai người hoặc hạn, quay về Mức 2. |

- Ngày giao của tầng Bây giờ: Ngày 60 kể từ khi bắt đầu thử, bàn giao phiếu kết quả 5 việc.
- Ngày ra quyết định của tầng Tiếp theo: Ngày 90 kể từ khi bắt đầu thử, quyết định có chuẩn bị bộ đánh giá mở rộng hay không.
