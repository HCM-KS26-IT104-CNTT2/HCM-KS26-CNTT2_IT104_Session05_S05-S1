## S1. Bảng màu dễ đọc cho trang vườn rau cộng đồng

- Mức: Sáng tạo (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: màu, mã HEX, tỷ lệ tương phản, thuộc tính chữ (Lesson 02); lớp và bộ chọn hậu duệ (Lesson 03); tệp ngoài (Lesson 01)

**Bối cảnh.** Vườn rau Luống Xanh của khu tập thể Gò Mây có trang thông báo lịch thu hoạch, nhiều người xem là các bác lớn tuổi, đọc ngoài trời bằng điện thoại. Nhóm quản lý vườn muốn trang mang màu của vườn nhưng chữ nào cũng đọc rõ, và lịch thu hoạch nổi hơn các dòng khác.

**Giao diện tham khảo.** Một cách làm đạt yêu cầu, bạn không cần làm giống; chép lại thiết kế trong ảnh không được tính là bài của bạn. Thanh trên cùng của ảnh là tên tab.

Ở điện thoại (390 px):

![Giao diện tham khảo S1, 390 px](mau/tham_khao_390.png)

Ở máy tính (1280 px):

![Giao diện tham khảo S1, 1280 px](mau/tham_khao_1280.png)

**Yêu cầu.** Tự thiết kế bảng màu và kiểu chữ cho `starter/index.html` (nội dung giữ nguyên). Trước khi viết mã, ghi thiết kế vào `thiet_ke.md`. Ràng buộc tối thiểu:

- Bảng màu đủ năm vai trò: nền trang, chữ chính, màu chính (tiêu đề và liên kết điều hướng), màu nhấn (các dòng thu hoạch, đánh bằng một lớp tự đặt theo vai trò), chữ phụ (chân trang). Mọi chữ đạt tương phản từ 4,5 : 1 trên nền của nó; riêng chữ chính (đoạn văn, mục danh sách, ô bảng) đạt từ 7 : 1 vì các bác đọc ngoài trời.
- Phông có sẵn trên máy kèm họ chung; cỡ chữ bằng `px`, chữ thân bài (đoạn văn, danh sách, ô bảng, liên kết điều hướng) từ 18 px; có chiều cao dòng. Liên kết trong bài vẫn nhận ra được. Buổi này chỉ dùng `px`; Session 07 sẽ học đơn vị tương đối (`em`, `rem`, `%`) và quay lại bài toán cỡ chữ.
- Mọi kiểu trong `css/style.css`; màu ghi HEX; không id, không `!important`.

Tệp phát: `S1.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `starter/index.html`, `starter/css/style.css`.

**Đầu ra.** Hai tệp đã sửa và `thiet_ke.md` gồm: bảng màu (vai trò, mã HEX, nền đặt lên, tỷ lệ đo bằng bảng chọn màu của DevTools); bảng quy tắc (bộ chọn, số phần tử khớp); bảng tự kiểm ít nhất 4 dòng. Ví dụ một dòng tự kiểm:

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Chân trang đọc rõ | Bảng chọn màu, ngăn Styles | `#595f57` trên `#f6f8f1`: 6,13 : 1 |

**Cách chấm.** Theo mục Tiêu chí chấm của bài trên trang bài tập (100 điểm: thiết kế trước khi viết mã 20, ràng buộc tối thiểu của đề 30, chọn đúng theo ý nghĩa 25, chuẩn và hiển thị 15, quy ước mã và nộp bài 10); giảng viên chạy thêm bộ kiểm không công bố.
