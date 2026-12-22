---
share: true
created: 2026-02-03T13:43
updated: 2026-09-07T01:46
---
## Mục tiêu
- [Khi hợp nhất hoặc di chuyển tệp thì URL đã được chia sẻ vẫn truy cập được](../../../Ki%E1%BA%BFn%20tr%C3%BAc%20th%C3%B4ng%20tin/Chia%20s%E1%BA%BB%20d%E1%BB%AF%20li%E1%BB%87u/Khi%20h%E1%BB%A3p%20nh%E1%BA%A5t%20ho%E1%BA%B7c%20di%20chuy%E1%BB%83n%20t%E1%BB%87p%20th%C3%AC%20URL%20%C4%91%C3%A3%20%C4%91%C6%B0%E1%BB%A3c%20chia%20s%E1%BA%BB%20v%E1%BA%ABn%20truy%20c%E1%BA%ADp%20%C4%91%C6%B0%E1%BB%A3c.md)

Yêu cầu:
- Mỗi ghi chú có một id duy nhất
- Ngắn nhất có thể
- Từ id có thể xác định được là ghi chú gì
- Hai ghi chú có cùng thời gian tạo có id khác nhau
- Dù có chuyển ghi chú đi đâu hoặc thay đổi tiêu đề, nội dung thế nào thì id cũng không đổi
- Nếu phát hiện có hai ghi chú có chung một id (VD: lúc lập kho mới thì sao chép tệp "Tự ngẫm nghĩ, trải nghiệm") thì...

Khi nhập ghi chú lại thì lấy tất cả id?

## Giải pháp
### Khi tạo thì kiểm tra id được tạo gần nhất rồi gán id trong frontmatter luôn
Cần một nơi tập trung để lưu id gần nhất. Khi tạo mới thì cần cập nhật

### Dùng thời gian tạo dưới dạng unix rồi chuyển sang hệ 64
### Xếp theo thứ tự tạo ra rồi gán id từ trên xuống dưới
Có một bảng để chuyển đổi từ id sang thời gian tạo

### Tên ghi chú chính là ID
Cần có cách để thống nhất lịch sử hình thành của ghi chú ở tất cả các máy. Về cơ bản mỗi ghi chú là một kho git
