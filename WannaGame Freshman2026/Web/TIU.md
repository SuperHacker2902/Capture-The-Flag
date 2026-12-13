# TIU

<img width="1897" height="902" alt="image" src="https://github.com/user-attachments/assets/883dbce1-037e-4686-b74a-4807217485f1" />

**1. Hướng tiếp cận:**
- Kiểm tra từng đường link trong source code của web thì phát hiện URL của tấm hình có sử dụng biến `url`  để chèn địa chỉ

<img width="1581" height="782" alt="image" src="https://github.com/user-attachments/assets/469c83c7-700c-424f-86dd-d61b82b47f64" />

⟹ Liên tưởng đến lỗ hỏng **SSRF**

**2. Khai thác lỗ hỏng:**
- Kiểm tra file `app.py` thì thấy trang web sử dụng thư viện `redis`
- Để chạy lệnh **Redis**, mở **Docker** và nhập `redis-cli`

<img width="1618" height="522" alt="image" src="https://github.com/user-attachments/assets/29f5478c-97c9-4fc2-8187-ed0c53d02726" />


- Nhập lệnh `info` để xem thông tin và trạng thái hoạt động của **Redis Server**

<img width="1615" height="845" alt="image" src="https://github.com/user-attachments/assets/471619e4-7062-4d84-a474-498a65550cc4" />

- Đọc cheatsheet của **PayloadsAllTheThings** thì thấy có thể khai thác lỗ hỏng **SSRF** trên **Redis** bằng phương thức Gopher

Link: https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Server%20Side%20Request%20Forgery/SSRF-Advanced-Exploitation.md

<img width="1342" height="250" alt="image" src="https://github.com/user-attachments/assets/b9cbc0e0-76be-49ab-9a6a-58747ea3de75" />

- Tạo thử đường link **Gopher** chạy lệnh `info`

<img width="1452" height="733" alt="image" src="https://github.com/user-attachments/assets/f717b34b-5e0b-4db5-b064-850a4f69d84f" />


- Đọc file `init.py` thì thấy web có sử dụng hàm `hset` với flag

<img width="663" height="202" alt="image" src="https://github.com/user-attachments/assets/78d93a50-5394-40e2-9240-f45cb2c7777e" />

- Sau khi tra cứu thì thấy `hset` là lệnh trong **Redis** để thêm hoặc cập nhật một hoặc nhiều field trong một Hash và lệnh để lấy tất cả các cặp field-value của một Hash là `hgetall`

<img width="883" height="582" alt="image" src="https://github.com/user-attachments/assets/e968bb64-9e08-4a1e-af89-b6d497711311" />

- Trang web chặn `localhost` và các **hostname** tương tự với biến `url`

<img width="1230" height="22" alt="image" src="https://github.com/user-attachments/assets/e9e480ef-611f-42fc-a09f-56b323ecf0c9" />

  
- Đọc cheatsheet của **Payload Playground** thì thấy có thể thay thế `localhost` bằng `localtest.me`

<img width="1255" height="577" alt="image" src="https://github.com/user-attachments/assets/ec0a45df-cd5d-4ba6-a74b-2b4c58b81ad6" />

- Port mặc định của **Redis** là 6379

<img width="642" height="23" alt="image" src="https://github.com/user-attachments/assets/a7e09aba-885e-4cce-905b-7c2f9eb8e90a" />

  
- Tạo đường link **Gopher**: `gopher://localtest.me:6379/_hgetall%20flags` (Sau khi dán vào link phải chuyển dấu `%` thành `%25` theo **URL Encoding**)

<img width="1463" height="311" alt="image" src="https://github.com/user-attachments/assets/b802df4d-71af-400c-8d3a-89783dba273e" />

## Flag
W1{n1c3_7rY_d1ddy}
