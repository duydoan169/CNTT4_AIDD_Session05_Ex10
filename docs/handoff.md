# Tài liệu bàn giao (`docs/handoff.md`) – Session 05 – Exercise 10

## Trạng thái hiện tại của `ex10/app`

- **Đã hoàn thành (chờ commit riêng):** **Việc 1** – Thêm ô tìm kiếm theo nội dung ở màn **Lịch của tôi** (`app/src/MyBookings.jsx`, `app/src/styles.css`): lọc ngay khi gõ, không phân biệt hoa/thường, hiển thị `"Không tìm thấy lịch phù hợp"` khi không khớp. Đã `npm run build` và kiểm thử trình duyệt (0 lỗi console).
- **Chưa làm (mỗi việc mở 1 hội thoại mới, kiểm và commit riêng):** **Việc 2** và **Việc 3** dưới đây.
- **Lưu ý chung:** Không chạm lại `app/src/MyBookings.jsx`, giữ nguyên dữ liệu SQLite (`rooms`, `bookings`) và chạy `npm run build` trước khi báo xong.

---

## Việc 2 (Hội thoại mới #2): Hiện số lịch của mỗi phòng theo ngày chọn được ở màn "Phòng họp"

### 1. Yêu cầu đã chốt (từ `docs/chat-log.md`)
- Màn **Phòng họp** (`app/src/Rooms.jsx`) có ô chọn ngày (`<input type="date">`).
- **Yêu cầu của chị Linh:**
  - Ngày mặc định là **`14/12/2026`** (`2026-12-14`).
  - **Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm.**
- Mỗi thẻ phòng hiển thị số lịch chưa hủy của phòng đó trong ngày đang chọn (ví dụ: `Số lịch ngày 14/12/2026: 1`).
- Backend (`app/server/index.js`): mở rộng `GET /api/rooms` hỗ trợ tham số `?date=YYYY-MM-DD` (trả thêm `bookingCount` đếm từ `bookings` với `date = ? AND cancelled_at IS NULL`); khi không truyền `date` vẫn giữ nguyên cấu trúc cũ để không ảnh hưởng `BookingForm.jsx`.

### 2. Phạm vi file dự kiến
- `app/server/index.js`
- `app/src/Rooms.jsx`
- `app/src/styles.css` (nếu cần căn chỉnh ô chọn ngày)

### 3. Lời giao sẵn dùng cho hội thoại mới
```text
Làm duy nhất Việc 2 trong dự án `ex10/app` (không đụng vào `MyBookings.jsx` hay `BookingForm.jsx`):
1. Ở `server/index.js`, mở rộng `GET /api/rooms` để khi có query `?date=YYYY-MM-DD`, mỗi phòng trả thêm `bookingCount` là số lịch chưa hủy (`cancelled_at IS NULL`) của phòng đó trong đúng ngày `date`. Khi không truyền `date`, giữ nguyên hành vi cũ.
2. Ở `src/Rooms.jsx`, thêm ô chọn ngày (`type="date"`) với ngày mặc định là `2026-12-14` (14/12/2026). Khi đổi ngày, gọi lại `GET /api/rooms?date=...` và hiển thị số lịch của từng phòng trên thẻ phòng.
3. Giữ nguyên nút "Đặt phòng này", giao diện tiếng Việt và CSS hiện có.
4. Chạy `npm run build`, kiểm tra thử với ngày `2026-12-14`, thử hủy một lịch trong ngày đó rồi xác nhận số lịch giảm đi (không đếm lịch đã hủy). Không commit.
```

### 4. Tiêu chí kiểm tra trước khi commit Việc 2
- [ ] Mở màn **Phòng họp** thấy ô ngày mặc định `2026-12-14`.
- [ ] Với dữ liệu mẫu ban đầu: Phòng Sen = `1`, Phòng Trúc = `1`, Phòng Mai = `0`.
- [ ] Đổi sang `2026-12-15`: Phòng Mai = `1`, Phòng Sen = `0`, Phòng Trúc = `0`.
- [ ] Hủy 1 lịch ở **Lịch của tôi** → quay lại **Phòng họp**, số lịch giảm đúng 1 (không đếm lịch đã hủy).
- [ ] `npm run build` không lỗi.

---

## Việc 3 (Hội thoại mới #3): Đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới"

### 1. Yêu cầu đã chốt (từ `docs/chat-log.md`)
- Đổi tiêu đề màn Đặt phòng (`TITLES.book` trong `app/src/main.jsx`) từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
- **Điểm cần lưu ý:** Trong log Nam chỉ yêu cầu đổi *tiêu đề màn*, nên giữ nguyên nhãn nút điều hướng `'Đặt phòng'` trên thanh nav (nếu Nam muốn đổi cả nút nav thì xác nhận trước khi sửa).

### 2. Phạm vi file dự kiến
- `app/src/main.jsx`

### 3. Lời giao sẵn dùng cho hội thoại mới
```text
Làm duy nhất Việc 3 trong dự án `ex10/app`:
- Đổi tiêu đề màn Đặt phòng (`TITLES.book` trong `src/main.jsx`) từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
- Giữ nguyên nhãn nút điều hướng `'Đặt phòng'` và không sửa bất kỳ file nào khác.
- Chạy `npm run build` để xác nhận không lỗi. Không commit.
```

### 4. Tiêu chí kiểm tra trước khi commit Việc 3
- [ ] Bấm sang màn **Đặt phòng** thấy tiêu đề `<h1>` hiển thị `"Đặt phòng mới"`.
- [ ] Nút điều hướng và chức năng đặt phòng vẫn hoạt động bình thường.
- [ ] `git diff` chỉ thay đổi đúng 1 dòng trong `app/src/main.jsx`.
- [ ] `npm run build` không lỗi.
