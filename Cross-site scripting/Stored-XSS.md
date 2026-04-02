# Stored XSS (Stored Cross-Site Scripting)

Phần này giải thích **Stored XSS** là gì, mô tả tác động của các cuộc tấn công **Stored XSS**, và hướng dẫn cách phát hiện lỗ hổng này.

---

## Stored XSS là gì?

**Stored cross-site scripting** (còn được gọi là **second-order XSS** hoặc **persistent XSS**) xảy ra khi ứng dụng nhận dữ liệu từ nguồn không tin cậy và đưa dữ liệu đó vào các HTTP response sau này theo cách không an toàn.

### Ví dụ thực tế

Giả sử một trang web cho phép người dùng gửi bình luận trên các bài đăng blog, và các bình luận này được hiển thị cho người dùng khác. Người dùng gửi bình luận bằng HTTP request như sau:
```http
POST /post/comment HTTP/1.1
Host: vulnerable-website.com
Content-Length: 100

postId=3&comment=This+post+was+extremely+helpful.&name=Carlos+Montoya&email=carlos%40normal-user.net
```

Sau khi bình luận được gửi, bất kỳ người dùng nào truy cập bài đăng blog sẽ nhận được trong phản hồi của ứng dụng:
```html
<p>This post was extremely helpful.</p>
```

Nếu ứng dụng không thực hiện bất kỳ xử lý nào khác với dữ liệu, kẻ tấn công có thể gửi một **bình luận độc hại** như sau:
```html
<script>/* Bad stuff here... */</script>
```

Trong request của kẻ tấn công, bình luận này sẽ được **URL-encode** thành:
```
comment=%3Cscript%3E%2F*%2BBad%2Bstuff%2Bhere...%2B*%2F%3C%2Fscript%3E
```

Bất kỳ người dùng nào truy cập bài đăng blog sau đó sẽ nhận được:
```html
<p><script>/* Bad stuff here... */</script></p>
```

**Script** do kẻ tấn công cung cấp sẽ thực thi trong trình duyệt của người dùng nạn nhân, trong ngữ cảnh **phiên làm việc** của họ với ứng dụng.

---

## Tác động của tấn công Stored XSS

Nếu kẻ tấn công có thể kiểm soát một **script** được thực thi trong trình duyệt của nạn nhân, họ thường có thể **xâm phạm hoàn toàn** người dùng đó — tương tự như tác động của **Reflected XSS**.

### Điểm khác biệt then chốt so với Reflected XSS

Về khả năng khai thác, sự khác biệt chính giữa **Reflected XSS** và **Stored XSS** là:

- **Stored XSS** cho phép các cuộc tấn công **khép kín hoàn toàn trong ứng dụng**
- Kẻ tấn công **không cần** tìm cách bên ngoài để dụ người dùng thực hiện một request cụ thể
- Kẻ tấn công chỉ cần đặt **exploit** vào ứng dụng và **chờ đợi** người dùng gặp phải nó

### Ưu thế đặc biệt với người dùng đã đăng nhập

Tính chất khép kín của **Stored XSS** đặc biệt quan trọng khi lỗ hổng **XSS** chỉ ảnh hưởng đến những người dùng **đang đăng nhập**:

- Với **Reflected XSS**: Cuộc tấn công phải được **tính thời điểm chính xác** — người dùng bị dụ thực hiện request khi chưa đăng nhập sẽ không bị xâm phạm
- Với **Stored XSS**: Người dùng **chắc chắn đã đăng nhập** vào thời điểm họ gặp phải exploit

---

## Stored XSS trong các ngữ cảnh khác nhau

Có nhiều biến thể khác nhau của **Stored XSS**. Vị trí của dữ liệu được lưu trữ trong phản hồi của ứng dụng xác định:
- Loại **payload** nào cần thiết để khai thác
- Mức độ **tác động** của lỗ hổng

Ngoài ra, nếu ứng dụng thực hiện bất kỳ **validation** hoặc xử lý nào trên dữ liệu trước khi lưu trữ, hoặc tại thời điểm dữ liệu được đưa vào phản hồi, điều này thường ảnh hưởng đến loại **XSS payload** cần dùng.

---

## Cách phát hiện và kiểm tra lỗ hổng Stored XSS

Nhiều lỗ hổng **Stored XSS** có thể được phát hiện bằng **Burp Suite's web vulnerability scanner**.

Kiểm tra thủ công **Stored XSS** khó hơn **Reflected XSS** vì cần kiểm tra cả **entry points** lẫn **exit points**.

### Entry Points (Điểm đầu vào)

