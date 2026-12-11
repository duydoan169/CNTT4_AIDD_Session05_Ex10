# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đọc docs/chat-log.md, tách rõ có những việc nào và mỗi việc đã chốt điều gì (bao gồm yêu cầu của chị Linh). Đề xuất và so sánh ít nhất 2 cách tổ chức hội thoại theo 4 tiêu chí: dễ kiểm, dễ bỏ một việc, số lần phải giải thích lại, nguy cơ lẫn việc; chọn 1 cách và viết lời giao cho từng việc.` | Tách thành 3 việc độc lập (tìm kiếm ở Lịch của tôi, đếm số lịch theo ngày ở Phòng họp, đổi tiêu đề Đặt phòng), lập bảng so sánh 3 cách tổ chức hội thoại, chọn **Cách 1 (1 việc = 1 hội thoại riêng + 1 commit + `docs/handoff.md`)** và soạn lời giao riêng cho từng việc. | Đối chiếu lại từng dòng 1–10 của `docs/chat-log.md` để đảm bảo không sót yêu cầu nào của Nam và chị Linh (không phân biệt hoa/thường, lời nhắn `"Không tìm thấy lịch phù hợp"`, không đếm lịch đã hủy, ngày mặc định `14/12/2026`, tiêu đề `'Đặt phòng mới'`). |
| 2 | *(Lời giao Việc 1 – áp dụng Cách 1 trên `ex10/app`)* `Làm duy nhất Việc 1 trong dự án ex10/app (không sửa Rooms.jsx, BookingForm.jsx, main.jsx hay server/index.js): Thêm ô tìm theo nội dung (title) ở màn "Lịch của tôi" (src/MyBookings.jsx), lọc ngay khi gõ, không phân biệt chữ hoa chữ thường. Khi người dùng đã có lịch nhưng tìm không ra lịch nào phù hợp thì hiển thị đúng thông báo "Không tìm thấy lịch phù hợp" trong .empty-state (giữ nguyên trạng thái "Bạn chưa có lịch đặt phòng nào." khi danh sách gốc rỗng). Dùng lại CSS hiện có trong src/styles.css. Chạy npm run build và kiểm thử trên trình duyệt. Không commit.` | Sửa `app/src/MyBookings.jsx` (thêm state `searchQuery`, ô nhập `Tìm theo nội dung`, lọc `title.toLowerCase()` theo thời gian thực, tách thông báo `"Không tìm thấy lịch phù hợp"`) và thêm `.booking-search` ở `app/src/styles.css`; chạy `npm run build` thành công. | Khởi chạy `npm run server` + `npm run dev`, kiểm thử trực tiếp trên trình duyệt: xem mặc định 2 lịch, gõ `"DEMO"` lọc ra đúng `"Demo cho khách"`, gõ `"báo cáo quý"` hiện đúng `"Không tìm thấy lịch phù hợp"`, xóa ô tìm hiện lại đủ 2 lịch, kiểm tra màn **Phòng họp** không bị ảnh hưởng, chụp 4 ảnh vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Không phát hiện lỗi lệch chức năng ở Việc 1 (khi cài đặt theo cách tách riêng 1 việc / 1 hội thoại). Tuy nhiên, trong hội thoại gốc `docs/chat-log.md` của Nam, agent từng bị kẹt ở câu 9–10 (*"Bạn muốn làm tiếp phần nào?"*) vì 3 việc đan xen chưa commit và Nam chưa kiểm tra màn hình sau câu 2.
- **Phát hiện bằng cách nào:** Đọc kỹ `docs/chat-log.md` và đối chiếu phạm vi file thay đổi của Việc 1 (`git status` chỉ có `app/src/MyBookings.jsx` và `app/src/styles.css`), sau đó chạy kiểm thử đầy đủ trên trình duyệt với 4 kịch bản.
- **Đã xử lý và kiểm lại ra sao:** Tách hoàn toàn 3 việc thành 3 lời giao độc lập; triển khai và kiểm thử trọn vẹn Việc 1 trước (0 lỗi console, `npm run build` pass), đồng thời ghi rõ bối cảnh, yêu cầu của chị Linh, lời giao sẵn dùng và checklist kiểm thử của Việc 2 và Việc 3 vào `docs/handoff.md` để mở hội thoại mới làm tiếp không bị lẫn việc.

---

## 3. Phân tích `docs/chat-log.md`: Tách 3 việc & các điểm đã chốt

