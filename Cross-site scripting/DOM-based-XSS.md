# DOM-based XSS (DOM-based Cross-Site Scripting)

Phần này mô tả **DOM-based XSS**, giải thích cách phát hiện lỗ hổng **DOM XSS**, và hướng dẫn cách khai thác với các **source** và **sink** khác nhau.

---

## DOM-based XSS là gì?

Lỗ hổng **DOM-based XSS** thường phát sinh khi **JavaScript** lấy dữ liệu từ một **source** do kẻ tấn công kiểm soát (chẳng hạn như **URL**) và truyền dữ liệu đó đến một **sink** hỗ trợ thực thi mã động, như `eval()` hoặc `innerHTML`. Điều này cho phép kẻ tấn công thực thi **JavaScript độc hại**, thường dẫn đến việc chiếm quyền kiểm soát tài khoản của người dùng khác.

Để thực hiện tấn công **DOM-based XSS**, kẻ tấn công cần đặt dữ liệu vào một **source** để nó được truyền đến một **sink** và gây ra thực thi **JavaScript** tùy ý.

### Source phổ biến nhất

**Source** phổ biến nhất cho **DOM XSS** là **URL**, thường được truy cập thông qua đối tượng `window.location`. Kẻ tấn công có thể tạo một link dẫn nạn nhân đến trang dễ bị tấn công với **payload** trong phần **query string** và **fragment** của URL. Trong một số trường hợp (như trang 404 hoặc trang web chạy PHP), **payload** cũng có thể được đặt trong **path**.

---

## Cách kiểm tra DOM-based XSS

Phần lớn lỗ hổng **DOM XSS** có thể được phát hiện nhanh chóng bằng **Burp Suite's web vulnerability scanner**. Để kiểm tra thủ công, cần sử dụng trình duyệt có **developer tools** như **Chrome**, và kiểm tra từng **source** một cách riêng lẻ.

---

### Kiểm tra HTML Sinks

Để kiểm tra **DOM XSS** trong **HTML sink**:

1. Đặt một chuỗi **alphanumeric ngẫu nhiên** vào **source** (ví dụ: `location.search`)
2. Dùng **developer tools** để kiểm tra HTML và tìm vị trí chuỗi xuất hiện
3. Trong **Chrome developer tools**, dùng `Ctrl+F` (hoặc `Cmd+F` trên MacOS) để tìm kiếm trong **DOM**

> **Lưu ý quan trọng:** Tùy chọn **"View source"** của trình duyệt **không hoạt động** với kiểm tra **DOM XSS** vì nó không phản ánh các thay đổi được thực hiện trong HTML bởi **JavaScript**.

Với mỗi vị trí chuỗi xuất hiện trong **DOM**, cần xác định **ngữ cảnh** và tinh chỉnh đầu vào. Ví dụ: nếu chuỗi xuất hiện trong **thuộc tính có dấu ngoặc kép**, hãy thử chèn dấu ngoặc kép để thoát khỏi thuộc tính.

> **Lưu ý về URL-encoding:** **Chrome**, **Firefox** và **Safari** sẽ **URL-encode** `location.search` và `location.hash`, trong khi **IE11** và **Microsoft Edge** (pre-Chromium) thì không. Nếu dữ liệu bị **URL-encode** trước khi xử lý, tấn công **XSS** có thể không hoạt động.

---

### Kiểm tra JavaScript Execution Sinks

Kiểm tra **JavaScript execution sink** khó hơn vì đầu vào không nhất thiết xuất hiện trong **DOM**. Thay vào đó, cần dùng **JavaScript debugger**:

