# Nhật ký giao việc — Bài 01: Màn mới không theo quyết định thiết kế

## Bảng đối chiếu 5 quyết định thiết kế (`docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table className="booking-table">`) | Thẻ (`.booking-list` và `.booking-card`) | `src/MyBookings.jsx`, kiểm trên `http://localhost:5190` |
| 2 | Định dạng ngày và giờ | `2026-12-14`, `09:00 - 10:00` | `"Thứ Hai, 14/12"`, `"09:00–10:00"` (dấu en-dash `–`) | `src/MyBookings.jsx`, kiểm trên `http://localhost:5190` |
| 3 | Màu chính và bo góc nút | `.btn-cancel` màu `#1d4ed8`, `border-radius: 2px` | Màu chính `#b3121b` (`--primary`), nút bo góc `8px` | `evidence/ex01-after-empty.png` |
| 4 | Xác nhận hủy lịch | Bấm `Hủy` gọi thẳng `cancelBooking(booking.id)` (hủy ngay không hỏi) | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng `confirm()` | Kiểm trực tiếp trên thẻ `"Họp nhóm tuần"` và `"Demo cho khách"` |
| 5 | Trạng thái không có lịch nào | Chỉ in `<p>Không có dữ liệu.</p>` | Hiện lời nhắn và nút `"Đặt phòng"` (`.empty-state`, gọi `onBookRoom`) | `evidence/ex01-after-empty.png` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Sửa màn "Lịch của tôi" trong `src/MyBookings.jsx` và `src/styles.css` theo đúng 5 quyết định trong `docs/design-decisions.md`: hiển thị danh sách bằng thẻ `.booking-card`, định dạng ngày `"Thứ Hai, 14/12"` và giờ `"09:00–10:00"`, dùng màu chính `#b3121b` và nút bo góc `8px`, xác nhận hủy ngay trên thẻ bằng nút `"Chắc chắn hủy"` (không dùng `confirm()`), và khi không còn lịch nào thì hiện lời nhắn kèm nút `"Đặt phòng"`. | Sửa `src/MyBookings.jsx` (thêm `formatDate`, chuyển `<table>` sang `.booking-list`/`.booking-card`, thêm trạng thái `confirmingId` với nút `"Chắc chắn hủy"` / `"Giữ lại"`, thêm `.empty-state` với nút `"Đặt phòng"` gọi `onBookRoom`) và xóa `.booking-table`, `.btn-cancel` khỏi `src/styles.css`. | Chạy `npm run build` sạch; mở `http://localhost:5190`, vào tab `"Lịch của tôi"`, bấm `"Hủy lịch"` → `"Chắc chắn hủy"` từng lịch đến khi rỗng và bấm `"Đặt phòng"`; chụp 3 ảnh trong `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch sau khi sửa (trước khi sửa có đủ 5 chỗ lệch như bảng trên).
- Phát hiện bằng cách nào: Đối chiếu trực tiếp từng dòng trong `docs/design-decisions.md` với `src/MyBookings.jsx`, `src/styles.css` và kiểm tra giao diện thực tế trên trình duyệt.
- Đã xử lý và kiểm lại ra sao: Đã sửa đủ 5 điểm, chạy `npm run build` không lỗi, kiểm tra trực tiếp cả 5 quyết định trên `http://localhost:5190` (kể cả trạng thái không còn lịch nào) và lưu ảnh chứng minh tại `evidence/`.
