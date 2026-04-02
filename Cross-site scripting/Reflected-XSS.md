# Reflected XSS (Reflected Cross-Site Scripting)

Phần này giải thích **Reflected XSS** là gì, mô tả tác động của các cuộc tấn công **Reflected XSS**, và hướng dẫn cách phát hiện lỗ hổng này.

---

## Reflected XSS là gì?

**Reflected cross-site scripting** (hay **Reflected XSS**) xảy ra khi ứng dụng nhận dữ liệu từ một HTTP request và đưa dữ liệu đó vào phản hồi ngay lập tức theo cách không an toàn.

**Ví dụ:** Giả sử một trang web có chức năng tìm kiếm nhận từ khóa tìm kiếm do người dùng cung cấp qua tham số URL:
```
https://insecure-website.com/search?term=gift
```

Ứng dụng hiển thị lại từ khóa tìm kiếm trong phản hồi:
```html
<p>You searched for: gift</p>
```

Nếu ứng dụng không thực hiện bất kỳ xử lý nào khác với dữ liệu đó, kẻ tấn công có thể tạo ra một cuộc tấn công như sau:
```
https://insecure-website.com/search?term=<script>/* Bad stuff here... */</script>
```

URL này dẫn đến phản hồi:
```html
<p>You searched for: <script>/* Bad stuff here... */</script></p>
```

Nếu một người dùng khác truy cập URL do kẻ tấn công tạo ra, **script** do kẻ tấn công cung cấp sẽ thực thi trong trình duyệt của nạn nhân, trong ngữ cảnh **phiên làm việc** của họ với ứng dụng.

---

## Tác động của tấn công Reflected XSS

Nếu kẻ tấn công có thể kiểm soát một **script** được thực thi trong trình duyệt của nạn nhân, họ thường có thể **xâm phạm hoàn toàn** người dùng đó. Cụ thể, kẻ tấn công có thể:

- Thực hiện **bất kỳ hành động** nào trong ứng dụng mà người dùng có thể thực hiện
- Xem **bất kỳ thông tin** nào mà người dùng có thể xem
- Chỉnh sửa **bất kỳ thông tin** nào mà người dùng có thể chỉnh sửa
- Khởi tạo tương tác với **người dùng ứng dụng khác**, bao gồm các cuộc tấn công độc hại, sẽ có vẻ xuất phát từ người dùng nạn nhân ban đầu

### Cơ chế phát tán tấn công

Kẻ tấn công có thể dụ nạn nhân thực hiện một request mà họ kiểm soát thông qua nhiều cách:
- Đặt **link** trên trang web do kẻ tấn công kiểm soát
- Đặt **link** trên trang web khác cho phép tạo nội dung
- Gửi **link** qua email, tweet hoặc tin nhắn khác

Cuộc tấn công có thể nhắm mục tiêu trực tiếp vào một người dùng cụ thể, hoặc là cuộc tấn công **bừa bãi** nhắm vào bất kỳ người dùng nào của ứng dụng.

> **Lưu ý:** Do cần có cơ chế phát tán bên ngoài, tác động của **Reflected XSS** thường **ít nghiêm trọng hơn Stored XSS** — nơi mà một cuộc tấn công khép kín có thể được thực hiện ngay bên trong ứng dụng dễ bị tấn công.

---

## Reflected XSS trong các ngữ cảnh khác nhau

Có nhiều biến thể khác nhau của **Reflected XSS**. Vị trí của dữ liệu được phản chiếu trong phản hồi của ứng dụng xác định:
- Loại **payload** nào cần thiết để khai thác
- Mức độ **tác động** của lỗ hổng

Ngoài ra, nếu ứng dụng thực hiện bất kỳ **validation** hoặc xử lý nào trên dữ liệu đã gửi trước khi phản chiếu, điều này thường ảnh hưởng đến loại **XSS payload** cần dùng.

---

## Cách phát hiện và kiểm tra lỗ hổng Reflected XSS

Hầu hết các lỗ hổng **Reflected XSS** có thể được phát hiện nhanh chóng bằng **Burp Suite's web vulnerability scanner**.

Kiểm tra thủ công bao gồm các bước sau:

### Bước 1 — Kiểm tra mọi điểm đầu vào
Kiểm tra riêng từng **entry point** cho dữ liệu trong HTTP request của ứng dụng, bao gồm:
- Tham số trong **URL query string**
- Dữ liệu trong **message body**
- **URL file path**
- **HTTP headers** (mặc dù hành vi XSS chỉ có thể kích hoạt qua một số header nhất định có thể không khai thác được trong thực tế)

### Bước 2 — Gửi giá trị alphanumeric ngẫu nhiên
Với mỗi **entry point**, gửi một **giá trị ngẫu nhiên duy nhất** và xác định xem giá trị đó có được phản chiếu trong phản hồi hay không.

