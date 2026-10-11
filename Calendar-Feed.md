# Calendar Feed — đồng bộ lịch iCal từ Airbnb / Booking.com

Trang này giải thích cách hueni-api lấy lịch đặt phòng từ các kênh OTA (Airbnb, Booking.com…) của chủ nhà và biến chúng thành `bookings`, để tab **Phòng trống** trên hueni.me luôn đúng.

Mã nguồn chính:
- [`app/models/calendar_feed.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/calendar_feed.rb) — kiểm tra URL, tải, đọc và cập nhật lịch
- [`app/jobs/sync_calendar_feed_job.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/jobs/sync_calendar_feed_job.rb) — job chạy đồng bộ cho một feed
- [`app/jobs/sync_calendar_feeds_job.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/jobs/sync_calendar_feeds_job.rb) — job chạy mỗi giờ, tạo job đồng bộ cho từng feed
- [`test/models/calendar_feed_sync_test.rb`](https://github.com/trungle1612/hueni-api/blob/main/test/models/calendar_feed_sync_test.rb) — các tình huống đã được kiểm thử

## 1. Calendar feed là gì?

Mỗi OTA cho chủ nhà một **đường link lịch iCal** (file `.ics`) liệt kê các ngày phòng đã có khách hoặc bị chặn. hueni-api lưu link này cho từng phòng và định kỳ tải về.

- Một phòng có thể có **nhiều feed** (ví dụ vừa Airbnb vừa Booking.com).
- Mỗi sự kiện (`VEVENT`) trong feed trở thành một `booking` với `source = "ical"`, `status = "confirmed"`.
- Booking từ iCal là **chỉ đọc** trong trang quản trị: muốn sửa thì sửa trên OTA.

```
places ─┬─ rooms ─┬─ bookings (manual: chủ nhà tự nhập)
        │         └─ calendar_feeds ── bookings (ical: lấy từ feed)
```

## 2. Dữ liệu

Bảng `calendar_feeds`:

| Cột | Ý nghĩa |
|---|---|
| `room_id` | Phòng mà feed thuộc về |
| `url` | Link iCal của OTA. **Bí mật** — link chứa token truy cập |
| `provider` | `airbnb` \| `booking` \| `other` |
| `last_synced_at` | Lần đồng bộ thành công gần nhất |
| `last_error`, `last_error_at` | Lỗi gần nhất (nếu có) và thời điểm xảy ra |

Booking iCal có thêm cột `removed_from_feed_at`: thời điểm OTA bỏ một booking **đã check-in** khỏi feed (xem bước 3).

Mỗi booking iCal được nhận diện bằng cặp **(`calendar_feed_id`, `uid`)** — `uid` là mã sự kiện do OTA cấp. Cặp này là duy nhất trong database.

Xoá một feed sẽ xoá luôn các booking lấy từ feed đó.

## 3. Bảo vệ link feed

**Link là bí mật.** Link iCal cho phép bất kỳ ai xem lịch của chủ nhà, nên:
- Không bao giờ trả về trong API công khai `/v1/*` (có test kiểm tra).
- Bị ẩn khỏi log của Rails (`filter_parameters` chứa `:url`).

**Chống SSRF.** Server sẽ tự đi tải link mà chủ nhà nhập, nên kẻ xấu có thể nhập link trỏ vào mạng nội bộ (ví dụ `http://127.0.0.1/…` hay `http://169.254.169.254/…` — máy chủ metadata của cloud). Vì vậy:

- Chỉ chấp nhận `http://` và `https://`.
- Tên miền được phân giải ra địa chỉ IP; link bị từ chối nếu **bất kỳ** IP nào là:
  - loopback (`127.x`, `::1`)
  - mạng riêng (`10.x`, `172.16–31.x`, `192.168.x`, `fd00::/8`)
  - link-local (`169.254.x`, `fe80::/10`)
  - `0.0.0.0`
- Kiểm tra **hai lần**: khi lưu feed, và **lại lúc tải**. Lúc tải, server kết nối thẳng tới đúng IP vừa kiểm tra, nên một tên miền "đổi IP" giữa hai lần phân giải (DNS rebinding) cũng không lọt vào mạng nội bộ được.

## 4. Quy trình đồng bộ

`CalendarFeed#sync` chạy 3 bước. Bước 1 và 2 **không động vào database**; chỉ khi cả hai thành công mới sang bước 3.

```mermaid
flowchart TD
    H[Mỗi giờ: SyncCalendarFeedsJob] --> A[SyncCalendarFeedJob feed_id]
    A --> B[1. Tải feed]
    B -->|lỗi| E[Ghi last_error, last_error_at<br/>KHÔNG đổi booking nào]
    B --> C[2. Đọc iCal]
    C -->|lỗi| E
    C --> D[3. Cập nhật bookings<br/>trong 1 transaction]
    D -->|lỗi| E
    D --> F[Ghi last_synced_at, xoá last_error<br/>Xoá cache vacancy]
```

### Bước 1 — Tải feed

| Giới hạn | Giá trị |
|---|---|
| Thời gian chờ (kết nối / đọc / ghi) | 15 giây |
| Dung lượng tối đa | 2 MB (đọc từng phần, vượt là dừng ngay) |
| Số lần chuyển hướng (redirect) | tối đa 3, mỗi lần đều kiểm tra lại SSRF |
| Mã phản hồi hợp lệ | chỉ `200` |

### Bước 2 — Đọc iCal

Dùng gem `icalendar`. Nếu nội dung không phải lịch iCal (ví dụ trang HTML đăng nhập) → lỗi.

Với mỗi sự kiện:
- Lấy `UID`, `DTSTART`, `DTEND`.
- **Ngày cả ngày** (`DTSTART;VALUE=DATE:20261010`) dùng nguyên.
- **Ngày giờ** (`DTSTART:20261024T170000Z`) đổi sang **ngày theo giờ Huế** (UTC+7). Ví dụ `17:00 UTC ngày 24` = `00:00 ngày 25` ở Huế → ngày 25.
- Thiếu `DTEND` → coi như ở 1 đêm.
- Bỏ qua sự kiện: không có `UID`, ngày kết thúc ≤ ngày bắt đầu, hoặc **đã kết thúc trước hôm qua** (không cần lịch sử cũ).
- Các khối "Not available" / "CLOSED" của OTA cũng được nhập, vì chúng cũng làm phòng không trống.

### Bước 3 — Cập nhật bookings (1 transaction)

1. Với mỗi sự kiện: tìm booking theo (`feed`, `uid`).
   - Chưa có → **tạo mới**.
   - Có rồi → **cập nhật ngày** (khách đổi ngày trên OTA).
2. Booking của feed này mà `uid` **không còn trong feed** và `end_date > hôm nay` (khách đã huỷ):
   - khách **chưa check-in** → **xoá**;
   - khách **đã check-in** → **không xoá**, ghi `removed_from_feed_at` (nhãn **"OTA đã huỷ"**, ghi vào Hoạt động) để chủ nhà xử lý. Feed có lại `uid` đó → xoá `removed_from_feed_at`.
   Booking đã kết thúc (kể cả trả phòng hôm nay) được giữ lại làm lịch sử.
3. Ghi `last_synced_at = bây giờ`, xoá `last_error`.
4. Xoá cache vacancy (`Vacancy.bust`) để `/v1/vacancy` tính lại ngay.

**Lịch rỗng hợp lệ** (OTA trả về `VCALENDAR` không có sự kiện nào) được coi là thành công → xoá hết booking tương lai **chưa check-in** của feed đó. Đây là trường hợp bình thường khi chủ nhà không còn khách nào trên OTA.

## 5. Xử lý lỗi

Nguyên tắc: **lỗi thì không thay đổi booking nào.**

| Tình huống | Kết quả |
|---|---|
| HTTP 500, 404… | `last_error = "RuntimeError: HTTP 500"`, booking giữ nguyên |
| Quá 15 giây | `last_error` ghi lỗi timeout, booking giữ nguyên |
| Nội dung không phải iCal | `last_error` ghi lỗi, booking giữ nguyên |
| Lớn hơn 2 MB | `last_error = "… response larger than 2 MB"` |
| Redirect quá 3 lần, hoặc tới IP nội bộ | `last_error` ghi lỗi, không gửi request tới IP nội bộ |

Lý do: nếu OTA tạm lỗi mà ta coi như "lịch rỗng", toàn bộ booking sẽ bị xoá và phòng hiện "trống" sai trên hueni.me. Giữ nguyên dữ liệu cũ an toàn hơn; lần đồng bộ sau sẽ cập nhật.

Lỗi hiện trên trang quản trị: thẻ **"Lỗi đồng bộ (n)"** ở Tổng quan, trang **Kênh OTA** và thẻ kênh trong trang Sửa phòng (xem [[Trang quản trị|Admin]] mục 6d).

## 6. Quy tắc ngày

- `end_date` là **ngày trả phòng, không tính** (exclusive): booking `10 → 12` chiếm đêm 10 và 11; ngày 12 phòng đã trống.
- "Hôm nay" luôn là ngày theo giờ Huế (`Asia/Ho_Chi_Minh`, `Date.current`). Ngày mới ở Huế bắt đầu lúc **17:00 UTC**.

## 7. Chạy đồng bộ

- `SyncCalendarFeedJob.perform_later(feed.id)` — đồng bộ một feed. Nếu feed đã bị xoá thì job bỏ qua.
- **Tự động mỗi giờ** (chỉ trên production): Solid Queue chạy `SyncCalendarFeedsJob` theo lịch trong [`config/recurring.yml`](https://github.com/trungle1612/hueni-api/blob/main/config/recurring.yml). Job này xếp hàng **một `SyncCalendarFeedJob` cho mỗi feed**, nên một feed chậm hoặc lỗi không làm chậm các feed khác. Môi trường development / test không tự đồng bộ, để máy dev không gọi tới OTA thật.
- **Thêm kênh** trong trang Sửa phòng: lưu xong là **đồng bộ ngay** (trong cùng request) để chủ nhà biết link có dùng được không.
- **Nút "Đồng bộ ngay"** trong menu **Kênh OTA** (chủ và nhân viên) và trang Sửa phòng (chỉ chủ): đồng bộ ngay trong request rồi báo kết quả. Mỗi feed **tối đa 1 lần / phút**, tính từ lần đồng bộ gần nhất (thành công hay lỗi, kể cả lần tự động mỗi giờ).
- Thêm / xoá / đồng bộ kênh: xem [[Trang quản trị|Admin]] mục 6d.

Chạy tay trong console:

```ruby
CalendarFeed.find(1).sync   # => true nếu thành công, false nếu lỗi (xem last_error)
```

Mỗi lần đồng bộ (mỗi giờ, "Đồng bộ ngay", thêm kênh — thành công hay lỗi) ghi một dòng vào bảng `sync_runs`: thời gian, kết quả, số đặt phòng mới / đổi ngày / xoá. Quản trị viên xem ở menu **Đồng bộ** ([[Trang quản trị|Admin]] mục 6j); giữ 30 ngày.

## 8. Giới hạn đã biết

- **Trễ tối đa ~1 giờ**: booking mới trên OTA chỉ xuất hiện sau lần đồng bộ kế tiếp. Mọi công cụ dùng iCal đều vậy.
- **Một chiều**: hold / booking nhập tay trên hueni chưa được đẩy sang OTA → OTA vẫn có thể bán trùng. Sẽ giải quyết bằng feed iCal xuất ra (#31, **chưa làm**).
- **Xung đột**: booking iCal không thể bị từ chối (OTA đã bán). Nếu trùng ngày với hold / booking tay, lịch quản trị đánh dấu xung đột (xem [[Trang quản trị|Admin]] mục 6c).
- **"Đồng bộ ngay" chạy trong request**: link OTA chậm có thể làm trang chờ tới ~15 giây mỗi lần kết nối. Bấm hai lần thật nhanh (trước khi lần đầu xong) vẫn có thể đồng bộ hai lần — vô hại, chỉ tốn một request.
- Link feed lưu dạng chữ thường trong database (chưa mã hoá). Cần mã hoá nếu file database hoặc bản backup được chia sẻ.
