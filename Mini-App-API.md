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

## Phía Mini App

- Lưu `token` bằng `nativeStorage` / `setStorage` của zmp-sdk, không dùng cookie.
- Mọi request: `Authorization: Bearer <token>`.
- Gặp **401** → gọi lại `getAccessToken()` rồi `POST /app/v1/session` trong nền (Zalo không hỏi lại khi người dùng đã cho phép), chỉ hiện màn đăng nhập khi lần đầu dùng hoặc khi `not_registered`.
- **Đăng xuất**: `DELETE /app/v1/session` rồi xoá token đã lưu.

**Cần kiểm tra trước pilot:** Mini App và đăng nhập Zalo trên web phải là **cùng một app Zalo** (cùng `ZALO_APP_ID`), vì Zalo id khác nhau giữa các app. Nếu khác, người dùng Mini App sẽ nhận `not_registered`.