| Việc | Phạm vi | Các dòng trong log | Những điều đã chốt (gồm yêu cầu của chị Linh) |
|---|---|---|---|
| **Việc 1** | Ô tìm kiếm theo nội dung ở màn **Lịch của tôi** (`src/MyBookings.jsx`, `src/styles.css`) | Dòng 1, 2, 7, 8 | - Thêm ô tìm theo nội dung (`title`).<br>- Lọc ngay khi gõ.<br>- Không phân biệt chữ hoa chữ thường.<br>- **Chị Linh:** Tìm không ra lịch nào thì hiện đúng `"Không tìm thấy lịch phù hợp"`. |
| **Việc 2** | Hiện số lịch của mỗi phòng theo ngày chọn được ở màn **Phòng họp** (`server/index.js`, `src/Rooms.jsx`) | Dòng 3, 4, 5 | - Cho chọn một ngày ở màn **Phòng họp**, hiện số lịch của từng phòng trong ngày đó.<br>- **Chị Linh:** Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm.<br>- **Chị Linh:** Ngày mặc định là `14/12/2026` (`2026-12-14`).<br>- Sửa `server/index.js` để trả thêm số lịch theo ngày. |
| **Việc 3** | Đổi tiêu đề màn **Đặt phòng** (`src/main.jsx`) | Dòng 6 | - Đổi tiêu đề màn Đặt phòng từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.<br>- Mặc định giữ nguyên nhãn nút nav `'Đặt phòng'` vì log chỉ yêu cầu đổi tiêu đề màn. |

---

## 4. So sánh các cách tổ chức hội thoại & lựa chọn

| Tiêu chí | Cách 1: Mỗi việc 1 hội thoại riêng (3 hội thoại nối tiếp, 1 việc = 1 commit + `handoff.md`) | Cách 2: Gom theo tầng (2 hội thoại: UI thuần Việc 1+3, Fullstack Việc 2) | Cách 3: 1 hội thoại duy nhất đi tuần tự theo checklist |
|---|---|---|---|
| **Dễ kiểm** | **Rất cao** – mỗi lần chỉ kiểm đúng 1 tính năng, diff gọn. | **Trung bình** – hội thoại 1 phải kiểm cùng lúc 2 màn khác nhau. | **Thấp** – lịch sử dài dễ rối, khó đối chiếu diff từng việc nếu chưa commit xen kẽ. |
| **Dễ bỏ một việc** | **Rất dễ** – bỏ hoặc hoãn 1 việc chỉ cần không mở hội thoại đó (hoặc revert đúng 1 commit). | **Trung bình** – nếu bỏ Việc 3 giữa chừng phải tách tay khỏi diff Việc 1. | **Khó** – dễ kéo theo thay đổi đan xen trong cùng cây làm việc. |
| **Số lần phải giải thích lại** | **Thấp nhờ `docs/handoff.md`** (chỉ dán lời giao đã chốt, không phải kể lại từ đầu). | **Trung bình** – cần nhắc lại 1 lần khi sang hội thoại 2. | **Ít nhất** – không phải mở hội thoại mới, nhưng ngữ cảnh phình to làm agent dễ quên chi tiết cũ. |
| **Nguy cơ lẫn việc** | **Rất thấp** – mỗi hội thoại khóa cứng phạm vi 1 việc. | **Trung bình** – 2 việc UI ở hội thoại 1 vẫn có thể trộn diff. | **Cao** – giống lỗi trong `chat-log.md`, một câu ngắn ("làm tiếp đi") khiến agent không rõ việc nào. |

- **Cách được chọn:** **Cách 1 (1 việc = 1 hội thoại riêng = 1 kiểm thử = 1 commit)** kết hợp tệp bàn giao `docs/handoff.md`.
- **Lý do:** Đáp ứng đúng quy tắc nghiệp vụ *"mỗi việc phải kiểm và commit riêng được"*, loại bỏ hoàn toàn nguy cơ lẫn việc của `chat-log.md`, và `docs/handoff.md` giải quyết nhược điểm phải giải thích lại khi mở hội thoại mới.

---

## 5. Lời giao cho từng việc

- **Việc 1 (đã thực hiện trên `ex10/app`):** Đã ghi nguyên văn tại mục **1. Lời giao đã dùng (Lần 2)** ở trên.
- **Việc 2 & Việc 3 (chưa làm, bàn giao sang 2 hội thoại mới):** Đã viết đầy đủ yêu cầu của chị Linh, phạm vi file, lời giao sẵn dùng và checklist kiểm thử trong **[docs/handoff.md](docs/handoff.md)**.

---

## 6. Kết quả kiểm thử Việc 1 & Minh chứng (`evidence/`)

- Chạy `npm run build` trong `app/` thành công (exit code 0).
- Kiểm thử thực tế trên trình duyệt (`http://localhost:5190`, 0 lỗi console):
  1. Màn **Lịch của tôi** mặc định hiển thị ô `Tìm theo nội dung` và đủ 2 lịch của Nam (`Họp nhóm tuần`, `Demo cho khách`): ![evidence/01-my-schedule-default.png](evidence/01-my-schedule-default.png)
  2. Gõ `"DEMO"` (chữ hoa) → lọc ngay khi gõ, không phân biệt hoa/thường, còn đúng `"Demo cho khách"`: ![evidence/02-case-insensitive-search.png](evidence/02-case-insensitive-search.png)
  3. Gõ `"báo cáo quý"` → hiển thị đúng lời nhắn của chị Linh `"Không tìm thấy lịch phù hợp"`: ![evidence/03-search-not-found.png](evidence/03-search-not-found.png)
  4. Xóa từ khóa → khôi phục đủ 2 lịch; chuyển sang màn **Phòng họp** xác nhận không bị ảnh hưởng: ![evidence/04-room-not-affected.png](evidence/04-room-not-affected.png)
