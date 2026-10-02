# Trang quản trị (Admin)

Trang quản trị là nơi **chủ homestay** và **quản trị viên** đăng nhập để quản lý phòng, lịch đặt phòng và kênh OTA. Trang này dùng trên điện thoại là chính.

> Trạng thái: **mọi trang quản trị đã xong** (#17, #18, #20–#23). Tiếp theo: đăng nhập bằng Zalo (xem [mục 7](#7-lộ-trình)).

Mã nguồn chính:
- [`app/controllers/concerns/authentication.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/concerns/authentication.rb) — kiểm tra đăng nhập cho mọi trang
- [`app/controllers/sessions_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/sessions_controller.rb) — đăng nhập / đăng xuất
- [`app/models/user.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/user.rb) — tài khoản, vai trò
- [`app/views/layouts/application.html.erb`](https://github.com/trungle1612/hueni-api/blob/main/app/views/layouts/application.html.erb) — khung giao diện (menu, thanh tab)
- [`app/helpers/application_helper.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/helpers/application_helper.rb) — danh sách mục menu
- [`app/controllers/admin/users_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/users_controller.rb) — người dùng
- [`app/controllers/password_setups_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/password_setups_controller.rb) — trang đặt mật khẩu từ link
- [`app/controllers/admin/calendar_feeds_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/calendar_feeds_controller.rb) — kênh OTA
- [`app/controllers/admin/calendars_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/calendars_controller.rb), [`app/controllers/admin/bookings_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/bookings_controller.rb) — lịch phòng, đặt phòng

## 1. Giao diện

| Đăng nhập (điện thoại) | Tổng quan (điện thoại) |
|---|---|
| ![Đăng nhập](images/login-phone.png) | ![Tổng quan trên điện thoại](images/admin-phone.png) |

**Máy tính:**

![Tổng quan trên máy tính](images/admin-desktop.png)

- **Điện thoại:** thanh trên cùng có chữ "hueni" và ảnh đại diện (chữ cái đầu của tên). Chạm vào ảnh đại diện → tên, vai trò, nút **Đăng xuất**. Menu chính là **thanh tab dưới đáy**, giống app điện thoại.
- **Máy tính** (màn hình rộng ≥ 1024 px): **thanh bên trái** chứa menu; tên, vai trò và nút Đăng xuất ở cuối thanh.
- Cả hai dùng chung **một danh sách menu**, nên luôn giống nhau.

Công nghệ: **Tailwind CSS 4 + daisyUI 5**, theme **autumn** (đỏ ấm). Không cần Node.js — daisyUI được lưu sẵn trong repo (`app/assets/tailwind/daisyui.mjs`). Trang quản trị **không** theo thiết kế của hueni.me.

## 2. Đăng nhập

- Đăng nhập bằng **số điện thoại + mật khẩu** tại `/session/new`.
- **Không có trang đăng ký.** Tài khoản do quản trị viên tạo (xem [mục 5](#5-tạo-tài-khoản)).
- Số điện thoại gõ kiểu nào cũng được: `0912345678`, `0912 345 678`, `0912.345.678`, `+84 912 345 678` đều là cùng một số. hueni lưu dạng **10 chữ số bắt đầu bằng 0** (chỉ nhận số Việt Nam).
- Sai số điện thoại hoặc mật khẩu → quay lại trang đăng nhập với thông báo **"Số điện thoại hoặc mật khẩu không đúng."**
- **Chống dò mật khẩu:** tối đa **10 lần thử trong 3 phút** cho mỗi địa chỉ IP; vượt quá → "Thử lại sau ít phút."
- Mở một trang quản trị khi chưa đăng nhập → chuyển tới trang đăng nhập; đăng nhập xong sẽ **quay lại đúng trang vừa mở**.
- Mật khẩu tối thiểu **8 ký tự**, lưu dạng mã hoá (bcrypt) — không ai đọc được mật khẩu gốc.

**Quên mật khẩu:** trang đăng nhập ghi *"Quên mật khẩu? Liên hệ quản trị viên để đặt lại."* Quản trị viên bấm **Tạo link đặt lại mật khẩu** trong trang Người dùng và gửi link qua Zalo (xem [mục 6e](#6e-người-dùng)). Chưa có email — sau này đăng nhập bằng Zalo.

## 3. Phiên đăng nhập

- Mỗi lần đăng nhập trên một thiết bị tạo **một phiên** (bảng `sessions`: thiết bị, IP).
- Phiên **không tự hết hạn** — chủ nhà mở điện thoại là dùng được ngay, không phải đăng nhập lại.
- **Đăng xuất** chỉ kết thúc phiên của **thiết bị đang dùng**; các thiết bị khác vẫn đăng nhập.
- Xoá tài khoản → mọi phiên của tài khoản đó mất hiệu lực ngay.
- Mất điện thoại: quản trị viên bấm **Tạo link đặt lại mật khẩu** cho tài khoản đó → mọi thiết bị bị đăng xuất, mật khẩu cũ hết dùng được.

## 4. Vai trò

| Vai trò | Tên hiển thị | Quyền |
|---|---|---|
| `admin` | Quản trị viên | Thấy mọi homestay; có thêm mục **Người dùng** |
| `owner` | Chủ homestay | Chỉ thấy homestay được gán cho mình |

Một tài khoản có thể quản lý **nhiều homestay**, và một homestay có thể có **nhiều tài khoản** (ví dụ vợ chồng, lễ tân) — liên kết qua bảng `place_memberships`.

**Phạm vi truy cập:** chủ homestay chỉ thấy homestay được gán, cùng phòng, kênh OTA và đặt phòng của các homestay đó. Mở đường link tới dữ liệu của homestay khác → **404** (như thể không tồn tại), để không lộ thông tin của người khác. Bỏ gán homestay → mất quyền ngay ở lần tải trang tiếp theo.

## 5. Tạo tài khoản

Quản trị viên tạo tài khoản trong trang **Người dùng** (xem [mục 6e](#6e-người-dùng)). Không có trang đăng ký.

Tài khoản quản trị viên đầu tiên (khi database còn trống) tạo trong Rails console:

```ruby
User.create!(phone_number: "0905 111 222", name: "Trung", role: "admin", password: "mật-khẩu-tạm-đủ-dài")
```

**Dữ liệu mẫu trên máy dev:** `bin/rails db:seed` tạo 3 homestay có phòng, đặt phòng, kênh OTA (dữ liệu bịa) và 2 tài khoản, mật khẩu `password123`: `0900 000 001` (quản trị viên), `0900 000 002` (chủ homestay). Chạy lại bao nhiêu lần cũng được; đặt phòng được làm mới quanh ngày hôm nay.

## 6. Menu

| Mục | Trạng thái | Ai thấy |
|---|---|---|
| Tổng quan | Đã có: homestay của bạn, số phòng trống hôm nay, lỗi đồng bộ | Mọi người |
| Lịch phòng | Đã có: lịch dạng timeline, giữ chỗ / đặt phòng / huỷ (xem [mục 6c](#6c-lịch-phòng)) | Mọi người |
| Kênh OTA | Đã có: trạng thái đồng bộ của mọi phòng (xem [mục 6d](#6d-kênh-ota)) | Mọi người |
| Người dùng | Đã có: tạo tài khoản, gán homestay, link đặt mật khẩu (xem [mục 6e](#6e-người-dùng)) | Chỉ quản trị viên |


## 6b. Tổng quan và quản lý phòng

| Tổng quan | Trang homestay | Sửa phòng |
|---|---|---|
| ![Tổng quan](images/dashboard-phone.png) | ![Trang homestay](images/place-phone.png) | ![Sửa phòng](images/room-form-phone.png) |

**Tổng quan** — mỗi homestay một thẻ, bấm vào để mở trang homestay:
- **"Còn X/Y phòng hôm nay"**: X phòng trống / Y phòng đang mở. **"Hết phòng hôm nay"** khi không còn phòng trống. **"Chưa có phòng"** khi homestay chưa có phòng nào đang mở.
- **"Lỗi đồng bộ (n)"**: n kênh OTA có lần đồng bộ gần nhất bị lỗi (xem [[Calendar Feed|Calendar-Feed]]).

**Trang homestay** — danh sách phòng, mỗi phòng có:
- số khách tối đa và giá mỗi đêm (giá **chỉ hiện trong trang quản trị**, không lên hueni.me);
- **trạng thái hôm nay**:

| Trạng thái | Nghĩa |
|---|---|
| Đang có khách | Có đặt phòng **đã xác nhận** phủ hôm nay (ưu tiên nếu vừa có xác nhận vừa có giữ chỗ) |
| Giữ chỗ | Chỉ có **giữ chỗ** hôm nay |
| Trống | Không có đặt phòng nào hôm nay |
| Đã tắt | Phòng đang tắt |

- **công tắc Mở/Tắt**: tắt phòng → không tính vào "Phòng trống" trên hueni.me **ngay lập tức**. Không xoá phòng (để giữ lịch sử đặt phòng).
- nút **Sửa** và **+ Thêm phòng** mở trang form riêng; nút **Lịch** mở [Lịch phòng](#6c-lịch-phòng) của homestay.

**Nhập giá**: gõ kiểu Việt Nam đều được — `450000`, `450.000`, `450,000`, `450 000 ₫`. Gõ sai như `450k` hay `-100` sẽ báo lỗi **"Giá mỗi đêm không phải là số"** thay vì lưu sai. Để trống = chưa có giá.

Lỗi nhập liệu hiện bằng tiếng Việt, ví dụ **"Tên phòng không thể để trống"**.

## 6c. Lịch phòng

| Lịch phòng | Đặt phòng mới | Sửa đặt phòng |
|---|---|---|
| ![Lịch phòng](images/calendar-phone.png) | ![Đặt phòng mới](images/booking-new-phone.png) | ![Sửa đặt phòng](images/booking-edit-phone.png) |

Mở từ mục **Lịch phòng** trên menu (vào homestay đầu tiên theo tên) hoặc nút **Lịch** trên trang homestay. Ai quản lý nhiều homestay sẽ thấy ô chọn homestay ở đầu trang.

**Timeline:** mỗi hàng là một **phòng đang mở**, mỗi cột là một ngày; hiện **14 ngày**, bắt đầu từ hôm nay. Nút **‹ ›** lùi/tới 14 ngày, **Hôm nay** quay về hôm nay. Trên điện thoại vuốt ngang để xem thêm ngày — tên phòng luôn đứng yên bên trái.

Mỗi đặt phòng là một **thanh** kéo dài từ ngày nhận phòng tới **trước** ngày trả phòng (ngày trả phòng là phòng trống, khách khác nhận được):

| Thanh | Nghĩa | Bấm vào |
|---|---|---|
| Đỏ đậm | **Đã xác nhận** | Sửa / huỷ |
| Vàng, viền nét đứt | **Giữ chỗ** | Sửa / xác nhận / huỷ |
| Xám, ghi "Airbnb" / "Booking.com" | Đặt phòng từ OTA (đồng bộ iCal) | **Chỉ xem**, không sửa được |
| Viền đỏ, phòng có ⚠ | **Trùng lịch** | — |

Chữ trên thanh: tên khách → nếu trống thì ghi chú → nếu trống thì tên OTA. Đặt phòng **đã huỷ** không hiện trên lịch.

**Đặt phòng mới:** chạm vào **ô trống** của một phòng → form điền sẵn phòng và ngày nhận phòng (trả phòng = hôm sau); hoặc nút **+ Đặt phòng**. Chọn **Giữ chỗ** hoặc **Đã xác nhận**; tên khách, số điện thoại, ghi chú không bắt buộc.

**Sửa:** chạm vào thanh → form sửa. Nút **Gọi** gọi ngay số điện thoại của khách. Nút **Huỷ đặt phòng** (cuối trang, có hỏi lại) chuyển đặt phòng sang **đã huỷ** — không xoá, vẫn giữ làm lịch sử, phòng trống lại ngay.

**Không cho đặt trùng:** đặt phòng (giữ chỗ hoặc đã xác nhận) không được trùng ngày với đặt phòng khác **cùng phòng**, kể cả đặt phòng từ OTA → báo lỗi **"Phòng đã có người đặt trong khoảng ngày này"**.

**Trùng lịch với OTA:** đặt phòng từ Airbnb / Booking.com **không thể từ chối** (OTA đã bán đêm đó). Nếu khách OTA đặt trùng ngày với một đặt phòng nhập tay, cả hai thanh có **viền đỏ**, phòng có dấu **⚠**, và đầu trang báo ví dụ *"⚠ Limdim: Airbnb 02/10–06/10 trùng với “Anh Minh”"*. Chủ nhà xử lý bằng cách đổi ngày, đổi phòng (huỷ rồi đặt lại) hoặc huỷ đặt phòng nhập tay.

Mọi thay đổi (đặt, xác nhận, huỷ) cập nhật **"Phòng trống" trên hueni.me ngay lập tức**.

## 6d. Kênh OTA

| Kênh OTA (menu) | Sửa phòng → Kênh OTA |
|---|---|
| ![Kênh OTA](images/feeds-phone.png) | ![Kênh OTA trong trang Sửa phòng](images/room-feeds-phone.png) |

Kênh OTA là **link lịch iCal** của Airbnb / Booking.com cho từng phòng; hueni tự đồng bộ **mỗi giờ** (chi tiết: [[Calendar Feed|Calendar-Feed]]).

**Menu Kênh OTA** — mọi phòng, chia theo homestay; phòng có kênh **lỗi** đứng đầu. Mỗi phòng ghi từng kênh và lần đồng bộ gần nhất, nhãn **"n lỗi"** / **OK** / **"Chưa có kênh"**. Chạm vào phòng → trang Sửa phòng.

**Trang Sửa phòng → mục Kênh OTA** — mỗi kênh một thẻ:
- tên kênh và **tên miền** của link (`www.airbnb.com/…`). Phần còn lại của link **không bao giờ hiện**, vì chứa mã truy cập bí mật;
- **"Đã đồng bộ 5 phút trước"**, **"Lỗi 2 giờ trước"** (kèm nội dung lỗi và lần thành công cuối) hoặc **"Chưa đồng bộ"**;
- nút **↻ Đồng bộ ngay**: đồng bộ ngay và báo **"Đã đồng bộ."** hoặc **"Đồng bộ lỗi: …"**. Mỗi kênh **tối đa 1 lần / phút** → **"Vừa đồng bộ, thử lại sau 1 phút."**;
- nút **Xoá** (có hỏi lại): xoá kênh **và mọi đặt phòng lấy từ kênh đó**; phòng trống lại trên hueni.me ngay.

**Thêm kênh:** chọn kênh (Airbnb / Booking.com / iCal khác), dán link `.ics`, bấm **Thêm và đồng bộ** → hueni đồng bộ ngay để biết link dùng được không: **"Đã thêm và đồng bộ."** hoặc **"Đã thêm, nhưng đồng bộ lỗi: …"** (kênh vẫn được lưu, sửa link thì xoá rồi thêm lại). Từ chối: link không phải `http(s)`, trỏ vào mạng nội bộ, hoặc **đã thêm** cho phòng này → **"Link iCal không hợp lệ"** / **"Link iCal đã tồn tại"**.

## 6e. Người dùng

Chỉ **quản trị viên** thấy mục này (chủ homestay mở link → 404).

| Danh sách | Thêm người dùng | Link đặt mật khẩu | Chủ nhà mở link |
|---|---|---|---|
| ![Người dùng](images/users-phone.png) | ![Thêm người dùng](images/user-new-phone.png) | ![Link đặt mật khẩu](images/user-link-phone.png) | ![Đặt mật khẩu](images/password-setup-phone.png) |

**Danh sách:** tên, vai trò, số điện thoại và homestay của từng người. Chủ homestay chưa được gán homestay nào hiện **"Chưa gán homestay"** (màu cam) — họ đăng nhập được nhưng không thấy gì.

**Thêm người dùng:** nhập tên, **số điện thoại** (dùng để đăng nhập), vai trò, đánh dấu các homestay → **Tạo tài khoản**. Quản trị viên **không đặt mật khẩu** và không bao giờ biết mật khẩu của người khác. Thay vào đó:

1. hueni hiện một **link đặt mật khẩu** (`…/dat-mat-khau/…`) trong khung xanh, **chỉ một lần**. Chạm để chọn, sao chép, gửi qua **Zalo**.
2. Chủ nhà chạm vào link → trang **Đặt mật khẩu** (thấy tên và số điện thoại của mình) → nhập mật khẩu tự chọn hai lần (ít nhất 8 ký tự) → **Lưu mật khẩu** → **đăng nhập luôn**. Điện thoại sẽ hỏi lưu mật khẩu.
3. Lần sau đăng nhập bằng số điện thoại + mật khẩu đó. Thường chỉ cần một lần trên mỗi thiết bị — phiên đăng nhập không tự hết hạn.

**Link an toàn hơn gửi mật khẩu:** link chỉ dùng được **một lần** (đặt xong là hết hiệu lực) và **hết hạn sau 7 ngày**. Tin nhắn Zalo bị lộ sau đó cũng vô dụng. Link hết hạn / đã dùng → trang báo *"Link đã hết hạn hoặc đã được dùng"*, nhờ quản trị viên gửi link mới. Quên chép link → bấm **Tạo link đặt lại mật khẩu**.

**Sửa:** chạm vào một người để đổi tên, số điện thoại, vai trò, homestay. Quản trị viên **không đổi được vai trò của chính mình** (tránh tự khoá mình khỏi trang này).

**Tạo link đặt lại mật khẩu** (có hỏi lại) — dùng khi chủ nhà quên mật khẩu, mất điện thoại hoặc lộ mật khẩu: mật khẩu cũ và mọi link cũ **hết dùng được ngay**, người đó bị **đăng xuất khỏi mọi thiết bị**, và hueni hiện link mới như trên. Không có nút này cho tài khoản của chính bạn.

**Chưa có:** xoá tài khoản (tạm dùng console: `User.find_by!(phone_number: "0912345678").destroy`), người dùng tự đổi mật khẩu khi đang đăng nhập, gửi link tự động qua Zalo.

## 7. Lộ trình

| Issue | Nội dung |
|---|---|
| #17 | Đăng nhập, khung giao diện ✅ |
| #18 | Gán homestay cho tài khoản; chủ nhà chỉ thấy homestay của mình (ngoài phạm vi → 404) ✅ |
| #20 | Tổng quan: danh sách homestay, số phòng trống hôm nay, lỗi đồng bộ; quản lý phòng ✅ |
| #21 | Lịch phòng dạng timeline (phòng × ngày): giữ chỗ, xác nhận, huỷ; đánh dấu xung đột với OTA ✅ |
| #22 | Kênh OTA: thêm link iCal, xem lần đồng bộ, nút "Đồng bộ ngay" (xem [[Calendar Feed|Calendar-Feed]]) ✅ |
| #23 | Người dùng: tạo tài khoản, gán homestay, link đặt mật khẩu; đăng nhập bằng số điện thoại ✅ (sau khi merge) |
| sau này | Đăng nhập bằng Zalo (thay cho mật khẩu do quản trị viên tạo) |

## 8. Bảo mật

- **Mọi trang đều yêu cầu đăng nhập**, trừ trang đăng nhập, API công khai `/v1/vacancy` và `/up` (kiểm tra máy chủ).
- Cookie phiên được ký (không giả mạo được); đăng nhập luôn tạo phiên mới.
- Nút Đăng xuất gửi kèm mã chống giả mạo (CSRF).
- Khi triển khai (#8–#10) cần bật HTTPS cho cookie (`force_ssl`) và cấu hình để ứng dụng thấy đúng IP người dùng sau nginx, để giới hạn đăng nhập hoạt động theo từng người.

## 9. Chạy trên máy dev

```bash
bin/dev    # http://localhost:3000 — chạy server + tự build CSS khi sửa giao diện
```

Kiểm thử:

```bash
bin/rails test          # model + request
bin/rails test:system   # đăng nhập thật bằng Chrome (headless)
```
