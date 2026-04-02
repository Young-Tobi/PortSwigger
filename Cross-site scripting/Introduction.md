# Cross-Site Scripting (XSS)

Phần này giải thích **XSS** là gì, mô tả các loại lỗ hổng **XSS** khác nhau, và hướng dẫn cách phát hiện cũng như ngăn chặn chúng.

---

## XSS là gì?

**Cross-site scripting** (hay **XSS**) là một lỗ hổng bảo mật web cho phép kẻ tấn công can thiệp vào các tương tác của người dùng với ứng dụng bị ảnh hưởng. Nó cho phép kẻ tấn công vượt qua **same origin policy** — cơ chế được thiết kế để cô lập các trang web khác nhau với nhau.

Lỗ hổng **XSS** thường cho phép kẻ tấn công:
- Giả mạo danh tính người dùng nạn nhân
- Thực hiện bất kỳ hành động nào mà người dùng có thể thực hiện
- Truy cập bất kỳ dữ liệu nào mà người dùng có quyền truy cập

Nếu nạn nhân có **quyền truy cập đặc quyền** trong ứng dụng, kẻ tấn công có thể giành toàn quyền kiểm soát toàn bộ chức năng và dữ liệu của ứng dụng.

---

## XSS hoạt động như thế nào?

**XSS** hoạt động bằng cách thao túng một trang web dễ bị tấn công để nó trả về **JavaScript độc hại** cho người dùng. Khi đoạn mã độc được thực thi trong trình duyệt của nạn nhân, kẻ tấn công có thể hoàn toàn chiếm quyền kiểm soát tương tác của họ với ứng dụng.

### Proof of Concept (PoC) cho XSS

Bạn có thể xác nhận hầu hết các loại lỗ hổng **XSS** bằng cách chèn một **payload** khiến trình duyệt của bạn thực thi một đoạn **JavaScript** tùy ý. Hàm `alert()` từ lâu đã được dùng phổ biến cho mục đích này vì nó ngắn gọn, vô hại và dễ nhận biết khi được gọi thành công.

> **Lưu ý với Chrome:** Từ phiên bản 92 trở đi (20/07/2021), các **cross-origin iframe** bị ngăn không cho gọi `alert()`. Trong trường hợp này, nên dùng hàm `print()` thay thế.

---

## Các loại tấn công XSS

Có ba loại tấn công **XSS** chính:

1. **Reflected XSS** — Script độc hại đến từ HTTP request hiện tại
2. **Stored XSS** — Script độc hại đến từ cơ sở dữ liệu của trang web
3. **DOM-based XSS** — Lỗ hổng nằm ở phía **client-side** thay vì **server-side**

---

### 1. Reflected Cross-Site Scripting

**Reflected XSS** là dạng đơn giản nhất của **cross-site scripting**. Nó xảy ra khi ứng dụng nhận dữ liệu từ một HTTP request và đưa dữ liệu đó vào phản hồi ngay lập tức theo cách không an toàn.

**Ví dụ lỗ hổng Reflected XSS:**
```
https://insecure-website.com/status?message=All+is+well.
```
```html
<p>Status: All is well.</p>
```

Kẻ tấn công có thể dễ dàng tạo ra một URL tấn công như sau:
```
https://insecure-website.com/status?message=<script>/* Bad stuff here... */</script>
```
```html
<p>Status: <script>/* Bad stuff here... */</script></p>
```

Nếu người dùng truy cập URL do kẻ tấn công tạo ra, **script** sẽ thực thi trong trình duyệt của người dùng trong ngữ cảnh **phiên làm việc** của họ với ứng dụng.

---

### 2. Stored Cross-Site Scripting

**Stored XSS** (còn gọi là **persistent XSS** hoặc **second-order XSS**) xảy ra khi ứng dụng nhận dữ liệu từ nguồn không tin cậy và đưa dữ liệu đó vào các HTTP response sau này theo cách không an toàn.

Dữ liệu có thể được gửi đến ứng dụng qua HTTP request, ví dụ:
- **Bình luận** trên bài đăng blog
- **Nickname** người dùng trong phòng chat
- **Thông tin liên hệ** trong đơn hàng khách hàng

**Ví dụ lỗ hổng Stored XSS:**

