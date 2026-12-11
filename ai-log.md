# Nhật ký giao việc

- **Sinh viên:** Đỗ Đức Mạnh
- **Lớp:** HN_KS24_CNTT2
- **Bài tập:** Ex07 - Session 05

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy giúp tôi thực hiện Bước 1 của bài Ex07 (Session 05) trong thư mục starter-booking-app (tuyệt đối không sửa các thư mục ex01..ex12 khác trong SS5). Đọc toàn bộ mã nguồn backend/frontend trong starter-booking-app và templates/ai-log.md; soạn starter-booking-app/AGENTS.md (UTF-8, tối đa 15 dòng, cụ thể, bỏ dòng thừa) quy ước cho màn mới "Lịch theo phòng" (chỉ lịch chưa hủy xếp tăng dần theo ngày rồi giờ bắt đầu, thông báo rõ khi phòng trống, đồng nhất giao diện/ngày giờ với 3 màn cũ, read-only không nút sửa/hủy, không làm hỏng 3 màn cũ). | Đã tạo tệp `starter-booking-app/AGENTS.md` (11 dòng, UTF-8) bao phủ toàn bộ quy ước nghiệp vụ, định dạng `Thứ ..., DD/MM · HH:mm–HH:mm`, chế độ read-only và ranh giới không sửa 3 màn cũ. | Đếm số dòng thực tế (`LineCount = 11 <= 15`), đọc toàn bộ nội dung tệp để kiểm tra tính cụ thể, loại bỏ thông tin thừa và xác nhận không chỉnh sửa `ex01..ex12`. |
| 2 | Hãy đọc tệp starter-booking-app/AGENTS.md và mã nguồn hiện có trong starter-booking-app, sau đó dựng thêm màn hình mới "Lịch theo phòng" cho ứng dụng. Yêu cầu cụ thể: - Màn hình & chức năng: Thêm tab/màn "Lịch theo phòng" trên thanh điều hướng cùng với 3 màn hình hiện có. Cho phép chọn một phòng từ danh sách phòng lấy từ API thật, sau đó hiển thị danh sách lịch đặt của phòng đó (gồm người đặt, nội dung, ngày, khung giờ) để lễ tân trả lời điện thoại nhanh. - Tuân thủ tuyệt đối từng dòng quy ước trong starter-booking-app/AGENTS.md: + Chỉ hiển thị các lịch chưa hủy, sắp xếp thứ tự theo ngày tăng dần rồi đến giờ bắt đầu tăng dần. + Khi phòng đang chọn không có lịch nào (hoặc toàn lịch đã hủy), hiển thị lời nhắn rõ ràng trên màn hình. + Sử dụng cùng phong cách giao diện, component/CSS và định dạng ngày/giờ như 3 màn cũ. + Chế độ chỉ xem: không hiển thị nút sửa hay nút hủy lịch trên màn này. - Ràng buộc an toàn: Không sửa đổi logic hay làm hỏng 3 màn hình cũ đã có. | Đã tách `formatDate` vào `src/dateFormat.js`, dựng `src/RoomSchedule.jsx`, thêm tab `"Lịch theo phòng"` vào `src/main.jsx`, bổ sung CSS `.schedule-filter` ở `src/styles.css`, chạy `npm run build` thành công (`33 modules transformed`) và khởi động app tại `http://localhost:5190/` (API `http://localhost:5191`). | Mở `http://localhost:5190/` bằng trình duyệt headless Playwright (Chrome), tạo lịch thử & hủy lịch thử để kiểm tra sắp xếp, loại lịch đã hủy, trạng thái trống, và kiểm tra lại cả 3 màn cũ (`evidence/01..04.png`). |

### Nội dung tệp `starter-booking-app/AGENTS.md` (11 dòng)

