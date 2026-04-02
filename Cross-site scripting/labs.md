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