Ứng dụng bảng tin cho phép người dùng gửi tin nhắn hiển thị cho người dùng khác:
```html
<p>Hello, this is my message!</p>
```

Kẻ tấn công có thể gửi một tin nhắn tấn công người dùng khác:
```html
<p><script>/* Bad stuff here... */</script></p>
```

---

### 3. DOM-based Cross-Site Scripting

**DOM-based XSS** xảy ra khi ứng dụng chứa **JavaScript phía client** xử lý dữ liệu từ nguồn không tin cậy theo cách không an toàn, thường bằng cách ghi dữ liệu đó trở lại **DOM**.

**Ví dụ lỗ hổng DOM-based XSS:**
```javascript
var search = document.getElementById('search').value;
var results = document.getElementById('results');
results.innerHTML = 'You searched for: ' + search;
```

Nếu kẻ tấn công kiểm soát được giá trị của **input field**, họ có thể tạo ra một giá trị độc hại:
```html
You searched for: <img src=1 onerror='/* Bad stuff here... */'>
```

Trong trường hợp thông thường, **input field** sẽ được lấy dữ liệu từ một phần của HTTP request (ví dụ: tham số **URL query string**), cho phép kẻ tấn công thực hiện tấn công bằng URL độc hại, tương tự như **Reflected XSS**.

---

## XSS có thể được dùng để làm gì?

Kẻ tấn công khai thác lỗ hổng **cross-site scripting** thường có thể:

- **Giả mạo** hoặc mạo danh người dùng nạn nhân
- Thực hiện **bất kỳ hành động** nào mà người dùng có thể thực hiện
- Đọc **bất kỳ dữ liệu** nào mà người dùng có thể truy cập
- Đánh cắp **thông tin đăng nhập** của người dùng
- Thực hiện **defacement** (thay đổi giao diện) ảo của trang web
- Chèn **trojan** vào trang web

---

## Tác động của lỗ hổng XSS

Tác động thực tế của một cuộc tấn công **XSS** phụ thuộc vào tính chất của ứng dụng, chức năng, dữ liệu và trạng thái của người dùng bị xâm phạm:

- **Ứng dụng brochureware** (tất cả người dùng ẩn danh, thông tin công khai): Tác động thường **tối thiểu**
- **Ứng dụng chứa dữ liệu nhạy cảm** (giao dịch ngân hàng, email, hồ sơ y tế): Tác động thường **nghiêm trọng**
- **Người dùng bị xâm phạm có quyền đặc quyền**: Tác động thường **nghiêm trọng ở mức tối đa**, cho phép kẻ tấn công kiểm soát hoàn toàn ứng dụng và xâm phạm tất cả người dùng cùng dữ liệu của họ

---

## Cách phát hiện và kiểm tra lỗ hổng XSS

- **Công cụ tự động:** Hầu hết các lỗ hổng **XSS** có thể được phát hiện nhanh chóng bằng **Burp Suite's web vulnerability scanner**

- **Kiểm tra thủ công Reflected và Stored XSS:** Gửi một chuỗi ký tự đơn giản (alphanumeric ngắn) vào mọi điểm đầu vào, xác định nơi đầu vào được trả về trong HTTP response, và kiểm tra từng vị trí

- **Kiểm tra thủ công DOM-based XSS:** Đặt đầu vào đơn giản vào tham số URL, dùng **developer tools** của trình duyệt để tìm kiếm trong **DOM**, và kiểm tra từng vị trí xem có thể khai thác không. Với các **DOM XSS** phức tạp hơn (như `document.cookie` hoặc `setTimeout`), cần review mã **JavaScript** trực tiếp

---

## Content Security Policy (CSP)

**Content Security Policy (CSP)** là một cơ chế trình duyệt nhằm giảm thiểu tác động của **cross-site scripting** và một số lỗ hổng khác. Nếu ứng dụng triển khai **CSP** có hành vi giống **XSS**, **CSP** có thể cản trở hoặc ngăn chặn khai thác lỗ hổng. Tuy nhiên, **CSP** thường có thể bị vượt qua để cho phép khai thác lỗ hổng bên dưới.

---

## Dangling Markup Injection

