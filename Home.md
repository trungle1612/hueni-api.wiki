**hueni-api** là backend Rails cho [hueni.me](https://hueni.me) — trang du lịch Huế. Gồm 3 phần:

1. **API công khai** `GET /v1/vacancy` — số phòng trống hôm nay của từng homestay, cho tab **Phòng trống** trên hueni.me.
2. **Trang quản trị** `/admin` — chủ homestay và nhân viên quản lý phòng, lịch, đặt phòng, nhận / trả phòng; quản trị viên quản lý tài khoản.
3. **Đồng bộ iCal** — lấy lịch đặt phòng từ Airbnb / Booking.com mỗi giờ.
4. **API cho Zalo Mini App** `/api/v1` — đang làm (#119 nhóm C), xem [[Mini-App-API]].

## Trang

- [[Trang quản trị (Admin)|Admin]]
- [[Calendar Feed — đồng bộ lịch iCal|Calendar-Feed]]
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
