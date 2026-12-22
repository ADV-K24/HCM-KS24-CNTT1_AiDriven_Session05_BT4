# Nhật ký giao việc

- Họ tên: Phạm Thanh Phong
- Lớp: HCM-KS24-CNTT1

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hiện tại bạn đang thấy những quy tắc nào của dự án này?` | Liệt kê đủ 4 quy ước từ `.agents/rules/conventions.md` (màu `#b3121b` & bo góc `8px`, ngày `"Thứ Hai, 14/12"` & giờ `"09:00–10:00"`, danh sách dạng thẻ, hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` không dùng `confirm()`) | Đối chiếu từng dòng với `.agents/rules/conventions.md` đã thêm `trigger: always_on` |
| 2 | `Hãy sửa màn hình Lịch của tôi cho đúng toàn bộ quy ước của dự án.` | Sửa `src/MyBookings.jsx`: thêm `formatDate` ra dạng `"Thứ Hai, 14/12"`, đổi giờ thành `09:00–10:00` (en-dash), bỏ `window.confirm()` và thay bằng nút `"Chắc chắn hủy"` + `"Không"` ngay trên thẻ | Mở web `http://localhost:5190`, bấm tab "Lịch của tôi" chụp `evidence/02-after-my-bookings.png`, bấm "Hủy lịch" chụp `evidence/03-after-inline-confirm.png`, kiểm không còn `confirm(` trong `src/MyBookings.jsx` và chạy `npm run build` thành công |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở bản ban đầu trước khi sửa file quy ước, màn hình "Lịch của tôi" (`src/MyBookings.jsx`) hiển thị ngày dạng `2026-12-14`, giờ dạng `09:00 - 10:00` (dấu gạch nối thường có khoảng trắng) và dùng `window.confirm()` khi bấm "Hủy lịch" — vi phạm 3/4 quy ước trong `.agents/rules/conventions.md`.
- Phát hiện bằng cách nào: Mở ứng dụng tại `http://localhost:5190` chụp ảnh màn hình trước khi sửa (`evidence/01-before-my-bookings.png`), đọc `src/MyBookings.jsx` và đối chiếu với `.agents/rules/conventions.md` thấy file quy ước thiếu YAML frontmatter `trigger: always_on`.
- Đã xử lý và kiểm lại ra sao: Thêm `---\ntrigger: always_on\n---` vào đầu `.agents/rules/conventions.md`, kiểm tra agent ở hội thoại mới đọc đủ quy tắc, sau đó sửa `src/MyBookings.jsx` theo đúng quy ước. Kiểm lại bằng ảnh màn hình sau khi sửa (`evidence/02-after-my-bookings.png`, `evidence/03-after-inline-confirm.png`) và chạy `npm run build` đạt không lỗi.