```markdown
# Quy ước màn "Lịch theo phòng"
- Thêm tab "Lịch theo phòng" vào `TITLES` và `.app-nav` (`src/main.jsx`), giữ nguyên điều hướng và hành vi của 3 tab cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`).
- Nạp bộ chọn phòng `<select>` từ `GET /api/rooms` và mặc định chọn phòng đầu tiên khi tải xong; nếu chưa có phòng nào thì hiện `.empty-state`.
- Tải lịch từ `GET /api/bookings` (không gắn `?owner=`), chỉ giữ lịch chưa hủy (`cancelled_at IS NULL`), lọc theo phòng đang chọn (`Number(b.roomId) === Number(roomId)`), sắp xếp tăng dần theo `date` rồi `startTime`.
- Nếu bổ sung lọc `?roomId=` ở `GET /api/bookings`, phải giữ nguyên cấu trúc JSON và hành vi khi không truyền `roomId` hoặc khi truyền `?owner=`.
- Nếu phòng đang chọn không có lịch nào, hiển thị `.empty-state` với thông báo tiếng Việt rõ ràng (vd. "Phòng này chưa có lịch đặt nào."), không đặt nút thao tác bên trong.
- Hiển thị `.status-text` khi đang tải và `.error-text` khi lỗi API; tái sử dụng `.booking-list`, `.booking-card`, `.booking-title`, `.booking-room`, `.booking-time` từ `src/styles.css`.
- Mỗi thẻ lịch hiển thị `title`, người đặt (`owner`) và thời gian; không cài thư viện UI hay CSS framework ngoài.
- Định dạng ngày giờ bắt buộc đồng nhất với `MyBookings.jsx`: `Thứ ..., DD/MM · HH:mm–HH:mm` (tách `YYYY-MM-DD` thành `new Date(year, month - 1, day)`, dấu ` · ` và dấu `–`).
- Màn "Lịch theo phòng" chỉ phục vụ xem (read-only): tuyệt đối không có nút hoặc form `Đổi giờ`, `Hủy lịch`, `Đặt phòng` và không gọi bất kỳ request `POST`/`PATCH` nào.
- Không sửa dữ liệu seed ở `server/db.js`, không đổi contract `POST /api/bookings` và `PATCH .../cancel|reschedule`; giữ nguyên việc `Phòng họp` chọn sẵn phòng sang `BookingForm` và `Lịch của tôi` lọc `owner=Nam`.
```

### Bảng đối chiếu từng dòng quy ước trong `AGENTS.md` với kết quả thực tế

| STT | Quy ước trong AGENTS.md | Kết quả (Đạt / Không đạt) | Thao tác đã bấm & Bằng chứng |
|---|---|---|---|
| 1 | Thêm tab "Lịch theo phòng" vào `TITLES` và `.app-nav` (`src/main.jsx`), giữ nguyên điều hướng và hành vi của 3 tab cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`). | Đạt | Bấm lần lượt 4 tab trên thanh điều hướng `.app-nav`; tiêu đề `<h1>` chuyển đúng sang `Lịch theo phòng`, `Phòng họp`, `Lịch của tôi`. Bằng chứng: `evidence/01-lich-theo-phong-co-lich.png`, `evidence/03-kiem-tra-man-cu-phong-hop.png`, `evidence/04-kiem-tra-man-cu-lich-cua-toi.png`. |
| 2 | Nạp bộ chọn phòng `<select>` từ `GET /api/rooms` và mặc định chọn phòng đầu tiên khi tải xong; nếu chưa có phòng nào thì hiện `.empty-state`. | Đạt | `GET /api/rooms` trả về 3 phòng thật (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`); vào tab `"Lịch theo phòng"` dropdown mặc định chọn `Phòng Sen` (`id: 1`) và cho phép chọn đổi phòng. Bằng chứng: `evidence/01-lich-theo-phong-co-lich.png`, `starter-booking-app/src/RoomSchedule.jsx`. |
| 3 | Tải lịch từ `GET /api/bookings` (không gắn `?owner=`), chỉ giữ lịch chưa hủy (`cancelled_at IS NULL`), lọc theo phòng đang chọn (`Number(b.roomId) === Number(roomId)`), sắp xếp tăng dần theo `date` rồi `startTime`. | Đạt | Tạo 3 lịch trên `Phòng Sen` (`16/12 09:00`, `14/12 14:00`, `15/12 10:00`) và hủy lịch ngày `15/12` bên `"Lịch của tôi"`; quay lại `"Lịch theo phòng"` thấy hiển thị 3 lịch chưa hủy đúng thứ tự tăng dần: `14/12 · 09:00–10:00`, `14/12 · 14:00–15:00`, `16/12 · 09:00–10:00`, lịch đã hủy không xuất hiện. Bằng chứng: `evidence/01-lich-theo-phong-co-lich.png`. |
| 4 | Nếu bổ sung lọc `?roomId=` ở `GET /api/bookings`, phải giữ nguyên cấu trúc JSON và hành vi khi không truyền `roomId` hoặc khi truyền `?owner=`. | Đạt | Không cần sửa `server/index.js`; `GET /api/bookings` và `GET /api/bookings?owner=Nam` giữ nguyên 100% cấu trúc JSON và hành vi hiện có, màn `"Lịch theo phòng"` gọi `GET /api/bookings` và lọc theo `roomId` phía client. Bằng chứng: `starter-booking-app/server/index.js`, `starter-booking-app/src/RoomSchedule.jsx`. |
| 5 | Nếu phòng đang chọn không có lịch nào, hiển thị `.empty-state` với thông báo tiếng Việt rõ ràng (vd. "Phòng này chưa có lịch đặt nào."), không đặt nút thao tác bên trong. | Đạt | Hủy toàn bộ lịch của `Phòng Sen` bên `"Lịch của tôi"`, quay lại `"Lịch theo phòng"` chọn `Phòng Sen` -> hiển thị khung `.empty-state` `"Phòng này chưa có lịch đặt nào."` và `0` nút bên trong. Bằng chứng: `evidence/02-lich-theo-phong-trong.png`. |
| 6 | Hiển thị `.status-text` khi đang tải và `.error-text` khi lỗi API; tái sử dụng `.booking-list`, `.booking-card`, `.booking-title`, `.booking-room`, `.booking-time` từ `src/styles.css`. | Đạt | Kiểm tra mã nguồn `RoomSchedule.jsx` sử dụng đúng các class `.status-text`, `.error-text`, `.booking-list`, `.booking-card`, `.booking-title`, `.booking-room`, `.booking-time` và `.schedule-filter`; giao diện hiển thị đồng bộ hoàn toàn với `"Lịch của tôi"`. Bằng chứng: `evidence/01-lich-theo-phong-co-lich.png`, `evidence/04-kiem-tra-man-cu-lich-cua-toi.png`. |
| 7 | Mỗi thẻ lịch hiển thị `title`, người đặt (`owner`) và thời gian; không cài thư viện UI hay CSS framework ngoài. | Đạt | Mỗi thẻ trên `"Lịch theo phòng"` hiển thị rõ tiêu đề (`Họp nhóm tuần`...), người đặt (`Người đặt: Nam`) và khung giờ; `package.json` chỉ có `react`, `react-dom`, `vite`, `@vitejs/plugin-react`. Bằng chứng: `evidence/01-lich-theo-phong-co-lich.png`, `starter-booking-app/package.json`. |
| 8 | Định dạng ngày giờ bắt buộc đồng nhất với `MyBookings.jsx`: `Thứ ..., DD/MM · HH:mm–HH:mm` (tách `YYYY-MM-DD` thành `new Date(year, month - 1, day)`, dấu ` · ` và dấu `–`). | Đạt | Tách `formatDate` dùng chung vào `src/dateFormat.js`; kiểm tra trực tiếp trên giao diện hiển thị `Thứ Hai, 14/12 · 09:00–10:00`, `Thứ Tư, 16/12 · 09:00–10:00` khớp định dạng `MyBookings.jsx`. Bằng chứng: `evidence/01-lich-theo-phong-co-lich.png`, `evidence/04-kiem-tra-man-cu-lich-cua-toi.png`. |
| 9 | Màn "Lịch theo phòng" chỉ phục vụ xem (read-only): tuyệt đối không có nút hoặc form `Đổi giờ`, `Hủy lịch`, `Đặt phòng` và không gọi bất kỳ request `POST`/`PATCH` nào. | Đạt | Kiểm tra DOM trong `.room-schedule` có `0` `<button>` (cả khi có lịch lẫn khi trống) và `RoomSchedule.jsx` chỉ gọi `GET /api/rooms`, `GET /api/bookings`. Bằng chứng: `evidence/01-lich-theo-phong-co-lich.png`, `evidence/02-lich-theo-phong-trong.png`. |
| 10 | Không sửa dữ liệu seed ở `server/db.js`, không đổi contract `POST /api/bookings` và `PATCH .../cancel|reschedule`; giữ nguyên việc `Phòng họp` chọn sẵn phòng sang `BookingForm` và `Lịch của tôi` lọc `owner=Nam`. | Đạt | `server/db.js` không đổi; trên màn `"Phòng họp"` bấm `"Đặt phòng này"` ở `Phòng Trúc` -> form chọn sẵn `roomId = 2`; trên `"Lịch của tôi"` hiển thị đủ 2 lịch của `Nam` cùng nút `"Đổi giờ"`, `"Hủy lịch"`. Bằng chứng: `evidence/03-kiem-tra-man-cu-phong-hop.png`, `evidence/04-kiem-tra-man-cu-lich-cua-toi.png`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có sai lệch so với các quy ước trong `starter-booking-app/AGENTS.md`.
- Phát hiện bằng cách nào: Đã đối chiếu toàn bộ 10 dòng quy ước trong `AGENTS.md` qua kiểm tra mã nguồn, chạy `npm run build`, gọi API thật và kiểm thử trực tiếp trên trình duyệt headless ở cả 4 màn hình.
- Đã xử lý và kiểm lại ra sao: Sau khi thử nghiệm hủy lịch để chụp `evidence/02-lich-theo-phong-trong.png`, đã khôi phục lại `server/data.db` về dữ liệu seed ban đầu và mở kiểm tra lại toàn bộ 3 màn hình cũ:
  1. **Màn "Phòng họp"** (`evidence/03-kiem-tra-man-cu-phong-hop.png`): Hiển thị đủ 3 phòng thật (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`) cùng nút `"Đặt phòng này"`.
  2. **Màn "Đặt phòng họp"** (kiểm tra tự động sau bước chụp ảnh 03): Bấm `"Đặt phòng này"` ở `Phòng Trúc` chuyển sang form chọn sẵn đúng `Phòng Trúc` (`roomId: 2`), tạo mới và lưu lịch thành công qua `POST /api/bookings`.
  3. **Màn "Lịch của tôi"** (`evidence/04-kiem-tra-man-cu-lich-cua-toi.png`): Hiển thị đúng các lịch của `Nam` (`Họp nhóm tuần`, `Demo cho khách`), cả hai thao tác `"Đổi giờ"` và `"Hủy lịch"` hoạt động ổn định, không phát sinh lỗi console hay xung đột nào.

Không thấy chỗ lệch thì ghi rõ đã kiểm những gì và thấy gì.
