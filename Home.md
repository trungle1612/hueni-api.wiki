**hueni-api** là backend Rails cho [hueni.me](https://hueni.me) — trang du lịch Huế. Gồm 3 phần:

1. **API công khai** `GET /v1/vacancy` — số phòng trống hôm nay của từng homestay, cho tab **Phòng trống** trên hueni.me; và API cho trang đặt phòng riêng (#172).
2. **Trang quản trị** `/admin` — chủ homestay và nhân viên quản lý phòng, lịch, đặt phòng, nhận / trả phòng; quản trị viên quản lý tài khoản.
3. **Đồng bộ iCal** — lấy lịch đặt phòng từ Airbnb / Booking.com mỗi giờ.
4. **Ứng dụng PMS (PWA)** — app trên điện thoại cho chủ và nhân viên, đang làm (#227), xem [[PWA]].
5. **API cho Zalo Mini App** `/api/v1` — đang làm (#119 nhóm C), xem [[Mini-App-API]].

## Trang

- [[Trang quản trị (Admin)|Admin]]
- [[Calendar Feed — đồng bộ lịch iCal|Calendar-Feed]]
- [[Ứng dụng PMS (PWA)|PWA]]
- [[API cho Zalo Mini App|Mini-App-API]]

## API công khai: `GET /v1/vacancy`

Không cần đăng nhập. Trả về JSON, khoá là `slug` của homestay (= `Place.id` trên hueni.me):

```json
{ "tomo-homestay": { "left": 1, "max_guests": 3 } }
```

- `left`: số phòng đang mở còn trống **hôm nay** (giờ Huế); `max_guests`: số khách tối đa lớn nhất trong các phòng còn trống.
- Cache 5 phút trên server, xoá ngay khi phòng / đặt phòng / kênh OTA thay đổi; trình duyệt cache 1 phút. Tối đa 60 request / phút mỗi IP.
- CORS chỉ cho `https://hueni.me` và `http://localhost:5173`.
- **Không bao giờ** trả về thông tin khách, link iCal hay `uid` của OTA (có test kiểm tra).

Mã nguồn: [`app/controllers/v1/vacancy_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/v1/vacancy_controller.rb), [`app/models/vacancy.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/vacancy.rb).

## API công khai: trang đặt phòng riêng (#172)

Trang đặt phòng của từng homestay nằm trên hueni.me; hueni-api chỉ có API. Không cần đăng nhập, CORS như trên (POST JSON có preflight `OPTIONS`). Chủ bật / tắt và chỉnh trong Mini App ([[Mini-App-API]] → Sửa trang đặt phòng).

**`GET /v1/places/:slug/booking_site?from=2026-11-20&to=2026-11-22`**: tối đa 60 request / phút.

```json
{ "name": "Demo Sông Hương", "open": true, "deposit_percent": 30, "hold_minutes": 30, "cutoff_hour": 20,
  "room_types": [{ "key": "double", "label": "Phòng đôi", "max_guests": 2, "left": 2, "total": 900000 }] }
```

- Đang tạm ngưng: chỉ `{ "name", "open": false }`. Slug sai: `404`.
- `left` / `total` (tiền phòng rẻ nhất cho cả kỳ, giá mùa đã tính) chỉ có khi `from` / `to` hợp lệ (1–30 đêm), ngược lại `null`.

**`POST /v1/places/:slug/bookings`**: tối đa 5 request / 10 phút mỗi IP.

```json
{ "booking": { "room_type": "double", "start_date": "2026-11-20", "end_date": "2026-11-22", "guests": 2,
  "guest_name": "Chị Hoa", "guest_phone": "0905 111 333", "note": "Đến khoảng 21h", "website": "" } }
```

- `website` là bẫy spam: để trống (ẩn trên form); có giá trị → `422`.
- Lấy phòng trống đầu tiên của loại đó (theo tên). Có cọc → giữ `hold_minutes` phút.
- Từ chối (`422`, `{ error: "invalid", message, errors }`): trang tạm ngưng, loại phòng ẩn, ngày đã qua, hôm nay sau `cutoff_hour`, quá 30 đêm, thiếu tên / số điện thoại, quá số khách, hết phòng. Lỗi **không bao giờ** nhắc đến đặt phòng của khách khác.
- `201` trả về trạng thái (dưới đây) kèm `token`: link trạng thái cho khách, hạn 90 ngày. Không trả lại tên, số điện thoại.

**`GET /v1/bookings/:token`**: trạng thái cho khách.

```json
{ "code": "DP-0142", "status": "held", "hold_expires_at": "2026-11-01T10:30:00.000+07:00", "homestay": "Demo Sông Hương",
  "start_date": "2026-11-20", "end_date": "2026-11-22", "room_type": "Phòng đôi", "guests": 2,
  "total": 900000, "deposit": 270000, "paid": 0,
  "bank": { "name": "Vietcombank", "account": "0123456789", "holder": "NGUYEN THI HOA", "content": "DP0142" } }
```

- `status`: `held` (chờ cọc, có `bank` để hiện VietQR với số tiền `deposit` và nội dung `content`), `confirmed`, `cancelled` (hết hạn giữ hoặc chủ huỷ).
- `deposit` = `deposit_percent` % tổng tiền, làm tròn lên 1.000 ₫. Chủ / nhân viên xác nhận bằng tay khi thấy tiền về (ghi thanh toán Chuyển khoản), chưa nối webhook ngân hàng.
- Chưa có tin nhắn cho khách (chờ #171): khách xem trạng thái qua link này.

Mã nguồn: [`app/controllers/v1/booking_site_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/v1/booking_site_controller.rb), `Place#book_online`, `Booking.expire_holds`.