Các **entry point** mà dữ liệu do kẻ tấn công kiểm soát có thể đưa vào quá trình xử lý của ứng dụng bao gồm:

- Tham số hoặc dữ liệu trong **URL query string** và **message body**
- **URL file path**
- **HTTP request headers** (có thể không khai thác được với **Reflected XSS** nhưng vẫn cần xem xét)
- Các **kênh ngoài băng tần** mà kẻ tấn công có thể đưa dữ liệu vào ứng dụng, ví dụ:
  - Ứng dụng **webmail** xử lý dữ liệu nhận qua email
  - Ứng dụng hiển thị **Twitter feed** xử lý dữ liệu từ tweet của bên thứ ba
  - **News aggregator** bao gồm dữ liệu từ các trang web khác

### Exit Points (Điểm đầu ra)

Các **exit point** cho tấn công **Stored XSS** là tất cả các HTTP response có thể được trả về cho bất kỳ loại người dùng nào trong bất kỳ tình huống nào.

---

## Phương pháp kiểm tra

### Thách thức khi xác định liên kết Entry–Exit

Bước đầu tiên trong kiểm tra **Stored XSS** là xác định các **liên kết giữa entry và exit point**. Điều này khó vì:

- Dữ liệu gửi đến bất kỳ **entry point** nào có thể xuất hiện từ bất kỳ **exit point** nào. Ví dụ: **display name** do người dùng cung cấp có thể xuất hiện trong một **audit log** mờ nhạt chỉ hiển thị với một số người dùng
- Dữ liệu đang được lưu trữ thường dễ bị **ghi đè** do các hành động khác trong ứng dụng. Ví dụ: chức năng **tìm kiếm** có thể hiển thị danh sách tìm kiếm gần đây, nhanh chóng bị thay thế khi người dùng thực hiện tìm kiếm khác

### Phương pháp thực tế

Thay vì kiểm tra từng hoán vị riêng lẻ (không thực tế với ứng dụng nhiều trang), phương pháp thực tế hơn là:

1. **Làm việc có hệ thống** qua các **entry point**
2. Gửi một **giá trị cụ thể** vào từng entry point
3. **Theo dõi phản hồi** của ứng dụng để phát hiện trường hợp giá trị đã gửi xuất hiện
4. Chú ý đặc biệt đến các chức năng liên quan như **bình luận trên blog**
5. Khi phát hiện giá trị trong phản hồi, xác định xem dữ liệu có thực sự được **lưu trữ qua các request khác nhau** hay chỉ đơn giản là được phản chiếu trong phản hồi ngay lập tức

### Kiểm tra lỗ hổng cụ thể

Khi đã xác định được **liên kết giữa entry và exit point**, cần kiểm tra riêng từng liên kết:

1. Xác định **ngữ cảnh** trong phản hồi nơi dữ liệu được lưu trữ xuất hiện
2. Kiểm tra các **XSS payload ứng viên** phù hợp với ngữ cảnh đó

> Tại bước này, phương pháp kiểm tra **về cơ bản giống với kiểm tra Reflected XSS**.

---

## Summary

| Đặc điểm | Stored XSS | Reflected XSS |
|---|---|---|
| **Tên khác** | Persistent XSS, Second-order XSS | — |
| **Nguồn gốc payload** | Cơ sở dữ liệu (đã lưu trữ) | HTTP request hiện tại |
| **Cơ chế phát tán** | Tự động (khép kín trong ứng dụng) | Cần link/cơ chế bên ngoài |
| **Yêu cầu đăng nhập** | Đảm bảo nạn nhân đã đăng nhập | Phải tính thời điểm chính xác |
| **Mức độ nguy hiểm** | **Cao hơn** | Trung bình |
| **Phạm vi ảnh hưởng** | Mọi người dùng truy cập trang bị nhiễm | Người dùng truy cập link độc hại |

**Điểm mấu chốt cần nhớ:**
- **Stored XSS** nguy hiểm hơn **Reflected XSS** vì tấn công **tự động và khép kín** trong ứng dụng
- Cần kiểm tra cả **entry points** (đầu vào) lẫn **exit points** (đầu ra) — điểm khác biệt quan trọng so với kiểm tra **Reflected XSS**
- Đừng quên các **kênh ngoài băng tần** như email, tweet, dữ liệu từ bên thứ ba
- Khi phát hiện giá trị trong phản hồi, cần xác nhận dữ liệu được **lưu trữ thực sự** chứ không chỉ phản chiếu tức thì
- Sau khi xác định liên kết **entry–exit**, phương pháp kiểm tra payload **tương tự Reflected XSS**