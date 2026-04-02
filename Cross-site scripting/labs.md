# APPRENTICE
## Bài 1: Reflected XSS into HTML context with nothing encoded

![alt text](images/image-13.png)

Bài lab chứa lỗ hổng reflected XSS trong chức năng `search`, mục tiêu của ta là khai thác để gọi hàm `alert`

Test thử chức năng search ta thấy nó hiện kết quả trả về cùng với dòng chữ X search results for 'ABC' như hình dưới

![alt text](images/image-1.png)

Vậy, input của ta sẽ được trả về hoàn toàn ra giao diện cho ta. Thử với input XSS như sau:
```html
`<script>alert(1)</script>`
```
Kết quả:

![alt text](images/image-2.png)
![alt text](images/image-3.png)

## Bài 2: Stored XSS into HTML context with nothing encoded

![alt text](images/image-4.png)
Bài lab chứa lỗ hổng stored cross-site scripting trong chức năng `comment`, mục tiêu của ta là khai thác để gọi hàm `alert`

Kiểm tra chức năng `comment` ta thấy nó có các mục input như sau:
![alt text](images/image-5.png)

Để test lỗi XSS, ta sẽ dùng payload như bài trên trong tất cả các field input. (Tuy nhiên server chỉ cho phép trên mục comment và name)
```html
`<script>alert(1)</script>`
```

Kết quả:
![alt text](images/image-6.png)
Quay trở về blog, popup hiện lên:
![alt text](images/image-8.png)

## Bài 3: DOM XSS in document.write sink using source location.search

![alt text](images/image-7.png)
Bài lab chưa lỗ hổng DOM-Based XSS trong chức năng search. Khai thác và gọi hàm alert.

- Kiểm tra source code ta thấy đoạn Javascript như sau:
  
![alt text](images/image-9.png)
Đoạn code thực hiện các bước sau:
1. Lấy giá trị tham số `search` từ URL:
```html
window.location.search
```
1. Gán giá trị đó vào biến `query`
2. Nếu `query` tồn tại -> gọi hàm `trackSearch(query)`
3. Hàm `trackSearch` sẽ chèn dữ liệu vào HTML bằng:
```
document.write(...)
```
Source (nguồn dữ liệu):
```html
(new URLSearchParams(window.location.search)).get('search')
```
Sink (điểm nguy hiểm):
```
document.write(...)
```
Để khai thác lỗ hổng, ta có payload:
```
https://0ade00240400e85e8103706300bd00e0.web-security-academy.net/?search="><script>alert(1)</script>
```
trong đó:
- `"` -> đóng attribute src
- `>` -> đóng thẻ `<img>`
- `<script>` -> chèn script độc hại

-> Trình duyệt sẽ thực thi JavaScript
![alt text](images/image-10.png)
- Kết quả:
  
![alt text](images/image-11.png)

## Bài 4: DOM XSS in document.write sink using source location.search inside a select element

![alt text](images/image-14.png)
Bài lab chứa lỗ hổng DOM-Based XSS trong chức năng `stock checker` khi nó sử dụng `document.write` để ghi giá trị tham số (trên URL) vào DOM. Khai thác và gọi hàm `alert`.

Mở source của trang web lên ta thấy phần code chứa lổ hỗng như sau:
![alt text](images/image-15.png)
Nếu trên URL có `storeId` nó sẽ ghi thêm 1 thẻ `option` vào DOM, nếu không thì nó ghi theo mặc định. (Các cửa hàng London, Paris, Milan).

Source (nguồn dữ liệu):
```
(new URLSearchParams(window.location.search)).get('storeId')
```
Sink (điểm nguy hiểm):
```
document.write(...)
```
Chỉ cần thêm url 1 param `storeId` với giá trị là payload XSS escape thẻ option là ta có thể khai thác được.

Ví dụ ta thêm &storeId=test123 thì nó sẽ ghi vào DOM như sau:
![alt text](images/image-16.png)

Chèn thêm payload sau vào URL:
```
&storeId="></select><img src=1 onerror=alert(1)>
```
![alt text](images/image-17.png)
- Kết quả:

![alt text](images/image-18.png)

## Bài 5: DOM XSS in innerHTML sink using source location.search
![alt text](images/image-19.png)
Bài lab chứa lỗi hổng DOM-Based XSS trong chức năng `search`, nó dùng hàm `innerHTML` để thay đổi content của 1 thẻ div dựa theo `search query`. Khai thác và gọi hàm `alert`.

Kiểm tra source code ta thấy đoạn script:
![alt text](images/image-20.png)
Đoạn code trên thực hiện các bước sau:
1. Lấy giá trị tham số `search` từ URL thông qua
```
window.location.search
```
2. Gán giá trị này vào biến `query`
3. Nếu `query` tòn tại, gọi hàm `doSearchQuery`
4. Hàm `doSearchQuery` sẽ chèn giá trị `query` vào phần tử HTML có id là `searchMessage` bằng thuộc tính `innerHTML`

Nội dung thẻ đó như sau:
![alt text](images/image-21.png)

Nội dung input của ta sẽ đc đặt thẳng vào nội dung thẻ span này, ta có thể khai thác trực tiếp mà không cần escape.

Vì innerHTML không chấp nhận thẻ script và cũng không thực thi các sự kiện svg onload, các để exploit là dùng thẻ img hoặc iframe.
```
?search=<img src=1 onerror=alert(1)>
```
![alt text](images/image-22.png)

- Kết quả:

![alt text](images/image-23.png)