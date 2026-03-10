# Kiểm tra cơ sở dữ liệu trong các cuộc tấn công SQL injection

Để khai thác các lỗ hổng tấn công SQL injection, ta cần tìm kiếm thông tin về cơ sở dữ liệu, bao gồm:
- Loại và phiên bản phần mềm cơ sở dữ liệu
- Các bảng và cột mà cơ sở dữ liệu chứa

## Truy vấn loại và phiên bản cơ sở dữ liệu
- Xác định bằng cách chèn các truy vấn dành riêng cho hệ cơ sở dữ liệu đó
  + Microsoft, MySQL	`SELECT @@version`
  + Oracle	            `SELECT * FROM v$version`
  + PostgreSQL	        `SELECT version()`
  
## Liệt kê nội dung của cơ sở dữ liệu
- Hầu hết các loại cơ sở dữ liệu (trừ Oracle) đều có một tập hợp các khung nhìn gọi là lược đồ thông tin `information_schema.tables`. Lược đồ này cung cấp thông tin về cơ sở dữ liệu
```
SELECT * FROM information_schema.tables
```
- Kết quả trả về sẽ có dạng:
```
TABLE_CATALOG  TABLE_SCHEMA  TABLE_NAME  TABLE_TYPE
=====================================================
MyDatabase     dbo           Products    BASE TABLE
MyDatabase     dbo           Users       BASE TABLE
MyDatabase     dbo           Feedback    BASE TABLE
```
- Sau đó truy vấn `information_schema.columns` để liệt kê các cột trong từng bảng riêng lẻ
```
SELECT * FROM information_schema.columns WHERE table_name = 'Users'
```
- Kết quả trả về sẽ có dạng:
```
TABLE_SCHEMA  TABLE_NAME  COLUMN_NAME  DATA_TYPE
=================================================================
MyDatabase     dbo           Users       UserId       int
MyDatabase     dbo           Users       Username     varchar
MyDatabase     dbo           Users       Password     varchar
```

## Liệt kê nội dung của cơ sở dữ liệu Oracle
Trên Oracle, bạn có thể tìm thấy thông tin tương tự như sau:

- Bạn có thể liệt kê các bảng bằng cách truy vấn all_tables:
```
SELECT * FROM all_tables
```
- Bạn có thể liệt kê các cột bằng cách truy vấn all_tab_columns:
```
SELECT * FROM all_tab_columns WHERE table_name = 'USERS'
```