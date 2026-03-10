# What is SQL Injection?

**SQL Injection (SQLi)** là một lỗ hổng bảo mật web cho phép kẻ tấn công can thiệp vào các câu truy vấn mà ứng dụng gửi tới cơ sở dữ liệu. Điều này có thể cho phép kẻ tấn công truy cập vào những dữ liệu mà bình thường họ không được phép xem.

Những dữ liệu này có thể bao gồm:
- Thông tin của người dùng khác
- Dữ liệu nhạy cảm của hệ thống
- Bất kỳ dữ liệu nào mà ứng dụng có quyền truy cập

Trong nhiều trường hợp, kẻ tấn công không chỉ có khả năng **đọc dữ liệu**, mà còn có thể **chỉnh sửa hoặc xóa dữ liệu**, từ đó gây ra những thay đổi lâu dài đối với **nội dung**.

Trong một số tình huống nghiêm trọng, kẻ tấn công có thể **leo thang** một cuộc tấn công SQL Injection để:
- Xâm nhập vào **máy chủ nền (underlying server)**
- Tấn công các **hạ tầng back-end khác**
- Thực hiện các **tấn công từ chối dịch vụ (Denial-of-Service – DoS)**

