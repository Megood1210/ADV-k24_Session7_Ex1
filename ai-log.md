# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Thêm khách mời cho lịch họp. Chạy build, không commit. | Agent bổ sung chức năng nhập khách mời khi tạo lịch, lưu thông tin khách mời và hiển thị khách mời trên thẻ lịch. | Đã chạy `npm ci` và `npm run build` trên Windows; bạn xác nhận cả hai lệnh thành công và ứng dụng mở được trên trình duyệt. Sau đó kiểm tra các tình huống ở phần 3. |

## 2. Quyết định nghiệp vụ cần đối chiếu

| Tình huống | Quyết định của chị Linh | Kết quả/nhận xét |
|---|---|---|
| Lịch không có khách mời | Khách mời không bắt buộc. | Đã thử tạo lịch không có khách mời; ứng dụng vẫn cho đặt lịch. Đạt. |
| Tổng số người vượt sức chứa phòng | Tổng số người gồm người đặt và khách mời không được vượt sức chứa phòng. | Chưa có kết quả kiểm tra trực tiếp trên trình duyệt được xác nhận. Không kết luận đạt/chưa đạt chỉ từ kết quả của phiên bản mã khác. |
| Hai khách trùng tên trong cùng một lịch | Chỉ ghi một lần. | Đã nhập hai khách mời trùng tên trong cùng một lịch. Sau khi bấm đặt phòng, ứng dụng hiển thị “Thông tin không hợp lệ”. Ứng dụng không cho đặt phòng, nhưng cách xử lý chưa khớp rõ ràng với yêu cầu “chỉ ghi một lần”; cần xem xét liệu nên tự loại tên trùng thay vì từ chối toàn bộ lịch. |
| Đổi giờ lịch có khách mời | Giữ nguyên danh sách khách mời. | Đã đổi giờ lịch có khách mời, tải lại trang (F5) và xác nhận tên khách mời vẫn hiển thị. Đạt. |
| Thẻ lịch có hơn ba khách mời | Hiển thị ba tên đầu tiên, phần còn lại ghi “và N người nữa”. | Đã tạo lịch có bốn khách mời. Thẻ lịch hiển thị ba tên và “1 người nữa”. Đạt, đúng quy tắc chị Linh. |

## 3. Một số kiểm tra thực tế và điểm cần lưu ý

- **Build:** Bạn xác nhận `npm ci` và `npm run build` đều thành công trên máy Windows; ứng dụng mở được trên trình duyệt.
- **Khách mời để trống:** Tạo lịch vẫn thành công.
- **Khách trùng tên trong cùng một lịch:** Sau khi nhập hai khách mời trùng tên và bấm đặt phòng, ứng dụng hiển thị “Thông tin không hợp lệ”. Không đặt được phòng. Đây là hành vi cần đối chiếu thêm: yêu cầu của chị Linh là chỉ ghi tên trùng một lần, không nhất thiết phải từ chối toàn bộ lịch.
- **Đổi giờ:** Sau khi đổi giờ và tải lại trang, tên khách mời vẫn còn.
- **Bốn khách mời:** Thẻ lịch hiển thị ba tên và “1 người nữa”, đúng yêu cầu; không ghi đây là lỗi hiển thị.
- **Sức chứa phòng:** Chưa xác nhận bằng thao tác trình duyệt trên đúng phiên bản đang nghiệm thu. Cần kiểm tra riêng nếu bài yêu cầu bằng chứng cho tình huống này.

## 4. Hai tình huống chưa được chị Linh chốt

1. Nếu cùng một người được mời vào nhiều lịch họp khác nhau, ứng dụng chỉ loại tên trùng trong từng lịch hay loại trên toàn bộ các lịch?
2. Nếu người đặt lịch cũng được nhập vào danh sách khách mời, ứng dụng có cho phép hay tự động loại người đó khỏi danh sách?

Không tự đặt quy tắc cho hai tình huống trên khi chưa hỏi chị Linh.

## 5. Kết luận

Đã kiểm tra build và các tình huống khách mời để trống, đổi giờ rồi tải lại trang, lịch có bốn khách mời và nhập hai khách trùng tên trong cùng một lịch. Thẻ lịch có bốn khách hiển thị ba tên cùng “1 người nữa”, đúng yêu cầu. Trường hợp khách trùng tên hiện bị từ chối với thông báo “Thông tin không hợp lệ”; cần đánh giá lại vì yêu cầu là chỉ ghi tên một lần. Cần tiếp tục xác minh giới hạn sức chứa trên đúng phiên bản được bàn giao. Không ghi nhận kết quả của bản mã đã chỉnh sửa như thể đó là kết quả kiểm thử của bản agent ban đầu.
