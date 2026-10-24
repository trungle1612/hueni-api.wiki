API JSON cho **Zalo Mini App** hueni (mã nguồn `hueni-zalo`), thay dữ liệu giả trong app. Đường dẫn `/app/v1/…`. Nhóm C của #119: đăng nhập (#152), đọc (#153), ghi (#154), báo cáo + tìm (#155).

## Đăng nhập (#152)

1. Mini App gọi `getAccessToken()` của zmp-sdk.
2. `POST /app/v1/session` với `{ "access_token": "…" }`. hueni-api hỏi Zalo (`graph.zalo.me/v2.0/me`, kèm `appsecret_proof`) để lấy **Zalo id**. Token của app Zalo khác bị Zalo từ chối.
3. Zalo id trùng một tài khoản đã liên kết Zalo trên web → trả về:

```json
{ "token": "…", "expires_at": "2026-11-23T20:00:00+07:00",
  "user": { "id": 3, "name": "Chị Lan" },
  "places": [ { "id": 1, "slug": "tomo-homestay", "name": "Tomo Homestay", "role": "owner" } ] }
```

Sau đó mọi request gửi header `Authorization: Bearer <token>`.

| Trường hợp | Mã | `error` |
|---|---|---|
| Zalo không xác nhận token (hết hạn, sai app, Zalo lỗi) | 401 | `zalo_rejected` |
| Zalo id chưa có tài khoản (đăng ký vẫn làm trên web) | 403 | `not_registered` |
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

**Cần kiểm tra trước pilot:** Mini App và đăng nhập Zalo trên web phải là **cùng một app Zalo** (cùng `ZALO_APP_ID`), vì Zalo id khác nhau giữa các app. Nếu khác, người dùng Mini App sẽ nhận `not_registered`.
