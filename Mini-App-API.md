API JSON cho **Zalo Mini App** hueni (mã nguồn `hueni-zalo`), thay dữ liệu giả trong app. Đường dẫn `/app/v1/…`. Nhóm C của #119: đăng nhập (#152), đọc (#153), ghi (#154), báo cáo + tìm (#155).

## Đăng nhập (#152)

Giống hệt **Đăng nhập bằng Zalo** trên web (api.hueni.me):

1. Mini App gọi `getAccessToken()` của zmp-sdk (và nên gọi thêm `getPhoneNumber()` để lấy `token` số điện thoại, khi người dùng đồng ý).
2. `POST /app/v1/session` với `{ "access_token": "…", "phone_token": "…" }` (`phone_token` không bắt buộc). hueni-api hỏi Zalo (`graph.zalo.me/v2.0/me`, kèm `appsecret_proof`) để lấy **Zalo id**. Token của app Zalo khác bị Zalo từ chối.
3. Tìm người dùng theo thứ tự, như trên web:
   - Zalo id đã liên kết với một tài khoản → đăng nhập.
   - Chưa có: **số điện thoại của tài khoản Zalo** (từ `phone_token`, Zalo đã xác minh) trùng số của chủ / nhân viên chưa liên kết Zalo → liên kết luôn rồi đăng nhập (#98). Không bao giờ áp dụng cho quản trị viên.
   - Vẫn không có → **đăng ký chủ nhà** (bên dưới).
4. Đăng nhập được → trả về:

```json
{ "token": "…", "expires_at": "2026-11-23T20:00:00+07:00",
  "user": { "id": 3, "name": "Chị Lan" },
  "places": [ { "id": 1, "slug": "tomo-homestay", "name": "Tomo Homestay", "role": "owner" } ] }
```

Sau đó mọi request gửi header `Authorization: Bearer <token>`.

| Trường hợp | Mã | `error` |
|---|---|---|
| Zalo không xác nhận token (hết hạn, sai app, Zalo lỗi) | 401 | `zalo_rejected` |
| Zalo id chưa có tài khoản → kèm `registration_token` và yêu cầu đăng ký gần nhất (`registration`, có thể `null`) | 403 | `not_registered` |
| Thiếu token, token sai hoặc hết hạn | 401 | `unauthorized` |
| Không có quyền (nhân viên làm việc của chủ) | 403 | `forbidden` |
| Không thuộc homestay của mình | 404 | `not_found` |
| Đăng nhập quá 10 lần / 3 phút | 429 | `rate_limited` |

Lỗi luôn có `message` tiếng Việt để hiện cho người dùng.

- Token dùng được **30 ngày kể từ lần dùng cuối** (dùng app thường xuyên thì không phải đăng nhập lại). Server chỉ lưu mã băm SHA-256, không lưu token.
- `DELETE /app/v1/session`: đăng xuất (xoá token này).
- **Tạo link liên kết Zalo** / **Tạo link đặt lại mật khẩu** trên web cũng xoá mọi token Mini App của người đó.
- `GET /app/v1/me`: tên và các homestay (`id, slug, name, role`), giống kiểu `Place` trong Mini App.
- CORS: mọi origin (không dùng cookie, chỉ token). Trả lời sẵn preflight `OPTIONS`.
- Quyền giống trang quản trị: chỉ homestay mình là thành viên; chủ / nhân viên như bảng quyền ở [[Admin]].

## Đăng ký chủ nhà trong Mini App

Giống trang `/dang-ky` trên web. Sau `not_registered`, gửi header `X-Registration-Token: <registration_token>` (hết hạn sau **30 phút**, như trên web; hết hạn → 401 `registration_expired`, đăng nhập Zalo lại để lấy token mới). Zalo id chỉ nằm trong token đã ký, không bao giờ lấy từ dữ liệu gửi lên.

- `GET /app/v1/registration`: yêu cầu gần nhất (`status` = `pending` / `approved` / `rejected`, tên, SĐT, homestay) hoặc `null`.
- `POST /app/v1/registration` với `{ "registration": { "name", "phone_number", "place_name", "maps_url" } }`: gửi yêu cầu, báo Telegram cho quản trị viên. Đang có yêu cầu chờ duyệt → 409 `pending`. Bị từ chối thì gửi lại được.
- `PATCH /app/v1/registration`: sửa yêu cầu **đang chờ duyệt** (link của quản trị viên vẫn dùng được).
- Sai dữ liệu → 422 `invalid` với `errors` theo từng ô (`{ "phone_number": ["Số điện thoại cần đủ 10 số…"] }`).
- Đã được duyệt (hoặc đã liên kết) → 409 `registered`: gọi lại `POST /app/v1/session`.

Quản trị viên duyệt ở **Người dùng** như với đăng ký trên web. Nhân viên không đăng ký: chủ thêm họ ở **Thành viên**, rồi họ đăng nhập Mini App bằng Zalo có cùng số điện thoại (cần `phone_token`), hoặc mở link liên kết Zalo chủ gửi.

## Đọc dữ liệu (#153)

Mọi request cần `Authorization: Bearer <token>`. `:slug` là `slug` trong `places` của `/me`. Homestay không thuộc mình → 404 `not_found`. Chủ và nhân viên gọi được tất cả; **nhân viên không bao giờ nhận `price` / `weekend_price` (giá mỗi đêm) và ghi chú phòng `note`**, như trang quản trị. Ngày là `YYYY-MM-DD`, giờ là ISO 8601 (giờ Việt Nam).

| Endpoint | Trả về |
|---|---|
| `GET /app/v1/places/:slug/rooms` | `{ rooms: [Room] }`, theo tầng (chưa ghi tầng cuối), phòng tạm ngưng cuối mỗi tầng |
| `GET /app/v1/places/:slug/today` | Hôm nay: `{ date, arrivals, departures, in_house: [Booking], dirty_rooms: [Room], issues: [Issue] }` |
| `GET /app/v1/places/:slug/today?day=mai` | Ngày mai: cùng các danh sách cho ngày mai; `issues` (Cần xử lý) vẫn là của hôm nay |
| `GET /app/v1/places/:slug/board` | Sơ đồ phòng hôm nay: `{ date, days: [{ room, state, booking, next }] }` |
| `GET /app/v1/places/:slug/calendar?from=&to=` | Lịch: `{ from, to, rooms, bookings, conflicts, maintenance_conflicts }` |
| `GET /app/v1/bookings/:id` | Chi tiết đặt phòng: Booking + tiền, thanh toán, dịch vụ |

**Room**

```json
{ "id": 1, "place_id": 1, "name": "Limdim", "max_guests": 4, "active": true, "housekeeping": "clean", "floor": 2,
  "kind": "Phòng đôi", "amenities": ["Máy lạnh", "Ban công"],
  "maintenance": { "reason": "Hỏng máy lạnh", "until": "2026-10-25" },
  "price": 500000, "weekend_price": 600000, "note": "Chìa khoá ở quầy" }
```

- `housekeeping`: `clean` | `dirty` | `maintenance`. `maintenance` chỉ có khi đang bảo trì; `until` là **ngày cuối cùng bị chặn (tính cả ngày đó)**.
- `kind`, `amenities`: nhãn tiếng Việt để hiện, `null` / `[]` khi chưa chọn.
- `price`, `weekend_price`, `note`: chỉ chủ nhà.

**Booking**

```json
{ "id": 12, "code": "DP-0142", "room_id": 1, "start_date": "2026-10-20", "end_date": "2026-10-22",
  "status": "confirmed", "source": "manual", "provider": null, "label": "Chị Hoa",
  "guest_name": "Chị Hoa", "guest_phone": "0905…", "guests": 2, "note": null, "cancel_reason": null,
  "checked_in_at": null, "checked_out_at": null, "declared_at": null, "removed_from_feed_at": null,
  "discount": { "amount": 50000, "reason": "Khách quen" }, "awaiting_deposit": false,
  "price": 500000, "weekend_price": 600000 }
```

- `end_date` **không tính** (ngày trả phòng là ngày trống). `status`: `confirmed` | `cancelled` (không còn Giữ chỗ).
- `source`: `manual` | `ical`; `provider` (`airbnb` / `booking` / `agoda` / `other`) chỉ có với đặt phòng OTA. `label`: tên để hiện (tên khách, ghi chú hoặc tên kênh).
- `awaiting_deposit`: Chưa cọc (đặt trực tiếp, chưa nhận phòng, chưa trả đồng nào).
- `discount` chỉ có khi có giảm giá. `price` / `weekend_price`: giá đã chốt, **chỉ chủ nhà**.

**Hôm nay** dùng chung model `Today` với Tổng quan trên web: `arrivals` = khách đến (cả khách đến sau nửa đêm tới 06:00), `departures` = khách đang ở có ngày trả hôm nay hoặc trước đó, `in_house` = khách đang ở, `dirty_rooms` = phòng chưa dọn (Ngày mai: phòng sẽ trống sau khi khách đi). `Issue`:

```json
{ "kind": "error", "title": "Trùng lịch OTA", "detail": "Airbnb và Chị Hoa · Phòng Limdim · 21/10", "booking_id": 12, "date": "2026-10-21" }
```

`kind`: `error` = trùng lịch OTA (mở lịch tại `date`), `clean` = khách đến mà phòng chưa dọn, `stay` = chưa khai báo lưu trú. `date` chỉ có với `error`.

**Sơ đồ phòng** (`RoomDay`): `state` = `off` (tạm ngưng) | `leaving` (đến ngày trả, khách còn ở) | `occupied` | `maintenance` | `arriving` (chờ khách) | `free`. `booking` = khách đang ở hoặc đang chờ, `next` = đặt phòng kế tiếp; `null` khi không có.

**Lịch**: phòng đang hoạt động × các ngày `[from, to)`. Mặc định `from` = hôm nay, 14 ngày; tối đa 62 ngày (`to` xa hơn bị cắt, `to` trả về là ngày thực dùng). `bookings` = đặt phòng đã xác nhận có đêm trong khoảng, cộng khách còn ở quá hạn. `conflicts` = `[{ "ota_id", "manual_id" }]` (OTA trùng đặt trực tiếp, chủ nhà xử lý). `maintenance_conflicts` = id các đặt phòng rơi vào ngày bảo trì.

**Chi tiết đặt phòng** = Booking (cả đặt phòng OTA) thêm:

```json
{ "room_total": 1000000, "total": 1190000, "paid": 300000, "due": 890000,
  "payments": [ { "id": 5, "amount": 300000, "kind": "payment", "method": "bank", "note": "Cọc", "at": "…", "by": "Chị Lan" } ],
  "charges": [ { "id": 3, "name": "Xe máy", "unit": "ngày", "price": 120000, "qty": 2, "amount": 240000, "at": "…" } ] }
```

- `room_total` = tiền phòng mọi đêm; `total` = tiền phòng + dịch vụ − giảm giá; `paid` = đã trả trừ hoàn tiền; `due` = Còn phải thu. `room_total` / `total` / `due` là `null` khi có đêm chưa có giá; `due` luôn `null` với đặt phòng OTA (khách trả trên OTA).
- `payments[].amount` **âm** với hoàn tiền (`kind: "refund"`); `method`: `cash` | `bank` | `card`.
- Nhân viên thấy `room_total`, `total`, `due`, thanh toán và dịch vụ (họ thu tiền ở quầy), không thấy giá mỗi đêm.

## Phía Mini App

- Lưu `token` bằng `nativeStorage` / `setStorage` của zmp-sdk, không dùng cookie.
- Mọi request: `Authorization: Bearer <token>`.
- Gặp **401** → gọi lại `getAccessToken()` rồi `POST /app/v1/session` trong nền (Zalo không hỏi lại khi người dùng đã cho phép), chỉ hiện màn đăng nhập khi lần đầu dùng hoặc khi `not_registered`.
- **Đăng xuất**: `DELETE /app/v1/session` rồi xoá token đã lưu.

**Cần kiểm tra trước pilot:** Mini App và đăng nhập Zalo trên web phải là **cùng một app Zalo** (cùng `ZALO_APP_ID`), vì Zalo id khác nhau giữa các app. Nếu khác, người dùng Mini App sẽ nhận `not_registered`.