1. Tìm các vị trí trong mã **JavaScript** nơi **source** được tham chiếu — dùng `Ctrl+Shift+F` (hoặc `Cmd+Alt+F` trên MacOS) trong **Chrome developer tools** để tìm kiếm trong toàn bộ mã **JavaScript**
2. Thêm **break point** tại vị trí **source** được đọc và theo dõi cách giá trị được sử dụng
3. Nếu **source** được gán cho các biến khác, dùng lại chức năng tìm kiếm để theo dõi các biến đó xem chúng có được truyền đến **sink** không
4. Khi tìm thấy **sink** được gán dữ liệu từ **source**, dùng **debugger** để kiểm tra giá trị bằng cách di chuột qua biến trước khi nó được gửi đến **sink**

---

### Kiểm tra DOM XSS bằng DOM Invader

Việc xác định và khai thác **DOM XSS** thực tế có thể rất tốn thời gian, đặc biệt với **JavaScript** phức tạp và đã được **minify**. Nếu dùng trình duyệt tích hợp của **Burp**, có thể tận dụng tiện ích mở rộng **DOM Invader** để tự động hóa phần lớn công việc.

---

## Khai thác DOM XSS với các Source và Sink khác nhau

Về nguyên tắc, một trang web dễ bị **DOM-based XSS** nếu có đường dẫn thực thi qua đó dữ liệu có thể truyền từ **source** đến **sink**. Các **sink** khác nhau có thuộc tính và hành vi khác nhau ảnh hưởng đến khả năng khai thác.

### document.write sink

**`document.write`** hoạt động với các phần tử **script**, nên có thể dùng **payload** đơn giản:
```javascript
document.write('... <script>alert(document.domain)</script> ...');
```

> **Lưu ý:** Trong một số tình huống, nội dung được ghi vào `document.write` bao gồm ngữ cảnh bao quanh cần được xem xét. Ví dụ: có thể cần đóng một số phần tử hiện có trước khi dùng **JavaScript payload**.

---

### innerHTML sink

**`innerHTML`** không chấp nhận phần tử **script** trên bất kỳ trình duyệt hiện đại nào, và sự kiện **svg onload** cũng không kích hoạt. Do đó, cần dùng các phần tử thay thế như `img` hoặc `iframe` kết hợp với **event handler** như `onload` và `onerror`:
```javascript
element.innerHTML='... <img src=1 onerror=alert(document.domain)> ...'
```

---

## DOM XSS trong thư viện bên thứ ba

Các ứng dụng web hiện đại thường sử dụng các thư viện và framework bên thứ ba, một số trong đó cũng là các **source** và **sink** tiềm năng cho **DOM XSS**.

### DOM XSS trong jQuery

Với **jQuery**, cần chú ý đến các **sink** có thể thay đổi phần tử **DOM**. Ví dụ, hàm `attr()` của **jQuery** có thể thay đổi thuộc tính của phần tử **DOM**:
```javascript
$(function() {
    $('#backLink').attr("href",(new URLSearchParams(window.location.search)).get('returnUrl'));
});
```

Có thể khai thác bằng cách chỉnh sửa **URL** để **source** `location.search` chứa một **JavaScript URL** độc hại:
```
?returnUrl=javascript:alert(document.domain)
```

**Sink** tiềm năng khác trong **jQuery** là hàm **`$()`** selector, có thể được dùng để chèn các đối tượng độc hại vào **DOM**. Một lỗ hổng cổ điển sử dụng selector kết hợp với `location.hash`:
```javascript
$(window).on('hashchange', function() {
    var element = $(location.hash);
    element[0].scrollIntoView();
});
```

Khai thác lỗ hổng này có thể dùng **iframe** để kích hoạt sự kiện **hashchange** mà không cần tương tác người dùng:
```html
<iframe src="https://vulnerable-website.com#" onload="this.src+='<img src=1 onerror=alert(1)>'">
```

> **Lưu ý:** Các phiên bản **jQuery** mới hơn đã vá lỗ hổng này bằng cách ngăn chèn HTML vào selector khi đầu vào bắt đầu bằng ký tự `#`. Tuy nhiên, vẫn có thể tìm thấy mã dễ bị tấn công trong thực tế.

