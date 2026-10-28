API JSON cho **Zalo Mini App** hueni (mã nguồn `hueni-zalo`), thay dữ liệu giả trong app. Đường dẫn `/api/v1/…`. Nhóm C của #119: đăng nhập (#152), đọc (#153), ghi (#154), báo cáo + tìm (#155).

## Đăng nhập (#152)

Giống hệt **Đăng nhập bằng Zalo** trên web (api.hueni.me):

1. Mini App gọi `getAccessToken()` của zmp-sdk (và nên gọi thêm `getPhoneNumber()` để lấy `token` số điện thoại, khi người dùng đồng ý).
2. `POST /api/v1/session` với `{ "access_token": "…", "phone_token": "…" }` (`phone_token` không bắt buộc). hueni-api hỏi Zalo (`graph.zalo.me/v2.0/me`, kèm `appsecret_proof`) để lấy **Zalo id**. Token của app Zalo khác bị Zalo từ chối.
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
- `DELETE /api/v1/session`: đăng xuất (xoá token này).
- **Tạo link liên kết Zalo** / **Tạo link đặt lại mật khẩu** trên web cũng xoá mọi token Mini App của người đó.
- `GET /api/v1/me`: tên và các homestay (`id, slug, name, role`), giống kiểu `Place` trong Mini App.
- CORS: mọi origin (không dùng cookie, chỉ token). Trả lời sẵn preflight `OPTIONS`.
- Quyền giống trang quản trị: chỉ homestay mình là thành viên; chủ / nhân viên như bảng quyền ở [[Admin]].

## Đăng ký chủ nhà trong Mini App

Giống trang `/dang-ky` trên web. Sau `not_registered`, gửi header `X-Registration-Token: <registration_token>` (hết hạn sau **30 phút**, như trên web; hết hạn → 401 `registration_expired`, đăng nhập Zalo lại để lấy token mới). Zalo id chỉ nằm trong token đã ký, không bao giờ lấy từ dữ liệu gửi lên.

- `GET /api/v1/registration`: yêu cầu gần nhất (`status` = `pending` / `approved` / `rejected`, tên, SĐT, homestay) hoặc `null`.
- `POST /api/v1/registration` với `{ "registration": { "name", "phone_number", "place_name", "maps_url" } }`: gửi yêu cầu, báo Telegram cho quản trị viên. Đang có yêu cầu chờ duyệt → 409 `pending`. Bị từ chối thì gửi lại được.
- `PATCH /api/v1/registration`: sửa yêu cầu **đang chờ duyệt** (link của quản trị viên vẫn dùng được).
- Sai dữ liệu → 422 `invalid` với `errors` theo từng ô (`{ "phone_number": ["Số điện thoại cần đủ 10 số…"] }`).
- Đã được duyệt (hoặc đã liên kết) → 409 `registered`: gọi lại `POST /api/v1/session`.

Quản trị viên duyệt ở **Người dùng** như với đăng ký trên web. Nhân viên không đăng ký: chủ thêm họ ở **Thành viên**, rồi họ đăng nhập Mini App bằng Zalo có cùng số điện thoại (cần `phone_token`), hoặc mở link liên kết Zalo chủ gửi.

## Đọc dữ liệu (#153)

Mọi request cần `Authorization: Bearer <token>`. `:id` là `id` trong `places` của `/me`. Homestay không thuộc mình → 404 `not_found`. Chủ và nhân viên gọi được tất cả; **nhân viên không bao giờ nhận `price` / `weekend_price` (giá mỗi đêm) và ghi chú phòng `note`**, như trang quản trị. Ngày là `YYYY-MM-DD`, giờ là ISO 8601 (giờ Việt Nam).

