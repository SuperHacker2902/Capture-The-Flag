# Yuuka's suspicion
| Competition| WannaGame Freshman 2026 |
|:-:|:-:|
| Category | Web Exploitation |
| Vulnerability | Path Traversal |
## Solution
Post **Yuuka came by again** chứa thông tin hữu ích là cần phải truy cập file `students.json`

<img width="955" height="652" alt="image" src="https://github.com/user-attachments/assets/7b8c26f8-da81-43bc-8610-dcfe519382ee" />

Kiểm tra thử **Student Records** có link `http://45.122.249.68:10317/schale/files` là schale file mà Yuuka đề cập

<img width="1483" height="763" alt="image" src="https://github.com/user-attachments/assets/435d64a3-35e1-4dae-b224-eb218cdc9194" />

Kiểm thử link của từng tấm hình thì thấy có tấm hình chèn đường dẫn vào biến `name`

<img width="1547" height="898" alt="image" src="https://github.com/user-attachments/assets/d422a3ff-1a25-4fd2-8aa9-c5686d23a1f7" />

Sử dụng kĩ thuật **Path Traversal** để truy cập file `schale/files/students.json` 

<img width="1542" height="957" alt="image" src="https://github.com/user-attachments/assets/0116d9f7-3bd9-497e-9f4c-a554fe80cba4" />

Thấy file khả nghi là `schale_bank_transfer_2026-11.csv`, ta truy cập để xem thử file đó

<img width="1546" height="602" alt="image" src="https://github.com/user-attachments/assets/f55064ff-312b-4d6f-a322-a04460363897" />

## Flag
```
W1{1_kn3w_y0u_4r3_h1d1ng_s0m3th1ng_s3ns31}
```
