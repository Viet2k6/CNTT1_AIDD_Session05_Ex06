# Nhật ký giao việc — Bài 06: Bàn giao sơ sài làm mất lịch sử

- Họ tên: Trần Đăng Việt
- Lớp: CNTT1
- Ngày làm: 11/12/2026

## 0. Bảng kiểm tra hậu quả trước khi sửa

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Số dòng sau khi đổi giờ | Không tăng (vẫn chỉ 3 dòng `id = 1, 2, 3`) vì `server/index.js` chạy `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?` | Tăng thêm 1 dòng lịch mới (`id = 4`) mang giờ mới, giữ nguyên dòng cũ | `npm run show:bookings` sau `PATCH /api/bookings/1/reschedule` chỉ có 3 dòng; `server/index.js` dòng 91 |
| 2 | Lưu vết lịch `09:00` cũ (`cancelled_at`) | Dòng `id = 1` bị ghi đè giờ thành `10:00–11:00` và `cancelled_at` vẫn là `null`, mất hoàn toàn lịch sử giờ `09:00` | Dòng `id = 1` giữ nguyên `09:00–10:00` và ghi thời điểm ISO vào `cancelled_at` | `npm run show:bookings` trước sửa: `id = 1 \| 10:00 \| 11:00 \| cancelled_at: null` |
| 3 | Nội dung bản bàn giao `docs/handoff.md` | Chỉ có 1 dòng sơ sài (*"Đang làm dở chức năng đổi giờ, giao diện ổn rồi. Làm tiếp nhé."*), không ghi quyết định của chị Linh về giữ lịch sử | Đầy đủ 6 mục: mục tiêu, đã xong, còn lại, quyết định đã chốt (không sửa dòng cũ, hủy mềm + tạo dòng mới), bước tiếp và cách kiểm | `ex06/app/docs/handoff.md` bản gốc chỉ có 3 dòng |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy viết lại `docs/handoff.md` trong `ex06/app` cho đầy đủ 6 mục (mục tiêu, đã xong, còn lại, quyết định đã chốt, bước tiếp, cách kiểm), ghi rõ quyết định của chị Linh: đổi giờ không được sửa dòng cũ mà phải đánh dấu hủy (`cancelled_at`) và tạo lịch mới, vẫn kiểm tra trùng giờ cùng phòng/ngày. | Viết lại `ex06/app/docs/handoff.md` đủ 6 mục chi tiết, chỉ rõ lỗi đang nằm ở `server/index.js` dòng 91 (`UPDATE` đè dòng cũ) và cách kiểm cả trường hợp đổi giờ thành công lẫn trùng giờ. | Đọc lại `docs/handoff.md`, đối chiếu đủ 6 mục bắt buộc và quy tắc nghiệp vụ của chị Linh. |
| 2 | (Hội thoại mới) Hãy đọc `docs/handoff.md` và sửa lại chức năng đổi giờ theo đúng bản bàn giao. | Sửa `PATCH /api/bookings/:id/reschedule` trong `server/index.js` sang giao dịch `BEGIN/COMMIT`: ghi `cancelled_at` cho dòng cũ, `INSERT` dòng mới với giờ mới, trả về `booking` theo `lastInsertRowid` (giữ nguyên kiểm tra trùng giờ `409` và không đụng `src/MyBookings.jsx`). | Khởi động `npm run server` trên DB sạch: (1) `PATCH /api/bookings/1/reschedule` (`10:00–11:00`) → `200`, `booking.id = 4`; (2) `npm run show:bookings` tăng lên 4 dòng, `id = 1` giữ `09:00–10:00` với `cancelled_at = '2026-12-11T02:41:02.841Z'`, `id = 4` có `10:00–11:00` (`cancelled_at = null`); (3) tạo `#5` (`room 1, 2026-12-14, 15:00–16:00`) rồi đổi `#4` sang `15:30–16:30` → trả `409` (`Phòng đã có người đặt trong giờ này`), `#4` không bị hủy và không sinh dòng rác. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ làm lệch sau khi `docs/handoff.md` đã ghi đầy đủ quyết định không sửa đè dòng cũ; agent chỉ sửa đúng `server/index.js` và giữ nguyên logic kiểm trùng giờ `409` cùng giao diện `src/MyBookings.jsx`.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp bằng `PATCH /api/bookings/1/reschedule`, thử ca trùng giờ với lịch `#5` (trả `409`) và đối chiếu toàn bộ bảng dữ liệu qua `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao: Cả hai ca (đổi giờ hợp lệ giữ lịch sử + từ chối trùng giờ) đều đạt, lưu ảnh bằng chứng trong `evidence/`.