- Giá trị nên đủ ngắn và chỉ chứa **ký tự alphanumeric** để vượt qua hầu hết **input validation**
- Nhưng phải đủ dài để tránh trùng khớp ngẫu nhiên trong phản hồi
- **Khoảng 8 ký tự alphanumeric ngẫu nhiên** thường là lý tưởng
- Có thể dùng **Burp Intruder's number payloads** với giá trị hex ngẫu nhiên

### Bước 3 — Xác định ngữ cảnh phản chiếu
Với mỗi vị trí trong phản hồi nơi giá trị ngẫu nhiên được phản chiếu, xác định **ngữ cảnh** của nó:
- Văn bản giữa các **HTML tag**
- Trong **thuộc tính tag** có thể có dấu ngoặc kép
- Trong **JavaScript string**
- v.v.

### Bước 4 — Kiểm tra payload ứng viên
Dựa trên ngữ cảnh phản chiếu, kiểm tra một **XSS payload** ban đầu sẽ kích hoạt thực thi **JavaScript** nếu được phản chiếu không thay đổi. Cách hiệu quả:
- Gửi request đến **Burp Repeater**
- Chèn **payload ứng viên** vào request
- Đặt **payload XSS** trước hoặc sau giá trị ngẫu nhiên ban đầu
- Dùng giá trị ngẫu nhiên làm từ khóa tìm kiếm trong view phản hồi của **Burp Repeater** để định vị nhanh vị trí phản chiếu

### Bước 5 — Kiểm tra các payload thay thế
Nếu **payload XSS** ứng viên bị ứng dụng chỉnh sửa hoặc chặn hoàn toàn, cần kiểm tra các **payload** và kỹ thuật thay thế có thể thực hiện tấn công **XSS** thành công dựa trên ngữ cảnh phản chiếu và loại **input validation** đang được áp dụng.

### Bước 6 — Kiểm tra tấn công trên trình duyệt thực
Nếu tìm thấy **payload** có vẻ hoạt động trong **Burp Repeater**, hãy chuyển cuộc tấn công sang trình duyệt thực:
- Dán URL vào thanh địa chỉ, hoặc
- Chỉnh sửa request trong **Burp Proxy's intercept view**

Thường tốt nhất là thực thi một đoạn **JavaScript** đơn giản như:
```javascript
alert(document.domain)
```
Điều này sẽ kích hoạt một **popup** hiển thị trong trình duyệt nếu cuộc tấn công thành công.

---

## Câu hỏi thường gặp

**Sự khác biệt giữa Reflected XSS và Stored XSS là gì?**
**Reflected XSS** xảy ra khi ứng dụng lấy đầu vào từ HTTP request và nhúng đầu vào đó vào phản hồi **ngay lập tức** theo cách không an toàn. Với **Stored XSS**, ứng dụng thay vào đó lưu trữ đầu vào và nhúng nó vào phản hồi **sau này** theo cách không an toàn.

**Sự khác biệt giữa Reflected XSS và Self-XSS là gì?**
**Self-XSS** liên quan đến hành vi ứng dụng tương tự **Reflected XSS** thông thường, tuy nhiên nó không thể được kích hoạt theo cách thông thường qua URL được tạo sẵn hoặc cross-domain request. Thay vào đó, lỗ hổng chỉ được kích hoạt nếu chính nạn nhân gửi **XSS payload** từ trình duyệt của họ. Thực hiện tấn công **Self-XSS** thường liên quan đến **social engineering** nạn nhân dán đầu vào do kẻ tấn công cung cấp vào trình duyệt. Do đó, nó thường được coi là vấn đề có **tác động thấp**.

---

## Summary

| Đặc điểm | Reflected XSS | Stored XSS | Self-XSS |
|---|---|---|---|
| **Nguồn gốc payload** | HTTP request hiện tại | Cơ sở dữ liệu | Trình duyệt của nạn nhân |
| **Cơ chế phát tán** | Link bên ngoài | Tự động (trang bị nhiễm) | Social engineering |
| **Mức độ nguy hiểm** | Trung bình | Cao | Thấp |
| **Phạm vi ảnh hưởng** | Người dùng truy cập link | Mọi người dùng truy cập trang | Chỉ nạn nhân tự kích hoạt |

**Điểm mấu chốt cần nhớ:**
- **Reflected XSS** yêu cầu **cơ chế phát tán bên ngoài** (link, email, v.v.) — đây là điểm khác biệt chính so với **Stored XSS**
- Kiểm tra thủ công cần kiểm tra **mọi entry point**: query string, message body, URL path, HTTP headers
- Luôn xác định **ngữ cảnh phản chiếu** trước khi chọn **payload** phù hợp
- Xác nhận thành công bằng cách kiểm tra trên **trình duyệt thực**, không chỉ dựa vào **Burp Repeater**