# TIU
| Competition| WannaGame Freshman 2026 |
|:-:|:-:|
| Category | Web Exploitation |
| Vulnerability | Server Side Request Forgery |
## Solution
Kiểm tra từng đường link trong source code của web thì phát hiện URL của tấm hình có sử dụng tham số `url`  để chèn địa chỉ

<img width="1581" height="782" alt="img1" src="assets/img1.png" />

⟹ Liên tưởng đến lỗ hỏng **SSRF**

Kiểm tra file `app.py` thì thấy trang web sử dụng thư viện `redis`

Để chạy lệnh **Redis**, mở **Docker** và nhập lệnh
```
redis-cli
```
<img width="1618" height="522" alt="img2" src="assets/img2.png" />


Để xem thông tin và trạng thái hoạt động của **Redis Server**, nhập lệnh
```
info
```
<img width="1615" height="845" alt="img3" src="assets/img3.png" />

Đọc cheatsheet của **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Server%20Side%20Request%20Forgery/SSRF-Advanced-Exploitation.md)** thì thấy có thể khai thác lỗ hỏng **SSRF** trên **Redis** bằng phương thức Gopher

Trang web chặn `localhost` và các **hostname** tương tự với biến `url`
```python
BLOCKED = ("localhost", "0.0.0.0", "::1", "127.", "0177.", "0x7f", "::ffff:", "0:0:0:0:0:0:0:1", "2130706433", "017700000001")
```
Đọc cheatsheet của **[Payload Playground](https://payloadplayground.com/)** thì thấy có thể thay thế `localhost` bằng `localtest.me`

<img width="1255" height="577" alt="img4" src="assets/img4.png" />


Tạo thử đường link **Gopher** chạy lệnh `info`

<img width="1452" height="733" alt="img5" src="assets/img5.png" />


Đọc file `init.py` thì thấy web có sử dụng hàm `hset` với flag
```python
def main():
    client = redis.Redis.from_url(REDIS_URL, decode_responses=True)

    if not client.exists("posts"):
        client.set("posts", json.dumps(POSTS, ensure_ascii=False))

    if not client.exists("flags"):
        client.hset("flags", secrets.token_hex(8), FLAG)
```
Sau khi tra cứu thì thấy `hset` là lệnh trong **Redis** để thêm hoặc cập nhật một hoặc nhiều field trong một Hash và lệnh để lấy tất cả các cặp field-value của một Hash là `hgetall`

<img width="883" height="582" alt="img6" src="assets/img6.png" />

Port mặc định của **Redis** là 6379
```python
REDIS_URL = os.environ.get("REDIS_URL", "redis://127.0.0.1:6379")
```
Tạo đường link **Gopher** (Sau khi dán vào link phải chuyển dấu `%` thành `%25` theo **URL Encoding**)
```
gopher://localtest.me:6379/_hgetall%20flags
``` 

<img width="1463" height="311" alt="img7" src="assets/img7.png" />

## Flag
```
W1{n1c3_7rY_d1ddy}
```