| Endpoint | Trả về |
|---|---|
| `GET /api/v1/places/:id/rooms` | `{ rooms: [Room] }`, theo tầng (chưa ghi tầng cuối), phòng tạm ngưng cuối mỗi tầng |
| `GET /api/v1/places/:id/today` | Hôm nay: `{ date, arrivals, departures, in_house: [Booking], dirty_rooms: [Room], issues: [Issue] }` |
| `GET /api/v1/places/:id/today?day=mai` | Ngày mai: cùng các danh sách cho ngày mai; `issues` (Cần xử lý) vẫn là của hôm nay |
| `GET /api/v1/places/:id/board` | Sơ đồ phòng hôm nay: `{ date, days: [{ room, state, booking, next }] }` |
| `GET /api/v1/places/:id/calendar?from=&to=` | Lịch: `{ from, to, rooms, bookings, conflicts, maintenance_conflicts }` |
| `GET /api/v1/bookings/:id` | Chi tiết đặt phòng: Booking + tiền, thanh toán, dịch vụ |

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

## Ghi dữ liệu (#154)

Cùng quy tắc với trang quản trị (cùng hàm của model, cùng quyền chủ / nhân viên). Gửi JSON (`Content-Type: application/json`).

- **Thành công**: mọi thao tác trên đặt phòng trả về **chi tiết đặt phòng** (như `GET /api/v1/bookings/:id`) sau khi đổi; tạo mới (đặt phòng, thanh toán, dịch vụ) trả **201**. Thao tác trên phòng trả về **Room**.
- **Bị từ chối / sai dữ liệu**: **422**

```json
{ "error": "invalid", "message": "Trùng lịch đêm 21/10 với Chị Hoa (20/10–22/10). Đổi ngày hoặc huỷ đặt phòng bị trùng.",
  "errors": { "base": ["Trùng lịch đêm 21/10 với Chị Hoa (20/10–22/10). Đổi ngày hoặc huỷ đặt phòng bị trùng."] } }
```

`errors` theo từng ô (`guests`, `start_date`, `cancel_reason`, `discount`, `amount`…), mỗi ô là câu đầy đủ tiếng Việt để hiện ngay dưới ô đó; `base` = lỗi không thuộc ô nào (trùng lịch, phòng đang có khách…). `message` = tất cả gộp thành một câu.
- Thiếu khối dữ liệu bắt buộc (ví dụ không có `booking`) → **400** `bad_request`. Nhân viên làm việc của chủ → **403** `forbidden`. Không thuộc homestay của mình → **404**.
- Lịch sử (Hoạt động) ghi tên người dùng Mini App như trên web.

### Đặt phòng

| Endpoint | Dữ liệu gửi | Ai |
|---|---|---|
| `GET /api/v1/places/:id/availability?room_id=&start_date=&end_date=&booking_id=` | `booking_id` khi đang sửa (không tự trùng với chính nó) | Chủ, nhân viên |
| `POST /api/v1/places/:id/bookings` | `{ booking: { room_id, start_date, end_date, guest_name, guest_phone, guests, note, deposit, deposit_method, price, weekend_price } }` | Chủ, nhân viên |
| `PATCH /api/v1/bookings/:id` | `{ booking: { start_date, end_date, guest_name, guest_phone, guests, note, price, weekend_price, status, cancel_reason }, refund_method }` | Chủ, nhân viên |
| `PATCH /api/v1/bookings/:id/discount` | `{ booking: { discount: "50k" \| "10%" \| "", discount_reason } }` | Chủ, nhân viên (tối đa 10%) |
| `POST /api/v1/bookings/:id/check_in` | `{ guests, collect }` | Chủ, nhân viên |
| `POST /api/v1/bookings/:id/check_out` | `{ collect }` | Chủ, nhân viên |
| `POST /api/v1/bookings/:id/no_show` | | Chủ, nhân viên |
| `POST /api/v1/bookings/:id/move` | `{ room_id }` | Chủ, nhân viên |
| `POST /api/v1/bookings/:id/declare` | | Chủ, nhân viên |
| `POST /api/v1/bookings/:id/undo_check_in`, `undo_check_out` | | Chỉ chủ |

