| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351px |
| Bề rộng khung đặt lịch tính đến viền | 1012px | 351px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012px | 370,5px |
| Có phải kéo ngang mới đọc hết trang | có | ko |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30px/30px | 30px/37,5px |
1. **Khung đặt lịch rộng 100% vẫn tràn:** Mặc định `content-box` cộng thêm `padding` (`48px`) và `border` (`4px`) vào ngoài bề rộng `100%` (trên `main` cố định `960px` thành `1012px`), gây tràn; bật `box-sizing: border-box` và `main` rộng `90%` (`351px` ở `390px`) mới nằm gọn.


2. **Đệm, viền giữ `px` vẫn ổn khi chữ lớn:** Chữ dùng `rem` tự giãn theo cài đặt, còn `padding`/`border` `px` giữ viền và khoảng thở gọn, không phình bố cục nhờ `box-sizing: border-box` và `%`.
