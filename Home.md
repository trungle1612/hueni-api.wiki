**hueni-api** là backend Rails cho [hueni.me](https://hueni.me) — trang du lịch Huế. Gồm 3 phần:

1. **API công khai** `GET /v1/vacancy` — số phòng trống theo ngày ở và số khách của từng homestay, cho tab **Phòng trống** trên hueni.me; và API cho trang đặt phòng riêng (#172).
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

Không cần đăng nhập. Tham số (tuỳ chọn, #311): `from`, `to` (YYYY-MM-DD, `to` là ngày trả phòng, tối đa 30 đêm), `guests` (số khách). Không có / sai / ngày đã qua → tối nay → mai, 1 khách. Khoá trong `places` là `slug` của homestay (= `Place.id` trên hueni.me):

```text
GET /v1/vacancy?from=2026-11-29&to=2026-12-01&guests=2
```

```json
{
  "date": "2026-11-29", "from": "2026-11-29", "to": "2026-12-01", "guests": 2,
  "updated_at": "2026-11-29T11:00:00.000+07:00",
  "places": {
    "tomo-homestay": { "left": 1, "max_guests": 3, "online": false },
    "hiuhill-homestay": { "left": 2, "max_guests": 4, "online": true, "price_from": 451000, "reply_minutes": 15, "transfer": true }
  },
  "next": { "date": "2026-12-02", "count": 3 }
}
```

- `left`: số phòng đang mở, không bảo trì, còn trống **mọi đêm** từ `from` đến trước `to` (giờ Huế) và đủ chỗ cho `guests`; `max_guests`: số khách tối đa lớn nhất trong các phòng đó. `date` = `from`.
- `online`: trang đặt phòng đang mở và còn nhận ở này (đặt tối nay sau giờ chốt của homestay → `false`). Khi `online`, `left` chỉ đếm phòng hiện trên hue-ni, đúng như trang đặt phòng (yêu cầu đang chờ cũng giữ phòng), kèm `price_from` (tổng tiền phòng rẻ nhất ÷ số đêm, làm tròn 1.000 ₫; không có khi phòng chưa có giá), `reply_minutes` và `transfer: true` nếu có xe đón sân bay.
- `updated_at`: lần đồng bộ OTA cũ nhất trong các homestay trả về (không có kênh → không có).
- `next`: chỉ khi mọi homestay đều `left = 0`: ngày nhận phòng đầu tiên trong 7 ngày sau `from`, cùng số đêm và số khách, có homestay còn phòng; `count` = số homestay còn phòng. Không có thì bỏ.
- Truy vấn mặc định (tối nay, 1 khách) cache 5 phút trên server, xoá ngay khi phòng / đặt phòng / kênh OTA thay đổi; truy vấn theo ngày không cache trên server; trình duyệt cache 1 phút. Tối đa 60 request / phút mỗi IP.
- CORS chỉ cho `https://hueni.me` và `http://localhost:5173`.
- **Không bao giờ** trả về thông tin khách, link iCal hay `uid` của OTA (có test kiểm tra).

Mã nguồn: [`app/controllers/v1/vacancy_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/v1/vacancy_controller.rb), [`app/models/vacancy.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/vacancy.rb).

## API công khai: trang đặt phòng riêng (#172)

Trang đặt phòng của từng homestay nằm trên hueni.me; hueni-api chỉ có API. Không cần đăng nhập, CORS như trên (POST JSON có preflight `OPTIONS`). Chủ bật / tắt và chỉnh trong PWA, trang *Hiển thị trên hue-ni* (#283, xem [[PWA]]) — Mini App ([[Mini-App-API]] → Sửa trang đặt phòng) vẫn chỉnh được cùng dữ liệu.

**Hai cách nhận** (#282, `places.site_mode`):
- `approve` = *Tôi duyệt từng yêu cầu* (mặc định cho cơ sở mới): khách gửi **yêu cầu**, chủ hoặc nhân viên bấm Nhận / Từ chối trên trang *Yêu cầu đặt phòng* của PWA (#284, xem [[PWA]]) trong `reply_minutes` phút (15 / 30 / 120), quá hạn thì yêu cầu hết hạn. Nhận mới tạo đặt phòng (có cọc thì giữ chờ cọc như dưới). Yêu cầu mới → Thông báo *Yêu cầu đặt phòng từ hue-ni* + Web Push cho chủ và nhân viên (khẩn, hết hạn cùng thời hạn trả lời).
- `auto` = *Tự nhận khi còn phòng*: đặt ngay như trước (cơ sở đã mở trước #282 giữ cách này).

Yêu cầu đang chờ **chỉ giữ phòng trên hue-ni**: mỗi yêu cầu chờ giữ phòng khách đã chọn (#290) — nếu phòng đó đã bị OTA lấy hoặc đổi loại thì giữ một phòng khác cùng loại — hoặc một phòng bất kỳ của loại đó đủ chỗ cho số khách, trong `left` / `rooms[].free` và trong việc nhận yêu cầu / đặt mới, nhưng lịch PMS và đồng bộ OTA vẫn thấy phòng trống (`/v1/vacancy` đếm như trang đặt phòng, #311). Lúc Nhận, phòng được kiểm tra lại (OTA hay khách vãng lai có thể đã lấy): trùng → không nhận, báo lý do.

**Bật trang cần đủ** (`Place#site_missing`): ảnh cho mỗi loại phòng đang hiện, vị trí trên bản đồ (lat/lng từ hueni), giờ nhận / trả phòng (quy định không bắt buộc), tài khoản chuyển khoản chỉ khi Cọc > 0. Thiếu → không bật được, lỗi ở `site_open`.

**`GET /v1/places/:slug/booking_site?from=2026-11-20&to=2026-11-22`**: tối đa 60 request / phút.

```json
{ "name": "Demo Sông Hương", "open": true, "deposit_percent": 30, "hold_minutes": 30, "cutoff_hour": 20,
  "mode": "approve", "reply_minutes": 30, "check_in": "14:00", "check_out": "12:00", "rules": "Không hút thuốc trong phòng.",
  "room_types": [{ "key": "double", "label": "Phòng đôi", "max_guests": 2, "left": 2, "total": 900000 }],
  "rooms": [{ "id": 12, "name": "203", "room_type": "double", "max_guests": 2, "free": true, "total": 900000 }] }
```

- Đang tạm ngưng: chỉ `{ "name", "open": false }`. Slug sai: `404`.
- `left` / `total` (tiền phòng rẻ nhất cho cả kỳ, giá mùa đã tính) chỉ có khi `from` / `to` hợp lệ (1–30 đêm), ngược lại `null`. `left` đã trừ yêu cầu đang chờ.
- `transfer` (#306): `{ "available": true, "airport": "Sân bay Phú Bài", "price": 200000 }` chỉ khi cơ sở là đối tác đưa đón (`places.transfer_partner`); ngược lại `null`. `price` mỗi chặng, khách trả tiền mặt cho tài xế.
- `rooms` (#290): từng phòng đang mở của các loại đang hiện, để khách đặt đúng phòng đã xem; `free` (còn nhận trên hue-ni, đã trừ yêu cầu đang chờ) / `total` chỉ có khi có ngày, ngược lại `null`.

**`POST /v1/places/:slug/bookings`**: tối đa 5 request / 10 phút mỗi IP.

```json
{ "booking": { "room_type": "double", "start_date": "2026-11-20", "end_date": "2026-11-22", "guests": 2,
  "guest_name": "Chị Hoa", "guest_phone": "0905 111 333", "note": "Đến khoảng 21h", "website": "" } }
```

- `room_id` (#290, tuỳ chọn) thay cho `room_type`: đặt đúng phòng đó (`id` từ `rooms` ở trên hoặc từ `GET /v1/places/:slug/photos`); loại phòng lấy theo phòng. Phòng của cơ sở khác, đang tắt, loại phòng ẩn → *Phòng này không nhận đặt online*; quá sức chứa → `errors.guests` *nhiều hơn sức chứa của phòng này*; đã có khách hoặc đang giữ cho yêu cầu khác → *Phòng này đã có khách trong những ngày đã chọn*.
- `transfer` (#306, tuỳ chọn): `{ "arrival": { "time": "14:30", "flight": "VJ123" }, "departure": true }` — đón sân bay ngày nhận phòng (cần `time` dạng `HH:MM`, `flight` ≤ 20 ký tự, tuỳ chọn) và/hoặc tiễn sân bay ngày trả phòng. Cơ sở không phải đối tác → `422` *Cơ sở này chưa có dịch vụ đưa đón sân bay*; `transfer` không phải object → `422`. Lỗi là câu tiếng Việt đầy đủ trong `message`. Không gửi `transfer` thì như cũ.
- `website` là bẫy spam: để trống (ẩn trên form); có giá trị → `422`.
- `auto`: lấy phòng đã chọn, hoặc phòng trống đầu tiên của loại đó (theo tên). Có cọc → giữ `hold_minutes` phút.
- `approve`: tạo yêu cầu (`status: "pending"`, `reply_by`, `code` dạng `YC-0012`), chưa có đặt phòng. Khách chọn phòng → cơ sở thấy *Khách chọn phòng 203*, Nhận chọn sẵn phòng đó (vẫn xếp được phòng khác cùng loại).
- Từ chối (`422`, `{ error: "invalid", message, errors }`): trang tạm ngưng, loại phòng ẩn, ngày đã qua, hôm nay sau `cutoff_hour`, quá 30 đêm, thiếu tên / số điện thoại, quá số khách, hết phòng. Lỗi **không bao giờ** nhắc đến đặt phòng của khách khác.
- `201` trả về trạng thái (dưới đây) kèm `token`: link trạng thái cho khách, hạn 90 ngày. Không trả lại tên, số điện thoại.

**`GET /v1/bookings/:token`**: trạng thái cho khách.

```json
{ "code": "DP-0142", "status": "held", "hold_expires_at": "2026-11-01T10:30:00.000+07:00", "homestay": "Demo Sông Hương",
  "start_date": "2026-11-20", "end_date": "2026-11-22", "room_type": "Phòng đôi", "room": "203", "guests": 2,
  "total": 900000, "deposit": 270000, "paid": 0,
  "bank": { "name": "Vietcombank", "account": "0123456789", "holder": "NGUYEN THI HOA", "content": "DP0142" } }
```

- Yêu cầu (`approve`) chưa nhận: `{ code: "YC-0012", status, reply_by, homestay, start_date, end_date, room_type, room, guests, reason, suggested }` (`room` = phòng khách chọn, hoặc `null`), `status` = `pending`, `declined` (`reason`: *Hết phòng loại này* / *Không nhận khách những ngày này* / *Không phù hợp quy định của cơ sở*, `suggested`: `{ start_date, end_date }` hoặc `null`) hoặc `expired`. Đã nhận: trạng thái đặt phòng như dưới, thêm `request` = mã yêu cầu, `deposit` theo % chọn lúc nhận.
- `room` = tên phòng đã xếp (đã đặt / đã nhận; có thể khác phòng khách chọn).
- `phone` = số của homestay, chỉ khi đã đặt / đã nhận và chủ bật *Báo khách số điện thoại* (`site_show_phone`), ngược lại `null`.
- `status`: `held` (chờ cọc, có `bank` để hiện VietQR với số tiền `deposit` và nội dung `content`), `confirmed`, `cancelled` (hết hạn giữ hoặc chủ huỷ).
- `deposit` = `deposit_percent` % tổng tiền, làm tròn lên 1.000 ₫. Chủ / nhân viên xác nhận bằng tay khi thấy tiền về (ghi thanh toán Chuyển khoản), chưa nối webhook ngân hàng.
- `transfers[]` (#306, cả yêu cầu lẫn đặt phòng): `{ kind: "arrival" | "departure", date, time, flight, price, status }`, `status` = `pending` / `done` / `cancelled`; không có thông tin tài xế. Từ chối / hết hạn yêu cầu và huỷ đặt phòng → `cancelled` (Khôi phục → `pending`). Đổi ngày trả phòng → chặng tiễn đổi theo; đổi ngày nhận phòng (kể cả nhận phòng sớm) → chặng đón bị huỷ, cơ sở đặt lại bằng tay. Số điện thoại tài xế (`places.driver_phone`) chỉ chủ / admin thấy, chưa có màn hình sửa (#307).
- Chưa có tin nhắn cho khách (chờ #171): khách xem trạng thái qua link này.

**Trang đặt phòng của khách** (#325): cùng `GET /v1/bookings/:token`, cho mọi đặt phòng trực tiếp (không iCal) có số điện thoại khách.

- Token = 24 ký tự ngẫu nhiên lưu trong DB (#335), ví dụ `https://hueni.me/dat-phong/AiGP4hhi9urG931s4AHMsosv`; không chứa mã đặt phòng. Không hết hạn theo ngày; *Tạo link mới* (màn hình ở #327) cấp token mới và làm mọi link cũ trả `404`. Link cũ (link dài trước #335, link cũ của hueni.me) vẫn mở được đến lúc đó, và câu trả lời có thêm `portal_token` để hue-ni lưu thay.
- Thêm vào trạng thái đặt phòng (`held` / `confirmed` / `cancelled`): `slug`, `phase`, `closes_on` (= ngày trả + 14), `check_in`, `check_out`, `rules`, `arrival_note`, `cancelled_at`, `cancel_reason` (lý do gõ tay trả về *Khác*), `cancel_policy`, `changes`, `door_code_available`.
- `phase` (giờ Huế): `before`; `during` từ ngày nhận (hoặc lúc nhận phòng sớm) đến giờ trả phòng (chưa đặt giờ = 12:00) hoặc lúc trả phòng; `after`; `closed` từ ngày `closes_on`, khi đó chỉ còn `homestay`, `start_date`, `end_date`, `phase`.
- `changes`: `[{ field: "room" | "dates", from, to, at }]` trong 48 giờ gần nhất; `room` là tên phòng, `dates` là `{ start_date, end_date }`.
- Không bao giờ có tên, số điện thoại khách, Wi‑Fi hay mã cửa.
- Tiền (`total`, `deposit`, `paid`, `transfers[].price`) chỉ có khi `held` (#330). `confirmed` / `cancelled` không có các trường này: xem trong `private` sau khi mở khoá. `201` của `POST /v1/places/:slug/bookings` vẫn trả số tiền. Yêu cầu chưa nhận (`pending` / `declined` / `expired`) vẫn có `transfers[].price` = giá đưa đón công khai của cơ sở.

**Mở khoá bằng 4 số cuối** (#326): `POST /v1/bookings/:token/unlock` với `{ "last4": "1333" }`.

- Đúng → `200 { unlock, expires_at, private }`. Không phải 4 chữ số → `422 { error: "invalid", message }`, không tính là một lần thử. Sai → `422 { error: "wrong_pin", left }`. Mỗi 5 lần sai thì khoá, lần đầu 15 phút, mỗi lần sau gấp đôi, `429 { error: "locked", until }`; mỗi IP tối đa 20 lần / 10 phút (`429 { error: "rate_limited" }`).
- `GET /v1/bookings/:token` kèm header `X-Booking-Unlock: <unlock>` trả thêm `private`. `unlock` hết hạn ở `closes_on`, hỏng khi *Tạo link mới* hoặc đổi số điện thoại khách. Cả hai trả `Cache-Control: no-store`.
- `private`: `guest_name`, `total`, `paid`, `due`, `bank` (chỉ khi còn thiếu và cơ sở có tài khoản), `transfers` (có `price`). Đặt phòng đã huỷ: `due` và `bank` là `null`.
- `wifi: { name, password }` và `door_code` chỉ có khi đặt phòng `confirmed` (không đang giữ chỗ) và `phase` = `during`.

**Nơi đã lưu** (#338): danh sách id địa điểm hue-ni khách lưu trên đặt phòng, để mọi thiết bị mở link đều thấy. Chỉ cần token, không cần mở khoá (id địa điểm không phải dữ liệu cá nhân).

- `GET /v1/bookings/:token` có thêm `places: [{ id, added_at }]` (cũ nhất trước) khi `phase` = `before` / `during` / `after`; không có khi `closed` hoặc đặt phòng đã huỷ.
- `POST /v1/bookings/:token/places` với `{ "place_id": "heritage_chua_thien_mu" }` → `200 { places }`; lưu lại id đã có không thêm dòng mới.
- `DELETE /v1/bookings/:token/places/:place_id` → `200 { places }`; xoá id không có vẫn `200`.
- Lỗi: `404` (token sai / đã thay bằng *Tạo link mới*), `422 { error: "invalid_place" }` (id không khớp `[A-Za-z0-9_-]{1,120}`), `422 { error: "too_many" }` (quá 50), `422 { error: "not_editable" }` (`phase` `after` / `closed`, đã huỷ, hoặc token của yêu cầu chưa nhận), `429 { error: "rate_limited" }` (150 lần thêm / xoá mỗi 10 phút cho mỗi link, không tính theo IP, #340).
- *Tạo link mới* chỉ đổi token, danh sách giữ nguyên. hueni-api không kiểm id với danh mục của hue-ni; hue-ni nên `DELETE` id không còn biết: id đó vẫn tính vào giới hạn 50. `DELETE` nhận mọi id đã lưu. Link cũ (trước #335) cũng sửa được danh sách, như mở khoá.

Mã nguồn: [`app/controllers/v1/booking_site_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/v1/booking_site_controller.rb), `Place#book_online`, `Booking.expire_holds`, `BookingRequest` (`#accept`, `#decline`, `.expire` mỗi phút).

## API công khai: khách du lịch đăng nhập bằng Zalo (#350, #351)

Khách trên hueni.me đăng nhập bằng Zalo để Hành trình và đặt phòng đã lưu theo họ sang máy khác (HUENI-FEAT-018). Tài khoản khách (`Traveler`) **không phải** tài khoản PMS: bảng riêng, token riêng; đăng nhập ở hueni.me không bao giờ mở phiên PMS, kể cả khi Zalo đó là của chủ homestay, và đăng nhập PMS không tạo tài khoản khách. Chỉ lưu Zalo id, tên Zalo, lần cuối dùng.

**`POST /v1/me/session`** với `{ "code": "…", "code_verifier": "…" }`: tối đa 10 request / 10 phút mỗi IP.
- hue-ni tự chạy bước xin quyền Zalo OAuth v4 (PKCE, `state`) trong trình duyệt, `redirect_uri` = `https://hueni.me/dang-nhap`, rồi gửi `code` lên đây. hueni-api đổi code ở `https://oauth.zaloapp.com/v4/access_token` (cần app secret, nên không chạy được ở trình duyệt), đọc `graph.zalo.me/v2.0/me`, tạo khách lần đầu hoặc dùng lại.
- `200 { "token": "…", "name": "Hoa" }`: token riêng cho thiết bị này, hết hạn 30 ngày sau lần dùng cuối, chỉ dùng được cho `/v1/me*` (`Authorization: Bearer <token>`). Token Zalo không được giữ.
- `401 zalo_refused`: code sai, đã dùng hoặc hết hạn. `502 zalo_unavailable`: Zalo không trả lời hoặc hồ sơ không có id. Không tạo gì.

**Dữ liệu đã lưu (#351):** mỗi khách một tài liệu JSON (Hành trình, link đặt phòng, trải nghiệm đã lưu, định dạng do hue-ni quyết định), lưu nguyên như gửi, hueni-api không đọc nội dung.
- **`GET /v1/me`** → `200 { "name": "Hoa", "data": {…} | null, "version": 3 }` (`Cache-Control: no-store`). Chưa ghi lần nào: `data` = `null`, `version` = `0`.
- **`PUT /v1/me/data`** với `{ "data": {…}, "version": 3 }` (`version` = bản đã đọc) → `200 { "version": 4 }`. Máy khác đã ghi trước → `409 { "error": "stale", "data": {…}, "version": 4 }` (bản hiện tại; hue-ni gộp rồi gửi lại). Body trên 64 KB → `413 too_large`; `data` không phải object hoặc `version` không phải số nguyên → `422 invalid`; không lưu gì. Tối đa 120 lần ghi / 10 phút mỗi khách → `429 rate_limited`.

**`DELETE /v1/me/session`** → `204`: đăng xuất thiết bị này (chỉ token này). **`DELETE /v1/me`** → `204`: xoá tài khoản khách, mọi token và dữ liệu đã lưu. Khách rút lại đồng ý cho Zalo app (webhook `user.revoke.consent`, xem [[Mini-App-API]]) cũng xoá tài khoản khách, mọi token và dữ liệu. Xoá tài khoản PMS không đụng tài khoản khách, và ngược lại. Không có token / token đã thu hồi → `401 unauthorized`.

`code`, `code_verifier` và `data` (chứa token trang khách) không ghi vào log, `data` không gửi lên Rollbar. Zalo app: cùng app với đăng nhập PMS; cần thêm `https://hueni.me/dang-nhap` và `http://localhost:5173/dang-nhap` làm callback trong Zalo console.

Mã nguồn: [`app/controllers/v1/me_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/v1/me_controller.rb), `ZaloIdentity.access_token`, `Traveler`, `TravelerToken`.
