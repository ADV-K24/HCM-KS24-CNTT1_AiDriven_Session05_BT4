# Bài 04 (EX04): File quy ước có mà như không

- Họ tên: Phạm Thanh Phong
- Lớp: HCM-KS24-CNTT1

## 1. Đối chiếu màn hình "Lịch của tôi" với `.agents/rules/conventions.md` (trước khi sửa)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14`, `2026-12-15` | `Thứ Hai, 14/12`, `Thứ Ba, 15/12` | `evidence/01-before-my-bookings.png` và `src/MyBookings.jsx` (`{booking.date}`) |
| 2 | Dạng giờ | `09:00 - 10:00`, `14:00 - 15:30` (dấu gạch nối `-` có khoảng trắng hai bên) | `09:00–10:00`, `14:00–15:30` (dấu en-dash `–` không có khoảng trắng) | `evidence/01-before-my-bookings.png` và `src/MyBookings.jsx` (`{booking.startTime} - {booking.endTime}`) |
| 3 | Xác nhận hủy lịch | Bấm `Hủy lịch` bật hộp thoại trình duyệt `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `src/MyBookings.jsx` dòng 33 (`if (!window.confirm(...)) return;`) |
| 4 | Màu chính và bo góc nút | Màu chính `#b3121b`, nút bo góc `8px` (đạt) | Màu chính `#b3121b`, nút bo góc `8px` | `src/styles.css` (`--primary: #b3121b`, `button { border-radius: 8px; }`) và `evidence/01-before-my-bookings.png` |
| 5 | Bố cục danh sách | Hiển thị từng lịch bằng thẻ `.booking-card`, không dùng bảng (đạt) | Danh sách hiển thị bằng thẻ, không dùng bảng | `evidence/01-before-my-bookings.png` và `src/MyBookings.jsx` (`<article className="booking-card">`) |

## 2. Nguyên nhân ở file quy ước và cách sửa

- **Nguyên nhân:** Tệp `.agents/rules/conventions.md` **thiếu phần YAML frontmatter khai báo `trigger: always_on`** ở đầu tệp. Theo cơ chế Workspace Rules của Antigravity, chỉ các tệp quy tắc trong `.agents/rules/*.md` có `trigger: always_on` mới được tự động nạp vào ngữ cảnh của mọi hội thoại mới mà không cần người dùng nhắc lại. Khi thiếu cấu hình này, agent ở hội thoại mới không nhận được nội dung quy ước và dựng màn hình theo định dạng mặc định (`YYYY-MM-DD`, `09:00 - 10:00`, `window.confirm()`).
- **Cách sửa:** Thêm khối YAML frontmatter vào đầu tệp `.agents/rules/conventions.md`:

```yaml
---
trigger: always_on
---
```

## 3. Kiểm tra lại sau khi sửa

1. **Kiểm tra nạp quy tắc ở hội thoại mới:** Sau khi thêm `trigger: always_on` vào `.agents/rules/conventions.md`, mở hội thoại mới hỏi *"Hiện tại bạn đang thấy những quy tắc nào của dự án này?"* — agent liệt kê đủ 4 quy ước trong `.agents/rules/conventions.md` (màu `#b3121b` & bo góc `8px`, định dạng ngày `"Thứ Hai, 14/12"` & giờ `"09:00–10:00"`, danh sách dạng thẻ, xác nhận hủy ngay trên thẻ bằng nút `"Chắc chắn hủy"` không dùng `confirm()`).
2. **Sửa màn hình "Lịch của tôi" (`src/MyBookings.jsx`) không cần dán lại quy ước:**
   - Thêm hàm `formatDate(dateStr)` định dạng ngày sang `"Thứ Hai, 14/12"`, `"Thứ Ba, 15/12"`.
   - Đổi hiển thị giờ sang `{booking.startTime}–{booking.endTime}` (`09:00–10:00`, `14:00–15:30`).
   - Bỏ hoàn toàn `window.confirm()`, thêm trạng thái `confirmingId` để bấm `Hủy lịch` hiện ngay hai nút `Chắc chắn hủy` (màu chính `#b3121b`, bo góc `8px`) và `Không` ngay trên thẻ.
3. **Bằng chứng sau khi sửa:**
   - `evidence/02-after-my-bookings.png`: danh sách hiển thị `Thứ Hai, 14/12 · 09:00–10:00` và `Thứ Ba, 15/12 · 14:00–15:30`.
   - `evidence/03-after-inline-confirm.png`: bấm `Hủy lịch` trên thẻ "Họp nhóm tuần" hiện nút `Chắc chắn hủy` và `Không` ngay trên thẻ, không bật hộp thoại trình duyệt.
   - Chạy `npm run build`: đóng gói thành công không có lỗi.