---

### DOM XSS trong AngularJS

Nếu framework **AngularJS** được sử dụng, có thể thực thi **JavaScript** mà không cần dấu ngoặc nhọn hay sự kiện. Khi trang web dùng thuộc tính **`ng-app`** trên một phần tử HTML, **AngularJS** sẽ thực thi **JavaScript** bên trong **dấu ngoặc nhọn kép** `{{ }}` — có thể xuất hiện trực tiếp trong HTML hoặc bên trong thuộc tính.

---

## DOM XSS kết hợp với Reflected và Stored Data

Một số lỗ hổng **DOM-based XSS** thuần túy khép kín trong một trang duy nhất. Tuy nhiên, **source** không chỉ giới hạn ở dữ liệu do trình duyệt cung cấp trực tiếp — chúng cũng có thể đến từ **server**.

### Reflected DOM XSS

Trong lỗ hổng **Reflected DOM XSS**, server xử lý dữ liệu từ request và đưa dữ liệu đó vào response. Dữ liệu được phản chiếu có thể được đặt vào một **JavaScript string literal** hoặc một mục dữ liệu trong **DOM**, chẳng hạn như một **form field**. Sau đó, một **script** trên trang xử lý dữ liệu được phản chiếu theo cách không an toàn và ghi vào **sink** nguy hiểm:
```javascript
eval('var data = "reflected string"');
```

### Stored DOM XSS

Trong lỗ hổng **Stored DOM XSS**, server nhận dữ liệu từ một request, lưu trữ nó, và sau đó đưa dữ liệu vào một response sau. Một **script** trong response sau đó chứa **sink** xử lý dữ liệu theo cách không an toàn:
```javascript
element.innerHTML = comment.author
```

---

## Danh sách Sinks dẫn đến DOM XSS

### JavaScript Sinks gốc

- `document.write()`
- `document.writeln()`
- `document.domain`
- `element.innerHTML`
- `element.outerHTML`
- `element.insertAdjacentHTML`
- `element.onevent`

### jQuery Sinks

- `add()`, `after()`, `append()`, `animate()`
- `insertAfter()`, `insertBefore()`, `before()`
- `html()`, `prepend()`
- `replaceAll()`, `replaceWith()`
- `wrap()`, `wrapInner()`, `wrapAll()`
- `has()`, `constructor()`, `init()`, `index()`
- `jQuery.parseHTML()`, `$.parseHTML()`

---

## Cách ngăn chặn DOM XSS

Ngoài các biện pháp chung cho lỗ hổng **DOM-based**, cần **tránh cho phép dữ liệu từ bất kỳ nguồn không tin cậy nào** được ghi động vào tài liệu HTML.

---

## Summary

| Khái niệm | Mô tả |
|---|---|
| **Source** | Nơi kẻ tấn công kiểm soát dữ liệu đầu vào (ví dụ: `location.search`, `location.hash`) |
| **Sink** | Nơi dữ liệu được xử lý nguy hiểm (ví dụ: `innerHTML`, `eval()`, `document.write()`) |
| **Taint flow** | Đường truyền dữ liệu từ **source** đến **sink** |

**Điểm mấu chốt cần nhớ:**
- **DOM XSS** xảy ra hoàn toàn **phía client** — không qua server
- **Source** phổ biến nhất là **URL** (`window.location`)
- Kiểm tra **HTML sink** dùng **developer tools**; kiểm tra **JavaScript execution sink** dùng **JavaScript debugger**
- **`innerHTML`** không chấp nhận `<script>` — dùng `<img onerror>` hoặc `<iframe onload>` thay thế
- Các thư viện bên thứ ba như **jQuery** và **AngularJS** cũng có thể là nguồn **sink** nguy hiểm
- **Reflected DOM XSS** và **Stored DOM XSS** là các biến thể kết hợp giữa **DOM XSS** và các loại **XSS** truyền thống