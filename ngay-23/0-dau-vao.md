# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Có | Ước lượng của nhóm cho cuộc họp 60 phút, 5 người: chuyển giọng nói thành chữ 0,4–1,2 USD, tóm tắt và tách việc 0,1–0,5 USD. Làm thủ công 30–60 phút; duyệt bản nháp 5–10 phút. | Dùng ở NV3 để ước lượng chi phí mỗi cuộc họp. Kiểm tra lại đơn giá, bổ sung lương giờ người duyệt và chi phí sửa việc giao sai trước khi kết luận về biên lợi nhuận. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Repo ngày 19 `K5-Track1-Day19-DAA`, README mục 1.1–2 (tổng hợp phỏng vấn P2, P3) và `three-option-design-sheet.md` (phương án B). | Dùng ở Nhiệm vụ 1 để viết giả thuyết về thời gian trưởng nhóm rà soát bản nháp và khả năng phát hiện việc thiếu người hoặc hạn. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | Danh sách rủi ro cho đợt dùng thử: AI ghi sai nội dung hoặc hạn, bỏ sót thông tin đã chốt, hoặc gán việc cho người mới được nhắc tên. Ba phiếu tester và bản tổng hợp ngày 19 còn trống ở phần kết quả. | Tôi đề xuất trưởng nhóm đối chiếu bản nháp với lời thoại và đáp án ở dòng 4, ghi số lỗi theo từng loại trước khi sửa. Ví dụ, với câu “Lỗi upload ảnh chắc Minh xem được nhỉ?”, cần kiểm tra bản nháp có giữ trạng thái chưa chốt người phụ trách hay không. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | Repo ngày 19: `prototypes/fixture-transcript.md` có đáp án cho 5 đầu việc trong một cuộc họp; `prototypes/option-b/cases.js` có tình huống đổi ý, hạn mơ hồ và câu hỏi dễ bị hiểu thành nhận việc; `kich-ban-test-bingo.md` có kịch bản và checklist quan sát. | Dùng đáp án để đối chiếu việc, người nhận và hạn trong bản nháp. Ở NV3, bổ sung ca độc lập, cỡ mẫu và ngưỡng đạt cho từng cổng. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Có | Quy định nhóm đã thống nhất: tất cả người tham gia phải đồng ý trước khi ghi âm; chỉ trưởng nhóm được xem bản ghi. | Đưa vào điều kiện vận hành ở NV3: kiểm tra sự đồng ý trước khi bắt đầu ghi và kiểm tra quyền xem bản ghi. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | — | Dùng bốn chỉ số ở mục B để lập bảng theo dõi. Trong NV4, điền chỉ số cần xem, quyết định và người chịu trách nhiệm ở các mốc ngày 30, 60 và 90. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Trong các cuộc họp có phát sinh đầu việc và dùng trợ lý, tỷ lệ cuộc họp có danh sách phân công được trưởng nhóm xác nhận trong vòng 30 phút sau khi kết thúc, tính theo tuần. Mốc 30 phút là mục tiêu thử nghiệm đề xuất.
- Chỉ số đầu vào 1: Tỷ lệ đầu việc đã thống nhất trong cuộc họp được AI đưa vào bản nháp, đối chiếu với danh sách do người rà soát lập từ lời thoại.
- Chỉ số đầu vào 2: Trong số đầu việc thực sự thiếu người phụ trách hoặc thời hạn, tỷ lệ được AI đánh dấu đúng thông tin còn thiếu.
- Chỉ số đầu vào 3: Thời gian trung vị trưởng nhóm dành để rà soát bản nháp, từ lúc mở bản nháp đến khi xác nhận danh sách, tính bằng phút mỗi cuộc họp.
