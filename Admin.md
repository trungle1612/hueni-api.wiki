# Trang quản trị (Admin)

Trang quản trị là nơi **chủ homestay** và **nhân viên** đăng nhập để quản lý phòng, lịch đặt phòng và kênh OTA; **quản trị viên** quản lý tài khoản. Trang này dùng trên điện thoại là chính.

> Trạng thái: **mọi trang quản trị đã xong** — danh sách issue ở [mục 7](#7-lộ-trình). Đăng nhập bằng Zalo ([#97](https://github.com/trungle1612/hueni-api/issues/97)) đã chạy; tự liên kết theo số điện thoại ([#98](https://github.com/trungle1612/hueni-api/issues/98)) đã có, hoạt động khi Zalo duyệt quyền `phone`. Chủ homestay tự đăng ký ([#103](https://github.com/trungle1612/hueni-api/issues/103)) đã chạy.

Mã nguồn chính:
- [`app/controllers/concerns/authentication.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/concerns/authentication.rb) — kiểm tra đăng nhập cho mọi trang
- [`app/controllers/sessions_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/sessions_controller.rb) — đăng nhập / đăng xuất
- [`app/models/user.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/user.rb) — tài khoản, vai trò
- [`app/views/layouts/application.html.erb`](https://github.com/trungle1612/hueni-api/blob/main/app/views/layouts/application.html.erb) — khung giao diện (menu, thanh tab)
- [`app/helpers/application_helper.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/helpers/application_helper.rb) — danh sách mục menu
- [`app/controllers/admin/members_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/members_controller.rb) — thành viên của homestay
- [`app/controllers/admin/users_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/users_controller.rb) — người dùng
- [`app/controllers/zalo_sessions_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/zalo_sessions_controller.rb), [`config/initializers/omniauth.rb`](https://github.com/trungle1612/hueni-api/blob/main/config/initializers/omniauth.rb) — đăng nhập / liên kết Zalo
- [`app/controllers/password_setups_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/password_setups_controller.rb) — trang mở từ link (liên kết Zalo, hoặc đặt mật khẩu cho quản trị viên)
- [`app/controllers/admin/calendar_feeds_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/calendar_feeds_controller.rb) — kênh OTA
- [`app/controllers/admin/calendars_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/calendars_controller.rb), [`app/controllers/admin/bookings_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/bookings_controller.rb) — lịch phòng, đặt phòng
- [`app/controllers/admin/activities_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/activities_controller.rb), [`app/helpers/admin/activity_helper.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/helpers/admin/activity_helper.rb) — nhật ký hoạt động

## 1. Giao diện

| Đăng nhập (điện thoại) | Tổng quan (điện thoại) |
|---|---|
| ![Đăng nhập](images/login-phone.png) | ![Tổng quan trên điện thoại](images/admin-phone.png) |

**Máy tính:**

![Tổng quan trên máy tính](images/admin-desktop.png)

- **Điện thoại:** thanh trên cùng có chữ "hueni" và ảnh đại diện (chữ cái đầu của tên). Chạm vào ảnh đại diện → tên (quản trị viên thêm chữ "Quản trị viên"), nút **Đăng xuất**. Menu chính là **thanh tab dưới đáy**, giống app điện thoại.
- **Máy tính** (màn hình rộng ≥ 1024 px): **thanh bên trái** chứa menu; tên (và "Quản trị viên" nếu có) và nút Đăng xuất ở cuối thanh.
- Cả hai dùng chung **một danh sách menu**, nên luôn giống nhau.
- **Thêm vào màn hình chính** (#239): <img src="images/app-icon.png" width="48" align="right" alt="Biểu tượng hueni"> hueni có biểu tượng riêng (logo hueni) và tên **hueni**. Trên iPhone, Safari **không tự hiện** lời mời cài: mở trang trong **Safari** (không phải trình duyệt trong Zalo / Messenger) → **Chia sẻ** → **Thêm vào MH chính**. Chrome trên iPhone: nút Chia sẻ trên thanh địa chỉ → **Thêm vào MH chính**. Mở từ biểu tượng → toàn màn hình, không có thanh địa chỉ. Đã thêm từ trước khi đổi biểu tượng → xoá biểu tượng cũ rồi thêm lại.

Công nghệ: **Tailwind CSS 4 + daisyUI 5**, theme **autumn** (đỏ ấm). Không cần Node.js — daisyUI được lưu sẵn trong repo (`app/assets/tailwind/daisyui.mjs`). Trang quản trị **không** theo thiết kế của hueni.me.

## 2. Đăng nhập

| Trang đăng nhập | Liên kết Zalo từ link | Liên kết khi đang đăng nhập |
|---|---|---|
| ![Đăng nhập](images/login-phone.png) | ![Liên kết Zalo](images/zalo-link-phone.png) | ![Liên kết Zalo trên Tổng quan](images/link-zalo-phone.png) |

- **Chủ homestay và nhân viên chỉ đăng nhập bằng Zalo** (#97): nút xanh **Đăng nhập bằng Zalo** tại `/session/new` → đồng ý trên Zalo → vào **Hôm nay** của ứng dụng PMS (`/hom-nay`, xem [[PWA]]). Trang quản trị `/admin` vẫn mở được từ **Thêm → Mở trang quản lý**. Không có mật khẩu.
- **Quản trị viên** đăng nhập bằng **số điện thoại + mật khẩu**: bấm dòng nhỏ **"Quản trị viên đăng nhập bằng mật khẩu"** dưới nút Zalo để mở form. Quản trị viên cũng có thể liên kết Zalo (từ trang của mình trong Người dùng).
- Chủ nhà / nhân viên nhập đúng số và mật khẩu vẫn **bị từ chối** với cùng thông báo **"Số điện thoại hoặc mật khẩu không đúng."** (không để lộ tài khoản là quản trị viên hay không).
- **Chủ homestay tự đăng ký** (#103): nút viền **Đăng ký làm chủ homestay bằng Zalo** dưới dòng *"Chưa có tài khoản?"* — cùng luồng Zalo. Zalo chưa liên kết với tài khoản nào (kể cả bấm nút xanh) → trang **Đăng ký làm chủ homestay** (`/dang-ky`), xem [Yêu cầu đăng ký](#yêu-cầu-đăng-ký). Người đã có tài khoản bấm nút đăng ký → đăng nhập luôn, kèm *"Bạn đã có tài khoản."* Zalo đăng nhập **không bao giờ tự tạo tài khoản**: quản trị viên gọi xác nhận rồi mới duyệt.
- Nhân viên **không đăng ký**: chủ homestay thêm họ ở mục **Thành viên**.
- **Tự liên kết theo số điện thoại** (#98, khi app Zalo được duyệt quyền `phone`): lần đầu bấm **Đăng nhập bằng Zalo**, nếu số điện thoại của tài khoản Zalo trùng số của một chủ nhà / nhân viên **chưa liên kết Zalo** → hueni liên kết và đăng nhập luôn, không cần link. Không áp dụng cho quản trị viên; Zalo dùng số khác thì vẫn dùng link bên dưới.
- **Liên kết Zalo** bằng tay:
  1. Mở **link liên kết** quản trị viên / chủ nhà gửi qua Zalo → trang **Liên kết Zalo** → bấm **Liên kết Zalo** → đăng nhập luôn, vào **Hôm nay**. Link dùng một lần.
  2. Đang đăng nhập (ví dụ đã đăng nhập bằng mật khẩu trước #97): **Tổng quan** có khung cam **Liên kết Zalo** cho tới khi liên kết xong.
- Một tài khoản Zalo chỉ liên kết được với **một** người dùng; dùng Zalo đã liên kết với người khác → *"Tài khoản Zalo này đã liên kết với người dùng khác."*
- Số điện thoại gõ kiểu nào cũng được: `0912345678`, `0912 345 678`, `0912.345.678`, `+84 912 345 678` đều là cùng một số. hueni lưu dạng **10 chữ số bắt đầu bằng 0** (chỉ nhận số Việt Nam).
- **Chống dò:** tối đa **10 lần thử trong 3 phút** cho mỗi địa chỉ IP, ở đăng nhập mật khẩu, đăng nhập Zalo và trang **đặt mật khẩu** từ link; vượt quá → "Thử lại sau ít phút."
- Mở một trang quản trị khi chưa đăng nhập → chuyển tới trang đăng nhập; đăng nhập xong sẽ **quay lại đúng trang vừa mở**.
- Mở **api.hueni.me** (trang `/`, #241) → hiện ngay trang đăng nhập, không qua trang trắng; đã đăng nhập → chủ / nhân viên vào **Hôm nay** (`/hom-nay`), quản trị viên vào **Tổng quan** (`/admin`). Trang này giữ thẻ xác minh tên miền của Zalo (`zalo-platform-site-verification`), đừng bỏ.
- Mật khẩu (quản trị viên) tối thiểu **8 ký tự**, lưu dạng mã hoá (bcrypt) — không ai đọc được mật khẩu gốc.

**Đổi Zalo, mất điện thoại, quên mật khẩu:** nhờ quản trị viên (mục 6e) hoặc chủ homestay (mục 6f) bấm **Tạo link liên kết Zalo** (quản trị viên: **Tạo link đặt lại mật khẩu**) và gửi link mới.

**Sau khi triển khai #97:** chủ nhà / nhân viên **đang đăng nhập** liên kết Zalo từ khung trên Tổng quan; ai đã đăng xuất cần link mới.

## 3. Phiên đăng nhập

- Mỗi lần đăng nhập trên một thiết bị tạo **một phiên** (bảng `sessions`: thiết bị, IP).
- Phiên **không tự hết hạn** — chủ nhà mở điện thoại là dùng được ngay, không phải đăng nhập lại.
- **Đăng xuất** chỉ kết thúc phiên của **thiết bị đang dùng**; các thiết bị khác vẫn đăng nhập.
- Xoá tài khoản → mọi phiên của tài khoản đó mất hiệu lực ngay.
- Mất điện thoại: quản trị viên hoặc chủ homestay bấm **Tạo link liên kết Zalo** cho tài khoản đó → mọi thiết bị bị đăng xuất, liên kết Zalo cũ và mật khẩu cũ hết dùng được.

## 4. Vai trò

**Tài khoản** có một trong hai vai trò:

| Vai trò tài khoản | Tên hiển thị | Quyền |
|---|---|---|
| `admin` | Quản trị viên | Quản lý **tài khoản**: có thêm mục **Người dùng** và **Đồng bộ** (lịch sử đồng bộ iCal, [mục 6j](#6j-lịch-sử-đồng-bộ)) (tạo tài khoản, gán người vào **mọi** homestay). **Không** xem hay sửa dữ liệu bên trong homestay (phòng, giá, lịch, đặt phòng, khách, kênh OTA, báo cáo, hoạt động, thành viên) — trừ homestay mình là **thành viên**, theo vai trò ở đó. Tổng quan có danh sách **mọi homestay**: tên, thành viên, số kênh OTA lỗi (xem [mục 6b](#6b-tổng-quan-và-quản-lý-phòng)) |
| `user` | Thành viên | Chỉ thấy homestay mình là thành viên; quyền tuỳ **vai trò tại từng homestay** |

> **Quản trị viên muốn giúp chủ nhà** (thiết lập phòng, sửa nhầm): vào **Người dùng** → sửa tài khoản của mình → chọn **Chủ** hoặc **Nhân viên** ở homestay đó. Chủ nhà thấy quản trị viên trong danh sách **Thành viên**; mọi thay đổi ghi vào **Hoạt động**. Xong việc thì bỏ vai trò đó.

**Tại mỗi homestay**, một thành viên là **Chủ** hoặc **Nhân viên** (bảng `place_memberships`). Một người có thể là chủ ở homestay này và nhân viên ở homestay khác; một homestay có thể có nhiều chủ và nhiều nhân viên.

| | Chủ | Nhân viên |
|---|---|---|
| Tổng quan, Lịch phòng | ✅ | ✅ |
| Đặt / sửa / huỷ đặt phòng, xem SĐT và ghi chú của khách | ✅ | ✅ |
| Lễ tân: Check-in / Check-out, Không đến, Đổi phòng, Đã khai báo, Dọn xong, Bảo trì | ✅ | ✅ |
| **Hoàn tác** Check-in / Check-out (trong ngày) | ✅ | ❌ |
| Phòng (menu **Phòng**): thêm, sửa, giá, nhận khách / tạm ngưng | ✅ | ❌ không có mục Phòng, **không thấy giá** |
| Kênh OTA: thêm, xoá | ✅ | ❌ |
| Kênh OTA: **Đồng bộ ngay** | ✅ | ✅ (trong trang Kênh OTA) |
| Thành viên: thêm, đổi vai trò, xoá, link liên kết Zalo | ✅ | ❌ |
| Hoạt động, Lịch sử (ai đổi gì) | ✅ | ❌ |
| Báo cáo (doanh thu, công nợ, xuất CSV) | ✅ | ❌ không thấy mục trong menu; có quyền **Xem báo cáo** thì mở được bằng link |
| Giảm giá (tối đa 10%) | ✅ (tối đa tiền phòng) | ✅ khi có quyền **Giảm giá** (bật sẵn) |
| Hoàn tiền, huỷ kèm hoàn tiền | ✅ | ✅ khi có quyền **Hoàn tiền không cần duyệt** |

Vai trò hiện bằng nhãn **"Chủ"** / **"Nhân viên"** trên thẻ homestay ở Tổng quan và cạnh tên homestay.

**Quyền thêm và khoá** (#168, đặt trong Zalo Mini App → Nhân viên): chủ bật cho từng nhân viên *Giảm giá*, *Hoàn tiền không cần duyệt*, *Xem báo cáo*. Nhân viên **bị khoá** mất quyền vào homestay đó (cả trang quản trị) và bị đăng xuất mọi nơi. Thêm / đổi quyền / khoá thành viên được ghi vào **Hoạt động**.

**Phạm vi truy cập:**
- Mở link tới homestay **mình không thuộc về** (hoặc dữ liệu đã bị xoá) → trang **"Không tìm thấy"** (404, như thể không tồn tại), để không lộ thông tin của người khác.
- Nhân viên mở trang chỉ dành cho chủ (ví dụ link cũ tới trang Sửa phòng) → trang **"Bạn không có quyền"** (403).
- Bỏ gán homestay → mất quyền ngay ở lần tải trang tiếp theo.
- Mỗi homestay luôn có **ít nhất một chủ**: không thể xoá hay hạ vai trò người chủ cuối cùng → **"Homestay cần ít nhất một chủ."**

| Nhân viên xem trang homestay | Nhân viên mở trang của chủ |
|---|---|
| ![Trang homestay của nhân viên](images/place-staff-phone.png) | ![Bạn không có quyền](images/forbidden-phone.png) |

## 5. Tạo tài khoản

Quản trị viên tạo tài khoản trong trang **Người dùng** (xem [mục 6e](#6e-người-dùng)); chủ homestay thêm người ở mục **Thành viên** (mục 6f). Chủ homestay mới cũng có thể **tự đăng ký bằng Zalo**, quản trị viên duyệt sau khi gọi xác nhận ([Yêu cầu đăng ký](#yêu-cầu-đăng-ký)).

Tài khoản quản trị viên đầu tiên (khi database còn trống) tạo trong Rails console:

```ruby
User.create!(phone_number: "0905 111 222", name: "Trung", role: "admin", password: "mật-khẩu-tạm-đủ-dài")
```

**Dữ liệu mẫu trên máy dev:** `bin/rails db:seed` tạo 3 homestay có phòng, đặt phòng, kênh OTA (dữ liệu bịa) và 3 tài khoản: `0900 000 001` / `password123` (quản trị viên, không là thành viên homestay nào), Chị Hoa (chủ 3 homestay) và Em Hằng (nhân viên ở homestay đầu tiên). Trên máy dev **không cần app Zalo thật**: cạnh nút Zalo có ô chọn "Zalo của Chị Hoa / Em Hằng / Zalo mới (chưa liên kết)". Chạy lại bao nhiêu lần cũng được; đặt phòng được làm mới quanh ngày hôm nay.

## 6a. Menu

| Mục | Trạng thái | Ai thấy |
|---|---|---|
| Tổng quan | Đã có: **Hôm nay / Ngày mai** (chờ đi, cần dọn, chờ đến, đang ở), **Cần xử lý**, bảng phòng của từng homestay, số phòng trống hôm nay, lỗi đồng bộ | Mọi người |
| Lịch phòng | Đã có: lịch dạng timeline, đặt phòng / huỷ / khôi phục, thanh toán, Chưa cọc / Đã cọc (xem [mục 6c](#6c-lịch-phòng)) | Mọi người |
| Kênh OTA | Đã có: trạng thái đồng bộ của mọi phòng (xem [mục 6d](#6d-kênh-ota)) | Mọi người |
| Phòng | Đã có: danh sách phòng của mọi homestay mình là chủ, thêm / sửa phòng, kênh OTA (xem [mục 6b](#6b-tổng-quan-và-quản-lý-phòng)) | Chủ (ít nhất một homestay) |
| Báo cáo | Đã có: 7 ngày / theo tháng, doanh thu, phòng có khách, giá trung bình, còn phải thu, công nợ, theo nguồn đặt + thực nhận, lượt khách đến, xuất CSV; tháng đang chạy tính đến hôm nay + đã đặt trước (xem [mục 6i](#6i-báo-cáo)) | Chủ (ít nhất một homestay) |
| Người dùng | Đã có: tạo tài khoản, gán homestay, link liên kết Zalo / đặt mật khẩu (xem [mục 6e](#6e-người-dùng)) | Chỉ quản trị viên |
| Đồng bộ | Đã có: lịch sử từng lần đồng bộ iCal (xem [mục 6j](#6j-lịch-sử-đồng-bộ)) | Chỉ quản trị viên |
| Mã mời | Đã có: tạo mã mời cho mọi homestay (vai trò, số lần, số ngày), thu hồi (xem [Mã mời](#mã-mời)) | Chỉ quản trị viên |


## 6b. Tổng quan và quản lý phòng

| Tổng quan | Trang homestay | Phòng | Sửa phòng |
|---|---|---|---|
| ![Tổng quan](images/today-phone.png) | ![Trang homestay](images/place-phone.png) | ![Phòng](images/rooms-phone.png) | ![Sửa phòng](images/room-form-phone.png) |

**Tổng quan** — trên cùng là nút chuyển **Hôm nay / Ngày mai** (#142), rồi 4 ô đếm: **Chờ đến · Chờ đi · Đang ở** (*1/2* = 1 trong 2 phòng đang nhận khách) **· Cần dọn** (mờ khi bằng 0), khung **Cần xử lý** và khối **Hôm nay** (xem [mục 6g](#6g-hôm-nay-nhận--trả-phòng-dọn-phòng)). Bên dưới, mỗi homestay một thẻ; bấm tên homestay để mở trang homestay. Nhãn **Chủ / Nhân viên** chỉ hiện khi bạn thuộc từ 2 homestay.

**Quản trị viên** còn có danh sách **Homestay** cuối trang: **mọi** homestay với tên, thành viên (Chủ / Nhân viên) và **"Kênh OTA lỗi: N"** nếu đồng bộ đang lỗi — để biết cần gọi ai. Không có số phòng trống, giá hay khách; tên chỉ bấm được ở homestay mình là thành viên.

| Tổng quan của quản trị viên |
|---|
| ![Quản trị viên: danh sách homestay](images/admin-accounts-phone.png) |

Các thẻ homestay:
- **"Còn X/Y phòng hôm nay"**: X phòng trống / Y phòng đang mở. **"Hết phòng hôm nay"** khi không còn phòng trống. **"Chưa có phòng"** khi homestay chưa có phòng nào đang mở.
- **"Lỗi đồng bộ (n)"**: n kênh OTA có lần đồng bộ gần nhất bị lỗi; bấm để mở **Kênh OTA** (xem [[Calendar Feed|Calendar-Feed]]).
- **Bảng phòng**: mỗi phòng một ô, **tô màu** theo trạng thái hôm nay (xanh lá Trống, xanh dương Đang có khách, đỏ Chờ khách, xám đậm Bảo trì, xám Tạm ngưng) (bảng bên dưới), kèm tên khách và ngày trả phòng, hoặc "Khách tới: dd/mm" nếu phòng trống. Ô có nhãn **Chưa dọn** khi phòng cần dọn. Bấm ô → trang homestay, cuộn tới phòng đó. Quản trị viên chỉ thấy bảng phòng của homestay mình là thành viên.

**Trang homestay** là bảng việc hằng ngày — trên cùng là nhãn **Còn X/Y phòng hôm nay** và **Lỗi đồng bộ (n)** (bấm → Kênh OTA), rồi các nút **Lịch · Hoạt động · Phòng** (Hoạt động và Phòng chỉ chủ thấy). Bên dưới là danh sách phòng: phòng nhận khách trước, phòng tạm ngưng cuối danh sách (mờ). Mỗi thẻ phòng bắt đầu bằng **dải màu theo trạng thái** (cùng màu với ô phòng ở Tổng quan) và có:
- **trạng thái hôm nay** (dùng chung cho bảng phòng ở Tổng quan):

| Trạng thái | Nghĩa |
|---|---|
| Trả hôm nay | Khách **đã nhận phòng** và hôm nay (hoặc đã quá) ngày trả phòng |
| Đang có khách | Khách **đã nhận phòng** (đã bấm Check-in) |
| Chờ khách | Có đặt phòng phủ hôm nay nhưng khách **chưa nhận phòng** (thêm "Trễ N ngày" nếu đã qua ngày nhận phòng) |
| Bảo trì | Phòng đang **bảo trì** tới ngày dự kiến xong (#121) |
| Trống | Không có ai ở / đặt hôm nay (kể cả khách đã trả phòng sớm) |
| Tạm ngưng | Phòng đang tạm ngưng |

> **Lưu ý:** trước #47, "Đang có khách" nghĩa là có đặt phòng đã xác nhận. Giờ phải **bấm Check-in** thì phòng mới thành "Đang có khách" — kể cả khách Airbnb / Booking.com.

- **theo tầng** (#138): khi có phòng ghi tầng, các thẻ xếp dưới tiêu đề *Tầng 1*, *Tầng 2*…, phòng chưa ghi tầng ở cuối (*Chưa ghi tầng*);
- khách hiện tại (tên · số khách, nút 📞 gọi), ngày ở và **"Tiếp theo: …"** cho đặt phòng kế tiếp;
- nhãn **Trễ N ngày** / **Chưa dọn** và các nút **Dọn xong / Không đến / Check-in / Check-out** ngay trên thẻ phòng (nhân viên cũng dùng được).
- **Báo bảo trì…** (#121, chủ và nhân viên; ẩn khi phòng đang có khách): nhập **Lý do** (ví dụ hỏng máy lạnh) và **Dự kiến xong** (từ hôm nay) → **Bảo trì**. Phòng bị **khoá từ hôm nay tới hết ngày dự kiến xong**: không còn là phòng trống trên hueni.me, không đặt mới / đổi ngày / khôi phục đặt phòng vào những đêm đó (báo *"Phòng bảo trì đến 03/10 (Hỏng máy lạnh). Chọn ngày từ 04/10 hoặc phòng khác."*), không Check-in hay đổi phòng sang được. Đặt phòng đã có từ trước vẫn giữ, lịch báo **trùng** để chủ đổi phòng / đổi ngày / huỷ. Thẻ phòng ghi *"Bảo trì đến 03/10 · Hỏng máy lạnh"* và nút **Xong bảo trì** (phòng sẵn sàng ngay). Qua ngày dự kiến xong mà chưa bấm, 00:05 hôm sau phòng tự chuyển sang **Chưa dọn**. Ghi vào Hoạt động: **Bảo trì**, **Xong bảo trì**, **Hết hạn bảo trì, cần dọn**.

| Báo bảo trì | Đang bảo trì | Lịch phòng |
|---|---|---|
| ![Báo bảo trì](images/maintenance-form-phone.png) | ![Đang bảo trì](images/place-maintenance-phone.png) | ![Lịch: bảo trì](images/calendar-maintenance-phone.png) |

Trang homestay **không** có giá, số khách tối đa hay nút sửa phòng nữa (#109): thiết lập phòng nằm ở mục **Phòng**.

**Phòng** (menu, chỉ chủ) — mỗi homestay mình là chủ một khối, có nút **+ Thêm phòng**. Mỗi phòng một dòng: **Phòng {tên}**, loại phòng · tầng (nếu có, #138), nhãn **Nhận khách** (xanh) / **Bảo trì đến dd/mm** (xám) / **Tạm ngưng** (vàng), số khách tối đa · giá mỗi đêm và giá **T6–T7** nếu có (giá **chỉ hiện trong trang quản trị**, không lên hueni.me) · số kênh OTA, nhãn **Lỗi đồng bộ** nếu có kênh lỗi, và nút **Sửa**. Phòng tạm ngưng xếp cuối. Lưu phòng xong quay về danh sách này.

| Thêm phòng | Báo lỗi | Sau khi thêm |
|---|---|---|
| ![Thêm phòng](images/room-new-phone.png) | ![Thêm phòng: lỗi](images/room-new-errors-phone.png) | ![Sau khi thêm: Kênh OTA](images/room-added-phone.png) |

**Thêm phòng** — **Tên phòng** (ví dụ 101, Sen, Gia đình; không cần ghi chữ "Phòng", hueni tự thêm), **Số khách tối đa** (sẵn 2, tính cả trẻ em), **Tầng** và **Loại phòng** (#138, không bắt buộc; ô Tầng gợi ý các tầng đã có; Loại phòng chọn trong danh sách cố định: Phòng đơn, Phòng đôi, Phòng gia đình, Dorm, Studio, Villa, hoặc *Chưa chọn*), **Tiện nghi** (Máy lạnh, Cửa sổ, Ban công, Bồn tắm, Bếp nhỏ, Bàn làm việc; hiện trên trang sửa đặt phòng cạnh loại phòng), **Ghi chú nội bộ** (chỉ chủ thấy, không lên hueni.me), **Giá mỗi đêm** và **Thứ 6, thứ 7** (cả hai không bắt buộc; để trống giá T6–T7 = như ngày thường). Phòng mới luôn **Nhận khách**, hiện trên hueni.me ngay sau khi lưu. Bấm **Thêm phòng** → mở trang của phòng đó, cuộn tới **Kênh OTA** với lời nhắc *"Đã thêm Phòng X. Phòng này có trên Airbnb / Booking.com? Dán link lịch bên dưới…"*. **Huỷ** quay về **Phòng**.

| Tầng, loại, tiện nghi | Trang homestay theo tầng |
|---|---|
| ![Sửa phòng: tầng, loại, tiện nghi](images/room-form-fields-phone.png) | ![Theo tầng](images/place-floors-phone.png) |

**Báo lỗi** — lỗi hiện **ngay dưới ô** sai (viền đỏ), con trỏ nhảy tới ô sai đầu tiên; ô giá giữ nguyên chữ đã gõ để sửa.

**Sửa phòng** — tiêu đề là **Phòng {tên}**, trên đó ghi homestay; nút ‹ quay về **Phòng**. Thứ tự: **Thông tin phòng** (tên, số khách tối đa, giá, trạng thái trên hueni.me) → **Kênh OTA** ([mục 6d](#6d-kênh-ota)) → **Lịch sử** (5 thay đổi gần nhất).
- **Trạng thái**: chọn **Nhận đặt phòng mới** (hiện là phòng trống trên hueni.me khi chưa có khách), **Bảo trì** (đang sửa chữa: hiện thêm ô **Lý do** và **Dự kiến xong**, giống *Báo bảo trì…* trên trang homestay) hoặc **Tạm ngưng** (không cho thuê một thời gian dài: không hiện trên hueni.me và lịch phòng). Có hiệu lực **ngay** khi bấm Lưu. Chọn Nhận khách / Tạm ngưng khi đang Bảo trì = xong bảo trì. Không còn công tắc bấm một chạm trên thẻ phòng.

  ![Sửa phòng: Bảo trì](images/room-form-maintenance.png) ![Phòng: nhãn Bảo trì](images/rooms-maintenance.png)
- **Số khách tối đa** hạ thấp hơn số khách của đặt phòng sắp tới vẫn **lưu**, thông báo nêu từng đặt phòng đó (*"Đặt phòng 01/10–03/10 có 4 khách, nhiều hơn tối đa 2."*) để chủ đổi phòng hoặc liên hệ khách (#122).
- **Xoá phòng** (cuối trang, #122): chỉ xoá được phòng **chưa từng có đặt phòng** (thêm nhầm) — bấm **Xoá Phòng …**, xác nhận, phòng và kênh OTA của phòng bị xoá, ghi **Xoá phòng** vào Hoạt động. Còn đặt phòng sắp tới → liệt kê (khách · ngày, bấm mở) và nhắc đổi phòng / huỷ trước, hoặc Tạm ngưng. Chỉ có đặt phòng cũ → không xoá, để giữ lịch sử và Báo cáo; đang sửa chữa thì chọn Bảo trì, không cho thuê nữa thì chọn Tạm ngưng.

  ![Còn đặt phòng sắp tới](images/room-delete-blocked-phone.png) ![Xoá phòng](images/room-delete-phone.png) ![Cảnh báo số khách](images/room-capacity-warning-phone.png)
- **Đổi giá chỉ áp dụng cho đặt phòng mới** (#120): mỗi đặt phòng giữ giá lúc tạo. Lưu giá mới xong, lời nhắc ghi *"N đặt phòng sắp tới giữ giá cũ."*; giá T6–T7 thấp hơn ngày thường thì nhắc kiểm tra lại (vẫn lưu).

**Nhập giá**: ô giá hiện sẵn dạng `450.000`; gõ kiểu Việt Nam đều được — `450000`, `450.000`, `450,000`, `450 000 ₫`, `450k`, `450 nghìn`, `1,2tr`, `1.5 triệu`. Gõ sai như `450kk` hay `-100` sẽ báo lỗi **"Giá mỗi đêm không phải là số"** thay vì lưu sai. Để trống = chưa có giá. Ô **Thứ 6, thứ 7** nhập giống vậy: đêm thứ 6 và thứ 7 tính giá này.

Lỗi nhập liệu hiện bằng tiếng Việt, ví dụ **"Tên phòng không thể để trống"**.

## 6c. Lịch phòng

| Lịch phòng | Đặt phòng mới | Sửa đặt phòng |
|---|---|---|
| ![Lịch phòng](images/calendar-phone.png) | ![Đặt phòng mới](images/booking-new-phone.png) | ![Sửa đặt phòng](images/booking-edit-phone.png) |

Mở từ mục **Lịch phòng** trên menu (vào homestay đầu tiên theo tên) hoặc nút **Lịch** trên trang homestay. Ai quản lý nhiều homestay sẽ thấy ô chọn homestay ở đầu trang. Homestay có loại phòng thì có thêm ô **Mọi loại phòng / Phòng đôi / …** để chỉ xem phòng thuộc loại đó (#138; giữ khi chuyển tuần).

**Timeline:** mỗi hàng là một **phòng đang mở**, mỗi cột là một ngày; hiện **14 ngày**, bắt đầu từ hôm nay. Nút **‹ ›** lùi/tới 14 ngày, **Hôm nay** quay về hôm nay. Trên điện thoại vuốt ngang để xem thêm ngày — tên phòng luôn đứng yên bên trái.

Mỗi đặt phòng là một **thanh** kéo dài từ ngày nhận phòng tới **trước** ngày trả phòng (ngày trả phòng là phòng trống, khách khác nhận được):

| Thanh | Nghĩa | Bấm vào |
|---|---|---|
| Đỏ đậm | **Đã cọc** — đặt phòng trực tiếp đã thu tiền (cọc hoặc thanh toán), hoặc khách đã nhận phòng | Sửa / huỷ |
| Vàng, **!** trước tên | **Chưa cọc** — đặt phòng trực tiếp chưa nhận phòng, chưa thu đồng nào (giống app Zalo) | Sửa (Ghi nhận thanh toán) / huỷ |
| Xám, ghi "Airbnb" / "Booking.com" | Đặt phòng từ OTA (đồng bộ iCal) | **Chỉ xem**, không sửa được |
| Đỏ nhạt, có **✓** trước tên | **Đã trả phòng** — khách đã đi; các đêm từ ngày trả phòng trở đi đã trống, đặt khách khác được | **Chỉ xem**, không sửa được |
| Đỏ nhạt viền đỏ, ghi "… · quá hạn" | **Quá hạn chưa trả phòng** — khách đã qua ngày trả mà chưa Check-out; thanh kéo dài tới hôm nay vì phòng vẫn có khách | Sửa / Check-out |
| Viền đỏ, phòng có ⚠ | **Trùng lịch** (với OTA, hoặc nằm trong ngày **bảo trì**) | — |
| Ô sọc xám, dưới tên phòng ghi **Bảo trì** | Phòng đang **bảo trì**: không bấm để đặt được | — |

Khách **trả phòng hôm nay** mà chưa Check-out không có thanh ở cột hôm nay (đêm nay vẫn đặt khách mới được); dưới tên phòng có dòng **"Trả: Anh Nam"**.

| Quá hạn và trả hôm nay |
|---|
| ![Lịch: quá hạn, trả hôm nay](images/calendar-overdue-phone.png) |

Chữ trên thanh: tên khách → nếu trống thì ghi chú → nếu trống thì tên OTA. Đặt phòng **đã huỷ** không hiện trên lịch.

**Đặt phòng mới:** chạm vào **ô trống** của một phòng → form điền sẵn phòng và ngày nhận phòng (trả phòng = hôm sau); hoặc nút **+ Đặt phòng** → chọn sẵn **phòng đầu tiên còn trống** đêm đó (homestay chỉ có 1 phòng đang nhận khách thì hiện tên phòng, không cần chọn). Danh sách phòng ghi số khách tối đa, ví dụ *"Limdim · tối đa 4 khách"*.

Thứ tự: **Phòng → Nhận / Trả phòng → dòng kiểm tra → Tên khách → Số điện thoại → Số khách (tối đa N) → Giá mỗi đêm (chỉ chủ) · Đã cọc → Ghi chú**. **Giá mỗi đêm** (#120) chỉ chủ thấy: để trống thì lấy giá phòng lúc lưu (cả giá thứ 6, thứ 7 của phòng); nhập giá thì mọi đêm theo giá đó. Sửa đặt phòng thì hiện giá đã chốt, có thêm ô **Thứ 6, thứ 7** — đổi giá phòng sau đó không làm đổi giá này, đổi phòng cũng giữ giá. Nhân viên không thấy và không gửi được giá. **Đã cọc** (chỉ khi tạo mới): số tiền khách đã cọc và hình thức (Tiền mặt / Chuyển khoản / Thẻ), chủ và nhân viên đều nhập được, để trống = chưa cọc; lưu thành khoản thu đầu tiên trong **Thanh toán** (#139), không lớn hơn tiền phòng. Sau đó thu thêm ở **Ghi nhận thanh toán**. Chỉ phòng và ngày là bắt buộc. **Số điện thoại** (nếu nhập) phải gọi được: chỉ số, dấu cách và `+ - . ( )`, 8–15 chữ số — số nước ngoài như `+82 10-1234-5678` vẫn được; gõ sai như `09o5…` báo **"Số điện thoại không hợp lệ: cần 8–15 chữ số"** ngay dưới ô. Tên khách tối đa 100 ký tự. **Không còn Giữ chỗ** (#127, giống app Zalo): mọi đặt phòng là đặt chắc chắn; tiền cọc xem ở **Đã cọc**. Bấm **Đặt phòng** để lưu, **Huỷ** quay về lịch.

**Dòng kiểm tra** ngay dưới ngày, cập nhật **mỗi khi đổi phòng hoặc ngày, trước khi lưu**:
- **"✓ Garden còn trống · 2 đêm (01/10–03/10)"** — đặt được;
- lỗi trùng lịch (như bên dưới), kèm **"Phòng khác còn trống: …"** để chọn phòng khác;
- **"Ngày trả phòng phải sau ngày nhận phòng (ít nhất 1 đêm)"**. Đổi ngày nhận phòng tới / qua ngày trả phòng thì ngày trả phòng tự dời sang hôm sau.

Trang **Sửa đặt phòng** dùng cùng form: dòng kiểm tra ghi **"✓ Không trùng lịch · N đêm"** (không tính chính đặt phòng này). Số khách quá giới hạn báo **ngay dưới ô Số khách**.

| Trùng lịch, trước khi lưu |
|---|
| ![Đặt phòng: trùng lịch](images/booking-new-taken-phone.png) |

**Mã đặt phòng** (#124): mỗi đặt phòng có mã **DP-0001**, đánh số riêng cho từng homestay theo thứ tự tạo (cả đặt phòng nhập tay và từ Airbnb / Booking.com; đặt phòng cũ được đánh số theo ngày tạo). Mã hiện ở tiêu đề trang sửa (*Sửa đặt phòng DP-0142*), khi giữ / rê chuột trên thanh lịch, và trong Hôm nay (*DP-0142 · Phòng Garden · 01/10–03/10*). Đổi phòng vẫn giữ mã. Mã không lên hueni.me.

  ![Mã trong Hôm nay](images/today-booking-code-phone.png) ![Mã trên trang sửa](images/booking-code-phone.png)

**Sửa:** chạm vào thanh → form sửa. Đầu trang có khối nhận/trả phòng: **Check-in** khi khách đến (hoặc **Nhận phòng sớm** trước ngày đến, xem [mục 6g](#6g-hôm-nay-nhận--trả-phòng-dọn-phòng)), **Check-out** khi khách đi (kể cả trả phòng sớm), hoặc giờ đã nhận / trả phòng. Nút **Gọi** gọi ngay số điện thoại của khách. Nút **Huỷ đặt phòng** (cuối trang; ẩn khi khách đã nhận phòng) mở khung **Lý do huỷ** (#123): chọn **Khách huỷ**, **Không đến**, **Đặt nhầm** hoặc **Khác** (hiện ô để gõ lý do), rồi bấm **Xác nhận huỷ**. Bắt buộc có lý do; chưa chọn thì báo *"Lý do huỷ không thể để trống"*. Đặt phòng chuyển sang **đã huỷ**: không xoá, vẫn giữ làm lịch sử, phòng trống lại ngay. Đặt phòng đã huỷ ghi *"Đã huỷ · lý do"* và có nút **Khôi phục đặt phòng** (nếu phòng vẫn trống những đêm đó; khôi phục thì bỏ lý do). Đã thu tiền thì khung huỷ hỏi thêm **Tiền cọc X**: **Giữ lại tiền cọc** (mặc định) hoặc, chỉ chủ, **Hoàn cọc · Tiền mặt / Chuyển khoản / Thẻ** (hoàn toàn bộ số đã thu, báo *"Đã huỷ đặt phòng. Đã hoàn X."*). Nhân viên chỉ giữ lại được: *"Chỉ chủ cơ sở hoàn cọc được."*

  ![Lý do huỷ](images/booking-cancel-phone.png) ![Đã huỷ](images/booking-cancelled-phone.png)

| Đặt phòng đã huỷ |
|---|
| ![Khôi phục đặt phòng](images/booking-cancelled-phone.png) |

### Thanh toán (#139)

| Thanh toán | Ghi nhận · Chuyển khoản | Huỷ: giữ / hoàn cọc | Tài khoản chuyển khoản |
|---|---|---|---|
| ![Thanh toán](images/payments-phone.png) | ![Ghi nhận thanh toán](images/payment-sheet-phone.png) | ![Hoàn cọc](images/cancel-refund-phone.png) | ![Tài khoản](images/bank-account-phone.png) |

Trang **Sửa đặt phòng** có khối **Thanh toán** ngay dưới khối nhận / trả phòng:
- **Tiền phòng**: chủ thấy từng dòng *2 đêm × 450.000 ₫*, *1 đêm T6–T7 × 550.000 ₫*; nhân viên chỉ thấy tổng **Tiền phòng** (cần biết để thu tiền, không thấy giá mỗi đêm). Chưa có giá → *"Chưa có giá phòng"*.
- Các khoản đã thu / hoàn: *Cọc · Tiền mặt · 22/10 · Chị Lan −300.000 ₫*. Chủ có nút **✕** xoá khoản ghi nhầm (có hỏi lại).
- **Còn phải thu X** (cam), **Đã thu đủ ✓**, hoặc **Thu dư X** khi giá bị hạ sau khi thu.
- **Ghi nhận thanh toán**: **Thu tiền / Hoàn tiền** (Hoàn tiền chỉ chủ), **Số tiền** (sẵn số còn phải thu, có thể thu một phần; `500k` cũng được), **Hình thức** Tiền mặt / Chuyển khoản / Thẻ, **Ghi chú**. Chọn **Chuyển khoản** thì hiện ngân hàng, số tài khoản, chủ tài khoản và **Nội dung: DP0142** (mã đặt phòng bỏ gạch). Thu quá số còn phải thu báo *"Số tiền không được lớn hơn số còn phải thu (X)"*; hoàn quá số đã thu cũng bị chặn. Đặt phòng đã huỷ chỉ hoàn tiền được.
- **Nhận phòng / Trả phòng khi còn nợ**: nút thành hai — **Thu X và nhận phòng** (#149; ghi khoản thu tiền mặt X rồi nhận phòng; trả phòng: **Thu X và trả phòng**) và **Nhận phòng, ghi nợ**; thông báo ghi *"· đã thu X"* hoặc *"· còn nợ X"*. Giống ở Tổng quan và trang homestay.
- **Tài khoản chuyển khoản** (chỉ chủ): khung gập cuối trang homestay, nhập **Ngân hàng**, **Số tài khoản**, **Chủ tài khoản**. Chưa nhập thì Chuyển khoản báo *"Chưa có tài khoản chuyển khoản"*.
- Đặt phòng Airbnb / Booking.com / Agoda: khách trả trên OTA, không ghi nhận thanh toán ở đây.
- Hoạt động ghi **Thu tiền** / **Hoàn tiền** / **Xoá khoản thu**: *300.000 ₫ · Chuyển khoản · DP-0142*. Đặt phòng có **Đã cọc** cũ được chuyển thành khoản *Cọc · Tiền mặt*.

### Dịch vụ và giảm giá (#140)

| Dịch vụ trên đặt phòng | Giảm giá | Danh sách dịch vụ (chủ) |
|---|---|---|
| ![Dịch vụ](images/folio-phone.png) | ![Giảm giá](images/discount-phone.png) | ![Danh sách dịch vụ](images/services-phone.png) |

- **+ Thêm dịch vụ** (chủ và nhân viên) trong khối Thanh toán: chọn từ danh sách của homestay (*Giặt ủi · 30.000 ₫/kg*), nhập **số lượng**, bấm **Thêm**. Dòng dịch vụ ghi *Nước suối · 2 chai × 15.000 ₫ 30.000 ₫*, có **✕** để bỏ (có hỏi lại). Giá được chép lúc thêm: chủ đổi giá trong danh sách sau đó không làm đổi đặt phòng đã thêm.
- **Giảm giá**: nhập số tiền (`50k`, `100.000`) hoặc phần trăm tiền phòng (`10%`), kèm **lý do** (bắt buộc). Không vượt quá tiền phòng (*"Giảm giá không được lớn hơn tiền phòng (X)"*); **nhân viên giảm tối đa 10%** (*"Giảm giá nhân viên giảm tối đa 10% tiền phòng (X)"*). Xoá trống ô số tiền → bỏ giảm giá. Dòng *Giảm giá · Khách quen −100.000 ₫*.
- Có dịch vụ hoặc giảm giá thì hiện dòng **Tổng** = tiền phòng + dịch vụ − giảm giá; **Còn phải thu** = Tổng − đã thu. Nút **Thu X và nhận phòng / trả phòng** cũng tính theo Tổng.
- **Dịch vụ** (chỉ chủ): khung gập trên trang homestay, mỗi dịch vụ một dòng **Tên · Giá · Đơn vị** (đơn vị để trống nếu tính một lần) với **Lưu** và **✕**; dòng cuối thêm dịch vụ mới. Trùng tên báo *"Tên dịch vụ đã tồn tại"*. Mọi homestay bắt đầu với 5 dịch vụ mẫu: Nước suối 15.000 ₫/chai, Giặt ủi 30.000 ₫/kg, Thuê xe máy 150.000 ₫/ngày, Nhận phòng sớm 100.000 ₫, Trả phòng muộn 150.000 ₫.
- Hoạt động ghi **Thêm dịch vụ** / **Bỏ dịch vụ** (*Nước suối × 2 chai · 30.000 ₫ · DP-0142*) và *Sửa đặt phòng: giảm giá — → 100.000 ₫ (Khách quen)*, kèm tên người làm.
- Sửa danh sách dịch vụ cũng ghi vào Hoạt động: **Thêm vào danh sách dịch vụ** / **Xoá khỏi danh sách dịch vụ** (*Giặt ủi · 30.000 ₫/kg*), **Sửa dịch vụ** (*Nước suối: giá 15.000 ₫ → 12.000 ₫*). 5 dịch vụ mẫu lúc tạo homestay không ghi.
- Phiếu thu gửi Zalo và hoá đơn điện tử: chưa làm.

**Không cho đặt trùng:** đặt phòng (chưa huỷ) không được trùng ngày với đặt phòng khác **cùng phòng**, kể cả đặt phòng từ OTA → báo lỗi nêu rõ trùng **đêm nào** và **với đặt phòng nào**, ví dụ **"Trùng lịch đêm 05/10 với Airbnb (05/10–08/10). Đổi ngày hoặc huỷ đặt phòng bị trùng."**

**Trùng lịch với OTA:** đặt phòng từ Airbnb / Booking.com **không thể từ chối** (OTA đã bán đêm đó). Nếu khách OTA đặt trùng ngày với một đặt phòng nhập tay, cả hai thanh có **viền đỏ**, phòng có dấu **⚠**, và đầu trang báo ví dụ *"⚠ Limdim: Airbnb 02/10–06/10 trùng với “Anh Minh”"*. Chủ nhà xử lý bằng cách đổi ngày, đổi phòng (huỷ rồi đặt lại) hoặc huỷ đặt phòng nhập tay.

Mọi thay đổi (đặt, huỷ, khôi phục) cập nhật **"Phòng trống" trên hueni.me ngay lập tức**.

## 6d. Kênh OTA

| Kênh OTA (menu) | Sửa phòng → Kênh OTA |
|---|---|
| ![Kênh OTA](images/feeds-phone.png) | ![Kênh OTA trong trang Sửa phòng](images/room-feeds-phone.png) |

Kênh OTA là **link lịch iCal** của Airbnb / Booking.com / **Agoda** (#125) cho từng phòng; hueni tự đồng bộ **mỗi giờ** (chi tiết: [[Calendar Feed|Calendar-Feed]]).

**Menu Kênh OTA** — mọi phòng, chia theo homestay; phòng có kênh **lỗi** đứng đầu. Mỗi phòng ghi từng kênh và lần đồng bộ gần nhất, nhãn **"n lỗi"** / **OK** / **"Chưa có kênh"**. Mỗi kênh có nút **↻ Đồng bộ ngay** (cả chủ và nhân viên). Chủ chạm vào tên phòng → trang Sửa phòng để thêm / xoá kênh.

- **↻ Đồng bộ tất cả** (#125, cạnh tên homestay; chủ và nhân viên): đồng bộ mọi kênh của homestay, chạy nền → *"Đang đồng bộ 3 kênh của … Tải lại trang sau ít phút."* Kênh vừa đồng bộ trong 1 phút qua được bỏ qua.
- **Hoa hồng** (#125, chỉ chủ): khung gập dưới tên homestay, dòng tóm tắt *"Airbnb 15,5% · Booking.com 18%"* hoặc *"Chưa nhập"*. Mở ra nhập **%** cho Airbnb / Booking.com / Agoda (nhận `15,5`; để trống = chưa biết; 0–100, sai thì báo *"Hoa hồng phải là số từ 0 đến 100."*), bấm **Lưu hoa hồng**. Áp dụng cho mọi phòng của homestay; dùng để tính **Thực nhận** trong Báo cáo.

  ![Hoa hồng và Đồng bộ tất cả](images/channels-commissions-phone.png)

**Trang Sửa phòng → mục Kênh OTA** — mỗi kênh một thẻ:
- tên kênh và **tên miền** của link (`www.airbnb.com/…`). Phần còn lại của link **không bao giờ hiện**, vì chứa mã truy cập bí mật;
- **"Đã đồng bộ 5 phút trước"**, **"Lỗi 2 giờ trước"** (kèm lần thành công cuối) hoặc **"Chưa đồng bộ"**;
- lỗi được ghi bằng lời, nói cần làm gì: **"Link iCal không còn dùng được. Lấy link mới trên Airbnb / Booking.com rồi thêm lại kênh."** (link hết hạn / bị xoá), **"Link này không đọc được thành lịch iCal (.ics). Kiểm tra lại link."**, hoặc **"Không tải được lịch lúc này. hueni tự thử lại mỗi giờ."** Quản trị viên thấy thêm nội dung lỗi gốc (chữ nhỏ) và ở trang [Đồng bộ](#6j-lịch-sử-đồng-bộ);
- nút **↻ Đồng bộ ngay**: đồng bộ ngay và báo **"Đã đồng bộ."** hoặc **"Đồng bộ lỗi. …"** (cùng câu như trên). Mỗi kênh **tối đa 1 lần / phút** → **"Vừa đồng bộ, thử lại sau 1 phút."**;
- nút **Xoá** (có hỏi lại): xoá kênh **và mọi đặt phòng lấy từ kênh đó**; phòng trống lại trên hueni.me ngay.

**OTA huỷ khi khách đang ở:** đồng bộ **không bao giờ xoá** đặt phòng OTA đã **check-in**. Nếu Airbnb / Booking.com bỏ đặt phòng đó khỏi lịch trong lúc khách đang ở, hueni giữ nguyên, gắn nhãn đỏ **"OTA đã huỷ"** (lịch: **⚠** trước tên) và ghi vào Hoạt động *"OTA đã huỷ, khách đang ở"* để chủ nhà xử lý. OTA có lại đặt phòng → nhãn tự mất. Đặt phòng OTA chưa check-in thì vẫn bị xoá như trước.

**Thêm kênh:** chọn kênh (Airbnb / Booking.com / Agoda / iCal khác), dán link `.ics`, bấm **Thêm và đồng bộ** → hueni đồng bộ ngay để biết link dùng được không: **"Đã thêm và đồng bộ."** hoặc **"Đã thêm, nhưng đồng bộ lỗi. …"** (kênh vẫn được lưu, sửa link thì xoá rồi thêm lại). Từ chối: link không phải `http(s)`, trỏ vào mạng nội bộ, hoặc **đã thêm** cho phòng này → **"Link iCal không hợp lệ"** / **"Link iCal đã tồn tại"**.

## 6e. Người dùng

Chỉ **quản trị viên** thấy mục này (chủ homestay mở link → 404). Đây là việc chính của quản trị viên; vai trò tại từng homestay chọn được ở **mọi** homestay, kể cả cho chính mình (để giúp chủ nhà, xem [mục 4](#4-vai-trò)).

| Danh sách | Thêm người dùng | Link liên kết Zalo | Chủ nhà mở link | Quản trị viên mở link |
|---|---|---|---|---|
| ![Người dùng](images/users-phone.png) | ![Thêm người dùng](images/user-new-phone.png) | ![Link liên kết Zalo](images/user-link-phone.png) | ![Liên kết Zalo](images/zalo-link-phone.png) | ![Đặt mật khẩu](images/password-setup-phone.png) |

**Danh sách:** tên, vai trò (**Quản trị viên** / **Thành viên**), số điện thoại, nhãn **Zalo** (đã liên kết) hoặc **Chưa liên kết Zalo** (màu cam, chỉ với thành viên — họ chưa đăng nhập được) và homestay kèm vai trò, ví dụ *"tomo homestay (Chủ), Hiu Hill (Nhân viên)"* — với quản trị viên cũng vậy. Thành viên chưa được gán homestay nào hiện **"Chưa gán homestay"** (màu cam) — họ đăng nhập được nhưng không thấy gì. Quản trị viên không là thành viên ở đâu thì không có dòng này (bình thường). Tài khoản đã tự xoá trong Mini App (*Xoá tài khoản*) không hiện trong danh sách; việc họ đã làm vẫn ghi trong Hoạt động với tên *"Người dùng đã xoá"*.

**Thêm người dùng:** nhập tên, **số điện thoại** (dùng để đăng nhập), vai trò tài khoản, và chọn **vai trò tại từng homestay** (— / Chủ / Nhân viên) → **Tạo tài khoản**. Quản trị viên **không đặt mật khẩu** và không bao giờ biết mật khẩu của người khác. Thay vào đó:

1. hueni hiện một **link liên kết Zalo** (`…/dat-mat-khau/…`) trong khung xanh, **chỉ một lần**. Chạm để chọn, sao chép, gửi qua **Zalo**.
2. Chủ nhà chạm vào link trên điện thoại có Zalo → trang **Liên kết Zalo** (thấy tên mình, không có ô mật khẩu) → **Liên kết Zalo** → đồng ý trên Zalo → **đăng nhập luôn**.
3. Lần sau bấm **Đăng nhập bằng Zalo**. Thường chỉ cần một lần trên mỗi thiết bị — phiên đăng nhập không tự hết hạn.

Tài khoản **quản trị viên** nhận **link đặt mật khẩu** thay vì link Zalo: mở link → trang **Đặt mật khẩu** → nhập mật khẩu hai lần (ít nhất 8 ký tự) → đăng nhập luôn.

**Link an toàn:** link chỉ dùng được **một lần** (liên kết / đặt xong là hết hiệu lực) và **hết hạn sau 7 ngày**. Tin nhắn Zalo bị lộ sau đó cũng vô dụng. Link hết hạn / đã dùng → trang báo *"Link đã hết hạn hoặc đã được dùng"*, nhờ gửi link mới. Quên chép link → bấm **Tạo link liên kết Zalo**.

**Sửa:** chạm vào một người để đổi tên, số điện thoại, vai trò, vai trò tại từng homestay. Bỏ người chủ cuối cùng của một homestay → báo lỗi, không lưu gì. Quản trị viên **không đổi được vai trò của chính mình** (tránh tự khoá mình khỏi trang này). Hạ một quản trị viên chưa liên kết Zalo xuống **Thành viên** → form nhắc gửi thêm **link liên kết Zalo** (thành viên không đăng nhập bằng mật khẩu được). Trang của chính bạn có khung **Liên kết Zalo** nếu bạn chưa liên kết.

**Tạo link liên kết Zalo** (thành viên) / **Tạo link đặt lại mật khẩu** (quản trị viên), có hỏi lại — dùng khi đổi tài khoản Zalo, mất điện thoại hoặc quên / lộ mật khẩu: **huỷ liên kết Zalo**, mật khẩu cũ và mọi link cũ **hết dùng được ngay**, người đó bị **đăng xuất khỏi mọi thiết bị**, và hueni hiện link mới như trên. Không có nút này cho tài khoản của chính bạn. Liên kết / huỷ liên kết Zalo **không** ghi vào nhật ký Hoạt động.

**Chưa có:** xoá tài khoản (tạm dùng console: `User.find_by!(phone_number: "0912345678").destroy`), quản trị viên tự đổi mật khẩu khi đang đăng nhập, gửi link tự động qua Zalo OA.

### Yêu cầu đăng ký

| Trang đăng ký | Đã gửi | Người dùng: yêu cầu chờ duyệt | Trang yêu cầu |
|---|---|---|---|
| ![Đăng ký](images/register-phone.png) | ![Đã gửi](images/register-sent-phone.png) | ![Yêu cầu đăng ký](images/users-requests-phone.png) | ![Trang yêu cầu](images/registration-request-phone.png) |

**Người đăng ký** (chủ homestay, sau khi đăng nhập Zalo, phiên đăng ký giữ **30 phút**):

- Điền **Tên** (lấy sẵn từ Zalo), **Số điện thoại** (10 số, chỉ để hueni gọi xác nhận), **Tên homestay** (gõ để chọn gợi ý từ hueni; không có thì gõ đầy đủ) và **Link Google Maps** (không bắt buộc; dán link thiếu `https://` cũng được) → **Gửi đăng ký**. Lỗi hiện ngay dưới ô nhập sai.
- Sau đó trang **Đã gửi đăng ký**: *"hueni sẽ gọi cho bạn ở số … trong 1–2 ngày để xác nhận."*, nhãn **Đang chờ duyệt**, và *"Bạn có thể đóng trang này."* Gõ sai → **Sai thông tin? Sửa lại** sửa ngay yêu cầu đang chờ (link Telegram của quản trị viên vẫn mở đúng yêu cầu, thấy thông tin mới). Mỗi tài khoản Zalo chỉ có **một** yêu cầu đang chờ.
- Bị từ chối → *"Yêu cầu trước chưa được duyệt."*, form điền sẵn thông tin đã gửi để gửi lại. Được duyệt → trang chuyển về đăng nhập: chỉ cần bấm **Đăng nhập bằng Zalo**.
- Số điện thoại đã có tài khoản → *"Số điện thoại này đã có tài khoản. Liên hệ quản trị viên."* **Cần giúp?** có nút **Gọi** và **Nhắn Zalo** cho hueni. **Thoát** xoá phiên đăng ký.
- Tối đa **10 lần gửi trong 3 phút** cho mỗi IP.

**Quản trị viên:**

- Có yêu cầu mới → tin nhắn vào **kênh Telegram** của hueni (tên + homestay + link tới trang yêu cầu; **không** có số điện thoại hay Zalo id). Menu **Người dùng** có số **2** (ô đỏ), **Tổng quan** có khung *"2 yêu cầu đăng ký chờ duyệt"*.
- **Người dùng** có mục **Yêu cầu đăng ký** ở trên cùng (ẩn khi không có), mỗi yêu cầu kèm nhãn cảnh báo nếu có: **Đã có chủ**, **Zalo đã có tài khoản**, **Không có SĐT để gọi**; yêu cầu đã xử lý nằm trong **Yêu cầu đăng ký đã xử lý** (ai duyệt / từ chối, ngày nào). Không xoá yêu cầu nào.
- **Trang yêu cầu** (tiêu đề là tên người đăng ký):
  - **Bước 1 · Gọi homestay để xác minh:** tên homestay, địa chỉ, **Chưa có chủ** / **Đã có chủ: …** và nút lớn **Gọi 0xxx xxx xxx** — SĐT của homestay **trên hueni**, không phải số người đăng ký gõ. Hỏi chủ nhà người này có phải chủ không. Người đăng ký gõ tên khác → hiện *"Người đăng ký gõ: …"*.
  - **Người đăng ký:** tên, tên Zalo, **SĐT để báo kết quả** (nhãn **chưa xác minh**), giờ gửi, và dòng **Điều khoản + Chính sách bảo mật** (#206): *"đồng ý bản 2026-11-04 lúc 09:30 05/11/2026"* khi gửi từ Zalo Mini App, *"chưa ghi nhận đồng ý"* khi gửi từ web. Duyệt → tài khoản mới mang theo bản và giờ đồng ý; trang sửa người dùng cũng hiện dòng này (chỉ xem).
  - **Bước 2 · Quyết định:** **Sửa homestay / ghi chú** (thu gọn) để chọn homestay khác — gõ vào ô **Tìm homestay…** để lọc danh sách (#193, #195: không cần dấu, gõ thiếu chữ vẫn ra — `Tịnh Hose` tìm ra *Tịnh House*; ô điền sẵn tên người đăng ký đã gõ), dùng khi người đăng ký gõ sai tên homestay đã có trên hueni — và ghi **Ghi chú** chỉ quản trị viên thấy; **Lưu** giữ lại mà chưa quyết định. Chọn homestay là tự lưu (#198): trang tải lại với SĐT để gọi và nhãn **Đã có chủ** của homestay vừa chọn.
- **Gọi trước khi duyệt** (liên quan tiền): đánh dấu **Tôi đã gọi 0xxx… và chủ nhà xác nhận** → **Tạo tài khoản chủ <homestay>** (có hỏi lại): hueni tạo tài khoản **đã liên kết Zalo** của người đó (không mật khẩu, không cần gửi link) và cho làm **Chủ** homestay đó. Xong → mở yêu cầu đang chờ tiếp theo (hết thì về **Người dùng**); hãy **báo họ** (gọi / Zalo) bấm **Đăng nhập bằng Zalo**.
- **Không có số để gọi** (homestay chưa có trên hueni, hoặc chưa có SĐT trên hueni): trang cảnh báo và mở sẵn **Ghi chú**. Chọn đúng homestay nếu có, hoặc xác minh cách khác rồi **ghi cách xác minh vào Ghi chú** — không có ghi chú thì không tạo được tài khoản. Chưa có homestay → **Tạo tài khoản (chưa có homestay)**: tài khoản chưa làm được gì cho đến khi được gán homestay ở trang người dùng.
- Homestay **đã có chủ** → không có nút tạo tài khoản, chỉ **Từ chối**, kèm tên và số của chủ hiện tại để hướng dẫn người này nhờ họ thêm ở mục **Thành viên**. hueni **không bao giờ** cho người thứ hai làm chủ qua đăng ký.
- Lúc bấm, hueni kiểm tra lại: số điện thoại hay Zalo đã thuộc tài khoản khác, homestay vừa có chủ, yêu cầu đã được xử lý → báo lỗi, **không tạo gì**. Zalo của yêu cầu đã liên kết tài khoản khác → trang báo và chỉ còn **Từ chối**.
- **Từ chối** (có hỏi lại): yêu cầu được giữ lại làm lịch sử. Yêu cầu đã xử lý hiện khung **Đã duyệt** / **Đã từ chối** (ai, lúc nào, ghi chú) ở trên cùng.

### Mã mời

Menu **Mã mời** (chỉ **quản trị viên**; chủ và nhân viên không thấy mục này, mở link → 404). Cách cho một người dùng Zalo mới vào homestay **không cần số điện thoại**, ví dụ nhân viên mới, hoặc tài khoản Zalo của người duyệt Mini App vào homestay demo.

| Mã mời |
|---|
| ![Mã mời](images/invites-admin-phone.png) |

- **Tạo mã mời:** chọn **homestay** (mọi homestay, không cần là thành viên), **vai trò** (Chủ / Nhân viên), **số lần** dùng (1–20, mặc định 1) và **số ngày** còn hạn (1–30, mặc định 7) → hueni hiện mã dạng `7K2P-9QXM`. **Khi Zalo duyệt Mini App:** không bao giờ đưa homestay thật. Chạy `bin/rails "invites:demo[5,14]"` trên máy chủ: lần đầu tạo homestay mẫu **Homestay Demo** (4 phòng, vài đặt phòng mẫu quanh hôm nay: khách đang ở, khách đến hôm nay đã cọc, khách đã trả phòng và trả đủ tiền, khách tuần sau), lần nào cũng in ra một mã **Chủ** mới (5 lần, 14 ngày) để gửi người duyệt. Homestay Demo không hiện trên hueni.me.
- Gửi mã qua Zalo. Người đó mở Mini App hueni, đăng nhập Zalo và nhập mã (chữ hoa / thường, có dấu cách hay gạch đều được) → có tài khoản (tên Zalo, không có số điện thoại) và vào homestay với vai trò của mã. Mã sai, hết hạn hay đã dùng hết đều báo *"Mã mời không đúng hoặc đã hết hạn."*
- **Mã còn dùng được:** mã, vai trò, homestay, *"Còn 1 lần · hết hạn …"*. **Thu hồi** (có hỏi lại) để huỷ mã; mã đã dùng hết hoặc hết hạn tự biến mất khỏi danh sách.

## 6f. Thành viên

Chủ homestay tự quản lý người làm việc ở homestay của mình — không cần nhờ quản trị viên.

| Mục Thành viên (trang homestay) | Thêm thành viên |
|---|---|
| ![Thành viên](images/members-phone.png) | ![Thêm thành viên](images/member-new-phone.png) |

**Mục Thành viên** ở cuối trang homestay (chỉ chủ thấy): tên, số điện thoại, nhãn **Zalo** / **Chưa liên kết Zalo**, nhãn **Chủ** / **Nhân viên**, nút **Sửa**.

**Thêm thành viên:** tên, số điện thoại, chọn **Chủ** hoặc **Nhân viên** → **Thêm và lấy link**. hueni tạo tài khoản và hiện **link liên kết Zalo** một lần (giống mục 6e): gửi qua Zalo, người đó mở link, liên kết Zalo và đăng nhập. Số điện thoại **đã có tài khoản** → *"Số điện thoại này đã được dùng. Nhờ quản trị viên thêm vào homestay."* (không cho biết tài khoản của ai).

**Sửa một thành viên:**
- **Đổi vai trò** Chủ ↔ Nhân viên.
- **Xoá khỏi homestay** (có hỏi lại): người đó mất quyền với homestay này, **tài khoản vẫn giữ**.
- **Tạo link liên kết Zalo** (đổi Zalo, mất điện thoại): huỷ liên kết Zalo cũ, đăng xuất khỏi mọi thiết bị, hiện link mới. Chỉ hiện với người **chỉ thuộc các homestay bạn là chủ** — không làm được cho người còn làm ở homestay của chủ khác, cho quản trị viên, hay cho chính mình.
- Bạn có thể tự hạ mình xuống nhân viên hoặc rời homestay, **nếu còn một chủ khác**.

**Chưa có:** chủ sửa tên / số điện thoại của thành viên (nhờ quản trị viên), thêm một tài khoản đã có vào homestay (nhờ quản trị viên), "ai đặt" trên đặt phòng, "Tài khoản của tôi".

## 6g. Hôm nay: nhận / trả phòng, dọn phòng

| Tổng quan | Trang homestay | Sửa đặt phòng |
|---|---|---|
| ![Hôm nay](images/today-phone.png) | ![Trang homestay](images/place-phone.png) | ![Sửa đặt phòng](images/booking-edit-phone.png) |

| Nhận phòng sớm | Đã trả phòng |
|---|---|
| ![Nhận phòng sớm](images/early-checkin-phone.png) | ![Đã trả phòng](images/booking-checked-out-phone.png) |

| Đang ở: Hoàn tác, Đã khai báo, Đổi phòng |
|---|
| ![Khách đang ở](images/booking-in-house-phone.png) |

| Ngày mai |
|---|
| ![Ngày mai](images/tomorrow-phone.png) |

**Cần xử lý · n** (#142, ngay dưới 4 ô đếm, chủ và nhân viên): những việc cần làm trước, mỗi dòng bấm để mở chỗ xử lý:
- **Trùng lịch OTA** (đỏ): đặt phòng Airbnb / Booking.com / Agoda trùng đêm với đặt phòng trực tiếp, từ hôm nay trở đi (*Airbnb và Chị Lan · Phòng Limdim · 11/10*) → mở Lịch phòng từ ngày trùng.
- **Khách đến, phòng chưa dọn**: khách Chờ đến hôm nay mà phòng còn *Chưa dọn* → mở thẻ phòng trên trang homestay.
- **Chưa khai báo lưu trú**: khách đang ở chưa bấm Đã khai báo → mở đặt phòng.

Hiện 3 dòng đầu, còn nữa thì bấm **Xem thêm N**. Không có gì thì khung này ẩn. Khung giống nhau ở Hôm nay và Ngày mai.

**Ngày mai:** cùng các nhóm nhưng cho ngày mai, **không có nút** (chỉ có 📞 gọi khách): **Chờ đi** = khách sẽ trả phòng ngày mai, **Sẽ cần dọn** = phòng của họ, **Chờ đến** = khách nhận phòng ngày mai, **Đang ở** = khách ở tiếp qua đêm mai. Không có ai thì ghi *"Ngày mai chưa có khách đến hay đi."*

### Tìm đặt phòng (#143)

| Kết quả | Không tìm thấy |
|---|---|
| ![Tìm đặt phòng](images/search-phone.png) | ![Không tìm thấy](images/search-empty-phone.png) |

Bấm 🔍 cạnh chữ **Tổng quan** (chủ và nhân viên). Tìm trong mọi đặt phòng của các homestay bạn là thành viên, gõ rồi bấm Enter:
- **Tên khách**, có dấu hay không dấu đều được: *mai* tìm ra *Chị Mái*, *Anh Mai Đức*.
- **Số điện thoại**, viết kiểu nào cũng được (*0905 123 456*, *+84905123456*, hoặc vài số đầu như *0905 123*).
- **Mã đặt phòng**: *DP-0004*, *dp4*, *0004* hoặc *4*.

Kết quả chia ba nhóm: **Đang ở**, **Sắp đến**, **Đã qua và đã huỷ** (mới nhất trước, tối đa 30; nhãn *Đã huỷ · lý do* hoặc *Đã trả phòng*). Bấm một dòng để mở đặt phòng (khách OTA → Lịch phòng từ ngày đến). Không có kết quả → **+ Đặt phòng mới** hoặc **Xoá tìm kiếm**. Từ khoá tìm không ghi vào log máy chủ.

Khối **Hôm nay** ở đầu Tổng quan là danh sách việc trong ngày, gộp mọi homestay của bạn (ai có từ 2 homestay sẽ thấy tên homestay trên từng dòng). Không có việc gì thì khối này ẩn.

**Quản trị viên** chỉ có Hôm nay và bảng phòng ở homestay mình là **thành viên** (Chủ / Nhân viên), như mọi người. Không là thành viên ở đâu → không có Hôm nay, không có bảng phòng, chỉ có danh sách homestay (mục 6b).

Các nhóm xếp theo nhịp một ngày:

| Nhóm | Ai | Nút |
|---|---|---|
| **Chờ đi** | Khách đã nhận phòng, hôm nay là ngày trả phòng. **"Quá hạn N ngày"** (đỏ) nếu đã qua ngày trả mà chưa bấm Check-out — phòng **vẫn tính là có khách** (không trống trên hueni.me, không đặt khách khác được) cho tới khi Check-out | **Check-out** |
| **Cần dọn** | Phòng chưa dọn | **Dọn xong** |
| **Chờ đến** | Đặt phòng phủ hôm nay, khách chưa nhận phòng (khách của **đêm qua** vẫn nằm đây tới **06:00** sáng). **"Trễ N ngày"** nếu đã qua ngày nhận phòng; **"Phòng chưa dọn"** nếu phòng chưa dọn; **"Phòng còn khách"** (thay nút Check-in) nếu khách trước chưa trả phòng | 📞 gọi khách (nếu có số), **Không đến** (khách trễ), ô **Số khách** (nếu đặt phòng chưa có) + **Check-in** |
| **Đang ở** | Khách đã nhận phòng, chưa tới ngày trả. **"Chưa khai báo lưu trú"** nếu chưa bấm Đã khai báo | **Đã khai báo** (trả phòng sớm: mở đặt phòng → Check-out) |

Bấm tên khách để mở đặt phòng (khách OTA → mở Lịch phòng, vì đặt phòng OTA chỉ xem).

**Check-in / Check-out** luôn **hỏi lại** ("Anh Minh nhận phòng Limdim?"); sửa nhầm thì **chủ** dùng **Hoàn tác** (bên dưới):
- **Check-in** bấm được tới **06:00 sáng ngày trả phòng** (khách tới sau nửa đêm vẫn nhận phòng cho đêm trước được). Đặt phòng chưa có số khách thì phải nhập **Số khách** (1 tới tối đa của phòng) khi check-in. Check-in là ghi nhận khách đã tới: **trùng lịch với OTA** hay **số khách vượt** mức tối đa mới của phòng **không chặn** check-in: câu hỏi lại có thêm dòng cảnh báo, ví dụ *"⚠ Trùng lịch đêm 05/10 với Airbnb (05/10–08/10)…"* (lịch vẫn báo trùng). Phòng chưa dọn vẫn check-in được, chỉ có cảnh báo. **Không** check-in được khi khách trước **chưa trả phòng** (*"Phòng đang có khách chưa trả phòng"*) — bấm Check-out cho khách trước.
- **Nhận phòng sớm:** khách tới **trước ngày nhận phòng** và phòng đang trống → trên trang homestay, phòng **Trống** có nút **Nhận phòng sớm** cho khách tiếp theo (trang sửa đặt phòng cũng có). Bấm (có hỏi lại: *"Chị Hoa nhận phòng sớm Garden? Ngày đến đổi 05/10 → 03/10"*) → **ngày nhận phòng đổi thành hôm nay** rồi check-in, nên các đêm thêm được tính là đã đặt và phòng không bị bán trùng. Chỉ được khi phòng **trống từ hôm nay tới ngày đến cũ**; nếu không báo *"Phòng chưa trống từ hôm nay"*. Đặt phòng Airbnb / Booking.com không nhận sớm được (đổi ngày trên OTA). Không có trong khối Hôm nay.
- **Check-out** ghi giờ khách đi và chuyển phòng sang **Chưa dọn**. Trả phòng sớm **làm trống các đêm còn lại** ngay (kể cả đêm của chính hôm trả phòng): phòng trống trên hueni.me, đặt hoặc nhận sớm khách khác được. Ngày ở của đặt phòng **giữ nguyên** làm lịch sử; trên lịch thanh chuyển **đỏ nhạt có ✓**. Sau khi trả phòng, đặt phòng **chỉ xem, không sửa được nữa** (form bị khoá, ghi *"không sửa được nữa"*).
- **Hoàn tác** (chỉ **chủ**, trong **ngày** đã bấm): trên trang sửa đặt phòng. Hoàn tác nhận phòng → khách về *Chờ khách* (nhận phòng sớm thì ngày đến không tự đổi lại). Hoàn tác trả phòng → khách về *Đang ở*; không được nếu đêm còn lại đã có khách khác hoặc phòng đang có khách khác. Trạng thái dọn phòng giữ nguyên. Ghi vào Hoạt động *"Hoàn tác nhận phòng / trả phòng"*.
- **Đổi phòng** (khách đang ở, đặt phòng nhập tay): trang sửa đặt phòng → **Đổi sang** [phòng] → **Đổi phòng**. Chỉ hiện phòng **cùng homestay**, đang mở, đủ chỗ cho số khách và **trống tới ngày trả phòng**. Cả đặt phòng chuyển sang phòng mới; phòng cũ thành **Chưa dọn**. Khách OTA đổi phòng trên Airbnb / Booking.com.
- **Khai báo lưu trú:** khách đang ở mà chưa khai báo có nhãn **"Chưa khai báo lưu trú"**; khai báo xong bấm **Đã khai báo** (Hôm nay hoặc trang sửa đặt phòng). Chỉ là lời nhắc, không chặn gì; hueni **không lưu** CCCD / hộ chiếu.
- Khách đã nhận phòng thì không huỷ được đặt phòng.
- **Dọn xong** chuyển phòng về sạch. Trạng thái dọn phòng **không** ảnh hưởng "Phòng trống" trên hueni.me.

**Khách không đến (no-show):** khách trễ có nút **Không đến** cạnh Check-in. Bấm (có hỏi lại) → đặt phòng bị **huỷ** với lý do **Không đến**, phòng trống lại ngay. Chỉ dùng cho đặt phòng nhập tay; khách Airbnb / Booking.com thì huỷ trên OTA. Nhãn "Trễ N ngày" là lời nhắc mỗi ngày cho tới khi xử lý.

**Nhân viên** làm được hết các việc trên (check-in, check-out, không đến, dọn xong, sửa số khách, đổi phòng, đã khai báo), **trừ Hoàn tác** (chỉ chủ).

**Quản trị viên** chỉ làm các việc này ở homestay mình là **thành viên** (nhân viên → như nhân viên, chủ → như chủ). Homestay khác thì không mở được (404).

## 6h. Hoạt động: ai đổi gì

| Trang Hoạt động | Lịch sử (sửa đặt phòng) | Lịch sử (sửa phòng) |
|---|---|---|
| ![Hoạt động](images/activity-phone.png) | ![Lịch sử đặt phòng](images/booking-history-phone.png) | ![Lịch sử phòng](images/room-history-phone.png) |

Chủ xem được **ai đã đổi gì** trong homestay: chủ, nhân viên, hay đồng bộ OTA. Nhân viên không thấy (mở link → "Bạn không có quyền").

**Trang Hoạt động:** trang homestay → nút **Hoạt động**. Mới nhất ở trên, nhóm theo ngày (Hôm nay, Hôm qua, Thứ hai 28/09…), 50 dòng một trang, bấm **Xem cũ hơn** để xem tiếp. Mỗi dòng: **biểu tượng màu** theo loại việc · nhãn **Phòng Sen** · **việc** (chữ đậm) · chi tiết; bên dưới là **người làm**, bên phải là **giờ**.

**Lịch sử:** cuối trang **Sửa đặt phòng** (lịch sử của đặt phòng đó, gồm cả thu / hoàn tiền và dịch vụ) và **Sửa phòng** (5 thay đổi gần nhất của phòng, đặt phòng và kênh OTA của phòng; **Xem tất cả hoạt động ›** mở trang Hoạt động). Ở đây không có nhãn phòng vì đã biết là phòng nào.

**Được ghi lại:**

| Việc | Ví dụ |
|---|---|
| Đặt phòng | **Đặt phòng** · Chị Mai 05/10–07/10, **Huỷ** · 03/10–04/10 · Khách huỷ (kèm lý do), **Khôi phục**; lịch sử cũ còn dòng **Giữ chỗ** / **Xác nhận** |
| Sửa đặt phòng | **Sửa đặt phòng** · Chị Mai: đổi ngày 05/10–07/10 → 06/10–08/10, SĐT: — → 0905…, số khách: 2 → 3, sửa ghi chú (không hiện nội dung) |
| Check-in / Check-out | **Nhận phòng** · Chị Mai, **Trả phòng** · Khách 04/10–05/10 (đặt phòng không có tên khách thì hiện ngày ở) |
| Hoàn tác, đổi phòng, khai báo | **Hoàn tác nhận phòng** · Chị Mai, **Hoàn tác trả phòng**, **Đổi phòng** · Chị Mai: Garden → Limdim, **Khai báo lưu trú** · Chị Mai |
| Dọn phòng | **Dọn xong** |
| Phòng | **Thêm phòng**, **Sửa phòng** · giá 300.000 ₫ → 350.000 ₫, giá T6–T7 như thường → 400.000 ₫, tối đa 2 → 3 khách, **Tạm ngưng phòng** / **Nhận khách lại** |
| Kênh OTA | **Thêm kênh** · Airbnb, **Xoá kênh** · Airbnb |
| Đồng bộ OTA | **Đặt phòng** · 12/10–14/10, **Đổi ngày** · 12/10–14/10 → 13/10–15/10, **Xoá đặt phòng** — người làm là **Airbnb** / **Booking.com** |
| OTA huỷ khi khách đang ở | **OTA đã huỷ, khách đang ở** · Khách 04/10–07/10 (đỏ), **OTA có lại đặt phòng** |
| Lỗi đồng bộ | **Đồng bộ lỗi** · HTTP 404 (đỏ), **Đồng bộ lại được** (xanh) |

- Đồng bộ **không đổi gì** thì không ghi. Lỗi đồng bộ chỉ ghi **khi lỗi thay đổi** (không ghi mỗi giờ).
- Bấm **Đồng bộ ngay** thì các thay đổi vẫn ghi là của Airbnb / Booking.com (OTA bán phòng, không phải người bấm).
- Lưu sửa đặt phòng mà không đổi gì thì không ghi.
- **Không** ghi: thành viên (thêm, đổi vai trò, xoá), và từng đặt phòng bị xoá theo khi xoá kênh OTA (dòng "xoá kênh" đã đủ).
- Link iCal (chứa mã bí mật của OTA) **không bao giờ** được lưu vào nhật ký.
- Nhật ký được giữ mãi. Thay đổi không có người làm (dữ liệu mẫu, console) hiện là **Hệ thống**.

## 6i. Báo cáo

| Báo cáo 7 ngày | Công nợ, theo phòng, theo nguồn |
|---|---|
| ![Báo cáo](images/report-phone.png) | ![Công nợ](images/report-debts-phone.png) |

Menu **Báo cáo** (chỉ chủ; nhân viên không thấy mục này, mở link → "Bạn không có quyền"). Mở homestay đầu tiên mình là chủ; đổi homestay ở ô chọn trên cùng (giữ nguyên kỳ). Ba thẻ trên cùng (#141): **7 ngày** (6 ngày trước tới hôm nay, so với 7 ngày trước đó) · **Tháng này** · **Tháng 9** (tháng trước). Ở xem theo tháng, bấm **‹ Tháng 9** / **Tháng 11 ›** để sang tháng khác, **Về tháng này** để quay lại.

- **Tháng đang chạy** tính từ ngày 1 **đến hôm nay** (ví dụ 1–20/10) và so với **cùng kỳ tháng trước** (1–20/9). Các đêm đã xác nhận **sau hôm nay** hiện riêng: "Đã đặt trước 3 đêm từ 21/10 đến cuối tháng · khoảng 1.200.000 ₫".
- **Tháng sau** (chưa đến): chỉ hiện số đã đặt trước, không so sánh.
- **Tháng đã qua:** cả tháng, so với cả tháng trước.
- Thay đổi hiện bằng nhãn **tăng / giảm N%** hoặc **bằng** (xanh = tốt hơn, đỏ = kém hơn; khách huỷ giảm là xanh). Không có số để so (tháng trước chưa có doanh thu, hai tháng đều 0) thì không hiện.

| Số | Nghĩa |
|---|---|
| **Doanh thu** | Số to nhất trên trang. Mỗi đêm có khách × **giá đã chốt của đặt phòng đó** (đêm thứ 6, thứ 7 theo giá T6–T7), cộng **dịch vụ** trừ **giảm giá** của đặt phòng (chia đều cho các đêm, nên đặt phòng qua hai tháng chia theo đêm), gồm cả **tiền chưa thu** và đơn Airbnb / Booking.com (giá phòng lúc đồng bộ về, chưa trừ hoa hồng). Đặt phòng tạo khi phòng chưa có giá thì theo giá phòng hiện tại. Đêm **chưa có giá** không tính tiền phòng (bấm **Chưa có giá** để nhập giá phòng). |
| **Phòng có khách** | Số đêm có khách ÷ (số ngày × số phòng), ví dụ "8 trong 40 đêm". Không tính đặt phòng đã huỷ. Khách trả phòng sớm thì các đêm còn lại không tính; khách quá hạn tính tới hôm nay. |
| **Giá trung bình mỗi đêm** | Tiền phòng (không tính dịch vụ, giảm giá) ÷ số đêm có khách có giá. |
| **Khách ở trung bình** | Số đêm trung bình của một lượt đặt đã xác nhận, khách đến trong kỳ. |
| **Khách huỷ** | (Đã huỷ + Airbnb / Booking.com đã huỷ) ÷ tất cả lượt khách đến trong kỳ. |
| **Còn phải thu** (màu cam) | Tổng **Còn phải thu** của các đặt phòng trực tiếp có đêm trong kỳ. Không hiện khi đã thu đủ. |

- **Công nợ chưa thu:** từng đặt phòng còn nợ (*Chị Mai · Garden · DP-0003 · 18/10–21/10* và số tiền), bấm mở phần Thanh toán của đặt phòng. Khách đã trả phòng hoặc đã qua ngày trả mà chưa thu đủ → chữ đỏ **quá hạn**.
- **Theo phòng:** đêm có khách / số ngày, doanh thu từng phòng và dòng **Tổng**. Hơn 5 phòng thì chỉ hiện **Top 5 phòng** doanh thu cao nhất (Tổng vẫn tính mọi phòng). Phòng đã tắt chỉ hiện nếu kỳ đó có đêm có khách.
- **Theo nguồn đặt:** một thanh tỉ lệ đêm theo Trực tiếp / Airbnb / Booking.com / Agoda, kèm bảng **Doanh thu** và **Thực nhận** = doanh thu trừ **hoa hồng %** đã nhập ở Kênh OTA (*Airbnb · 2 đêm · hoa hồng 15%*). Chưa nhập hoa hồng thì ghi *chưa nhập % hoa hồng* và Thực nhận bằng doanh thu; Trực tiếp *không hoa hồng*.
- **Xuất CSV** (góc phải): tải file mở được bằng Excel, mỗi đặt phòng có đêm trong kỳ một dòng: Mã, Phòng, Khách, Nhận phòng, Trả phòng, Nguồn, Đêm trong kỳ, Doanh thu trong kỳ, Còn phải thu.
- **Lượt khách đến:** đặt phòng có **ngày nhận phòng** trong kỳ: đặt phòng, đã huỷ (**gồm khách không đến**), **Airbnb / Booking.com đã huỷ** (đặt phòng OTA mà đồng bộ đã xoá, đếm từ nhật ký Hoạt động). Dòng bằng 0 không hiện.
- Tháng không có gì thì chỉ hiện một dòng, ví dụ "Tháng 1 không có đêm nào có khách và không có lượt đặt nào."
- Giới hạn: tắt phòng giữa tháng thì vẫn tính cả tháng; chưa có biểu đồ theo ngày như app Zalo.

## 6j. Lịch sử đồng bộ

![Lịch sử đồng bộ](images/sync-runs-phone.png)

Menu **Đồng bộ** (chỉ **quản trị viên**; người khác mở link → 404). Mỗi lần đồng bộ một kênh OTA là một dòng, mới nhất ở trên, nhóm theo giờ (*Hôm nay · 15:00*), 50 dòng một trang, **Xem cũ hơn** để xem tiếp.

Mỗi dòng: ✓ xanh (thành công) hoặc ⓘ đỏ (lỗi) · **homestay** · kênh (Airbnb / Booking.com / iCal) · **phòng**; bên phải là giờ bắt đầu và thời gian chạy.
- Thành công: **+N mới**, **N đổi ngày**, **N xoá**, hoặc **Không thay đổi**.
- Lỗi: nội dung lỗi (ví dụ *RuntimeError: HTTP 404*) — đặt phòng không bị đổi.
- Nhãn **Đồng bộ ngay** / **Thêm kênh** khi không phải lần tự động mỗi giờ.

Lọc theo **homestay** và **Chỉ lỗi**. Giữ **30 ngày** (tự xoá dòng cũ hơn mỗi ngày).

Đây là trang vận hành cho quản trị viên nên **có tên phòng** (ngoại lệ nhỏ của mục 4), nhưng **không** có khách, ngày đặt phòng hay link iCal.

## 7. Lộ trình

| Issue | Nội dung |
|---|---|
| #17 | Đăng nhập, khung giao diện ✅ |
| #239 | **Biểu tượng hueni** khi thêm vào màn hình chính, tên app **hueni** ✅ |
| #241 | `/` hiện ngay trang đăng nhập (trước đây hiện trang trắng rồi mới chuyển) ✅ |
| #18 | Gán homestay cho tài khoản; chủ nhà chỉ thấy homestay của mình (ngoài phạm vi → 404) ✅ |
| #20 | Tổng quan: danh sách homestay, số phòng trống hôm nay, lỗi đồng bộ; quản lý phòng ✅ |
| #21 | Lịch phòng dạng timeline (phòng × ngày): giữ chỗ, xác nhận, huỷ; đánh dấu xung đột với OTA ✅ |
| #22 | Kênh OTA: thêm link iCal, xem lần đồng bộ, nút "Đồng bộ ngay" (xem [[Calendar Feed|Calendar-Feed]]) ✅ |
| #23 | Người dùng: tạo tài khoản, gán homestay, link đặt mật khẩu; đăng nhập bằng số điện thoại ✅ |
| #44 | Vai trò theo homestay: Chủ / Nhân viên; chủ tự thêm thành viên ✅ |
| #47 | Hôm nay: check-in / check-out, số khách, dọn phòng; bảng phòng trên Tổng quan ✅ |
| #46 | Hoạt động: ai đổi phòng, đặt phòng, kênh OTA; lịch sử trên trang sửa ✅ |
| #51 | Hoạt động dễ đọc hơn: nhãn phòng, việc in đậm, biểu tượng theo loại ✅ |
| #53 | Tổng quan mới: ô đếm, nhóm có biểu tượng, ô phòng tô màu, nút Không đến ✅ |
| #55 | Trang homestay mới: dải màu trạng thái, phòng tắt xuống cuối, nút giống Tổng quan ✅ |
| #50 | Quản trị viên: Hôm nay và bảng phòng chỉ gồm homestay mình là thành viên ✅ |
| #83 | Việc lễ tân chỉ dành cho thành viên homestay; quản trị viên không là thành viên thì không check-in / check-out được ✅ |
| #85 | Quản trị viên chỉ quản lý tài khoản; dữ liệu homestay chỉ thành viên xem / sửa ✅ |
| #61 | Trả phòng làm trống các đêm còn lại; Nhận phòng sớm; thanh Đã trả phòng trên lịch ✅ |
| #63 | Đồng bộ OTA không xoá khách đang ở (nhãn "OTA đã huỷ"); khách quá hạn vẫn giữ phòng ✅ |
| #64 | Khách tới sau nửa đêm check-in được tới 06:00; check-in không bị chặn vì trùng lịch ✅ |
| #65 | Hoàn tác check-in / check-out trong ngày (chủ) ✅ |
| #66 | Đổi phòng cho khách đang ở ✅ |
| #67 | Nhập số khách khi check-in; nhắc khai báo lưu trú ✅ |
| #73 | Lịch phòng: hiện khách quá hạn và khách trả hôm nay ✅ |
| #77 | Báo cáo tháng cho chủ: công suất, doanh thu ước tính, ADR, RevPAR, kênh bán ✅ |
| #92 | Lịch sử đồng bộ iCal cho quản trị viên ✅ |
| #97 | Đăng nhập bằng Zalo (chủ nhà, nhân viên chỉ dùng Zalo; quản trị viên vẫn dùng mật khẩu) ✅ |
| #98 | Tự liên kết Zalo theo số điện thoại (cần quyền `phone` của Zalo) ✅ |
| #103 | Chủ homestay tự đăng ký bằng Zalo, quản trị viên gọi xác nhận rồi duyệt ✅ |
| #105 | Trang đăng ký: lỗi ngay dưới ô, sửa yêu cầu đang chờ, điền lại khi bị từ chối ✅ |
| #107 | Trang yêu cầu: gọi homestay trước, bắt buộc ghi chú khi không có số để gọi, khung đã duyệt / từ chối ✅ |
| #109 | Mục **Phòng** cho chủ: danh sách phòng, Nhận khách / Tạm ngưng, trang thêm / sửa phòng gọn hơn (lỗi dưới từng ô, giá `450k`, thêm xong tới Kênh OTA), lỗi đồng bộ bằng lời ✅ |
| #111 | Đặt phòng: kiểm tra phòng trống và số đêm ngay khi chọn ngày, chọn sẵn phòng trống, ô lớn hơn, lỗi dưới từng ô ✅ |
| #117 | Báo cáo dễ đọc: tiền phòng lên đầu, bỏ ADR / RevPAR, tháng đang chạy tính đến hôm nay + đã đặt trước, tháng trống một dòng ✅ |
| #152 | **Zalo Mini App**: đăng nhập bằng Zalo trong app, token 30 ngày (xem [[Mini-App-API]]) ✅ (sau khi merge) |
| #143 | **Tìm đặt phòng** theo tên (không dấu cũng được), số điện thoại, mã DP-0004; chia Đang ở · Sắp đến · Đã qua và đã huỷ ✅ |
| #149 | Nút thu tiền khi nhận / trả phòng đổi thành **Thu X và nhận phòng** ("Đã thu" dễ hiểu nhầm là đã thu rồi) ✅ |
| #142 | Tổng quan: **Hôm nay / Ngày mai**, **Cần xử lý** (trùng lịch OTA, khách đến phòng chưa dọn, chưa khai báo lưu trú), ô đếm Chờ đến · Chờ đi · Đang ở x/y · Cần dọn ✅ |
| #141 | **Báo cáo**: 7 ngày · Tháng này · tháng trước, doanh thu gồm dịch vụ − giảm giá, **Còn phải thu**, **Công nợ chưa thu** (quá hạn màu đỏ), **Thực nhận** theo hoa hồng, Top 5 phòng, **Xuất CSV** ✅ |
| #140 | **Dịch vụ** trên đặt phòng (danh sách riêng từng homestay, 5 dịch vụ mẫu), **Giảm giá** số tiền hoặc %, nhân viên tối đa 10%; Tổng = phòng + dịch vụ − giảm giá ✅ |
| #139 | **Thanh toán**: thu nhiều lần, hoàn tiền, Còn phải thu, Đã thu X khi nhận / trả phòng, giữ / hoàn cọc khi huỷ, tài khoản chuyển khoản ✅ |
| #138 | Phòng có **Tầng**, **Loại phòng** (danh sách cố định), **Tiện nghi**, **Ghi chú nội bộ**; trang homestay xếp theo tầng; lọc lịch theo loại ✅ |
| #125 | Kênh **Agoda**, **Hoa hồng %** từng kênh, **Đồng bộ tất cả** ✅ |
| #124 | **Mã đặt phòng DP-0001** riêng từng homestay, hiện trên trang sửa, lịch và Hôm nay ✅ |
| #123 | **Huỷ đặt phòng có lý do** (Khách huỷ / Không đến / Đặt nhầm / Khác), hiện trên đặt phòng và trong Lịch sử ✅ |
| #122 | **Xoá phòng** chưa có đặt phòng, cảnh báo khi hạ số khách tối đa ✅ |
| #121 | **Bảo trì** phòng: lý do + ngày dự kiến xong, khoá phòng trên lịch và hueni.me, nhân viên cũng báo được; chủ chọn được ở Sửa phòng cạnh Tạm ngưng ✅ |
| #127 | Bỏ **Giữ chỗ** (giống app Zalo): mọi đặt phòng là chắc chắn; lịch tô vàng **! Chưa cọc**; nút **Khôi phục đặt phòng** cho đặt phòng đã huỷ ✅ |
| #120 | Đặt phòng giữ giá đã chốt (đổi giá phòng chỉ áp dụng cho đặt phòng mới); giá thứ 6, thứ 7; báo cáo tính theo giá đã chốt; ô **Đã cọc** ✅ |

## 8. Bảo mật

- **Mọi trang đều yêu cầu đăng nhập**, trừ trang đăng nhập, API công khai `/v1/vacancy` và `/up` (kiểm tra máy chủ).
- Cookie phiên được ký (không giả mạo được); đăng nhập luôn tạo phiên mới.
- Nút Đăng xuất và nút Zalo gửi kèm mã chống giả mạo (CSRF).
- Zalo: chỉ nhận id Zalo không rỗng, không bao giờ tạo tài khoản; link liên kết đi qua session, không nằm trong URL gửi cho Zalo. App id / secret là biến môi trường `ZALO_APP_ID` / `ZALO_APP_SECRET` (Kamal secrets).
- **Chưa triển khai** (#8–#10 còn mở). Khi triển khai cần bật HTTPS cho cookie (`force_ssl`) và cấu hình để ứng dụng thấy đúng IP người dùng sau nginx, để giới hạn đăng nhập hoạt động theo từng người.

## 9. Chạy trên máy dev

```bash
bin/dev    # http://localhost:3000 — chạy server + tự build CSS khi sửa giao diện
```

Thử trên điện thoại (cùng Wi-Fi): chạy `ZALO_FAKE=1 BINDING=0.0.0.0 bin/dev` trong cửa sổ terminal riêng (chạy nền thì trình build CSS tự thoát và kéo server tắt theo), rồi mở `http://<IP của máy>:3000` (IP: `ipconfig getifaddr en0`). Đăng nhập bằng Zalo thật không chạy được qua IP; dùng Zalo giả. Service worker và thông báo cần HTTPS, nên qua IP chỉ thử được giao diện.

Kiểm thử:

```bash
bin/rails test          # model + request
bin/rails test:system   # đăng nhập thật bằng Chrome (headless)
```
