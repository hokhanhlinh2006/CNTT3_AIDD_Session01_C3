# Lý do chọn từng hàng trong bảng trường hợp (C3)

- **A 09:00 07/12**: Kiểm tra tình huống ban ngày có việc chưa xong ở cả hôm nay lẫn ngày mai, đồng thời có việc đã hoàn thành (T5). Giúp phát hiện lỗi quên lọc trạng thái hoàn thành hoặc chỉ lấy việc của một ngày.

- **B 03:00 07/12**: Kiểm tra thời điểm sáng sớm tại Việt Nam, khi ngày theo giờ địa phương có thể khác ngày UTC. Giúp phát hiện lỗi sử dụng ngày UTC thay vì ngày theo giờ máy.

- **C 09:00 31/12**: Kiểm tra ngày cuối tháng, cuối năm khi ngày mai chuyển sang 01/01/2027. Giúp phát hiện lỗi xử lý ngày khi chuyển tháng hoặc chuyển năm.

- **D 09:00 09/12**: Kiểm tra trường hợp không có việc nào đến hạn hôm nay hoặc ngày mai, kết quả mong đợi là chuỗi rỗng. Giúp phát hiện lỗi lấy cả việc quá hạn (T1) hoặc việc không có ngày đến hạn (T8).

- **E 09:00 05/12**: Kiểm tra trường hợp hôm nay không có việc đến hạn nhưng ngày mai có việc chưa hoàn thành (T1) và việc đã hoàn thành (T3). Giúp phát hiện lỗi bỏ sót ngày mai hoặc không lọc trạng thái hoàn thành.