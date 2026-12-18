# Ghi chép thiết kế – Trang vườn rau Luống Xanh

## Mình định làm gì
Người xem chủ yếu là các bác lớn tuổi, cầm điện thoại đọc giữa trời nắng, nên mình ưu tiên chữ đen đậm trên nền sáng và cỡ chữ to. Về màu, mình lấy cảm giác của khu vườn: nền màu kem, tiêu đề xanh lá thẫm, còn lịch thu hoạch dùng màu nâu đất để mắt dừng lại ở đó đầu tiên.

## Chọn màu
Mọi chữ đều đặt trên nền trang `#f7f5ec`. Tỷ lệ tương phản mình tính trước bằng công thức WCAG rồi sẽ đối chiếu lại với DevTools.

| Vai trò | HEX | Dùng cho | Nền | Tương phản |
|---|---|---|---|---|
| Nền trang | `#f7f5ec` | toàn trang | – | – |
| Chữ chính | `#1f2a1c` | đoạn văn, mục danh sách, ô bảng | `#f7f5ec` | 13,67 : 1 |
| Màu chính | `#1e5a2e` | h1, h2, menu điều hướng | `#f7f5ec` | 7,52 : 1 |
| Màu nhấn | `#8a3a0f` | ba dòng lịch thu hoạch | `#f7f5ec` | 7,14 : 1 |
| Chữ phụ | `#55594f` | dòng chân trang | `#f7f5ec` | 6,57 : 1 |
| Liên kết trong bài | `#174ea6` | "nội quy vườn" | `#f7f5ec` | 7,18 : 1 |

Chữ chính cần tối thiểu 7 : 1 và đang đạt 13,67 : 1. Các màu còn lại cần tối thiểu 4,5 : 1 và đều cao hơn mức đó.

## Chữ và khoảng dòng
- Họ phông: `"Segoe UI", Verdana, Arial, sans-serif`. Cả ba đều có sẵn trên máy, cuối danh sách là họ chung.
- Cỡ chữ đặt bằng `px`: thân bài 18 px, h2 26 px, h1 32 px.
- Chiều cao dòng 1,6 cho phần thân để các dòng không dính nhau khi xuống hàng trên màn hình hẹp.
- Liên kết trong bài đổi sang xanh dương và giữ gạch chân, vì vậy không bị lẫn với chữ thường.

## Các quy tắc đã viết

| Bộ chọn | Số phần tử khớp | Mục đích |
|---|---|---|
| `body` | 1 | nền, chữ chính, phông, cỡ chữ, chiều cao dòng |
| `h1, h2` | 5 | màu chính cho tiêu đề |
| `h1` | 1 | cỡ 32 px |
| `h2` | 4 | cỡ 26 px |
| `nav a` | 3 | màu chính, chữ đậm cho menu |
| `main p a` | 1 | liên kết trong bài |
| `.dong-thu-hoach` | 3 | màu nhấn cho lịch thu hoạch |
| `table` | 1 | gộp viền ô |
| `th, td` | 6 | khoảng đệm, căn trái |
| `footer p` | 1 | chữ phụ |

## Kiểm tra lại sau khi làm

| Kiểm cái gì | Dùng gì | Thấy gì |
|---|---|---|
| Chữ chính | Bảng chọn màu, ngăn Styles | `#1f2a1c` trên `#f7f5ec`: 13,67 : 1 |
| Tiêu đề và menu | Bảng chọn màu, ngăn Styles | `#1e5a2e` trên `#f7f5ec`: 7,52 : 1 |
| Lịch thu hoạch | Bảng chọn màu, ngăn Styles | `#8a3a0f` trên `#f7f5ec`: 7,14 : 1 |
| Chân trang | Bảng chọn màu, ngăn Styles | `#55594f` trên `#f7f5ec`: 6,57 : 1 |
| Liên kết trong bài | Bảng chọn màu và quan sát trang | `#174ea6` trên `#f7f5ec`: 7,18 : 1, có gạch chân |
| Cỡ chữ thân bài | Ngăn Computed | p, li, th, td, `nav a` đều 18 px |
| Không id, không `!important` | Tìm chuỗi trong `style.css` | không có chỗ nào |
| Hiển thị hai cỡ màn hình | Chế độ thiết bị của DevTools | 390 px và 1280 px đều không bị cuộn ngang |
