# Yuuka's suspicion
| Competition| WannaGame Freshman 2026 |
|:-:|:-:|
| Category | Web Exploitation |
| Vulnerability | Path Traversal |
## Solution
Post **Yuuka came by again** chứa thông tin hữu ích là cần phải truy cập file `students.json`

<img width="955" height="652" alt="image" src="assets/img1.png" />

Kiểm tra thử **Student Records** có link `http://45.122.249.68:10317/schale/files` là schale file mà Yuuka đề cập

<img width="1483" height="763" alt="image" src="assets/img2.png" />

Kiểm thử link của từng tấm hình thì thấy có tấm hình chèn đường dẫn vào tham số `name`

<img width="1547" height="898" alt="image" src="assets/img3.png" />

Sử dụng kĩ thuật **Path Traversal** để truy cập file `schale/files/students.json` 

<img width="1542" height="957" alt="image" src="assets/img4.png" />

Thấy file khả nghi là `schale_bank_transfer_2026-11.csv`, ta truy cập để xem thử file đó

<img width="1546" height="602" alt="image" src="assets/img5.png" />

## Flag
```
W1{1_kn3w_y0u_4r3_h1d1ng_s0m3th1ng_s3ns31}
```
