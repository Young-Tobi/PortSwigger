# Detecting SQL Injection Vulnerabilities

Bạn có thể phát hiện lỗ hổng SQL Injection **bằng phương pháp thủ công** thông qua việc thực hiện một tập hợp các bài kiểm tra có hệ thống đối với **mọi điểm nhập liệu (entry point)** trong ứng dụng.

Thông thường, quá trình này bao gồm việc gửi các payload sau:

- Ký tự **dấu nháy đơn `'`** để kiểm tra xem ứng dụng có trả về lỗi SQL hoặc các hành vi bất thường hay không.
- Các cú pháp SQL đặc biệt, trong đó biểu thức:
  - Đánh giá về **giá trị gốc (ban đầu)** của tham số
  - Và đánh giá về **một giá trị khác**
  
  Sau đó so sánh sự khác biệt trong phản hồi của ứng dụng.
- Các điều kiện logic Boolean như:
  - `OR 1=1`
  - `OR 1=2`
  
  để quan sát sự khác biệt trong phản hồi của ứng dụng.
- Các payload được thiết kế để **gây ra độ trễ về thời gian** khi được thực thi trong câu lệnh SQL, từ đó phát hiện sự khác biệt về **thời gian phản hồi**.
- Các payload **OAST (Out-of-band Application Security Testing)** nhằm kích hoạt tương tác mạng ngoài băng (out-of-band) khi được thực thi trong câu lệnh SQL, và theo dõi các tương tác mạng phát sinh.

Ngoài ra, bạn có thể phát hiện phần lớn các lỗ hổng SQL Injection một cách nhanh chóng và đáng tin cậy bằng cách sử dụng **Burp Scanner**.

---
## SQL injection in different parts of the query
Phần lớn các lỗ hổng SQL Injection xảy ra trong **mệnh đề `WHERE` của câu lệnh `SELECT`**. 

Tuy nhiên, lỗ hổng SQL Injection **có thể xuất hiện ở bất kỳ vị trí nào trong câu truy vấn SQL**, cũng như trong **nhiều loại câu lệnh SQL khác nhau**. Một số vị trí phổ biến khác mà SQL Injection thường phát sinh bao gồm:

- Trong các câu lệnh `UPDATE`, tại **giá trị được cập nhật** hoặc trong **mệnh đề `WHERE`**
- Trong các câu lệnh `INSERT`, tại **giá trị được chèn vào**
- Trong các câu lệnh `SELECT`, tại **tên bảng hoặc tên cột**
- Trong các câu lệnh `SELECT`, tại **mệnh đề `ORDER BY`**
---
