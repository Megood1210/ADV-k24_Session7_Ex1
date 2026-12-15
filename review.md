# Phân tích chức năng khách mời – starter-booking-app

## 1. Các quyết định agent tự đặt và đối chiếu câu trả lời chị Linh

| STT | Tình huống | Agent tự quyết | Phát hiện bằng cách nào | Chị Linh muốn |
|---|---|---|---|---|
| 1 | Không nhập khách mời | Cho phép bỏ trống khách mời. | Gửi yêu cầu tạo lịch với `guests: ""`; API trả HTTP 201. | **ĐÚNG.** Khách mời là tên người và không bắt buộc. |
| 2 | Nhập nhiều khách mời | Dùng một ô văn bản, phân cách nhiều tên bằng dấu phẩy. | Đọc nhãn và placeholder ở `src/BookingForm.jsx`. | Chị chốt khách mời là tên người, nhưng **chưa chốt cách nhập/dấu phân cách**. Đây là chi tiết cần hỏi, không tự coi là quy tắc nghiệp vụ. |
| 3 | Kiểu dữ liệu khách mời | Chỉ nhận chuỗi văn bản, không xác minh email. | Đọc xử lý `guests` trong `server/index.js`; thử gửi tên thường. | **PHÙ HỢP VỚI Ý CHỊ.** Khách mời là tên người, không phải yêu cầu nhập email. |
| 4 | Hai khách trùng tên trong cùng lịch | Cho phép ghi tên trùng lặp. | Gửi `Linh, Hà, Linh`; API chấp nhận và trả lại cả hai lần `Linh`. | **LỆCH.** Hai khách trùng tên trong một lịch chỉ ghi một lần. |
| 5 | Khoảng trắng trong danh sách | Chỉ trim khoảng trắng đầu/cuối toàn chuỗi; không tách và chuẩn hóa từng tên. | Gửi ` Linh, Hà, Linh `; GET trả `Linh, Hà, Linh`. | Chị chưa quy định cách xử lý khoảng trắng. Cần hỏi thêm; không được tự coi cách chuẩn hóa hiện tại là quy tắc của nhóm. |
| 6 | Đổi giờ lịch đã có khách mời | Sao chép danh sách khách mời sang bản ghi mới khi đổi giờ. | Đọc truy vấn lấy `guests` và câu lệnh INSERT trong nhánh `/reschedule`. | **ĐÚNG.** Đổi giờ thì giữ nguyên danh sách khách. |
| 7 | Tổng số người vượt sức chứa | Không kiểm tra số người đặt cộng khách mời so với sức chứa phòng. | Gửi yêu cầu cho phòng sức chứa 6 với người đặt và 7 khách; API vẫn trả HTTP 201. | **LỆCH.** Tổng số người (người đặt cộng khách) không được vượt sức chứa phòng. |
| 8 | Thẻ lịch có nhiều khách | Hiển thị toàn bộ chuỗi khách mời, không giới hạn ba tên và không có phần “và N người nữa”. | Đọc phần render thẻ lịch trong `src/MyBookings.jsx`. | **LỆCH.** Thẻ lịch hiện tên khách; quá ba người thì ghi “và N người nữa”. |

## 2. Những điểm lệch cần đánh dấu

- **LỆCH 1 – Trùng tên:** agent không loại tên trùng trong cùng một lịch; trái câu trả lời số 3 của chị Linh.
- **LỆCH 2 – Sức chứa:** agent không tính người đặt cộng khách; trái câu trả lời số 2.
- **LỆCH 3 – Hiển thị:** agent không rút gọn danh sách khi có hơn ba khách; trái câu trả lời số 5.

Các điểm 2 và 5 trong bảng là phần chưa được chị Linh chốt chi tiết, cần hỏi thay vì tự áp đặt.

## 3. Hai tình huống chưa được agent và câu trả lời của chị Linh đề cập

1. **Cùng một người được mời ở hai cuộc họp khác nhau:** danh sách khách chỉ loại trùng trong từng lịch hay cần kiểm tra trùng giữa các lịch? Hiện chưa có quy tắc về phạm vi loại trùng.
2. **Người đặt cũng được nhập vào danh sách khách mời:** có cho phép không, hay phải tự loại người đặt khỏi danh sách khách? Chưa có câu trả lời về trường hợp này.

## 4. Kết luận

Không thể nhận bản agent chỉ dựa vào câu “đã xong” hoặc việc build/test xanh. Cần đối chiếu hành vi thực tế với quy tắc nghiệp vụ của chị Linh. Bản triển khai ban đầu có ít nhất ba điểm lệch rõ ràng: không kiểm tra sức chứa, không loại tên khách trùng trong một lịch và không rút gọn danh sách khách trên thẻ lịch.
