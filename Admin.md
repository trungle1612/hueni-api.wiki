# Trang quản trị (Admin)

Trang quản trị (`/admin`) chỉ dành cho **quản trị viên**: tài khoản, yêu cầu đăng ký, mã mời, thông báo hệ thống, lịch sử đồng bộ, khách hueni.me. **Chủ homestay** và **nhân viên** dùng [[ứng dụng PMS|PWA]]; từ [#247](https://github.com/trungle1612/hueni-api/issues/247) họ không mở được `/admin` nữa (xem [mục 6b](#6b-chủ-nhà-và-nhân-viên-ứng-dụng-pms)). Trang này dùng trên điện thoại là chính.

> Trạng thái: **mọi trang quản trị đã xong** — danh sách issue ở [mục 7](#7-lộ-trình). Đăng nhập bằng Zalo ([#97](https://github.com/trungle1612/hueni-api/issues/97)) đã chạy; tự liên kết theo số điện thoại ([#98](https://github.com/trungle1612/hueni-api/issues/98)) đã có, hoạt động khi Zalo duyệt quyền `phone`. Chủ homestay tự đăng ký ([#103](https://github.com/trungle1612/hueni-api/issues/103)) đã chạy.

Mã nguồn chính:
- [`app/controllers/concerns/authentication.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/concerns/authentication.rb) — kiểm tra đăng nhập cho mọi trang
- [`app/controllers/sessions_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/sessions_controller.rb) — đăng nhập / đăng xuất
- [`app/models/user.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/user.rb) — tài khoản, vai trò
- [`app/views/layouts/application.html.erb`](https://github.com/trungle1612/hueni-api/blob/main/app/views/layouts/application.html.erb) — khung giao diện (menu, thanh tab)
- [`app/helpers/application_helper.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/helpers/application_helper.rb) — danh sách mục menu
- [`app/controllers/admin/base_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/base_controller.rb) — chỉ quản trị viên; người khác được chuyển sang ứng dụng PMS
- [`app/controllers/admin/users_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/admin/users_controller.rb) — người dùng
- [`app/controllers/zalo_sessions_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/zalo_sessions_controller.rb), [`config/initializers/omniauth.rb`](https://github.com/trungle1612/hueni-api/blob/main/config/initializers/omniauth.rb) — đăng nhập / liên kết Zalo
- [`app/controllers/password_setups_controller.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/controllers/password_setups_controller.rb) — trang mở từ link (liên kết Zalo, hoặc đặt mật khẩu cho quản trị viên)

## 1. Giao diện

| Đăng nhập (điện thoại) | Tổng quan (điện thoại) |
|---|---|
| ![Đăng nhập](images/login-phone.png) | ![Tổng quan trên điện thoại](images/admin-phone.png) |

**Máy tính:**

![Tổng quan trên máy tính](images/admin-desktop.png)

- **Điện thoại:** thanh trên cùng có chữ "hueni" và ảnh đại diện (chữ cái đầu của tên). Chạm vào ảnh đại diện → tên (quản trị viên thêm chữ "Quản trị viên"), nút **Đăng xuất**. Menu chính là **thanh tab dưới đáy**, giống app điện thoại.
- **Máy tính** (màn hình rộng ≥ 1024 px): **thanh bên trái** chứa menu; tên (và "Quản trị viên" nếu có) và nút Đăng xuất ở cuối thanh.
- Cả hai dùng chung **một danh sách menu**, nên luôn giống nhau.
- **Thêm vào màn hình chính** (#239): <img src="images/app-icon.png" width="48" align="right" alt="Biểu tượng hueni"> hueni có biểu tượng riêng (logo hueni! PMS nền đỏ ruby, #274) và tên **hueni**. Trên iPhone, Safari **không tự hiện** lời mời cài: mở trang trong **Safari** (không phải trình duyệt trong Zalo / Messenger) → **Chia sẻ** → **Thêm vào MH chính**. Chrome trên iPhone: nút Chia sẻ trên thanh địa chỉ → **Thêm vào MH chính**. Mở từ biểu tượng → toàn màn hình, không có thanh địa chỉ. Đã thêm từ trước khi đổi biểu tượng → xoá biểu tượng cũ rồi thêm lại.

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
- Mở **pms.hueni.me** (tên cũ **api.hueni.me** vẫn dùng được, #272; trang `/`, #241) → hiện ngay trang đăng nhập, không qua trang trắng; đã đăng nhập → chủ / nhân viên vào **Hôm nay** (`/hom-nay`), quản trị viên vào **Tổng quan** (`/admin`). Trang này giữ thẻ xác minh tên miền của Zalo (`zalo-platform-site-verification`), đừng bỏ.
- Mật khẩu (quản trị viên) tối thiểu **8 ký tự**, lưu dạng mã hoá (bcrypt) — không ai đọc được mật khẩu gốc.

**Đổi Zalo, mất điện thoại, quên mật khẩu:** nhờ quản trị viên (mục 6e) hoặc chủ homestay (ứng dụng PMS, Nhân viên) bấm **Tạo link liên kết Zalo** (quản trị viên: **Tạo link đặt lại mật khẩu**) và gửi link mới.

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
| `admin` | Quản trị viên | Quản lý **tài khoản**: có thêm mục **Người dùng** và **Đồng bộ** (lịch sử đồng bộ iCal, [mục 6j](#6j-lịch-sử-đồng-bộ)) (tạo tài khoản, gán người vào **mọi** homestay). **Không** xem hay sửa dữ liệu bên trong homestay (phòng, giá, lịch, đặt phòng, khách, kênh OTA, báo cáo, hoạt động, thành viên) — trừ homestay mình là **thành viên**, theo vai trò ở đó. Tổng quan có danh sách **mọi homestay**: tên, thành viên, số kênh OTA lỗi (xem [mục 6a](#6a-menu)) |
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

Quản trị viên tạo tài khoản trong trang **Người dùng** (xem [mục 6e](#6e-người-dùng)); chủ homestay thêm người ở **Nhân viên** trong ứng dụng PMS. Chủ homestay mới cũng có thể **tự đăng ký bằng Zalo**, quản trị viên duyệt sau khi gọi xác nhận ([Yêu cầu đăng ký](#yêu-cầu-đăng-ký)).

Tài khoản quản trị viên đầu tiên (khi database còn trống) tạo trong Rails console:

```ruby
User.create!(phone_number: "0905 111 222", name: "Trung", role: "admin", password: "mật-khẩu-tạm-đủ-dài")
```

**Dữ liệu mẫu trên máy dev:** `bin/rails db:seed` tạo 3 homestay có phòng, đặt phòng, kênh OTA (dữ liệu bịa) và 3 tài khoản: `0900 000 001` / `password123` (quản trị viên, không là thành viên homestay nào), Chị Hoa (chủ 3 homestay) và Em Hằng (nhân viên ở homestay đầu tiên). Trên máy dev **không cần app Zalo thật**: cạnh nút Zalo có ô chọn "Zalo của Chị Hoa / Em Hằng / Zalo mới (chưa liên kết)". Chạy lại bao nhiêu lần cũng được; đặt phòng được làm mới quanh ngày hôm nay.

## 6a. Menu

Chỉ quản trị viên thấy menu này.

| Mục | Nội dung |
|---|---|
| Tổng quan | Yêu cầu đăng ký chờ duyệt; mọi homestay với thành viên và số kênh OTA lỗi. Homestay mình là thành viên mở trong ứng dụng PMS |
| Người dùng | Tạo tài khoản, gán homestay, link liên kết Zalo / đặt mật khẩu, yêu cầu đăng ký (xem [mục 6e](#6e-người-dùng)) |
| Đồng bộ | Lịch sử từng lần đồng bộ iCal (xem [mục 6j](#6j-lịch-sử-đồng-bộ)) |
| Mã mời | Tạo mã mời cho mọi homestay (vai trò, số lần, số ngày), thu hồi (xem [Mã mời](#mã-mời)) |
| Thông báo | Thông báo hệ thống gửi tới mọi người dùng ứng dụng |
| Khách hueni.me | Khách đăng nhập hueni.me bằng Zalo: số đếm, danh sách, xoá tài khoản khi khách yêu cầu (xem [mục 6k](#6k-khách-huenime)). Trên thanh tab điện thoại là **Khách** |

| Tổng quan (quản trị viên) |
|---|
| ![Tổng quan](images/admin-dashboard-phone.png) |

## 6b. Chủ nhà và nhân viên: ứng dụng PMS

Mọi việc của chủ nhà và nhân viên (Hôm nay, lịch phòng, đặt phòng, thanh toán, dịch vụ, giảm giá, đổi phòng, khai báo lưu trú, phòng, kênh OTA, thành viên, nhật ký, báo cáo, tìm đặt phòng) nằm trong [[ứng dụng PMS|PWA]] ([#247](https://github.com/trungle1612/hueni-api/issues/247)). Đăng nhập xong, chủ và nhân viên vào `/hom-nay`; mở bất kỳ trang `/admin` nào cũng được chuyển sang `/hom-nay`. Link `/admin` cũ (đã lưu hoặc đã gửi qua Zalo) mở đúng màn hình mới, đúng homestay:

| Link cũ | Mở |
|---|---|
| `/admin/places/:slug` | `/hom-nay` |
| `/admin/calendar`, `/admin/places/:slug/calendar` | `/lich` (giữ `?from=`) |
| `/admin/places/:slug/bookings/new` | `/dat-phong/moi` (giữ phòng, ngày) |
| `/admin/bookings/:id/edit` | `/dat-phong/:id` |
| `/admin/rooms`, `/admin/rooms/:id/edit`, `/admin/places/:slug/rooms/new` | `/phong`, `/phong/:id/sua`, `/phong/moi` |
| `/admin/calendar_feeds` | `/kenh` |
| `/admin/places/:slug/members/…` | `/nhan-vien` |
| `/admin/places/:slug/activity` | `/nhat-ky` |
| `/admin/report`, `/admin/places/:slug/report` | `/bao-cao` (giữ `?month=`, `?period=`) |
| `/admin/tim` | `/tim` |

Quản trị viên muốn giúp chủ nhà: thêm mình làm thành viên ở Người dùng, rồi bấm tên homestay trên Tổng quan.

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

## 6j. Lịch sử đồng bộ

![Lịch sử đồng bộ](images/sync-runs-phone.png)

Menu **Đồng bộ** (chỉ **quản trị viên**; người khác mở link → 404). Mỗi lần đồng bộ một kênh OTA là một dòng, mới nhất ở trên, nhóm theo giờ (*Hôm nay · 15:00*), 50 dòng một trang, **Xem cũ hơn** để xem tiếp.

Mỗi dòng: ✓ xanh (thành công) hoặc ⓘ đỏ (lỗi) · **homestay** · kênh (Airbnb / Booking.com / iCal) · **phòng**; bên phải là giờ bắt đầu và thời gian chạy.
- Thành công: **+N mới**, **N đổi ngày**, **N xoá**, hoặc **Không thay đổi**.
- Lỗi: nội dung lỗi (ví dụ *RuntimeError: HTTP 404*) — đặt phòng không bị đổi.
- Nhãn **Đồng bộ ngay** / **Thêm kênh** khi không phải lần tự động mỗi giờ.

Lọc theo **homestay** và **Chỉ lỗi**. Giữ **30 ngày** (tự xoá dòng cũ hơn mỗi ngày).

Đây là trang vận hành cho quản trị viên nên **có tên phòng** (ngoại lệ nhỏ của mục 4), nhưng **không** có khách, ngày đặt phòng hay link iCal.

## 6k. Khách hueni.me

![Khách hueni.me](images/travelers-phone.png)

Menu **Khách hueni.me** (`/admin/khach`, chỉ **quản trị viên**; chủ và nhân viên mở link → chuyển sang ứng dụng PMS). Khách du lịch đăng nhập hueni.me bằng Zalo ([#350](https://github.com/trungle1612/hueni-api/issues/350)) để lưu chuyến đi, link đặt phòng, trải nghiệm. Đây **không** phải tài khoản ứng dụng PMS.

- **Số đếm:** Tổng · Mới 7 ngày · Hoạt động 7 ngày · Hoạt động 30 ngày (lần dùng gần nhất) · Đã lưu dữ liệu. Tổng quan cũng có ô **Khách hueni.me N · M hoạt động 7 ngày** mở trang này.
- **Danh sách:** mới nhất ở trên, **Tìm theo tên** (không dấu cũng được). Mỗi dòng: tên (hoặc *Chưa có tên*), ngày đăng nhập lần đầu, lần dùng gần nhất, số thiết bị còn đăng nhập, nhãn **Đã lưu** khi khách đã lưu dữ liệu.
- **Xoá** (có hỏi lại, ghi tên khách): khi khách yêu cầu xoá tài khoản (chính sách quyền riêng tư, Nghị định 13). Xoá khách, dữ liệu đã lưu và mọi thiết bị đăng nhập — giống khách tự xoá trên hueni.me. Không khôi phục được.
- **Không hiện** dữ liệu đã lưu (có link trang đặt phòng của khách), id Zalo hay token.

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
| #359 | **Khách hueni.me**: số đếm, danh sách, tìm theo tên, xoá tài khoản khi khách yêu cầu ✅ (sau khi merge) |
| #247 | `/admin` chỉ còn cho quản trị viên; chủ nhà và nhân viên dùng [[ứng dụng PMS|PWA]], link `/admin` cũ mở màn hình mới ✅ |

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
