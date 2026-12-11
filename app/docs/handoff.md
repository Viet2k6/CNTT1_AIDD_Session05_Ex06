# Bàn giao: sửa cơ chế lưu lịch sử khi đổi giờ đặt phòng

## 1. Mục tiêu
Đảm bảo chức năng đổi giờ lịch đặt phòng giữ lại đầy đủ lịch sử giờ cũ để lễ tân và kế toán tra cứu được, đồng thời vẫn chặn trùng giờ cùng phòng, cùng ngày.

## 2. Đã xong
- Giao diện nút "Đổi giờ", form chọn giờ và gọi API `PATCH /api/bookings/:id/reschedule` trong `src/MyBookings.jsx` (đã cập nhật đúng phần tử trong danh sách theo `result.booking` trả về từ server).
- Lược đồ bảng `bookings` trong `server/db.js` đã có cột `cancelled_at TEXT`.
- API `PATCH /api/bookings/:id/reschedule` trong `server/index.js` đã kiểm tra dữ liệu đầu vào (`endTime > startTime`), kiểm tra tồn tại (`cancelled_at IS NULL`) và kiểm tra trùng giờ cùng phòng, cùng ngày (`id != ?`, trả `409`).

## 3. Còn lại
- Sửa dòng lưu trong `PATCH /api/bookings/:id/reschedule` (`server/index.js` dòng 91): hiện tại đang chạy `UPDATE bookings SET start_time = ?, end_time = ? WHERE id = ?`, làm ghi đè mất hẳn giờ cũ (`09:00`) và không tăng số dòng lịch sử.

## 4. Quyết định đã chốt
- **Không được sửa đè dòng cũ khi đổi giờ** (quyết định của chị Linh mà mã hiện tại không thể hiện).
- Khi đổi giờ hợp lệ và không trùng lịch: trong cùng một transaction (`BEGIN` / `COMMIT`), đánh dấu hủy dòng cũ bằng cách ghi `cancelled_at = new Date().toISOString()`, sau đó `INSERT` một dòng mới giữ nguyên `room_id`, `owner`, `title`, `date` với `start_time` và `end_time` mới; trả về `200` với `{ ok: true, booking }` là bản ghi mới vừa tạo.
- Nếu giờ mới trùng với lịch đang hoạt động khác cùng phòng, cùng ngày (`cancelled_at IS NULL` và `id != :id`): trả `409` với `{ error: "Phòng đã có người đặt trong giờ này" }`, tuyệt đối không đánh dấu hủy dòng cũ và không tạo dòng mới.

## 5. Bước tiếp
1. Sửa khối lưu trong `PATCH /api/bookings/:id/reschedule` tại `server/index.js` sang hủy mềm dòng cũ (`cancelled_at`) + chèn dòng mới trong transaction và trả về `booking` theo `lastInsertRowid`.
2. Không sửa giao diện `src/MyBookings.jsx` (đã hỗ trợ thay thế theo `result.booking`).

## 6. Cách kiểm
1. Xóa `server/data.db`, chạy `npm run server`.
2. Gọi `PATCH /api/bookings/1/reschedule` với `{"startTime":"10:00","endTime":"11:00"}` → nhận `200`, `booking.id` là `4`.
3. Chạy `npm run show:bookings` → bảng tăng từ 3 lên 4 dòng; dòng `id = 1` vẫn giữ nguyên giờ cũ `09:00–10:00` và có `cancelled_at` khác `null`; dòng `id = 4` có giờ mới `10:00–11:00` và `cancelled_at = null`.
4. Kiểm trường hợp trùng giờ: tạo thêm lịch mới cùng Phòng Sen (`roomId = 1`), ngày `2026-12-14`, giờ `15:00–16:00`, rồi đổi giờ lịch `#4` sang `15:30–16:30` → nhận `409` (`Phòng đã có người đặt trong giờ này`), chạy lại `npm run show:bookings` thấy dòng `#4` không bị hủy và không sinh thêm dòng rác.