**Dangling markup injection** là một kỹ thuật có thể được sử dụng để thu thập dữ liệu cross-domain trong các tình huống mà không thể thực hiện khai thác **XSS** đầy đủ do **input filter** hoặc các biện pháp bảo vệ khác. Kỹ thuật này thường có thể được khai thác để thu thập thông tin nhạy cảm hiển thị với người dùng khác, bao gồm **CSRF token** có thể được dùng để thực hiện các hành động trái phép thay mặt người dùng.

---

## Cách ngăn chặn tấn công XSS

Ngăn chặn **cross-site scripting** đôi khi đơn giản nhưng cũng có thể rất khó tùy thuộc vào độ phức tạp của ứng dụng. Nhìn chung, việc ngăn chặn hiệu quả cần kết hợp các biện pháp sau:

- **Filter đầu vào khi nhận:** Tại điểm nhận đầu vào của người dùng, **filter** nghiêm ngặt nhất có thể dựa trên những gì được mong đợi hoặc hợp lệ
- **Encode dữ liệu khi xuất:** Tại điểm xuất dữ liệu do người dùng kiểm soát trong HTTP response, **encode** đầu ra để ngăn nó bị hiểu là nội dung active. Tùy thuộc vào ngữ cảnh đầu ra, có thể cần kết hợp **HTML, URL, JavaScript và CSS encoding**
- **Sử dụng response header phù hợp:** Dùng header `Content-Type` và `X-Content-Type-Options` để đảm bảo trình duyệt diễn giải response đúng cách
- **Content Security Policy (CSP):** Là **tuyến phòng thủ cuối cùng**, dùng **CSP** để giảm mức độ nghiêm trọng của các lỗ hổng **XSS** vẫn còn tồn tại

---

## Câu hỏi thường gặp

**Lỗ hổng XSS phổ biến như thế nào?**
**XSS** rất phổ biến và có lẽ là lỗ hổng bảo mật web xảy ra thường xuyên nhất.

**Tấn công XSS phổ biến như thế nào?**
Khó có được dữ liệu đáng tin cậy về các cuộc tấn công **XSS** trong thực tế, nhưng nó có lẽ ít bị khai thác hơn so với các lỗ hổng khác.

**Sự khác biệt giữa XSS và CSRF là gì?**
**XSS** liên quan đến việc khiến trang web trả về **JavaScript độc hại**, trong khi **CSRF** liên quan đến việc dụ người dùng nạn nhân thực hiện các hành động họ không có ý định thực hiện.

**Sự khác biệt giữa XSS và SQL injection là gì?**
**XSS** là lỗ hổng **client-side** nhắm vào người dùng ứng dụng khác, trong khi **SQL injection** là lỗ hổng **server-side** nhắm vào **cơ sở dữ liệu** của ứng dụng.

**Cách ngăn chặn XSS trong PHP?**
**Filter** đầu vào bằng whitelist các ký tự được phép và dùng type hints hoặc type casting. **Escape** đầu ra bằng `htmlentities` và `ENT_QUOTES` cho ngữ cảnh HTML, hoặc dùng **JavaScript Unicode escapes** cho ngữ cảnh JavaScript.

**Cách ngăn chặn XSS trong Java?**
**Filter** đầu vào bằng whitelist các ký tự được phép và dùng thư viện như **Google Guava** để HTML-encode đầu ra cho ngữ cảnh HTML, hoặc dùng **JavaScript Unicode escapes** cho ngữ cảnh JavaScript.

---

## Summary

| Loại XSS | Nguồn gốc | Phạm vi |
|---|---|---|
| **Reflected XSS** | HTTP request hiện tại | Client-side |
| **Stored XSS** | Cơ sở dữ liệu (persistent) | Client-side |
| **DOM-based XSS** | Xử lý JavaScript phía client | Client-side |

**Điểm mấu chốt cần nhớ:**
- **XSS** cho phép kẻ tấn công thực thi **JavaScript** tùy ý trong trình duyệt của nạn nhân
- Ba loại chính: **Reflected**, **Stored**, **DOM-based**
- Biện pháp phòng thủ: **filter đầu vào**, **encode đầu ra**, **CSP**, **response header** phù hợp
- **Stored XSS** nguy hiểm hơn **Reflected XSS** vì nó tự động ảnh hưởng đến mọi người dùng truy cập trang bị nhiễm
- **CSP** là **tuyến phòng thủ cuối cùng**, không phải giải pháp thay thế cho các biện pháp khác