- **Kiểm tra còn trống** trả `{ "available": false, "problems": ["Trùng lịch đêm …"], "free_room_ids": [2, 5] }`: chạy đúng các kiểm tra khi lưu (ngày, trùng lịch, bảo trì). `free_room_ids` = phòng khác còn trống những đêm đó, chỉ có khi phòng đã chọn không được.
- **Tạo đặt phòng**: `price` / `weekend_price` chỉ chủ gửi được (nhân viên gửi cũng bị bỏ qua); để trống = lấy giá phòng lúc lưu. `deposit` (Đã cọc, nhận `"300k"`) + `deposit_method` (`cash` / `bank` / `card`) thành khoản thanh toán đầu tiên.
- **Sửa / huỷ**: chỉ đặt phòng trực tiếp (đặt phòng OTA → 404). Huỷ = `status: "cancelled"` kèm `cancel_reason` (`Khách huỷ`, `Không đến`, `Đặt nhầm` hoặc tự ghi); khôi phục = `status: "confirmed"`. Huỷ khi khách đã trả tiền: gửi `refund_method` để **hoàn hết** (chỉ chủ; nhân viên gửi bị bỏ qua, tiền giữ lại). Khách đã trả phòng thì không sửa được.
- **Nhận phòng**: `guests` bắt buộc khi đặt phòng chưa có số khách. `collect: true` = *Thu X và nhận phòng*: thu luôn số còn phải thu bằng tiền mặt; không gửi = ghi nợ. Nhận phòng sớm (trước ngày đến) chuyển ngày đến về hôm nay. Đặt phòng OTA cũng nhận / trả phòng được.
- **Trả phòng**: phòng chuyển sang *chưa dọn*; `collect` như trên.
- **Không đến**: huỷ với lý do *Không đến*. **Đổi phòng**: khách đang ở sang phòng trống khác cùng homestay, phòng cũ thành *chưa dọn*. **Hoàn tác**: trong ngày.

### Thanh toán và dịch vụ (chỉ đặt phòng trực tiếp)

| Endpoint | Dữ liệu gửi | Ai |
|---|---|---|
| `POST /api/v1/bookings/:id/payments` | `{ payment: { amount, payment_method, kind, note } }` | Thu: chủ, nhân viên. Hoàn (`kind: "refund"`): chỉ chủ |
| `DELETE /api/v1/bookings/:id/payments/:payment_id` | | Chỉ chủ (xoá khoản ghi nhầm) |
| `GET /api/v1/places/:id/services` | | Chủ, nhân viên |
| `POST /api/v1/bookings/:id/charges` | `{ service_id, quantity }` | Chủ, nhân viên |
| `DELETE /api/v1/bookings/:id/charges/:charge_id` | | Chủ, nhân viên |

- `amount` nhận số hoặc `"300k"`. Thu không vượt *Còn phải thu*, hoàn không vượt *Đã trả*; đặt phòng đã huỷ chỉ hoàn được.
- Dịch vụ lấy từ danh mục của homestay (`services`: `{ id, name, price, unit }`); tên, giá, đơn vị được chép vào hoá đơn, đổi danh mục sau không làm đổi.

### Phòng

| Endpoint | Dữ liệu gửi | Ai |
|---|---|---|
| `POST /api/v1/rooms/:id/clean` | | Chủ, nhân viên (Dọn xong; phòng bảo trì = Xong bảo trì) |
| `PATCH /api/v1/rooms/:id/maintenance` | `{ room: { maintenance_reason, maintenance_until } }` | Chủ, nhân viên |

Bảo trì chặn phòng từ hôm nay đến hết `maintenance_until`; không đặt được khi phòng đang có khách.

## Phía Mini App

- Lưu `token` bằng `nativeStorage` / `setStorage` của zmp-sdk, không dùng cookie.
- Mọi request: `Authorization: Bearer <token>`.
- Gặp **401** → gọi lại `getAccessToken()` rồi `POST /api/v1/session` trong nền (Zalo không hỏi lại khi người dùng đã cho phép), chỉ hiện màn đăng nhập khi lần đầu dùng hoặc khi `not_registered`.
- **Đăng xuất**: `DELETE /api/v1/session` rồi xoá token đã lưu.

**Cần kiểm tra trước pilot:** Mini App và đăng nhập Zalo trên web phải là **cùng một app Zalo** (cùng `ZALO_APP_ID`), vì Zalo id khác nhau giữa các app. Nếu khác, người dùng Mini App sẽ nhận `not_registered`.
