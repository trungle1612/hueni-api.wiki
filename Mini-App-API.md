API JSON cho **Zalo Mini App** hueni (mã nguồn `hueni-zalo`). Cùng dữ liệu và cùng quy tắc với trang quản trị: Mini App chỉ là một giao diện khác, mọi kiểm tra (trùng lịch, quyền chủ / nhân viên, tiền) nằm ở server.

```
https://pms.hueni.me/api/v1
```

Tên cũ `https://api.hueni.me` vẫn chạy y hệt (cùng đường dẫn, không chuyển hướng, #272) cho các bản Mini App đã phát hành; bản mới dùng `pms.hueni.me`.

Chạy local: `http://localhost:3000/api/v1`. Nhóm C của #119: đăng nhập (#152), đọc (#153), ghi (#154), báo cáo + tìm (#155), Kênh OTA (#157), Hoạt động (#158), cài đặt homestay (#162), giá theo mùa và chính sách (#163), trang đặt phòng riêng (#172), đồng ý Điều khoản + Chính sách bảo mật (#206), xoá tài khoản (#192), webhook Zalo rút lại đồng ý (#225), thông báo (#213, #216), ảnh phòng (#187). Nhóm D: đoàn (#164), khách (#165), buồng phòng (#166), giao ca (#167), nhân viên và quyền (#168).

**Mục lục**

- [Xác thực](#xác-thực) · [Lỗi](#lỗi) · [Quy ước](#quy-ước)
- [Phiên đăng nhập](#phiên-đăng-nhập) · [Người dùng](#người-dùng) · [Đăng ký chủ nhà](#đăng-ký-chủ-nhà)
- [Homestay](#homestay) · [Phòng](#phòng) · [Đặt phòng](#đặt-phòng) · [Thanh toán](#thanh-toán) · [Dịch vụ](#dịch-vụ) · [Giá](#giá)
- [Hôm nay](#hôm-nay) · [Sơ đồ phòng](#sơ-đồ-phòng) · [Lịch](#lịch) · [Tìm đặt phòng](#tìm-đặt-phòng) · [Báo cáo](#báo-cáo) · [Kênh OTA](#kênh-ota) · [Hoạt động](#hoạt-động) · [Thông báo](#thông-báo) · [Đoàn](#đoàn) · [Khách](#khách) · [Buồng phòng](#buồng-phòng) · [Giao ca](#giao-ca) · [Nhân viên](#nhân-viên)
- [Phía Mini App](#phía-mini-app)

---

## Xác thực

Mọi request (trừ đăng nhập và đăng ký) gửi token của **hueni-api** trong header:

```
Authorization: Bearer xxxxxxxxxyyyyyyyyyzzzz*****
```

Token lấy từ [`POST /session`](#đăng-nhập), **không phải** access token của Zalo (access token Zalo chỉ dùng một lần để đăng nhập).

- Dùng được **30 ngày kể từ lần dùng cuối**. Server chỉ lưu mã băm SHA-256.
- Mất hiệu lực khi đăng xuất, hoặc khi trên web bấm **Tạo link liên kết Zalo** / **Tạo link đặt lại mật khẩu** cho người đó.
- Thiếu, sai hoặc hết hạn → `401 unauthorized`.

Quyền giống trang quản trị: chỉ thấy homestay mình là thành viên. Trong mỗi homestay, **chủ** (`owner`) làm được mọi việc; **nhân viên** (`staff`) làm việc ở quầy nhưng không thấy giá mỗi đêm và không làm việc chỉ dành cho chủ (ghi rõ ở từng endpoint).

CORS: mọi origin (không dùng cookie). Server trả lời sẵn preflight `OPTIONS`.

## Lỗi

hueni-api dùng mã HTTP thông thường: `2xx` thành công, `4xx` do dữ liệu gửi lên hoặc quyền, `5xx` lỗi server.

| Mã | Ý nghĩa |
|---|---|
| `200` | Thành công |
| `201` | Đã tạo (đặt phòng, thanh toán, dịch vụ, phiên, yêu cầu đăng ký) |
| `204` | Thành công, không có nội dung (đăng xuất, đồng ý điều khoản) |
| `400` | Thiếu khối dữ liệu bắt buộc (ví dụ không có `booking`) |
| `401` | Chưa đăng nhập / token hết hạn; Zalo không xác nhận token; token đăng ký hết hạn |
| `403` | Không có quyền (nhân viên làm việc của chủ); tài khoản Zalo chưa đăng ký |
| `404` | Không tồn tại hoặc không thuộc homestay của mình |
| `409` | Xung đột trạng thái (đã có yêu cầu đăng ký đang chờ, đã được duyệt…) |
| `422` | Dữ liệu sai hoặc thao tác bị từ chối theo quy tắc (trùng lịch, phòng đang có khách…); đồng bộ OTA lỗi |
| `429` | Gửi quá nhiều lần (đăng nhập, đăng ký) hoặc vừa đồng bộ kênh, thử lại sau |

**Đối tượng lỗi**

| Trường | Kiểu | Mô tả |
|---|---|---|
| `error` | string | Mã lỗi cố định để Mini App xử lý, xem bảng dưới |
| `message` | string | Câu tiếng Việt để hiện ngay cho người dùng |
| `errors` | object | Chỉ có với `invalid`: lỗi theo từng ô, mỗi ô là danh sách câu đầy đủ. `base` = lỗi không thuộc ô nào |

```json
{
  "error": "invalid",
  "message": "Trùng lịch đêm 21/10 với Chị Hoa (20/10–22/10). Đổi ngày hoặc huỷ đặt phòng bị trùng.",
  "errors": {
    "base": ["Trùng lịch đêm 21/10 với Chị Hoa (20/10–22/10). Đổi ngày hoặc huỷ đặt phòng bị trùng."]
  }
}
```

| `error` | Mã | Khi nào |
|---|---|---|
| `unauthorized` | 401 | Thiếu token, token sai hoặc hết hạn → đăng nhập lại |
| `zalo_rejected` | 401 | Zalo không xác nhận access token (hết hạn, sai app, Zalo lỗi) |
| `registration_expired` | 401 | Token đăng ký quá 30 phút → đăng nhập Zalo lại |
| `not_registered` | 403 | Tài khoản Zalo chưa có trong hueni → [đăng ký chủ nhà](#đăng-ký-chủ-nhà) |
| `forbidden` | 403 | Không có quyền làm việc này |
| `not_found` | 404 | Không tìm thấy (không có `message`) |
| `bad_request` | 400 | Thiếu dữ liệu gửi lên |
| `pending` | 409 | Đã có yêu cầu đăng ký đang chờ duyệt |
| `not_pending` | 409 | Không có yêu cầu đăng ký nào đang chờ để sửa |
| `registered` | 409 | Tài khoản đã được duyệt / liên kết → gọi lại `POST /session` |
| `invalid` | 422 | Dữ liệu sai hoặc bị từ chối, xem `errors` |
| `terms_required` | 422 | Liên kết bằng số điện thoại / gửi đăng ký mà thiếu `terms_version`: không liên kết, không lưu gì |
| `rate_limited` | 429 | Quá 10 lần / 3 phút (đăng nhập, đăng ký); kênh vừa đồng bộ chưa đến 1 phút |
| `sync_failed` | 422 | Đồng bộ kênh OTA lỗi; kèm `feed` với lý do |

## Quy ước

- Gửi JSON: `Content-Type: application/json`.
- **Ngày** `"2026-10-20"` (giờ Huế). **Thời điểm** ISO 8601 có múi giờ: `"2026-10-20T14:05:12.000+07:00"`.
- **Khoảng ngày** `start_date` / `end_date`: `end_date` **không tính**, là ngày trả phòng (ngày đó phòng trống). 20/10 → 22/10 = 2 đêm.
- **Tiền** là số nguyên VND (`500000`). Ô tiền gửi lên nhận cả `"500k"`, `"1.2tr"`, `"500.000"`.
- Trường không có giá trị trả về `null`. Một số trường chỉ có mặt khi có nghĩa (ghi *có điều kiện*) hoặc chỉ cho chủ (ghi *chỉ chủ*): nhân viên **không bao giờ** nhận `price`, `weekend_price` và ghi chú phòng `note`.
- `:id` của homestay là `id` trong `places` của [`GET /me`](#lấy-người-dùng-hiện-tại).

---

## Phiên đăng nhập

Đăng nhập giống hệt **Đăng nhập bằng Zalo** trên web: cùng một app Zalo, cùng tài khoản.

### Đăng nhập

```
POST /api/v1/session
```

Đổi access token Zalo lấy token hueni-api. Server hỏi Zalo (`graph.zalo.me/v2.0/me`, kèm `appsecret_proof`) để lấy Zalo id, rồi tìm người dùng theo thứ tự:

1. Zalo id đã liên kết → đăng nhập.
2. Chưa liên kết: **số điện thoại của tài khoản Zalo** (từ `phone_token`, Zalo đã xác minh) trùng số của chủ / nhân viên chưa có Zalo → liên kết luôn rồi đăng nhập. Không áp dụng cho quản trị viên. Bước này cần `terms_version` (người dùng đã đánh dấu đồng ý Điều khoản + Chính sách bảo mật); thiếu → `422 terms_required`, không hỏi số điện thoại, không liên kết.
3. Vẫn không có → `403 not_registered` kèm `registration_token` để [đăng ký chủ nhà](#đăng-ký-chủ-nhà).

Không cần header `Authorization`.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `access_token` | string | bắt buộc | Từ `getAccessToken()` của zmp-sdk |
| `phone_token` | string | không bắt buộc | `token` từ `getPhoneNumber()` khi người dùng đồng ý; dùng cho bước 2 |
| `terms_version` | string | *có điều kiện* | Bản Điều khoản + Chính sách bảo mật Mini App đã hiện (ngày của văn bản, ví dụ `2026-11-04`, tối đa 20 ký tự). Bắt buộc khi gửi `phone_token` và Zalo chưa liên kết; lưu kèm giờ đồng ý vào tài khoản được liên kết |

**Trả về** token, hạn dùng, người dùng và các homestay.

```bash
curl -X POST https://pms.hueni.me/api/v1/session \
  -H "Content-Type: application/json" \
  -d '{ "access_token": "zmp-access-token", "phone_token": "zmp-phone-token", "terms_version": "2026-11-04" }'
```

```json
{
  "token": "7mQ2vZ9xKpL4nR8sT1wY3bC6dF5gH0jA",
  "expires_at": "2026-11-19T10:00:00.000+07:00",
  "user": { "id": 3, "name": "Chị Hoa", "terms_version": "2026-11-04" },
  "places": [
    { "id": 1, "slug": "demo-song-huong", "name": "Demo Sông Hương", "role": "owner" }
  ]
}
```

Chưa đăng ký (`403`):

```json
{
  "error": "not_registered",
  "message": "Tài khoản Zalo này chưa có trong hueni.",
  "registration_token": "eyJfcmFpbHMi…",
  "registration": null
}
```

`registration` = [yêu cầu đăng ký](#đối-tượng-registration) gần nhất của Zalo này, hoặc `null`.

### Đăng xuất

```
DELETE /api/v1/session
```

Xoá token đang dùng. **Trả về** `204`, không có nội dung.

```bash
curl -X DELETE https://pms.hueni.me/api/v1/session -H "Authorization: Bearer $TOKEN"
```

---

## Người dùng

### Đối tượng User

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `name` | string | |
| `terms_version` | string | Bản Điều khoản + Chính sách bảo mật đồng ý gần nhất, hoặc `null` (chưa đồng ý). Khác bản Mini App đang hiện → hỏi lại rồi gọi [`POST /me/terms`](#đồng-ý-điều-khoản) |
| `notifications_off` | array | Loại thông báo người này đã tắt ([Cài đặt thông báo](#cài-đặt-thông-báo)); mặc định `["room"]` |

### Đối tượng Place

Một homestay người dùng là thành viên.

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | Dùng trong mọi đường dẫn `/places/:id/…` |
| `slug` | string | Mã homestay trên hueni.me |
| `name` | string | Tên homestay |
| `role` | string | `owner` (chủ) hoặc `staff` (nhân viên) |

### Lấy người dùng hiện tại

```
GET /api/v1/me
```

**Trả về** `user` ([User](#đối-tượng-user)) và danh sách `places` (sắp theo tên).

```bash
curl https://pms.hueni.me/api/v1/me -H "Authorization: Bearer $TOKEN"
```

```json
{
  "user": { "id": 3, "name": "Chị Hoa", "terms_version": "2026-11-04" },
  "places": [
    { "id": 1, "slug": "demo-song-huong", "name": "Demo Sông Hương", "role": "owner" },
    { "id": 2, "slug": "demo-kim-long", "name": "Demo Kim Long", "role": "staff" }
  ]
}
```

### Đồng ý điều khoản

```
POST /api/v1/me/terms
```

Ghi nhận người đang đăng nhập đồng ý Điều khoản + Chính sách bảo mật: khi đăng nhập bằng Zalo đã liên kết (không qua bước số điện thoại), hoặc khi có bản mới. Chỉ ghi cho chính mình, không nhận id người dùng. hueni-api giữ bản và giờ đồng ý **gần nhất**.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `version` | string | bắt buộc | Bản Mini App đã hiện, ví dụ `2026-11-04` (tối đa 20 ký tự) |

**Trả về** `204`. Thiếu `version` → `422 terms_required`; dài quá → `422 invalid`.

```bash
curl -X POST https://pms.hueni.me/api/v1/me/terms \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "version": "2026-11-04" }'
```

### Xoá tài khoản

```
DELETE /api/v1/me
```

Xoá tài khoản của người đang đăng nhập (yêu cầu của Zalo cho Mini App). Chỉ xoá chính mình, không nhận id người dùng. Mini App hỏi lại bằng một bảng xác nhận trước khi gọi.

- Tài khoản được **ẩn danh**: tên thành *"Người dùng đã xoá"*, bỏ số điện thoại, liên kết Zalo, bản điều khoản đã đồng ý; mọi phiên đăng nhập (Mini App và web) kết thúc, mọi vai trò ở các homestay bị gỡ, yêu cầu đăng ký cũ bị xoá. Thanh toán, giao ca và **Hoạt động** của homestay vẫn còn, người làm hiện là *"Người dùng đã xoá"*.
- Là **chủ cuối cùng** của một homestay: đặt phòng của homestay đó (kèm thanh toán, dịch vụ, yêu cầu hoàn tiền, lịch sử), đoàn và hồ sơ khách bị xoá; nhân viên ở đó cũng bị gỡ. Homestay, phòng, kênh OTA và cài đặt vẫn giữ (quản trị viên có thể gán chủ mới).
- Homestay còn chủ khác: chỉ gỡ vai trò của mình, dữ liệu giữ nguyên.

Sau đó token cũ → `401 unauthorized`; đăng nhập lại bằng Zalo đó → `403 not_registered` như tài khoản mới.

**Trả về** `204`.

```bash
curl -X DELETE https://pms.hueni.me/api/v1/me \
  -H "Authorization: Bearer $TOKEN"
```

### Webhook Zalo: rút lại đồng ý

```
POST /api/v1/zalo/webhook
```

Zalo gọi địa chỉ này (Webhook URL trong mini.zalo.me/developers → Open APIs → Quản lý APIs), không phải Mini App. Không có token: Zalo ký mỗi sự kiện bằng header `x-zevent-signature` = SHA-256 hex của các giá trị trong payload (khoá xếp A→Z, nối liền, object ghi dạng JSON) + API Key của Mini App (`ZALO_API_KEY`).

Sự kiện `user.revoke.consent` (người dùng rút lại đồng ý cho Mini App trong Zalo) **xoá tài khoản** có Zalo id = `userId`, giống hệt [Xoá tài khoản](#xoá-tài-khoản), xoá yêu cầu đăng ký chủ nhà của Zalo đó, và xoá tài khoản khách du lịch trên hueni.me cùng Zalo id với mọi token (#350, cùng Zalo app). *Xoá tài khoản* PMS không xoá tài khoản khách du lịch, và ngược lại.

**Tham số** (JSON)

| Tên | Kiểu | Mô tả |
|---|---|---|
| `event` | string | `user.revoke.consent`; sự kiện khác được nhận và bỏ qua |
| `appId` | string | Id ứng dụng Zalo; khác ứng dụng của hueni → bỏ qua |
| `userId` | string | Zalo id của người dùng |
| `timestamp` | number | Thời điểm (ms) |

**Trả về** `200` (kể cả người dùng không có hoặc đã xoá: Zalo có thể gửi lại). Chữ ký sai hoặc thiếu → `401`. Quá 60 lần / phút → `429`.

```bash
curl -X POST https://pms.hueni.me/api/v1/zalo/webhook \
  -H "Content-Type: application/json" \
  -H "x-zevent-signature: $SIGNATURE" \
  -d '{"event":"user.revoke.consent","appId":"1234567890","userId":"5550001112223334","timestamp":1670553442564}'
```

---

## Đăng ký chủ nhà

Giống trang `/dang-ky` trên web. Dùng sau khi đăng nhập trả `not_registered`: gửi header `X-Registration-Token: <registration_token>` (hết hạn sau **30 phút**) thay cho `Authorization`. Zalo id chỉ nằm trong token đã ký, không bao giờ lấy từ dữ liệu gửi lên.

Quản trị viên được báo qua Telegram, gọi số hueni của homestay để xác minh rồi duyệt ở **Người dùng**. Duyệt xong, gọi lại `POST /session` là vào được. Nhân viên không đăng ký: chủ thêm họ ở **Thành viên**, rồi họ đăng nhập bằng Zalo có cùng số điện thoại (cần `phone_token`).

### Đối tượng Registration

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `status` | string | `pending` (chờ duyệt), `approved`, `rejected` |
| `name` | string | Tên chủ nhà |
| `phone_number` | string | 10 số, bắt đầu bằng 0 |
| `place_name` | string | Tên homestay chủ nhà nhập |
| `maps_url` | string | Link Google Maps của homestay, có thể `null` |
| `homestay` | string | Tên homestay trên hueni.me khớp với `place_name`, hoặc tên đã nhập |
| `created_at` | timestamp | |

### Xem yêu cầu gần nhất

```
GET /api/v1/registration
```

**Trả về** `{ "registration": Registration | null }`.

### Gửi yêu cầu

```
POST /api/v1/registration
```

**Tham số** (trong `registration`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `name` | string | bắt buộc | |
| `phone_number` | string | bắt buộc | Nhận `+84 912 345 678`, lưu `0912345678` |
| `place_name` | string | bắt buộc | |
| `maps_url` | string | không bắt buộc | Link Google Maps |
| `terms_version` | string | bắt buộc | Bản Điều khoản + Chính sách bảo mật đã đồng ý, ví dụ `2026-11-04`. Thiếu → `422 terms_required`, không lưu gì. Duyệt xong, tài khoản mới mang theo bản và giờ đồng ý |

**Trả về** `201` với `{ "registration": Registration }`. Đang có yêu cầu chờ duyệt → `409 pending`. Bị từ chối thì gửi lại được.

```bash
curl -X POST https://pms.hueni.me/api/v1/registration \
  -H "X-Registration-Token: $REGISTRATION_TOKEN" -H "Content-Type: application/json" \
  -d '{ "registration": { "name": "Chị Hoa", "phone_number": "0912345678", "place_name": "Demo Sông Hương", "terms_version": "2026-11-04" } }'
```

```json
{
  "registration": {
    "id": 7, "status": "pending", "name": "Chị Hoa", "phone_number": "0912345678",
    "place_name": "Demo Sông Hương", "maps_url": null, "homestay": "Demo Sông Hương",
    "created_at": "2026-10-20T10:00:00.000+07:00"
  }
}
```

### Sửa yêu cầu đang chờ

```
PATCH /api/v1/registration
```

Cùng tham số với gửi yêu cầu (kể cả `terms_version`, giờ đồng ý cập nhật lại). Chỉ sửa được yêu cầu `pending` (không có → `409 not_pending`). **Trả về** `{ "registration": Registration }`.

---

## Homestay

Cài đặt của một homestay. Thông tin hueni.me (địa chỉ, điện thoại, đánh giá…) do hueni quản lý, không sửa ở đây.

### Đối tượng Place detail

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id`, `slug`, `name`, `role` | | Như [Place](#đối-tượng-place) |
| `bank` | object | Tài khoản chuyển khoản `{ name, account, holder }`, hiện khi khách trả bằng Chuyển khoản (nội dung chuyển khoản = mã đặt phòng bỏ dấu gạch, `DP0142`). `null` khi chưa có ngân hàng và số tài khoản |
| `long_stay` | boolean | Ở dài ngày đang bật: đặt phòng mới từ 7 đêm giảm 10% tiền phòng |
| `cancel_policy` | object | Chính sách huỷ `{ key, label, text }`; `key` = `flex` (Linh hoạt), `mid` (Vừa phải), `strict` (Không hoàn). Chỉ để hiện cho khách, **không** đổi số tiền hoàn khi huỷ |
| `booking_site` | object | *Chỉ chủ.* Trang đặt phòng riêng: `{ open, deposit_percent, hidden_room_types, hold_minutes, cutoff_hour, room_types }`, `room_types` = loại phòng đang hiện trên trang. Xem [Sửa trang đặt phòng](#sửa-trang-đặt-phòng) |
| `commissions` | object | *Chỉ chủ.* % hoa hồng mỗi kênh OTA giữ lại: `{ "airbnb": 15.5, "booking": 18 }`; kênh chưa đặt thì không có. Dùng cho Thực nhận trong Báo cáo |

### Lấy homestay

```
GET /api/v1/places/:id
```

Chủ và nhân viên. **Trả về** Place detail.

```json
{
  "id": 1, "slug": "demo-song-huong", "name": "Demo Sông Hương", "role": "owner",
  "bank": { "name": "Vietcombank", "account": "0123456789", "holder": "NGUYEN THI HOA" },
  "long_stay": true,
  "cancel_policy": { "key": "mid", "label": "Vừa phải", "text": "Huỷ miễn phí trước 3 ngày. Sau đó mất cọc. Không đến: tính 1 đêm." },
  "commissions": { "airbnb": 15.5, "booking": 18.0 }
}
```

### Sửa hoa hồng OTA

```
PATCH /api/v1/places/:id/commissions
```

**Chỉ chủ.** **Tham số** `place.commissions`: `{ "airbnb": 15, "booking": "15,5", "agoda": "" }`; mỗi giá trị từ 0 đến 100, rỗng = bỏ. Chỉ nhận `airbnb`, `booking`, `agoda`. **Trả về** Place detail.

### Sửa Ở dài ngày / Chính sách huỷ

```
PATCH /api/v1/places/:id/rules
```

**Chỉ chủ.**

**Tham số** (trong `place`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `long_stay` | boolean | | Bật / tắt Ở dài ngày. Chỉ áp dụng cho đặt phòng tạo sau đó |
| `cancel_policy` | string | | `flex`, `mid` hoặc `strict` |

**Trả về** Place detail.

```bash
curl -X PATCH https://pms.hueni.me/api/v1/places/1/rules \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "place": { "long_stay": true, "cancel_policy": "mid" } }'
```

### Sửa trang đặt phòng

```
PATCH /api/v1/places/:id/booking_site
```

**Chỉ chủ.** Trang đặt phòng riêng của homestay trên hueni.me (#172): khách chọn ngày, loại phòng, gửi yêu cầu; có cọc thì phòng được giữ chờ chuyển khoản. Hết hạn giữ mà chưa thu đồng nào, đặt phòng tự huỷ (lý do *Hết hạn giữ chỗ*). Ghi thanh toán ([Thanh toán](#thanh-toán)) hoặc nhận phòng là hết giữ.

**Tham số** (trong `booking_site`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `open` | boolean | | Đang nhận đặt phòng online. Bật cần ít nhất một loại phòng hiện và đủ mục *Thông tin cần có* (#282: ảnh mỗi loại phòng, vị trí bản đồ, giờ nhận / trả phòng, tài khoản chuyển khoản chỉ khi Cọc > 0; quy định không bắt buộc; #304) |
| `deposit_percent` | integer | | `0` (trả khi nhận phòng, không giữ), `30`, `50`, `100` |
| `hidden_room_types` | array | | Loại phòng không nhận đặt online (`double`, `family`…). Phòng chưa có loại không bao giờ hiện |
| `hold_minutes` | integer | | Giữ phòng chờ cọc: `15`, `30`, `120` |
| `cutoff_hour` | integer | | Khách nhận phòng hôm nay đặt được đến giờ này: `18`, `20`, `22` |

**Trả về** Place detail. Lỗi gắn với `site_open`, `site_deposit_percent`… (tên cột).

```bash
curl -X PATCH https://pms.hueni.me/api/v1/places/1/booking_site \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "booking_site": { "open": true, "deposit_percent": 30, "hidden_room_types": ["dorm"], "hold_minutes": 30, "cutoff_hour": 20 } }'
```

### Sửa tài khoản chuyển khoản

```
PATCH /api/v1/places/:id/bank
```

**Chỉ chủ.**

**Tham số** (trong `place`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `bank_name` | string | | Ngân hàng, tối đa 100 ký tự |
| `bank_account` | string | | Số tài khoản, tối đa 30 ký tự |
| `bank_holder` | string | | Chủ tài khoản, tối đa 100 ký tự |

**Trả về** Place detail.

### Thành viên

```
GET /api/v1/places/:id/members
```

Danh sách để chọn người làm (dọn phòng, giao ca…). Chủ và nhân viên. Chỉ tên và vai trò, **không có số điện thoại**. Mời / đổi vai trò / xoá thành viên làm trên web.

**Trả về** `{ "members": [{ "id", "name", "role" }] }`, chủ trước rồi theo tên.

---

## Phòng

### Đối tượng Room

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `place_id` | integer | Homestay |
| `name` | string | Tên phòng |
| `max_guests` | integer | Số khách tối đa |
| `active` | boolean | `false` = tạm ngưng nhận khách |
| `housekeeping` | string | `clean` (sạch), `dirty` (chưa dọn), `maintenance` (bảo trì) |
| `floor` | integer | Tầng, có thể `null` |
| `room_type` | string | Mã loại phòng (bảng dưới), có thể `null`. Gửi mã này khi lưu phòng |
| `kind` | string | Nhãn loại phòng để hiện (Phòng đôi…), có thể `null` |
| `amenity_keys` | array | Mã tiện nghi (bảng dưới). Gửi mã này khi lưu phòng |
| `amenities` | array | Nhãn tiện nghi để hiện (Máy lạnh, Ban công…) |
| `maintenance` | object | *Có điều kiện*: chỉ khi đang bảo trì. `reason` và `until` = **ngày cuối cùng** bị chặn (tính cả ngày đó) |
| `price` | integer | *Chỉ chủ.* Giá mỗi đêm, có thể `null` |
| `weekend_price` | integer | *Chỉ chủ.* Giá đêm thứ 6, thứ 7 khi khác, có thể `null` |
| `photos` | array | Ảnh phòng `[{ id, url }]`, thứ tự tải lên, tối đa 10. `url` công khai trên hueni.me, không đổi (mỗi lần tải là đường dẫn mới) |
| `note` | string | *Chỉ chủ.* Ghi chú nội bộ |

```json
{
  "id": 1, "place_id": 1, "name": "Sen", "max_guests": 2, "active": true, "housekeeping": "maintenance",
  "floor": 2, "room_type": "double", "kind": "Phòng đôi", "amenity_keys": ["ac", "balcony"], "amenities": ["Máy lạnh", "Ban công"],
  "maintenance": { "reason": "Hỏng máy lạnh", "until": "2026-10-25" },
  "photos": [{ "id": 7, "url": "https://hueni.me/images/places/nha-sen/rooms/1/3f9a1c2b7d4e5f60.webp" }],
  "price": 350000, "weekend_price": 400000, "note": "Chìa khoá ở quầy"
}
```

**Loại phòng** (`room_type` → `kind`): `single` Phòng đơn · `double` Phòng đôi · `family` Phòng gia đình · `dorm` Dorm · `studio` Studio · `villa` Villa.

**Tiện nghi** (`amenity_keys` → `amenities`): `ac` Máy lạnh · `window` Cửa sổ · `balcony` Ban công · `bathtub` Bồn tắm · `kitchen` Bếp nhỏ · `desk` Bàn làm việc.

### Danh sách phòng

```
GET /api/v1/places/:id/rooms
```

Mọi phòng của homestay, theo tầng (chưa ghi tầng cuối cùng), trong mỗi tầng phòng tạm ngưng xếp cuối. Chủ và nhân viên.

**Trả về** `{ "rooms": [Room] }`.

```bash
curl https://pms.hueni.me/api/v1/places/1/rooms -H "Authorization: Bearer $TOKEN"
```

### Thêm phòng

```
POST /api/v1/places/:id/rooms
```

**Chỉ chủ.**

**Tham số** (trong `room`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `name` | string | bắt buộc | Không trùng phòng khác của homestay |
| `max_guests` | integer | bắt buộc | Từ 1 |
| `price` | money | | Giá mỗi đêm; đổi giá chỉ áp dụng cho đặt phòng mới |
| `weekend_price` | money | | Giá đêm thứ 6, thứ 7; trống = như ngày thường |
| `active` | boolean | | Nhận đặt phòng mới; mặc định `true` |
| `floor` | integer | | 0–200 |
| `room_type` | string | | Mã loại phòng |
| `amenities` | array | | Mã tiện nghi, ví dụ `["ac", "balcony"]` |
| `note` | string | | Ghi chú nội bộ, tối đa 1000 ký tự |

**Trả về** `201` với Room.

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/rooms \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "room": { "name": "Sen", "max_guests": 2, "price": "350k", "floor": 2, "room_type": "double", "amenities": ["ac", "balcony"] } }'
```

### Sửa phòng

```
PATCH /api/v1/rooms/:id
```

**Chỉ chủ.** Cùng tham số với thêm phòng, chỉ gửi các trường cần đổi. Hạ `max_guests` thấp hơn số khách của đặt phòng sắp tới vẫn lưu được (đặt phòng giữ nguyên), kèm cảnh báo.

**Trả về** Room thêm `notices`: các câu cần báo cho chủ, ví dụ:

```json
{
  "id": 1, "name": "Sen", "price": 400000, "…": "…",
  "notices": ["2 đặt phòng sắp tới giữ giá cũ.", "Đặt phòng 25/10–27/10 có 3 khách, nhiều hơn tối đa 2."]
}
```

### Xoá phòng

```
DELETE /api/v1/rooms/:id
```

**Chỉ chủ.** Chỉ xoá được phòng **chưa từng có đặt phòng** (phòng thêm nhầm); các kênh OTA của phòng bị xoá theo. Phòng đã có đặt phòng → `422` (*Phòng đã có đặt phòng nên không xoá được.*): tắt `active` để ngưng nhận khách thay vì xoá. **Trả về** `204`.

### Dọn xong

```
POST /api/v1/rooms/:id/clean
```

Phòng chuyển sang `clean`. Với phòng đang bảo trì, đây là **Xong bảo trì**. Chủ và nhân viên.

**Trả về** Room.

### Bảo trì

```
PATCH /api/v1/rooms/:id/maintenance
```

Chặn phòng từ hôm nay đến hết `maintenance_until`: không nhận đặt phòng mới, không nhận phòng, không đổi phòng vào, không tính là phòng trống. Không đặt được khi phòng đang có khách. Hết hạn, phòng tự chuyển sang `dirty`. Chủ và nhân viên.

**Tham số** (trong `room`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `maintenance_reason` | string | bắt buộc | Tối đa 200 ký tự |
| `maintenance_until` | date | bắt buộc | Không trước hôm nay |

**Trả về** Room.

```bash
curl -X PATCH https://pms.hueni.me/api/v1/rooms/1/maintenance \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "room": { "maintenance_reason": "Hỏng máy lạnh", "maintenance_until": "2026-10-25" } }'
```

### Thêm ảnh phòng

```
POST /api/v1/rooms/:id/photos
```

**Chỉ chủ.** Một ảnh mỗi request, gửi `multipart/form-data` (không phải JSON). Server chỉ giữ bản WebP cạnh dài 1600px, **đã xoá EXIF / GPS**, xoay theo hướng chụp.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `photo` | file | bắt buộc | JPEG, PNG, WebP hoặc HEIC (nhận dạng theo nội dung tệp), tối đa 5 MB |

**Trả về** `201` với Room (có `photos` mới). Thiếu `photo` → `400`. Ảnh thứ 11, sai loại, quá lớn → `422` với `errors.photos`:

```json
{ "error": "invalid", "message": "Ảnh phòng tối đa 10 ảnh mỗi phòng", "errors": { "photos": ["Ảnh phòng tối đa 10 ảnh mỗi phòng"] } }
```

Các câu khác: *Ảnh phòng chỉ nhận JPEG, PNG, WebP hoặc HEIC*, *Ảnh phòng quá lớn, mỗi ảnh tối đa 5 MB*.

```bash
curl -X POST https://pms.hueni.me/api/v1/rooms/1/photos \
  -H "Authorization: Bearer $TOKEN" -F "photo=@phong-sen.jpg"
```

### Xoá ảnh phòng

```
DELETE /api/v1/rooms/:id/photos/:photo_id
```

**Chỉ chủ.** Xoá cả tệp: đường dẫn cũ trả `404`. **Trả về** Room.

---

## Đặt phòng

### Đối tượng Booking

Xuất hiện trong danh sách (Hôm nay, sơ đồ phòng, lịch).

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `code` | string | Mã đặt phòng `DP-0142`, riêng từng homestay |
| `room_id` | integer | |
| `start_date` | date | Ngày nhận phòng |
| `end_date` | date | Ngày trả phòng (không tính đêm đó) |
| `status` | string | `confirmed` hoặc `cancelled` |
| `source` | string | `manual` (đặt trực tiếp) hoặc `ical` (từ OTA, chỉ đọc) |
| `provider` | string | Kênh OTA: `airbnb`, `booking`, `agoda`, `other`; `null` với đặt trực tiếp |
| `label` | string | Tên để hiện: tên khách, ghi chú, hoặc tên kênh |
| `guest_name` | string | |
| `guest_phone` | string | |
| `guests` | integer | Số khách |
| `note` | string | |
| `cancel_reason` | string | Lý do huỷ |
| `checked_in_at` | timestamp | Đã nhận phòng lúc |
| `checked_out_at` | timestamp | Đã trả phòng lúc |
| `declared_at` | timestamp | Đã khai báo lưu trú lúc |
| `removed_from_feed_at` | timestamp | OTA đã huỷ một đặt phòng khách đang ở |
| `group_id` | integer | Đoàn của đặt phòng, `null` nếu không có ([Đoàn](#đoàn)) |
| `pays_own` | boolean | *Khách tự trả* trong đoàn một hoá đơn |
| `discount` | object | *Có điều kiện*: `{ amount, reason }` khi có giảm giá |
| `awaiting_deposit` | boolean | Chưa cọc: đặt trực tiếp, chưa nhận phòng, chưa trả đồng nào |
| `online` | boolean | Khách tự đặt trên trang đặt phòng riêng (#172) |
| `hold_expires_at` | timestamp | Đang giữ chờ cọc đến lúc này; `null` khi đã thu tiền, đã nhận phòng hoặc không cần cọc |
| `price` | integer | *Chỉ chủ.* Giá mỗi đêm đã chốt khi đặt |
| `weekend_price` | integer | *Chỉ chủ.* Giá đêm thứ 6, thứ 7 đã chốt |

### Đối tượng Booking detail

Booking cộng thêm tiền. Mọi endpoint thay đổi một đặt phòng đều trả về đối tượng này.

| Trường | Kiểu | Mô tả |
|---|---|---|
| *mọi trường của Booking* | | |
| `room_total` | integer | Tiền phòng mọi đêm (giá đã chốt + % mùa của đêm đó − Ở dài ngày, xem [Giá](#giá)); `null` khi có đêm chưa có giá |
| `total` | integer | Tổng = tiền phòng + dịch vụ − giảm giá |
| `paid` | integer | Đã trả (trừ tiền đã hoàn) |
| `due` | integer | Còn phải thu = `total − paid`. Luôn `null` với đặt phòng OTA (khách trả trên OTA) |
| `payments` | array | [Payment](#đối-tượng-payment), cũ trước |
| `charges` | array | [Charge](#đối-tượng-charge), cũ trước |

Nhân viên thấy `room_total`, `total`, `paid`, `due`, thanh toán và dịch vụ (họ thu tiền ở quầy), không thấy `price` / `weekend_price`.

```json
{
  "id": 12, "code": "DP-0142", "room_id": 1, "start_date": "2026-10-20", "end_date": "2026-10-22",
  "status": "confirmed", "source": "manual", "provider": null, "label": "Chị Hoa",
  "guest_name": "Chị Hoa", "guest_phone": "0905000111", "guests": 2, "note": null, "cancel_reason": null,
  "checked_in_at": null, "checked_out_at": null, "declared_at": null, "removed_from_feed_at": null,
  "discount": { "amount": 50000, "reason": "Khách quen" }, "awaiting_deposit": false, "online": false, "hold_expires_at": null,
  "price": 500000, "weekend_price": 600000,
  "room_total": 1000000, "total": 1190000, "paid": 300000, "due": 890000,
  "payments": [
    { "id": 5, "amount": 300000, "kind": "payment", "method": "bank", "note": "Cọc",
      "at": "2026-10-18T09:12:00.000+07:00", "by": "Chị Hoa" }
  ],
  "charges": [
    { "id": 3, "name": "Thuê xe máy", "unit": "ngày", "price": 120000, "qty": 2, "amount": 240000,
      "at": "2026-10-20T15:00:00.000+07:00" }
  ]
}
```

### Lấy đặt phòng

```
GET /api/v1/bookings/:id
```

Cả đặt phòng trực tiếp và OTA. **Trả về** Booking detail.

### Kiểm tra còn trống

```
GET /api/v1/places/:id/availability
```

Dòng "còn trống / trùng lịch" trực tiếp của form đặt phòng. Chạy đúng các kiểm tra khi lưu: ngày hợp lệ, trùng lịch, bảo trì.

**Tham số** (query)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `room_id` | integer | bắt buộc | |
| `start_date` | date | bắt buộc | |
| `end_date` | date | bắt buộc | |
| `booking_id` | integer | không bắt buộc | Đặt phòng đang sửa, để không tự trùng với chính nó |

**Trả về**

| Trường | Kiểu | Mô tả |
|---|---|---|
| `available` | boolean | |
| `problems` | array | Các câu lỗi, rỗng khi còn trống |
| `free_room_ids` | array | Phòng khác còn trống những đêm đó; chỉ có phần tử khi phòng đã chọn không được |

```bash
curl "https://pms.hueni.me/api/v1/places/1/availability?room_id=1&start_date=2026-10-21&end_date=2026-10-23" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "available": false,
  "problems": ["Trùng lịch đêm 21/10 với Chị Hoa (20/10–22/10). Đổi ngày hoặc huỷ đặt phòng bị trùng."],
  "free_room_ids": [2, 5]
}
```

### Tạo đặt phòng

```
POST /api/v1/places/:id/bookings
```

Đặt phòng trực tiếp. Chủ và nhân viên. Không được trùng đặt phòng khác của phòng đó, không rơi vào ngày bảo trì.

**Tham số** (trong `booking`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `room_id` | integer | bắt buộc | Phòng của homestay này |
| `start_date` | date | bắt buộc | |
| `end_date` | date | bắt buộc | Sau `start_date` ít nhất 1 đêm |
| `guest_name` | string | | Tối đa 100 ký tự |
| `guest_phone` | string | | 8–15 chữ số |
| `guests` | integer | | 1 đến `max_guests` của phòng |
| `note` | string | | |
| `deposit` | money | | Đã cọc: thành khoản thanh toán đầu tiên, không quá tiền phòng |
| `deposit_method` | string | | `cash` (mặc định), `bank`, `card` |
| `price` | money | *chỉ chủ* | Giá mỗi đêm; để trống = giá phòng lúc lưu. Nhân viên gửi bị bỏ qua |
| `weekend_price` | money | *chỉ chủ* | Giá đêm thứ 6, thứ 7 |

**Trả về** `201` với Booking detail.

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/bookings \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "booking": { "room_id": 1, "start_date": "2026-10-21", "end_date": "2026-10-23",
        "guest_name": "Anh Tuấn", "guests": 2, "deposit": "200k", "deposit_method": "bank" } }'
```

### Sửa hoặc huỷ đặt phòng

```
PATCH /api/v1/bookings/:id
```

Chỉ đặt phòng trực tiếp (OTA → `404`). Khách đã trả phòng thì không sửa được (`422`). Chủ và nhân viên. Chỉ gửi các trường cần đổi.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `booking.start_date`, `booking.end_date`, `booking.guest_name`, `booking.guest_phone`, `booking.guests`, `booking.note` | | | Như khi tạo |
| `booking.price`, `booking.weekend_price` | money | *chỉ chủ* | Đổi giá đã chốt |
| `booking.status` | string | | `cancelled` = huỷ, `confirmed` = khôi phục |
| `booking.cancel_reason` | string | khi huỷ | `Khách huỷ`, `Không đến`, `Đặt nhầm` hoặc tự ghi (tối đa 200 ký tự) |
| `refund_method` | string | *quyền `refund`* | Khi huỷ mà khách đã trả tiền: `cash` / `bank` / `card` để **hoàn hết**. Không gửi (hoặc không có quyền) = giữ tiền |

Không huỷ được khi khách đã nhận phòng. Khôi phục xoá lý do huỷ.

**Trả về** Booking detail.

```bash
curl -X PATCH https://pms.hueni.me/api/v1/bookings/12 \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "booking": { "status": "cancelled", "cancel_reason": "Khách huỷ" }, "refund_method": "bank" }'
```

### Giảm giá

```
PATCH /api/v1/bookings/:id/discount
```

Chỉ đặt phòng trực tiếp. Chủ: tối đa bằng tiền phòng. Nhân viên có quyền `discount` (bật sẵn, [Nhân viên](#nhân-viên)): tối đa **10%** tiền phòng; không có quyền → `403`.

**Tham số** (trong `booking`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `discount` | string | | `"50k"`, `"50000"` hoặc `"10%"` (của tiền phòng). Rỗng = bỏ giảm giá |
| `discount_reason` | string | khi có giảm | Tối đa 200 ký tự |

**Trả về** Booking detail.

### Nhận phòng

```
POST /api/v1/bookings/:id/check_in
```

Cả đặt phòng OTA. Chủ và nhân viên. Bị từ chối khi phòng còn khách chưa trả, đặt phòng đã huỷ hoặc đã kết thúc. Khách đến sau nửa đêm (trước 06:00) vẫn tính cho hôm trước. Nhận phòng sớm (trước ngày đến, chỉ đặt trực tiếp, phòng trống từ hôm nay) chuyển `start_date` về hôm nay.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `guests` | integer | khi đặt phòng chưa có số khách | Số khách thực tế |
| `collect` | boolean | | `true` = **Thu X và nhận phòng**: ghi luôn một khoản tiền mặt bằng số còn phải thu. Không gửi = ghi nợ |

**Trả về** Booking detail.

```bash
curl -X POST https://pms.hueni.me/api/v1/bookings/12/check_in \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "guests": 2, "collect": true }'
```

### Trả phòng

```
POST /api/v1/bookings/:id/check_out
```

Phòng chuyển sang `dirty`; các đêm còn lại được giải phóng (ngày đặt giữ nguyên làm lịch sử). Chủ và nhân viên.

**Tham số** `collect` như khi nhận phòng.

**Trả về** Booking detail.

### Không đến

```
POST /api/v1/bookings/:id/no_show
```

Huỷ với lý do *Không đến*. Chủ và nhân viên. **Trả về** Booking detail.

### Đổi phòng

```
POST /api/v1/bookings/:id/move
```

Khách đang ở (đặt trực tiếp) chuyển sang phòng trống khác cùng homestay; cả đặt phòng chuyển theo, phòng cũ thành `dirty`. Chủ và nhân viên.

**Tham số** `room_id` (integer, bắt buộc). **Trả về** Booking detail.

### Đã khai báo lưu trú

```
POST /api/v1/bookings/:id/declare
```

Đánh dấu đã khai báo lưu trú (chỉ là nhắc việc). Khách phải đã nhận phòng. Chủ và nhân viên. **Trả về** Booking detail.

### Hoàn tác nhận / trả phòng

```
POST /api/v1/bookings/:id/undo_check_in
POST /api/v1/bookings/:id/undo_check_out
```

Sửa một lần bấm nhầm, **trong ngày**. **Chỉ chủ.** **Trả về** Booking detail.

---

## Thanh toán

Chỉ đặt phòng trực tiếp (OTA → `404`). Không sửa được một khoản đã ghi: ghi nhầm thì chủ xoá rồi ghi lại.

### Đối tượng Payment

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `amount` | integer | Số tiền; **âm** với tiền hoàn |
| `kind` | string | `payment` (thu) hoặc `refund` (hoàn) |
| `method` | string | `cash` (tiền mặt), `bank` (chuyển khoản), `card` (thẻ) |
| `note` | string | |
| `at` | timestamp | |
| `by` | string | Người ghi, có thể `null` |

### Ghi thanh toán

```
POST /api/v1/bookings/:id/payments
```

Thu: chủ và nhân viên. Hoàn: chủ và nhân viên có quyền `refund` ([Nhân viên](#nhân-viên)); không có quyền → `403`, gửi [Xin hoàn tiền](#xin-hoàn-tiền). Thu không vượt *Còn phải thu*, hoàn không vượt *Đã trả*; đặt phòng đã huỷ chỉ hoàn được.

**Tham số** (trong `payment`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `amount` | money | bắt buộc | Lớn hơn 0 |
| `payment_method` | string | bắt buộc | `cash`, `bank`, `card` |
| `kind` | string | | `payment` (mặc định) hoặc `refund` |
| `note` | string | | Tối đa 200 ký tự |

**Trả về** `201` với Booking detail.

```bash
curl -X POST https://pms.hueni.me/api/v1/bookings/12/payments \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "payment": { "amount": "300k", "payment_method": "bank" } }'
```

### Xoá thanh toán

```
DELETE /api/v1/bookings/:id/payments/:payment_id
```

**Chỉ chủ.** **Trả về** Booking detail.

---

## Dịch vụ

Danh mục dịch vụ do chủ đặt cho từng homestay (trên web). Thêm vào đặt phòng thì tên, giá, đơn vị được **chép** vào hoá đơn: đổi danh mục sau không làm đổi hoá đơn cũ.

### Đối tượng Service

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `name` | string | Nước suối, Giặt ủi… |
| `price` | integer | Đơn giá |
| `unit` | string | chai, kg, ngày… có thể `null` |

### Đối tượng Charge

Một dịch vụ trên hoá đơn của đặt phòng.

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `name` | string | |
| `unit` | string | |
| `price` | integer | Đơn giá lúc thêm |
| `qty` | integer | Số lượng |
| `amount` | integer | `price × qty` |
| `at` | timestamp | |

### Danh mục dịch vụ

```
GET /api/v1/places/:id/services
```

Chủ và nhân viên. **Trả về** `{ "services": [Service] }`, theo tên.

### Thêm vào danh mục

```
POST /api/v1/places/:id/services
```

**Chỉ chủ.**

**Tham số** (trong `service`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `name` | string | bắt buộc | Tối đa 50 ký tự, không trùng (không phân biệt hoa thường) |
| `price` | money | bắt buộc | Đơn giá |
| `unit` | string | | chai, kg, ngày…, tối đa 20 ký tự |

**Trả về** `201` với Service.

### Sửa dịch vụ

```
PATCH /api/v1/services/:id
```

**Chỉ chủ.** Cùng tham số. Hoá đơn đã có dịch vụ này không đổi. **Trả về** Service.

### Xoá khỏi danh mục

```
DELETE /api/v1/services/:id
```

**Chỉ chủ.** Đặt phòng đã có dịch vụ này vẫn giữ nguyên. **Trả về** `204`.

### Thêm dịch vụ vào đặt phòng

```
POST /api/v1/bookings/:id/charges
```

Chỉ đặt phòng trực tiếp chưa huỷ. Chủ và nhân viên.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `service_id` | integer | bắt buộc | Dịch vụ trong danh mục của homestay |
| `quantity` | integer | | 1–999, mặc định 1 |

**Trả về** `201` với Booking detail.

```bash
curl -X POST https://pms.hueni.me/api/v1/bookings/12/charges \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "service_id": 4, "quantity": 2 }'
```

### Bỏ dịch vụ

```
DELETE /api/v1/bookings/:id/charges/:charge_id
```

Chủ và nhân viên. **Trả về** Booking detail.

---

## Giá

Loại phòng và giá (#163). Giá mỗi đêm của đặt phòng:

```
giá đêm = giá đã chốt (thứ 6, thứ 7: giá cuối tuần) × (1 + % mùa) × (1 − 10% nếu Ở dài ngày), làm tròn đến 1.000 ₫
```

- **Mùa**: các mùa trùng nhau thì lấy % cao hơn. Mỗi đêm giữ % mùa **lúc đêm đó được đặt**: thêm, sửa, xoá mùa sau đó không đổi giá đặt phòng đã có; đêm thêm vào khi sửa ngày thì lấy mùa hiện tại.
- **Ở dài ngày**: đặt phòng từ **7 đêm** giảm 10%, nếu homestay bật lúc tạo đặt phòng ([Place detail](#đối-tượng-place-detail) `long_stay`). Sửa ngày còn dưới 7 đêm thì hết giảm.
- **Phụ thu theo khách**: chỉ để hiện cho khách, **không** tự cộng vào hoá đơn. Thu thì thêm một [dịch vụ](#dịch-vụ).
- Giá đặt phòng của nhân viên vẫn ẩn; họ thấy `room_total`.

### Đối tượng Season

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `name` | string | Tết, Lễ 30/4 – 1/5, Mùa hè… |
| `from`, `to` | date | Đêm đầu và đêm cuối, **tính cả hai** |
| `pct` | integer | % cộng thêm, 1–200 |

### Danh sách mùa

```
GET /api/v1/places/:id/seasons
```

**Chỉ chủ.** **Trả về** `{ "seasons": [Season] }`, theo ngày bắt đầu.

```json
{ "seasons": [{ "id": 3, "name": "Tết Nguyên đán", "from": "2027-02-04", "to": "2027-02-12", "pct": 50 }] }
```

### Thêm mùa

```
POST /api/v1/places/:id/seasons
```

**Chỉ chủ.**

**Tham số** (trong `season`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `name` | string | bắt buộc | Tối đa 50 ký tự |
| `from` | date | bắt buộc | |
| `to` | date | bắt buộc | Không trước `from` (*Đến ngày phải từ ngày bắt đầu trở đi*) |
| `pct` | integer | bắt buộc | 1–200 |

**Trả về** `201` với Season.

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/seasons \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "season": { "name": "Tết Nguyên đán", "from": "2027-02-04", "to": "2027-02-12", "pct": 50 } }'
```

### Sửa / xoá mùa

```
PATCH  /api/v1/seasons/:id
DELETE /api/v1/seasons/:id
```

**Chỉ chủ.** Sửa: cùng tham số, trả về Season. Xoá: `204`. Đặt phòng đã có giữ giá cũ. Thêm, sửa, xoá đều ở Hoạt động.

### Đối tượng Surcharge

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `name` | string | Người lớn thêm, Trẻ 6 – 11 tuổi… |
| `price` | integer | `0` = Miễn phí |
| `unit` | string | đêm…, có thể `null` |

### Phụ thu theo khách

```
GET /api/v1/places/:id/surcharges
```

Chủ và nhân viên. **Trả về** `{ "surcharges": [Surcharge] }`. Homestay mới có sẵn: Người lớn thêm 150.000/đêm, Trẻ 6 – 11 tuổi 75.000/đêm, Trẻ dưới 6 tuổi miễn phí.

### Thêm / sửa / xoá phụ thu

```
POST   /api/v1/places/:id/surcharges
PATCH  /api/v1/surcharges/:id
DELETE /api/v1/surcharges/:id
```

**Chỉ chủ.** **Tham số** (trong `surcharge`): `name` (bắt buộc, tối đa 50 ký tự, không trùng), `price` (money, bắt buộc), `unit` (tối đa 20 ký tự). **Trả về** `201` / Surcharge / `204`.

---

## Hôm nay

Cùng logic với **Tổng quan** trên web (model `Today`), cho một homestay.

### Đối tượng Today

| Trường | Kiểu | Mô tả |
|---|---|---|
| `date` | date | Ngày của các danh sách (hôm nay, hoặc ngày mai) |
| `arrivals` | array | [Booking] khách đến (gồm khách đến sau nửa đêm, tới 06:00) |
| `departures` | array | [Booking] khách đang ở có ngày trả hôm nay hoặc đã quá hạn |
| `in_house` | array | [Booking] khách đang ở |
| `dirty_rooms` | array | [Room] phòng chưa dọn (ngày mai: phòng sẽ trống sau khi khách đi) |
| `issues` | array | [Issue] **Cần xử lý**, luôn của hôm nay |
| `feed_errors` | integer | Số kênh OTA đang lỗi đồng bộ, cho mục **Lỗi đồng bộ (n)** (xem [Kênh OTA](#kênh-ota)) |

### Đối tượng Issue

| Trường | Kiểu | Mô tả |
|---|---|---|
| `kind` | string | `error` = trùng lịch OTA; `clean` = khách đến mà phòng chưa dọn; `stay` = chưa khai báo lưu trú |
| `title` | string | Tiêu đề tiếng Việt |
| `detail` | string | Chi tiết: khách, phòng, ngày |
| `booking_id` | integer | Đặt phòng cần mở |
| `date` | date | Chỉ với `error`: ngày nên mở lịch; còn lại `null` |

### Lấy Hôm nay

*Chỉ chủ:* `cash_differences` = các lần [chốt ca](#giao-ca) lệch hôm nay `{ id, at, by, expected, counted, difference, note }`; nhân viên nhận `null`.

```
GET /api/v1/places/:id/today
```

Chủ và nhân viên.

**Tham số** (query) `day` = `mai` để lấy **Ngày mai**: các danh sách cho ngày mai, `issues` vẫn của hôm nay.

**Trả về** Today.

```bash
curl "https://pms.hueni.me/api/v1/places/1/today?day=mai" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "date": "2026-10-21",
  "arrivals": [ { "id": 14, "code": "DP-0144", "room_id": 2, "label": "Airbnb", "…": "…" } ],
  "departures": [],
  "in_house": [],
  "dirty_rooms": [],
  "issues": [
    { "kind": "error", "title": "Trùng lịch OTA", "detail": "Airbnb và Chị Hoa · Phòng Sen · 21/10",
      "booking_id": 12, "date": "2026-10-21" }
  ],
  "feed_errors": 1
}
```

---

## Sơ đồ phòng

Trạng thái từng phòng hôm nay, cùng logic với trang homestay trên web (model `RoomDay`).

### Đối tượng RoomDay

| Trường | Kiểu | Mô tả |
|---|---|---|
| `room` | object | Room |
| `state` | string | `off` (tạm ngưng), `leaving` (đến ngày trả, khách còn ở), `occupied` (có khách), `maintenance` (bảo trì), `arriving` (chờ khách), `free` (trống) |
| `booking` | object | Booking đang ở hoặc đang chờ, hoặc `null` |
| `next` | object | Booking kế tiếp, hoặc `null` |

### Lấy sơ đồ phòng

```
GET /api/v1/places/:id/board
```

Chủ và nhân viên. Phòng xếp như [danh sách phòng](#danh-sách-phòng).

**Trả về** `{ "date": date, "days": [RoomDay] }`.

---

## Lịch

### Lấy lịch

```
GET /api/v1/places/:id/calendar
```

Phòng đang hoạt động × các ngày `[from, to)`, như trang Lịch trên web. Chủ và nhân viên.

**Tham số** (query)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `from` | date | | Mặc định hôm nay |
| `to` | date | | Không tính; mặc định `from` + 14 ngày, tối đa `from` + 62 ngày (xa hơn bị cắt) |

**Trả về**

| Trường | Kiểu | Mô tả |
|---|---|---|
| `from`, `to` | date | Khoảng thực dùng |
| `rooms` | array | [Room] đang hoạt động, theo tên |
| `bookings` | array | [Booking] đã xác nhận có đêm trong khoảng, cộng khách còn ở quá hạn |
| `conflicts` | array | `{ ota_id, manual_id }`: đặt phòng OTA trùng đặt trực tiếp, chủ cần xử lý |
| `maintenance_conflicts` | array | Id các đặt phòng rơi vào ngày bảo trì |

```bash
curl "https://pms.hueni.me/api/v1/places/1/calendar?from=2026-10-20&to=2026-11-03" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "from": "2026-10-20", "to": "2026-11-03",
  "rooms": [ { "id": 1, "name": "Sen", "…": "…" } ],
  "bookings": [ { "id": 12, "room_id": 1, "start_date": "2026-10-20", "end_date": "2026-10-22", "…": "…" } ],
  "conflicts": [ { "ota_id": 14, "manual_id": 12 } ],
  "maintenance_conflicts": []
}
```

---

## Tìm đặt phòng

### Tìm

```
POST /api/v1/places/:id/search
```

Tìm đặt phòng trong homestay này (cả trực tiếp và OTA, cả đã huỷ). Chủ và nhân viên. Từ khoá gửi trong **body**, không đặt trên URL, để tên và số điện thoại khách không nằm trong lịch sử trình duyệt hay log (server cũng ẩn `q` khỏi log).

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `q` | string | bắt buộc | Tên khách (từ 2 ký tự, không cần dấu: `hoa` tìm được *Hoà*, *Hoa*), số điện thoại (từ 3 chữ số, `84…` hay `0…` đều được), hoặc mã đặt phòng (`DP-0142`, `142`). Tối đa 50 ký tự; rỗng = không có kết quả |

**Trả về**

| Trường | Kiểu | Mô tả |
|---|---|---|
| `in_house` | array | [Booking] khách đang ở, ai trả phòng sớm trước |
| `upcoming` | array | [Booking] sắp đến (đã xác nhận, chưa nhận phòng), gần nhất trước |
| `past` | array | [Booking] còn lại (đã trả phòng, đã huỷ…), mới nhất trước, tối đa 30 |

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/search \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "q": "hoa" }'
```

```json
{
  "in_house": [],
  "upcoming": [ { "id": 14, "code": "DP-0144", "label": "Anh Hoà", "start_date": "2026-10-25", "…": "…" } ],
  "past": [ { "id": 12, "code": "DP-0142", "label": "Chị Hoa", "start_date": "2026-10-18", "…": "…" } ]
}
```

---

## Báo cáo

Cùng số liệu với trang **Báo cáo** trên web (model `Report`). **Chủ**, và nhân viên có quyền `report` ([Nhân viên](#nhân-viên)); còn lại → `403`.

### Đối tượng Report

Một đêm = một ngày có khách ngủ. Kỳ đang diễn ra tính **đến hôm nay** (`last`); các đêm đã đặt sau hôm nay nằm ở `ahead`. Tỉ lệ là số từ 0 đến 1, `null` khi không có gì để chia.

| Trường | Kiểu | Mô tả |
|---|---|---|
| `period` | string | `"2026-10"` (tháng) hoặc `"7d"` (7 ngày qua) |
| `first`, `finish` | date | Đầu và cuối kỳ |
| `last` | date | Ngày cuối được tính (hôm nay nếu kỳ đang diễn ra) |
| `days` | integer | Số ngày từ `first` đến `last` |
| `current` | boolean | Kỳ đang diễn ra |
| `future` | boolean | Tháng sau: chỉ có đêm đã đặt trước |
| `empty` | boolean | Không có đêm, đặt phòng hay huỷ nào |
| `revenue` | integer | Doanh thu: mỗi đêm theo giá đã chốt + dịch vụ − giảm giá chia đều theo đêm; gồm cả tiền chưa thu |
| `sold` | integer | Số đêm có khách |
| `available` | integer | Số đêm có thể bán (phòng × ngày) |
| `occupancy` | number | Công suất = `sold / available` |
| `adr` | integer | Giá phòng trung bình mỗi đêm (bỏ các đêm chưa có giá) |
| `unpriced` | boolean | Có đêm chưa có giá |
| `alos` | number | Số đêm trung bình mỗi lượt khách (đặt phòng đã xác nhận) |
| `booking_count` | integer | Số đặt phòng có ngày đến trong kỳ |
| `outcomes` | object | `{ confirmed, cancelled }` trong số đó (cancelled gồm không đến) |
| `ota_cancelled` | integer | Đặt phòng OTA đã bị kênh huỷ |
| `cancellation_rate` | number | Tỉ lệ huỷ, gồm OTA huỷ |
| `ahead`, `ahead_revenue` | integer | Đêm đã đặt sau hôm nay trong kỳ và doanh thu của chúng |
| `due` | integer | Tổng còn phải thu của `debts` |
| `channels` | array | Theo nguồn đặt: `{ key, label, nights, bookings, revenue, commission, net }`. `key` = `manual` / `airbnb` / `booking` / `agoda` / `other`; `commission` = % hoa hồng chủ đặt ở Kênh OTA (`null` = chưa đặt); `net` = Thực nhận |
| `rooms` | array | Từng phòng: `{ room_id, name, sold, revenue }` (`revenue` `null` khi phòng chưa có giá) |
| `top_rooms` | array | 5 phòng doanh thu cao nhất, cùng dạng |
| `debts` | array | Công nợ chưa thu: [Booking] trực tiếp có đêm trong kỳ còn nợ, thêm `due` và `overdue` (khách đã đi hoặc lẽ ra đã đi), trả phòng sớm nhất trước |
| `previous` | object | *Có điều kiện* (không có với tháng sau): kỳ trước để so sánh: `{ first, last, revenue, occupancy, adr, alos, cancellation_rate }`. Tháng đang diễn ra so với cùng số ngày của tháng trước; 7 ngày so với 7 ngày trước đó |

### Lấy báo cáo

```
GET /api/v1/places/:id/report
```

**Tham số** (query)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `month` | string | | `YYYY-MM`; mặc định tháng này. Sai định dạng = tháng này |
| `period` | string | | `7d` = 7 ngày qua (bỏ qua `month`) |

**Trả về** Report.

```bash
curl "https://pms.hueni.me/api/v1/places/1/report?month=2026-10" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "period": "2026-10", "first": "2026-10-01", "finish": "2026-10-31", "last": "2026-10-20", "days": 20,
  "current": true, "future": false, "empty": false,
  "revenue": 12450000, "sold": 31, "available": 100, "occupancy": 0.31, "adr": 401613, "unpriced": false,
  "alos": 2.1, "booking_count": 14, "outcomes": { "confirmed": 13, "cancelled": 1 }, "ota_cancelled": 1,
  "cancellation_rate": 0.13, "ahead": 9, "ahead_revenue": 3600000, "due": 890000,
  "channels": [
    { "key": "manual", "label": "Trực tiếp", "nights": 18, "bookings": 8, "revenue": 7200000, "commission": null, "net": 7200000 },
    { "key": "airbnb", "label": "Airbnb", "nights": 13, "bookings": 6, "revenue": 5250000, "commission": 15, "net": 4462500 }
  ],
  "rooms": [ { "room_id": 1, "name": "Sen", "sold": 9, "revenue": 3150000 } ],
  "top_rooms": [ { "room_id": 1, "name": "Sen", "sold": 9, "revenue": 3150000 } ],
  "debts": [ { "id": 12, "code": "DP-0142", "label": "Chị Hoa", "end_date": "2026-10-22", "due": 890000, "overdue": false, "…": "…" } ],
  "previous": { "first": "2026-09-01", "last": "2026-09-20", "revenue": 10100000, "occupancy": 0.27, "adr": 390000, "alos": 1.9, "cancellation_rate": 0.1 }
}
```

### Xuất CSV

```
GET /api/v1/places/:id/report.csv
```

Cùng tham số. **Trả về** file CSV (UTF-8 có BOM để Excel đọc được tiếng Việt), mỗi dòng một đặt phòng có đêm trong kỳ: Mã, Phòng, Khách, Nhận phòng, Trả phòng, Nguồn, Đêm trong kỳ, Doanh thu trong kỳ, Còn phải thu. Tên file `bao-cao-<slug>-<first>-<last>.csv`.

```bash
curl -o bao-cao.csv "https://pms.hueni.me/api/v1/places/1/report.csv?period=7d" -H "Authorization: Bearer $TOKEN"
```

---

## Kênh OTA

Lịch iCal của Airbnb / Booking.com / Agoda gắn với từng phòng; hueni tự đồng bộ mỗi giờ. Mini App **chỉ xem** tình trạng và bấm **Đồng bộ ngay**; thêm / xoá kênh làm trên web (chủ). Không bao giờ trả về link đầy đủ (link chứa mã truy cập của OTA), chỉ tên miền.

### Đối tượng Feed

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `room_id` | integer | |
| `provider` | string | `airbnb`, `booking`, `agoda`, `other` |
| `label` | string | Airbnb, Booking.com, Agoda, iCal |
| `host` | string | Tên miền của link (`www.airbnb.com`) |
| `last_synced_at` | timestamp | Lần đồng bộ thành công gần nhất, có thể `null` |
| `last_error_at` | timestamp | Lần lỗi gần nhất, `null` khi lần cuối thành công |
| `error` | string | `null` khi lần cuối thành công. `gone` = link không còn dùng được, `parse` = không đọc được thành lịch iCal, `fetch` = không tải được lúc này (tự thử lại mỗi giờ) |
| `error_message` | string | Việc cần làm, tiếng Việt, ứng với `error` |

### Đối tượng RoomFeeds

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | Phòng |
| `name` | string | |
| `active` | boolean | |
| `feeds` | array | [Feed], cũ trước. Rỗng = **Chưa có kênh** |

### Danh sách kênh

```
GET /api/v1/places/:id/calendar_feeds
```

Mọi phòng của homestay với các kênh của nó; phòng có kênh lỗi xếp trước, rồi theo tên. Chủ và nhân viên.

**Trả về** `{ "rooms": [RoomFeeds] }`.

```bash
curl https://pms.hueni.me/api/v1/places/1/calendar_feeds -H "Authorization: Bearer $TOKEN"
```

```json
{
  "rooms": [
    {
      "id": 1, "name": "Sen", "active": true,
      "feeds": [
        { "id": 3, "room_id": 1, "provider": "airbnb", "label": "Airbnb", "host": "www.airbnb.com",
          "last_synced_at": "2026-10-20T09:00:04.000+07:00", "last_error_at": "2026-10-20T10:00:03.000+07:00",
          "error": "gone", "error_message": "Link iCal không còn dùng được. Lấy link mới trên Airbnb / Booking.com rồi thêm lại kênh." }
      ]
    },
    { "id": 2, "name": "Cúc", "active": true, "feeds": [] }
  ]
}
```

### Đồng bộ ngay

```
POST /api/v1/calendar_feeds/:id/sync
```

Tải lịch của kênh ngay (chờ kết quả, tối đa khoảng 15 giây). Đồng bộ lỗi thì không đặt phòng nào bị đổi. Mỗi kênh tối đa **1 lần / phút**. Thay đổi được ghi vào Lịch sử dưới tên kênh (Airbnb, Booking.com…). Chủ và nhân viên.

**Trả về** Feed khi thành công. Vừa đồng bộ chưa đến 1 phút → `429 rate_limited`. Lỗi → `422`:

```json
{
  "error": "sync_failed",
  "message": "Đồng bộ lỗi. Không tải được lịch lúc này. hueni tự thử lại mỗi giờ.",
  "feed": { "id": 3, "error": "fetch", "error_message": "Không tải được lịch lúc này. hueni tự thử lại mỗi giờ.", "…": "…" }
}
```

```bash
curl -X POST https://pms.hueni.me/api/v1/calendar_feeds/3/sync -H "Authorization: Bearer $TOKEN"
```

---

## Hoạt động

Ai đã làm gì, như trang **Hoạt động** và khối **Lịch sử** của đặt phòng trên web: cùng câu chữ (server viết sẵn tiếng Việt, Mini App chỉ hiện). **Chỉ chủ** (nhân viên → `403`). Mới nhất trước, 50 dòng mỗi trang; Mini App tự nhóm theo ngày.

### Đối tượng Activity

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | Dùng làm `before` để lấy trang sau |
| `at` | timestamp | |
| `kind` | string | Loại để chọn biểu tượng / màu: `check_in`, `check_out`, `clean`, `booking`, `cancel`, `edit`, `sync`, `room`, `feed`, `error`, `ok`, `stay` (`hold` chỉ có trong lịch sử cũ, trước khi bỏ Giữ chỗ) |
| `action` | string | Việc đã làm: *Nhận phòng*, *Thu tiền*, *Đồng bộ lỗi*… |
| `detail` | string | Chi tiết, có thể `null`: khách, ngày, số tiền, thay đổi (`giá 450.000 ₫ → 500.000 ₫`) |
| `actor` | string | Tên người làm, tên kênh OTA (Airbnb, Booking.com…) khi đồng bộ, hoặc *Hệ thống* |
| `room_id` | integer | Có thể `null` |
| `room_name` | string | Tên phòng lúc xem, có thể `null` |

### Hoạt động của homestay

```
GET /api/v1/places/:id/activity
```

**Tham số** (query) `before` = `next_before` của trang trước (bỏ trống = trang đầu; giá trị sai cũng ra trang đầu). `filter` (#168): `cancel` (Huỷ: huỷ / xoá đặt phòng), `price` (Giá: đổi giá phòng, giá đặt phòng, giảm giá, danh mục dịch vụ, mùa, phụ thu), `money` (Tiền: thu, hoàn, xin hoàn, dịch vụ, khoản chi, chốt ca); bỏ trống = Tất cả.

**Trả về**

| Trường | Kiểu | Mô tả |
|---|---|---|
| `activities` | array | [Activity], mới nhất trước, tối đa 50 |
| `next_before` | integer | Gửi làm `before` để xem cũ hơn; `null` khi đã hết (đúng 50 dòng cuối thì trang sau rỗng) |

```bash
curl "https://pms.hueni.me/api/v1/places/1/activity" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "activities": [
    { "id": 912, "at": "2026-10-20T14:05:12.000+07:00", "kind": "check_in", "action": "Nhận phòng",
      "detail": "Chị Hoa", "actor": "Em Hằng", "room_id": 1, "room_name": "Sen" },
    { "id": 911, "at": "2026-10-20T14:04:40.000+07:00", "kind": "ok", "action": "Thu tiền",
      "detail": "890.000 ₫ · Tiền mặt · DP-0142", "actor": "Em Hằng", "room_id": 1, "room_name": "Sen" },
    { "id": 905, "at": "2026-10-20T10:00:03.000+07:00", "kind": "error", "action": "Đồng bộ lỗi",
      "detail": "Link iCal không còn dùng được. Lấy link mới trên Airbnb / Booking.com rồi thêm lại kênh.", "actor": "Airbnb", "room_id": 2, "room_name": "Cúc" }
  ],
  "next_before": null
}
```

### Lịch sử của đặt phòng

```
GET /api/v1/bookings/:id/history
```

Chỉ các thay đổi của đặt phòng này, gồm thanh toán và dịch vụ của nó. Cả đặt phòng OTA. Cùng tham số `before` và cùng dạng trả về như Hoạt động.

---

## Thông báo

Màn **Thông báo** (chuông trên Hôm nay) của một thành viên tại một homestay, mới nhất trước:

- **Việc người khác đã làm** trong 30 ngày qua. Mỗi việc được ghi lại lúc xảy ra và lưu bằng job nền ngay sau khi việc đó xong (thường vài giây; thao tác bị từ chối thì không có thông báo), câu chữ giữ nguyên như lúc ghi, `at` là giờ xảy ra. Việc của chính mình không hiện. Nguồn: tên người làm, tên kênh OTA (đồng bộ), *Khách đặt online* (trang đặt phòng) hoặc *Hệ thống*.
- **Cần xử lý ngay**, tính lúc xem: trùng phòng với OTA (mất khi đã xử lý), nhắc khai báo lưu trú lúc 08:00 và 21:00 khi còn khách chưa khai báo, kênh OTA đang lỗi.
- **Thông báo của hueni** (tính năng mới, bảo trì), quản trị viên viết ở `/admin/thong-bao`.

Mọi thành viên xem được; tiền (Thu tiền, Chốt ca lệch) và Chờ duyệt **chỉ chủ** thấy.

### Đối tượng Notification

| Trường | Kiểu | Mô tả |
|---|---|---|
| `key` | string | Khoá để đánh dấu đã đọc. `n…` việc đã lưu, `c…` trùng phòng, `r<homestay>-<giờ>` nhắc khai báo, `f…` kênh lỗi, `a…` thông báo hueni |
| `type` | string | Loại theo cài đặt: `book` (đặt / huỷ), `money` (tiền, *chỉ chủ*), `reg` (khai báo lưu trú), `room` (buồng phòng), `approve` (chờ duyệt, *chỉ chủ*), `news` (hueni), `channel` (trùng phòng và lỗi kênh, không tắt được) |
| `icon` | string | `book`, `money`, `alert`, `room`, `team`, `news` |
| `tone` | string | `""`, `err`, `warn`, `pos`, `info` |
| `title` | string | *Đặt phòng mới*, *Đặt phòng bị huỷ*, *OTA đã huỷ, khách đang ở*, *Thu tiền*, *Chốt ca lệch*, *Dọn xong*, *Báo hỏng / thiếu đồ*, *Yêu cầu hoàn tiền chờ bạn duyệt*, *Trùng phòng…*, *2 đặt phòng chưa khai báo lưu trú*, *Airbnb không đồng bộ được*, hoặc tiêu đề thông báo hueni |
| `body` | string | Chi tiết, có thể `null`: khách + ngày, số tiền, phòng |
| `source` | string | Ai / cái gì gây ra |
| `at` | timestamp | |
| `urgent` | boolean | Cần làm: trùng phòng, kênh lỗi, nhắc khai báo, yêu cầu hoàn tiền **còn chờ** |
| `unread` | boolean | |
| `link` | object | Màn để mở: `{ screen, id }`, `screen` = `booking` (`id` = đặt phòng), `today`, `channels`, `shift`, `housekeeping`, `approvals`; `null` khi không có |
| `announcement` | object | Chỉ với thông báo hueni: `{ kind, kicker, title, intro, blocks: [{ h, ordered, items }], note, cta, cta_path }` |

### Danh sách thông báo

```
GET /api/v1/places/:id/notifications
```

Đã bỏ các loại người dùng tắt. **Trả về** `{ notifications: [Notification], unread, action }`: `unread` = số chưa đọc, `action` = số chưa đọc **và** cần làm (`urgent`).

```bash
curl "https://pms.hueni.me/api/v1/places/1/notifications" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "notifications": [
    { "key": "r1-2026110821", "type": "reg", "icon": "alert", "tone": "warn", "title": "1 đặt phòng chưa khai báo lưu trú",
      "body": "Chị Hoa · Phòng Sen", "source": "Khai báo lưu trú", "at": "2026-11-08T21:00:00.000+07:00",
      "urgent": true, "unread": true, "link": { "screen": "today" }, "announcement": null },
    { "key": "n57", "type": "money", "icon": "money", "tone": "pos", "title": "Thu tiền",
      "body": "300.000 ₫ · Chuyển khoản · DP-0142 · Phòng Sen", "source": "Em Hằng", "at": "2026-11-08T14:05:12.000+07:00",
      "urgent": false, "unread": true, "link": { "screen": "booking", "id": 142 }, "announcement": null },
    { "key": "n56", "type": "book", "icon": "book", "tone": "", "title": "Đặt phòng mới",
      "body": "Chị Hoa 08/11–10/11 · Phòng Sen", "source": "Em Hằng", "at": "2026-11-08T14:04:40.000+07:00",
      "urgent": false, "unread": false, "link": { "screen": "booking", "id": 142 }, "announcement": null }
  ],
  "unread": 2,
  "action": 1
}
```

### Đánh dấu đã đọc

```
POST /api/v1/places/:id/notifications/read
POST /api/v1/places/:id/notifications/unread
```

`read`: khi chạm một thông báo, hoặc **Đọc hết** (gửi mọi `key` đang hiện). `unread`: **Hoàn tác** sau Đọc hết. Đánh dấu theo người dùng; gửi lại nhiều lần không sao.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `keys` | array | bắt buộc | Các `key`, tối đa 500, mỗi key ≤ 40 ký tự (khác thì bỏ qua) |

**Trả về** `204`.

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/notifications/read \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "keys": ["n56", "n57"] }'
```

### Cài đặt thông báo

```
PATCH /api/v1/me/notifications
```

Loại thông báo người đang đăng nhập muốn tắt, cho mọi homestay. `channel` (trùng phòng và lỗi kênh) không tắt được; loại không có thì bỏ qua. `GET /me` trả về trong `user.notifications_off`.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `off` | array | bắt buộc | Các `type` muốn tắt: `book`, `money`, `reg`, `room`, `approve`, `news`; `[]` = bật hết |

**Trả về** `204`.

```bash
curl -X PATCH https://pms.hueni.me/api/v1/me/notifications \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "off": ["room", "news"] }'
```

---

## Đoàn

Đặt phòng theo đoàn (#164): nhiều phòng, một người liên hệ. Mỗi phòng là một **đặt phòng thường** có `group_id`, nên vẫn hiện ở Hôm nay, Lịch, Báo cáo và theo mọi quy tắc (trùng lịch, bảo trì, nhận / trả phòng). Chủ và nhân viên; **giá đoàn** (`discount_pct`) chỉ chủ đặt, lúc tạo đoàn. Mã đoàn `DOAN-0001`, riêng từng homestay.

Giá đoàn được **chốt vào Giảm giá** của từng đặt phòng (`discount.reason` = *Giá đoàn DOAN-0001*), nên `total` / `due`, *Còn phải thu* và *Công nợ chưa thu* trong Báo cáo tự khớp. **Bỏ phòng khỏi đoàn** = huỷ đặt phòng đó ([Sửa hoặc huỷ đặt phòng](#sửa-hoặc-huỷ-đặt-phòng), lý do tuỳ ý). **Hoàn tác** = hoàn tác của từng đặt phòng.

### Đối tượng Group

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `code` | string | `DOAN-0001` |
| `name` | string | Tên đoàn |
| `contact` | string | Trưởng đoàn |
| `phone` | string | |
| `origin` | string | Nguồn: *Công ty lữ hành*, *Điện thoại / Zalo*, *Trực tiếp* (chữ tự do, tối đa 100 ký tự) |
| `discount_pct` | integer | Giá đoàn: % giảm tiền phòng, 0–100 |
| `bill` | string | `one` (một hoá đơn cho đoàn) hoặc `split` (tách theo phòng) |
| `bookings` | array | [Booking detail] các phòng của đoàn, theo tên phòng; phòng đã bỏ khỏi đoàn không có |
| `total` | integer | Tổng các phòng **tính vào đoàn**: mọi phòng khi `split`; khi `one` trừ phòng *Khách tự trả* |
| `paid` | integer | Đã trả, cùng các phòng đó |
| `due` | integer | Còn phải thu, cùng các phòng đó |

Booking có thêm `group_id` (`null` nếu không thuộc đoàn) và `pays_own` (*Khách tự trả*, chỉ có ý nghĩa khi đoàn `one`).

### Tạo đoàn

```
POST /api/v1/places/:id/groups
```

Đặt **tất cả phòng hoặc không phòng nào**: một phòng không đặt được thì cả đoàn không được tạo, lỗi ghi rõ phòng nào. Mỗi phòng: khách = tên đoàn, SĐT = SĐT đoàn, số khách = tối đa của phòng.

**Tham số**

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `group.name` | string | bắt buộc | Tối đa 100 ký tự |
| `group.contact` | string | | |
| `group.phone` | string | | |
| `group.origin` | string | | |
| `group.discount_pct` | integer | | *Chỉ chủ* (nhân viên gửi thì bị bỏ qua). Mặc định 0 |
| `group.bill` | string | | `one` (mặc định) hoặc `split` |
| `room_ids` | array | bắt buộc | Ít nhất 2 phòng của homestay |
| `start_date` | date | bắt buộc | |
| `end_date` | date | bắt buộc | |

**Trả về** `201` với Group. `422` khi trùng lịch / bảo trì / ít hơn 2 phòng:

```json
{ "error": "invalid", "message": "Phòng Cúc: Trùng lịch đêm 11/11 với Chị Hoa (11/11–13/11). Đổi ngày hoặc huỷ đặt phòng bị trùng.",
  "errors": { "base": ["Phòng Cúc: Trùng lịch đêm 11/11 với Chị Hoa (11/11–13/11). Đổi ngày hoặc huỷ đặt phòng bị trùng."] } }
```

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/groups \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "group": { "name": "Đoàn Sao Mai", "contact": "Anh Minh", "phone": "0901234567", "discount_pct": 10 },
        "room_ids": [1, 2], "start_date": "2026-11-10", "end_date": "2026-11-12" }'
```

```json
{
  "id": 3, "code": "DOAN-0003", "name": "Đoàn Sao Mai", "contact": "Anh Minh", "phone": "0901234567",
  "origin": null, "discount_pct": 10, "bill": "one",
  "bookings": [
    { "id": 201, "code": "DP-0150", "room_id": 2, "group_id": 3, "pays_own": false, "guest_name": "Đoàn Sao Mai",
      "start_date": "2026-11-10", "end_date": "2026-11-12", "guests": 2,
      "discount": { "amount": 60000, "reason": "Giá đoàn DOAN-0003" }, "room_total": 600000, "total": 540000, "paid": 0, "due": 540000, "...": "…" },
    { "id": 200, "code": "DP-0149", "room_id": 1, "group_id": 3, "...": "…", "total": 900000, "due": 900000 }
  ],
  "total": 1440000, "paid": 0, "due": 1440000
}
```

### Lấy đoàn

```
GET /api/v1/groups/:id
```

**Trả về** Group. Mở từ một Booking có `group_id`.

### Sửa đoàn

```
PATCH /api/v1/groups/:id
```

**Tham số** (trong `group`): `name`, `contact`, `phone`, `origin`, `bill`. Giá đoàn không đổi sau khi tạo (gửi `discount_pct` bị bỏ qua). Đổi tên đoàn không đổi tên khách trên các đặt phòng đã có. **Trả về** Group.

### Thêm phòng vào đoàn

```
POST /api/v1/groups/:id/bookings
```

**Tham số**: `room_id`, `start_date`, `end_date` (bắt buộc cả ba). Đặt như khi tạo đoàn, cùng giá đoàn. **Trả về** `201` với Group; `422` với lý do (`errors.base` = *Phòng X: …*).

### Đổi phòng / Khách tự trả

```
PATCH /api/v1/groups/:id/bookings/:booking_id
```

**Tham số** (trong `booking`)

| Tên | Kiểu | Mô tả |
|---|---|---|
| `room_id` | integer | Phòng mới. Khách đang ở → như [Đổi phòng](#đổi-phòng) (phòng cũ thành chưa dọn); chưa đến → đổi phòng của đặt phòng, kiểm tra trùng lịch như khi lưu; đã trả phòng → `422` |
| `pays_own` | boolean | `true` = *Khách tự trả*, `false` = *Tính vào đoàn* |

Gửi cả hai thì cả hai cùng được lưu hoặc không. **Trả về** Group; `422` với lỗi của đặt phòng. Đặt phòng đã bỏ khỏi đoàn → `404`.

### Nhận phòng cả đoàn

```
POST /api/v1/groups/:id/check_in
```

Nhận phòng mọi phòng chưa nhận, **tất cả hoặc không**, cùng quy tắc như [Nhận phòng](#nhận-phòng) (phòng chưa có số khách lấy tối đa của phòng; không thu tiền). **Trả về** Group; `422` với *Phòng X: lý do*, hoặc *Cả đoàn đã nhận phòng*.

### Thu tiền cho đoàn

```
POST /api/v1/groups/:id/payments
```

Một hoá đơn: số tiền được chia thành **một Payment cho mỗi phòng tính vào đoàn**, lấp *Còn phải thu* từng phòng theo tên phòng. Không vượt `due` của đoàn. Ghi chú mặc định *Thu theo đoàn DOAN-0001*. Hoàn tiền / xoá khoản: theo từng đặt phòng ([Thanh toán](#thanh-toán)).

**Tham số** (trong `payment`): `amount` (money, bắt buộc), `payment_method` (`cash`, `bank`, `card`, bắt buộc), `note`.

**Trả về** Group.

```bash
curl -X POST https://pms.hueni.me/api/v1/groups/3/payments \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "payment": { "amount": "600k", "payment_method": "bank" } }'
```

---

## Khách

Hồ sơ khách (#165), riêng từng homestay. Chủ và nhân viên. Một khách = các đặt phòng **trực tiếp** cùng số điện thoại (chỉ so chữ số, `+84 912…` = `0912…`); không có SĐT thì cùng tên (bỏ dấu). Đặt phòng OTA không có hồ sơ. Không tự gộp: khách đổi số thì thành khách mới.

**Tên và SĐT không bao giờ nằm trong URL**: danh sách là `POST` với `q` trong body (không ghi vào log), hồ sơ mở qua một đặt phòng của khách.

### Đối tượng Guest

| Trường | Kiểu | Mô tả |
|---|---|---|
| `booking_id` | integer | Đặt phòng mới nhất của khách; dùng để mở hồ sơ |
| `name` | string | Tên trên đặt phòng mới nhất |
| `phone` | string | SĐT trên đặt phòng mới nhất |
| `visits` | integer | Lần ở (không tính đặt phòng đã huỷ) |
| `returning` | boolean | Khách quen: ở từ 2 lần |
| `first_stay` | date | Ngày nhận phòng của lần đầu |
| `last_stay` | date | Ngày nhận phòng của lần mới nhất |
| `flag` | string | Cần lưu ý: lý do, `null` khi không đánh dấu |

### Đối tượng Guest profile

| Trường | Kiểu | Mô tả |
|---|---|---|
| *mọi trường của Guest* | | |
| `note` | string | Ghi chú cho lễ tân |
| `paid` | integer | Đã trả, mọi đặt phòng |
| `due` | integer | Còn nợ, các đặt phòng chưa huỷ |
| `bookings` | array | [Booking] mọi đặt phòng của khách, mới nhất trước |

Booking detail có thêm `guest_flag`: lý do *Cần lưu ý* của khách đó, để lễ tân thấy trên mọi đặt phòng.

### Danh sách / tìm khách

```
POST /api/v1/places/:id/guests
```

**Tham số** (body) `q`: tên (có hoặc không dấu), SĐT hoặc mã DP. Bỏ trống = khách có lần ở gần nhất. Tối đa 50, lần ở mới nhất trước.

**Trả về** `{ "guests": [Guest] }`.

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/guests \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{ "q": "hoa" }'
```

```json
{ "guests": [
  { "booking_id": 142, "name": "Chị Hoa", "phone": "0912000111", "visits": 2, "returning": true,
    "first_stay": "2026-08-01", "last_stay": "2026-10-20", "flag": null }
] }
```

### Lấy hồ sơ khách

```
GET /api/v1/bookings/:id/guest
```

Hồ sơ của khách trong đặt phòng `:id`. Đặt phòng OTA, hoặc không có tên và SĐT → `404`. **Trả về** Guest profile.

### Sửa ghi chú / đánh dấu

```
PATCH /api/v1/bookings/:id/guest
```

Chủ và nhân viên. Đánh dấu và bỏ đánh dấu được ghi vào [Hoạt động](#hoạt-động) (*Đánh dấu khách cần lưu ý* · tên · lý do), không có SĐT. Ghi chú không ghi vào Hoạt động.

**Tham số** (trong `guest`)

| Tên | Kiểu | Mô tả |
|---|---|---|
| `note` | string | Ghi chú cho lễ tân, tối đa 1000 ký tự |
| `flag` | string | Lý do *Cần lưu ý*, tối đa 200 ký tự; chuỗi rỗng = bỏ đánh dấu |

**Trả về** Guest profile.

---

## Buồng phòng

Việc dọn phòng hôm nay (#166). Chủ và nhân viên. Checklist cố định 5 việc. **Dọn sau trả phòng** = mọi phòng *chưa dọn* (`housekeeping = dirty`: sau trả phòng, đổi phòng, hết bảo trì); **Dọn hằng ngày** = phòng có khách đang ở, không lưu việc. **Xong** cần người làm và đủ 5 việc, rồi phòng thành `clean` như [Dọn xong](#dọn-xong) (ghi vào Hoạt động). Việc của ngày trước chưa xong bị bỏ: hôm nay bắt đầu lại.

### Đối tượng Cleaning

| Trường | Kiểu | Mô tả |
|---|---|---|
| `room_id` | integer | |
| `room_name` | string | |
| `kind` | string | `checkout` (dọn sau trả phòng) hoặc `daily` (dọn hằng ngày) |
| `urgent` | boolean | Gấp · khách đến hôm nay |
| `damage_note` | string | Báo hỏng / thiếu đồ của phòng, có thể `null` |
| `task` | object | Việc hôm nay, `null` khi chưa ai bắt đầu (và luôn `null` với `daily`): `{ id, assignee_id, assignee_name, checks: [5 boolean], started_at, done_at }` |

Room có thêm `damage_note` (mọi người đều thấy).

### Danh sách việc dọn

```
GET /api/v1/places/:id/housekeeping
```

Phòng đang nhận khách. Gấp trước, rồi dọn sau trả phòng, rồi dọn hằng ngày; cùng nhóm theo tên phòng. Phòng dọn xong hôm nay vẫn có trong danh sách (`task.done_at`) để Hoàn tác. Nhóm theo người làm: Mini App tự nhóm theo `assignee_id`, người chọn được lấy từ [Thành viên](#thành-viên).

**Trả về** `{ date, checklist: [5 nhãn], rows: [Cleaning] }`.

```json
{
  "date": "2026-10-20",
  "checklist": ["Thay ga, vỏ gối, khăn tắm", "Lau phòng tắm, bồn cầu", "Hút bụi, lau sàn", "Bổ sung nước suối, giấy, xà phòng", "Kiểm tra đồ để quên, đồ hỏng"],
  "rows": [
    { "kind": "checkout", "urgent": true, "room_id": 1, "room_name": "Sen", "damage_note": null,
      "task": { "id": 7, "assignee_id": 5, "assignee_name": "Em Hằng", "checks": [true, true, false, false, false], "started_at": "2026-10-20T10:05:00.000+07:00", "done_at": null } },
    { "kind": "daily", "urgent": false, "room_id": 2, "room_name": "Cúc", "damage_note": "Vòi sen rỉ nước", "task": null }
  ]
}
```

### Giao việc / đánh dấu / bắt đầu

```
PATCH /api/v1/rooms/:id/cleaning
```

Chỉ phòng *chưa dọn* (khác → `422` *Phòng không cần dọn*). Gửi trường nào sửa trường đó.

**Tham số** (trong `cleaning`)

| Tên | Kiểu | Mô tả |
|---|---|---|
| `assignee_id` | integer | Người làm: thành viên của homestay |
| `checks` | array | Đủ 5 `true` / `false`, theo thứ tự `checklist` |
| `start` | boolean | `true` = Bắt đầu (ghi `started_at` lần đầu) |

**Trả về** Cleaning.

### Xong, phòng sẵn sàng

```
POST /api/v1/rooms/:id/cleaning/finish
```

`422` khi chưa chọn người (*Chọn người dọn trước*) hoặc chưa đủ việc (*Đánh dấu đủ 5 việc trước khi xong*). **Trả về** Cleaning; phòng thành `clean`.

### Hoàn tác dọn xong

```
POST /api/v1/rooms/:id/cleaning/undo
```

Trong ngày, khi phòng vẫn `clean`: phòng lại *chưa dọn*, việc mở lại như trước. Chưa có việc dọn xong hôm nay → `404`. **Trả về** Cleaning.

### Báo hỏng / thiếu đồ

```
PATCH /api/v1/rooms/:id/damage
```

Chủ và nhân viên. Ghi chú trên phòng đến khi xoá; không chặn phòng (muốn chặn thì chủ đặt [Bảo trì](#bảo-trì)). Ghi vào Hoạt động. Chưa lưu ảnh.

**Tham số** (trong `room`) `damage_note`: tối đa 200 ký tự, rỗng = đã xử lý. **Trả về** Cleaning.

---

## Giao ca

Két tiền mặt của homestay (#167), một két mỗi homestay. Chủ và nhân viên. **Một ca = mọi thứ từ lần chốt ca trước**, không theo giờ. Server tính số *Phải có trong két*; Mini App chỉ hiện và gửi số đếm.

`expected` = `opening` (số để lại két ở lần chốt trước) + tiền mặt thu − tiền mặt hoàn − khoản chi, từ lần chốt trước. Chuyển khoản và thẻ hiện riêng (`other`), không vào két.

### Đối tượng Shift

| Trường | Kiểu | Mô tả |
|---|---|---|
| `since` | timestamp | Lần chốt ca trước, `null` khi chưa chốt lần nào |
| `opening` | integer | Tiền đầu ca: `keep` của lần chốt trước, 0 nếu chưa có |
| `cash_in` | integer | Tiền mặt đã thu |
| `cash_out` | integer | Tiền mặt đã hoàn cho khách |
| `expenses_total` | integer | Tổng khoản chi |
| `expected` | integer | Phải có trong két |
| `other` | object | `{ bank, card }`: thu trừ hoàn, không vào két |
| `expenses` | array | `{ id, amount, reason, at, by, user_id }` |
| `last_close` | object | [ShiftClose] lần chốt trước, có thể `null` |

### Đối tượng ShiftClose

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `at` | timestamp | |
| `by` | string | Người chốt |
| `opening` | integer | |
| `expected` | integer | Số app tính lúc chốt |
| `counted` | integer | Số đếm được |
| `difference` | integer | `counted − expected`: âm = thiếu, dương = thừa |
| `denominations` | object | `{ "500000": 2, … }` khi đếm theo mệnh giá, có thể `null` |
| `keep` | integer | Để lại két cho ca sau (phần còn lại giao chủ) |
| `handed_to_id`, `handed_to` | integer, string | Người nhận ca |
| `note` | string | |

### Xem ca hiện tại

```
GET /api/v1/places/:id/shift
```

**Trả về** Shift.

```json
{ "since": "2026-10-20T06:02:11.000+07:00", "opening": 1000000, "cash_in": 1800000, "cash_out": 0,
  "expenses_total": 150000, "expected": 2650000, "other": { "bank": 2400000, "card": 0 },
  "expenses": [ { "id": 4, "amount": 150000, "reason": "Mua nước suối, giấy vệ sinh", "at": "2026-10-20T09:15:00.000+07:00", "by": "Em Hằng", "user_id": 5 } ],
  "last_close": { "id": 9, "keep": 1000000, "...": "…" } }
```

### Ghi khoản chi

```
POST /api/v1/places/:id/cash_expenses
```

**Tham số** (trong `expense`): `amount` (money, > 0, bắt buộc), `reason` (bắt buộc, tối đa 200 ký tự). **Trả về** `201` với Shift. Ghi vào Hoạt động.

### Sửa / xoá khoản chi

```
PATCH  /api/v1/cash_expenses/:id
DELETE /api/v1/cash_expenses/:id
```

Người ghi khoản đó hoặc chủ (người khác → `403`), **trước khi chốt ca** (sau → `422` *Ca đã chốt, không sửa được khoản chi này.*). Cùng tham số. **Trả về** Shift.

### Chốt ca và bàn giao

```
POST /api/v1/places/:id/shift/close
```

**Tham số** (trong `shift_close`)

| Tên | Kiểu | | Mô tả |
|---|---|---|---|
| `counted` | money | bắt buộc nếu không gửi `denominations` | Nhập tổng |
| `denominations` | object | | Đếm theo mệnh giá: `{ "500000": 2, "200000": 1, … }` (500k, 200k, 100k, 50k, 20k, 10k); có thì `counted` = tổng |
| `keep` | money | bắt buộc | Để lại két, không quá `counted` |
| `handed_to_id` | integer | | Người nhận ca: thành viên của homestay |
| `note` | string | bắt buộc khi lệch | Lý do thiếu / thừa, tối đa 500 ký tự |

Lệch thì chủ thấy ở **Hôm nay** (`cash_differences`, chỉ chủ, các lần chốt lệch trong ngày) và trong Hoạt động (*Chốt ca lệch* · Thiếu 50.000 ₫ · lý do). Chưa có thông báo đẩy.

**Trả về** `201` `{ close: ShiftClose, shift: Shift }` (ca mới, bắt đầu từ `keep`).

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/shift/close \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "shift_close": { "counted": "2.6tr", "keep": "1tr", "handed_to_id": 7, "note": "Thối nhầm cho khách" } }'
```

---

## Nhân viên

Thành viên của homestay và quyền của họ (#168, ADR-001 trong hueni-workspace). **Chỉ chủ** (nhân viên → `403`), trừ *Xin hoàn tiền*. Vai trò vẫn là `owner` (chủ) và `staff` (nhân viên); nhân viên có thêm **quyền thêm** riêng ở từng homestay. Chủ có mọi quyền.

| Quyền | Nghĩa | Không có quyền |
|---|---|---|
| `discount` | Giảm giá đến 10% tiền phòng. **Bật sẵn** cho nhân viên mới | [Giảm giá](#giảm-giá) → `403` |
| `refund` | Hoàn tiền không cần duyệt ([Ghi thanh toán](#ghi-thanh-toán) `kind: refund`, huỷ kèm `refund_method`) | `403`; gửi [Xin hoàn tiền](#xin-hoàn-tiền) |
| `report` | Xem [Báo cáo](#báo-cáo) và Xuất CSV | `403` |

`GET /me` trả thêm `permissions` cho mỗi homestay (chủ: cả ba), để Mini App ẩn nút.

**Khoá** một nhân viên: mất quyền vào homestay này (mọi request về nó → `404`, không còn trong `/me`) và bị **đăng xuất khỏi app và web ở mọi thiết bị**. Không khoá được chủ. Mở khoá: đăng nhập lại là vào được.

Mọi thay đổi (thêm, đổi vai trò / quyền, khoá, xoá) được ghi vào [Hoạt động](#hoạt-động).

### Đối tượng Member

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | Id thành viên (dùng trong URL) |
| `user_id` | integer | |
| `name` | string | |
| `phone` | string | |
| `role` | string | `owner` hoặc `staff` |
| `permissions` | array | Quyền thêm; chủ: cả ba |
| `locked` | boolean | Đã khoá |
| `invited` | boolean | Chờ nhận lời mời: chưa liên kết Zalo |
| `last_active_at` | timestamp | Lần cuối dùng app hoặc web, có thể `null` |

### Danh sách nhân viên

```
GET /api/v1/places/:id/memberships
```

Chủ trước, rồi theo tên. **Trả về** `{ "members": [Member] }`. (Danh sách chọn người của nhân viên vẫn là [Thành viên](#thành-viên): chỉ tên và vai trò.)

### Mời nhân viên

```
POST /api/v1/places/:id/memberships
```

**Tham số** (trong `member`): `name` (bắt buộc), `phone_number` (bắt buộc, 10 số bắt đầu bằng 0; `+84…` được đổi), `role` (`owner` / `staff`), `permissions` (mảng, mặc định `["discount"]`). Số đã có tài khoản → `422`, lỗi ở `errors.base` (*Số điện thoại này đã được dùng. Nhờ quản trị viên thêm vào homestay.*, không nói số của ai; giống `/admin` và PWA). Không giới hạn số tài khoản.

**Trả về** `201` `{ member: Member, setup_link }`: link dùng một lần (7 ngày) để gửi qua Zalo; người nhận mở link để liên kết Zalo rồi đăng nhập bằng Zalo.

```bash
curl -X POST https://pms.hueni.me/api/v1/places/1/memberships \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{ "member": { "name": "Anh Tú", "phone_number": "0911222333", "role": "staff", "permissions": ["discount", "report"] } }'
```

### Đổi vai trò / quyền

```
PATCH /api/v1/memberships/:id
```

**Tham số** (trong `member`): `role`, `permissions` (gửi cả mảng; `[]` = bỏ hết). Homestay phải còn ít nhất một chủ. **Trả về** `{ member: Member }`.

### Khoá / mở khoá

```
POST /api/v1/memberships/:id/lock
POST /api/v1/memberships/:id/unlock
```

**Trả về** `{ member: Member }`. Khoá chủ → `422`.

### Tạo link liên kết Zalo mới

```
POST /api/v1/memberships/:id/setup_link
```

Mất máy, đổi Zalo: huỷ liên kết Zalo cũ, đăng xuất mọi nơi, trả link mới. Chỉ cho người mà mọi homestay của họ đều do bạn làm chủ, không cho chính bạn (→ `403`). **Trả về** `{ member, setup_link }`.

### Xoá thành viên

```
DELETE /api/v1/memberships/:id
```

**Trả về** `204`. Chủ cuối cùng → `422`.

### Đối tượng RefundRequest

| Trường | Kiểu | Mô tả |
|---|---|---|
| `id` | integer | |
| `amount` | integer | |
| `payment_method` | string | `cash`, `bank`, `card` |
| `note` | string | |
| `status` | string | `pending` (chờ duyệt), `approved`, `rejected` |
| `at`, `by` | timestamp, string | Lúc gửi, người gửi |
| `decided_at` | timestamp | |
| `payment_id` | integer | Khoản hoàn đã ghi khi duyệt |
| `booking` | object | `{ id, code, label, room_name, paid }` |

### Xin hoàn tiền

```
POST /api/v1/bookings/:id/refund_requests
```

Chủ và nhân viên. Không quá số đã thu. **Tham số** (trong `refund_request`): `amount`, `payment_method`, `note`. **Trả về** `201` RefundRequest.

### Chờ duyệt

```
GET  /api/v1/places/:id/refund_requests
POST /api/v1/refund_requests/:id/approve
POST /api/v1/refund_requests/:id/reject
```

**Chỉ chủ.** Danh sách các yêu cầu đang chờ, cũ nhất trước: `{ "refund_requests": [RefundRequest] }`. **Duyệt** ghi khoản hoàn (người ghi = người xin) theo quy tắc của [Thanh toán](#thanh-toán); không ghi được → `422` với lý do. Yêu cầu đã xử lý → `422`. Trả về RefundRequest. Gửi, duyệt, từ chối đều ở Hoạt động.

---

## Phía Mini App

- Lưu token bằng `nativeStorage` / `setStorage` của zmp-sdk, không dùng cookie.
- Mọi request: `Authorization: Bearer <token>`.
- Gặp **401** → gọi lại `getAccessToken()` rồi `POST /session` trong nền (Zalo không hỏi lại khi người dùng đã cho phép); chỉ hiện màn đăng nhập lần đầu hoặc khi `not_registered`.
- **Đăng xuất**: `DELETE /session` rồi xoá token đã lưu.
- Hiện `message` của lỗi; với `invalid`, hiện từng câu trong `errors` dưới ô tương ứng, `errors.base` ở đầu form.
- Sau mỗi thao tác, dùng Booking detail trả về để cập nhật màn hình thay vì gọi lại `GET`.

**Cần kiểm tra trước pilot:** Mini App và đăng nhập Zalo trên web phải là **cùng một app Zalo** (cùng `ZALO_APP_ID`), vì Zalo id khác nhau giữa các app. Nếu khác, người dùng Mini App sẽ nhận `not_registered`.
