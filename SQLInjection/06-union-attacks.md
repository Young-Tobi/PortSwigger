# SQL Injection UNION Attacks

Khi một ứng dụng bị lỗ hổng SQL Injection và kết quả của câu truy vấn được trả về trong response của ứng dụng, bạn có thể sử dụng từ khóa **`UNION`** để truy xuất dữ liệu từ các bảng khác trong cơ sở dữ liệu. Kỹ thuật này thường được gọi là **SQL Injection UNION attack**.

---

## UNION hoạt động như thế nào?
Từ khóa **`UNION`** cho phép bạn:
- Thực thi **một hoặc nhiều câu lệnh `SELECT` bổ sung**
- Sau đó **gộp (append)** kết quả của chúng vào kết quả của câu truy vấn ban đầu

### Ví dụ
```sql
SELECT a, b FROM table1
UNION
SELECT c, d FROM table2;
```
Câu truy vấn trên sẽ trả về một tập kết quả duy nhất gồm hai cột, trong đó:

Dữ liệu từ các cột a, b của table1

Và dữ liệu từ các cột c, d của table2

---

## Điều kiện để UNION hoạt động
Để một câu truy vấn UNION hoạt động hợp lệ, hai điều kiện quan trọng sau phải được thỏa mãn:

- Các câu truy vấn riêng lẻ phải trả về cùng số lượng cột

- Kiểu dữ liệu của từng cột giữa các câu truy vấn phải tương thích với nhau

Nếu một trong hai điều kiện trên không được đáp ứng, câu truy vấn sẽ bị lỗi.

---

## Khai thác SQL Injection bằng UNION

Để thực hiện một cuộc tấn công SQL Injection sử dụng UNION, bạn cần đảm bảo payload của mình thỏa mãn hai điều kiện trên. Thông thường, điều này yêu cầu bạn phải xác định:

- Số lượng cột mà câu truy vấn gốc đang trả về

- Những cột nào trong kết quả truy vấn gốc có kiểu dữ liệu phù hợp để chứa dữ liệu từ câu truy vấn được inject

---

# Xác định số lượng cột yêu cầu
Có 2 phương pháp để xác định có bao nhiêu cột được trả về từ câu truy vấn gốc:
- Chèn các mệnh đề `ORDER BY` và tăng chỉ số cột cho tới khi gặp lỗi
```
' ORDER BY 1--
' ORDER BY 2--
' ORDER BY 3--
etc.
```
Khi chỉ số cột vượt quá số lượng cột thực tế trong tập kết quả, cơ sở dữ liệu sẽ trả về lỗi như:

`The ORDER BY position number 3 is out of range of the number of items in the select list.`

- Gửi một loạt các gói dữ liệu `UNION SELECT` chỉ định số lượng giá trị `NULL` khác nhau
```
' UNION SELECT NULL--
' UNION SELECT NULL,NULL--
' UNION SELECT NULL,NULL,NULL--
etc.
```
Nếu số lượng giá trị `NULL` không khớp với số lượng cột, cơ sở dữ liệu sẽ trả về lỗi như:

`All queries combined using a UNION, INTERSECT or EXCEPT operator must have an equal number of expressions in their target lists.`

---

# Cú pháp cơ sở dữ liệu cụ thể

Cú pháp SQL có thể **khác nhau giữa các hệ quản trị cơ sở dữ liệu**. Khi thực hiện SQL Injection, việc hiểu rõ những khác biệt này là rất quan trọng để payload hoạt động chính xác.

---

## SQL Injection trên Oracle

Trên **Oracle**, mọi câu lệnh `SELECT` **bắt buộc phải sử dụng từ khóa `FROM`** và **chỉ định một bảng hợp lệ**.

Oracle cung cấp một bảng hệ thống dựng sẵn có tên là **`DUAL`**, thường được sử dụng khi cần thực hiện một câu lệnh `SELECT` mà không truy vấn dữ liệu từ bảng thực tế.

### Ví dụ payload SQL Injection trên Oracle
```
'UNION SELECT NULL FROM DUAL--
```

Để biết chi tiết hơn về cú pháp cơ sở dữ liệu cụ thể, có thể xem phần [SQL Injection Cheat Sheet](09-cheat-sheet.md)

---

# Finding Columns with a Useful Data Type

Một cuộc tấn công **SQL Injection sử dụng `UNION`** cho phép bạn truy xuất kết quả từ câu truy vấn được inject. Trong hầu hết các trường hợp, **dữ liệu quan trọng mà attacker muốn lấy thường ở dạng chuỗi (string)**, chẳng hạn như:
- Username
- Password
- Email
- API key

Do đó, bạn cần xác định **một hoặc nhiều cột trong kết quả của câu truy vấn gốc** có **kiểu dữ liệu là chuỗi**, hoặc **tương thích với dữ liệu chuỗi**.

---

## Xác định cột có thể chứa dữ liệu dạng chuỗi

Sau khi đã xác định được **số lượng cột** mà câu truy vấn gốc trả về, bước tiếp theo là **kiểm tra từng cột** để xem cột nào có thể chứa dữ liệu dạng chuỗi.

Cách thực hiện là gửi một loạt payload `UNION SELECT`, trong đó **chỉ một cột chứa giá trị chuỗi**, còn các cột khác được đặt là `NULL`.

---

### Ví dụ 

Giả sử câu truy vấn gốc trả về **4 cột**, bạn có thể lần lượt gửi các payload sau:

```
' UNION SELECT 'a', NULL, NULL, NULL--
' UNION SELECT NULL,'a',NULL,NULL--
' UNION SELECT NULL,NULL,'a',NULL--
' UNION SELECT NULL,NULL,NULL,'a'--
```
Nếu kiểu dữ liệu cột không tương thích với dữ liệu chuỗi, truy vấn được chèn sẽ gây ra lỗi cơ sở dữ liệu như:

`Conversion failed when converting the varchar value 'a' to data type int.`

---

# Using a SQL injection UNION attack to retrieve interesting data
Khi đã xác định được số lượng cột được trả về bởi truy vấn ban đầu và tìm ra những cột có thể chứa dữ liệu chuỗi, ta đã có thể truy xuất dữ liệu cần thiết.

Giả sử rằng:
- Truy vấn ban đầu trả về hai cột, cả hai đều có thể chứa dữ liệu dạng chuỗi.
- Điểm chèn là một chuỗi được đặt trong dấu ngoặc kép bên trong mệnh đề WHERE.
- Cơ sở dữ liệu chứa một bảng có tên là users với các cột username và password

Trong ví dụ này, ta có thể truy xuất nội dung của users bảng bằng cách nhập dữ liệu:
```
'UNION SELECT username, password FROM users--
```

---

# Retrieving Multiple Values Within a Single Column

Trong một số trường hợp, câu truy vấn gốc trong ví dụ trước chỉ trả về một cột duy nhất.

Khi đó, bạn vẫn có thể truy xuất nhiều giá trị cùng lúc trong một cột bằng cách nối (concatenate) các giá trị lại với nhau. 

Bạn nên thêm một ký tự phân tách (separator) để dễ dàng phân biệt các giá trị sau khi chúng được gộp chung.

---

## Ví dụ trên Oracle

Trên **Oracle**, bạn có thể gửi payload sau:

```sql
' UNION SELECT username || '~' || password FROM users--
