# Ứng dụng PMS (PWA)

Ứng dụng quản lý homestay cho **chủ** và **nhân viên**, chạy trên điện thoại như một app (thêm vào màn hình chính), không cần Zalo Mini App. Thiết kế theo bộ màn hình *Simple PMS* (EPIC [#227](https://github.com/trungle1612/hueni-api/issues/227), ADR-002). `/admin` chỉ còn cho quản trị viên ([#247](https://github.com/trungle1612/hueni-api/issues/247), xem [[Admin]]); `/api/v1` (Zalo Mini App) vẫn chạy như cũ.

> Trạng thái: khung app, Đăng nhập ([#228](https://github.com/trungle1612/hueni-api/issues/228)) ✅ · **Hôm nay** ([#229](https://github.com/trungle1612/hueni-api/issues/229)) ✅ · **Lịch phòng** ([#230](https://github.com/trungle1612/hueni-api/issues/230)) ✅ · **Chi tiết / Sửa đặt phòng** ([#231](https://github.com/trungle1612/hueni-api/issues/231)) ✅ · **Đặt phòng mới** ([#232](https://github.com/trungle1612/hueni-api/issues/232)) ✅ · **Phòng** ([#233](https://github.com/trungle1612/hueni-api/issues/233)) ✅ · **Báo cáo** ([#234](https://github.com/trungle1612/hueni-api/issues/234)) ✅ · **Tìm đặt phòng** ([#235](https://github.com/trungle1612/hueni-api/issues/235)) ✅ · **Thêm, Tài khoản, Điều khoản** ([#236](https://github.com/trungle1612/hueni-api/issues/236)) ✅ · **Cài đặt cơ sở** ([#244](https://github.com/trungle1612/hueni-api/issues/244)) ✅ · **Nhân viên và nhật ký** ([#245](https://github.com/trungle1612/hueni-api/issues/245)) ✅ · **Kênh bán phòng** ([#246](https://github.com/trungle1612/hueni-api/issues/246)) ✅ · **Thông báo và Web Push** ([#237](https://github.com/trungle1612/hueni-api/issues/237)) ✅ · **Ảnh phòng** ([#187](https://github.com/trungle1612/hueni-api/issues/187)) ✅ · **Giới thiệu** ([#271](https://github.com/trungle1612/hueni-api/issues/271)) ✅ · **Hiển thị trên hue-ni** ([#283](https://github.com/trungle1612/hueni-api/issues/283)) ✅ · **Yêu cầu đặt phòng** ([#284](https://github.com/trungle1612/hueni-api/issues/284)) ✅ · **Gọi / Nhắn Zalo khách, Hoàn tác** ([#292](https://github.com/trungle1612/hueni-api/issues/292)) ✅ · **Đưa đón sân bay** ([#307](https://github.com/trungle1612/hueni-api/issues/307)) ✅ · **Gửi trang thông tin cho khách, Wi‑Fi, mã cửa, đường đến** ([#327](https://github.com/trungle1612/hueni-api/issues/327)) ✅ · **Đã gửi / Khách đã mở, lời nhắn, Tin nhắn, Mã QR** ([#332](https://github.com/trungle1612/hueni-api/issues/332)) ✅ (sau khi merge) · **Bỏ trang chủ nhà trong `/admin`**, thêm Giảm giá, Hoàn tiền, Xoá khoản thu, Đổi phòng, Khai báo lưu trú vào Chi tiết đặt phòng ([#247](https://github.com/trungle1612/hueni-api/issues/247)) ✅.

Mã nguồn: [`app/controllers/pms/`](https://github.com/trungle1612/hueni-api/tree/main/app/controllers/pms), [`app/views/pms/`](https://github.com/trungle1612/hueni-api/tree/main/app/views/pms), [`app/models/today.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/today.rb), [`app/models/room_calendar.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/room_calendar.rb).

## Hôm nay (`/hom-nay`)

Chủ và nhân viên vào thẳng màn này sau khi đăng nhập Zalo (và khi mở `/`); quản trị viên vẫn vào `/admin`.

| Danh sách | Thu tiền khi trả phòng | Hoàn tác |
|---|---|---|
| ![Hôm nay](images/pwa-today-phone.png) | ![Bảng xác nhận](images/pwa-sheet-phone.png) | ![Hoàn tác](images/pwa-toast-phone.png) |

Màn hình đầu tiên sau khi đăng nhập, cho **cơ sở đang chọn** (đổi cơ sở ở Thêm). Danh sách lấy từ `Today` (cùng nguồn với Zalo Mini App).

- **Thanh trên:** 🔔 Thông báo (chấm đỏ khi có thông báo chưa đọc), 🔍 Tìm đặt phòng và **+ Đặt phòng** (Đặt phòng mới).
- **4 ô đếm:** Chờ đến · Chờ đi · Đang ở / số phòng đang mở · Cần dọn (bấm để mở Phòng, lọc Cần dọn).
- **Cần xử lý** (dải vàng): Trùng lịch OTA, Khách đến mà phòng chưa dọn, Chưa khai báo lưu trú; bên phải là **Xem** / **Khai báo**.
- **Nhận phòng · 1 chờ / 2**, **Trả phòng · 0 chờ / 1**: mỗi dòng có tên phòng, tên khách, số đêm / số khách / kênh OTA, *chưa cọc*, *trễ N ngày*, *quá hạn N ngày*, *OTA đã huỷ*, và **Còn thu X** khi khách còn nợ. Khách đã nhận / trả hôm nay vẫn ở lại danh sách với nhãn **Đã nhận** / **Đã trả**.
- **Nhận** / **Trả**: bấm là xong. Nếu khách còn nợ, phòng chưa dọn hoặc chưa có số khách, hiện bảng xác nhận ở dưới: **Đã thu X, nhận phòng** (ghi một khoản tiền mặt) hoặc **Nhận phòng, ghi nợ**; nhập **Số khách** khi đặt phòng chưa có.
- Sau khi nhận / trả phòng hiện thông báo ở dưới 6 giây; **chủ** có nút **Hoàn tác** (nhân viên không có).
- Không nhận phòng được (phòng còn khách chưa trả, đang bảo trì…) → hiện lý do màu đỏ.
- Trước 06:00 sáng, khách đến muộn của hôm qua vẫn ở danh sách Nhận phòng.
- **Ngày mai**: cùng các nhóm cho ngày mai (Sẽ đến · Sẽ đi · Dự kiến ở · Cần dọn), không có nút.
- **Lịch** mở Lịch phòng của PWA. Bấm vào dòng khách mở **Chi tiết đặt phòng**.

Quyền: chủ và nhân viên đều nhận / trả phòng; chỉ chủ hoàn tác. Đặt phòng / phòng của cơ sở khác → 404; nhân viên bấm Hoàn tác → 403.

## Lịch phòng (`/lich`)

| Tuần này | Bấm vào thanh |
|---|---|
| ![Lịch phòng](images/pwa-calendar-phone.png) | ![Chi tiết thanh](images/pwa-calendar-sheet-phone.png) |

7 ngày × các phòng đang mở của cơ sở đang chọn, bắt đầu từ hôm nay. Đặt phòng và trùng lịch lấy từ `RoomCalendar` (cùng nguồn với Zalo Mini App).

- **Thanh trên:** khoảng ngày và số phòng; **Hôm nay** (khi đang xem tuần khác), 🔍 Tìm, **‹ ›** tuần trước / tuần sau.
- **Thanh đặt phòng** bắt đầu giữa ô (nhận phòng buổi chiều) và kết thúc giữa ô (trả phòng buổi sáng): **Đang ở** (đỏ đậm), **Đã cọc** / Đã thanh toán (xanh), **! Chưa cọc** (vàng), **Trả hôm nay** (viền nét đứt), **Bảo trì** (xám, từ hôm nay đến hết ngày bảo trì).
- Bấm thanh → bảng dưới: trạng thái, nhãn **OTA đã huỷ** / **Trùng lịch**, tên khách, phòng · ngày · số đêm · kênh OTA, **Mở đặt phòng** → Chi tiết đặt phòng.
- Bấm **ô trống** → Đặt phòng mới với phòng và ngày điền sẵn. Ngày đã qua, ngày bảo trì và đêm đã có khách không bấm được.
- **Trùng lịch** (đặt phòng OTA trùng đặt phòng trực tiếp, hoặc đặt phòng rơi vào ngày bảo trì): dải vàng ở trên với **Xem**, thanh có viền đỏ, hai thanh trùng nằm hai hàng. Không bao giờ bị từ chối; chủ tự sửa hoặc huỷ.
- Màn hình hẹp hơn 356px: chỉ lưới lịch cuộn ngang, trang không cuộn ngang.

Quyền: chủ và nhân viên đều xem; không có giá tiền trên lịch.

## Chi tiết đặt phòng (`/dat-phong/:id`) và Sửa đặt phòng (`/dat-phong/:id/sua`)

| Chi tiết | Ghi nhận thanh toán | Huỷ đặt phòng | Sửa |
|---|---|---|---|
| ![Chi tiết](images/pwa-booking-phone.png) | ![Thu tiền](images/pwa-booking-pay-phone.png) | ![Huỷ](images/pwa-booking-cancel-phone.png) | ![Sửa](images/pwa-booking-edit-phone.png) |

| Khách đang ở | Giảm giá | Hoàn tiền | Đổi phòng |
|---|---|---|---|
| ![Đang ở](images/pwa-booking-desk-phone.png) | ![Giảm giá](images/pwa-booking-discount-phone.png) | ![Hoàn tiền](images/pwa-booking-refund-phone.png) | ![Đổi phòng](images/pwa-booking-move-phone.png) |

Mở từ mọi dòng khách ở Hôm nay, thanh trên Lịch phòng và dải Trùng lịch.

- **Thanh trên:** tên khách, mã DP-0142 · phòng; **Sửa** (chỉ đặt phòng trực tiếp chưa trả phòng).
- **Trạng thái:** Sắp đến (Đến hôm nay / Đến T4 21/10 / Trễ từ…), Đang ở, Quá hạn trả phòng, Đã trả phòng, **Đã huỷ** + lý do. Thêm nhãn *Chưa cọc*, *OTA đã huỷ*.
- **Khách:** điện thoại, số khách, nguồn (Trực tiếp / Đặt online / Airbnb…); **Gọi**, **Nhắn Zalo**.
- **Lưu trú:** ngày nhận / trả (và giờ đã nhận / đã trả), phòng · số đêm. Khách đang ở: **Đổi phòng** (chọn phòng trống cùng cơ sở; phòng cũ chuyển sang cần dọn) và **Đã khai báo lưu trú** (khi chưa khai báo). Chủ và nhân viên.
- **Gửi trang thông tin cho khách** (#327, đặt phòng trực tiếp; chủ và nhân viên): link `https://hueni.me/dat-phong/…` của khách (giờ nhận phòng, đường đi, wifi và số liên hệ; khách mở bằng điện thoại, không cần cài app), **Sao chép**, **Gửi qua Zalo cho <tên khách>** (chép link rồi mở đúng cuộc trò chuyện Zalo với số của khách để dán). Khách đã huỷ hoặc đã trả phòng vẫn gửi được (trang hiện lý do huỷ / biên nhận); 14 ngày sau ngày trả phòng → *Trang thông tin đã đóng*. Chưa có số điện thoại → *Cần số điện thoại của khách để gửi link.* Đặt phòng OTA không có khối này.
  - Dòng trạng thái dưới link (#332): *Chưa gửi cho khách* → *Đã gửi · khách chưa mở* (sau khi bấm Sao chép, Gửi qua Zalo, Tin nhắn hoặc App khác; chỉ biết là đã bấm, không biết tin nhắn đã đi chưa) → *Khách đã mở lúc 30/09 10:42* (lần đầu khách mở bằng link hiện tại; link cũ hay link sai không tính). Đặt phòng đã huỷ: *Khách mở link sẽ thấy đặt phòng đã huỷ*. Không ghi vào Lịch sử / Nhật ký.
  - Nút **⋯** (*Cách gửi khác và cài đặt trang*) mở bảng **Gửi trang thông tin cho khách**: **Lời nhắn kèm link** (soạn sẵn *Chào <tên>, <cơ sở> gửi thông tin đặt phòng: giờ nhận phòng 14:00 ngày 01/10, …*, sửa được, không lưu) + **Sao chép lời nhắn và link** (xoá mất link trong lời nhắn thì link được thêm lại ở cuối); **Gửi bằng**: Zalo (chép lời nhắn, mở Zalo của khách), Tin nhắn (mở SMS tới số khách, có sẵn lời nhắn), App khác (menu chia sẻ của máy; không có thì chép lời nhắn: *Máy này không có menu chia sẻ. Đã sao chép lời nhắn kèm link.*), **Mã QR** của link (*Khách quét bằng camera điện thoại. Hợp khi khách đang đứng ở quầy.*); **Khách sẽ thấy** (mã đặt phòng, ngày, phòng; giờ, quy định, đường đến; sau khi nhập 4 số cuối điện thoại: tiền còn phải thu, wifi và mã cửa từ ngày nhận phòng).
  - **Tạo link mới, link cũ ngừng hoạt động** (trong bảng ⋯, hỏi *Link cũ sẽ không mở được nữa*): link cũ, kể cả link hueni.me cũ, ngừng hoạt động; trạng thái về *Chưa gửi cho khách*; ghi vào Lịch sử / Nhật ký là *Tạo link mới cho khách*.

  | Đã mở | Bảng ⋯ với Mã QR |
  |---|---|
  | ![Trang thông tin cho khách](images/pwa-booking-link-phone.png) | ![Gửi trang thông tin cho khách](images/pwa-booking-link-sheet-phone.png) |
- **Thanh toán:** chủ thấy từng đêm × giá; nhân viên chỉ thấy *Tiền phòng* (tổng). Dịch vụ (nút ✕ để bỏ), Giảm giá, Tổng, các khoản đã thu / hoàn, **Còn phải thu**. Nút **Ghi nhận thanh toán** (số tiền điền sẵn số còn thu, có thể thu một phần; Tiền mặt / Chuyển khoản / Thẻ, chuyển khoản hiện tài khoản và nội dung DP0142) và **+ Thêm dịch vụ** (từ danh sách dịch vụ của cơ sở). Thu quá số còn nợ → báo lỗi đỏ. **Giảm giá**: số tiền (`50k`) hoặc % trên tiền phòng, kèm lý do; để trống là bỏ giảm giá; nhân viên tối đa 10%, cần quyền giảm giá. **Hoàn tiền** (khi đã thu, cả đặt phòng đã huỷ): chủ hoặc nhân viên có quyền hoàn tiền ghi ngay; nhân viên khác **gửi yêu cầu**, chủ duyệt ở Nhân viên → Chờ duyệt. Không hoàn quá số đã thu. Chủ **xoá khoản thu / hoàn ghi nhầm** bằng nút ✕.
- **Ghi chú**, **Lịch sử** (chỉ chủ).
- **Huỷ đặt phòng…** (chưa nhận phòng): chọn lý do (Khách huỷ / Không đến / Đặt nhầm / Lý do khác); nếu đã cọc: *Giữ lại tiền cọc* hoặc *Hoàn cọc · tiền mặt / chuyển khoản / thẻ* (chủ, hoặc nhân viên có quyền hoàn tiền). Đặt phòng đã huỷ vẫn mở được, nút dưới là **Khôi phục đặt phòng**.
- **Nút dưới cùng** (thay thanh tab): **Nhận phòng** / **Nhận phòng sớm** (phòng trống từ hôm nay) / **Trả phòng**, cùng bảng xác nhận như Hôm nay (thu tiền, phòng chưa dọn, số khách). Sau khi bấm, quay lại đúng trang này với thông báo và **Hoàn tác** (chủ).
- **Đặt phòng OTA** (Airbnb, Booking.com…): chỉ xem, nhận / trả phòng; không Sửa, không thu tiền, không dịch vụ, không huỷ (khách thanh toán qua kênh OTA).

**Sửa đặt phòng:** Khách (số điện thoại, tên, số khách), Lưu trú (ngày nhận / trả, kiểm tra trùng lịch ngay khi đổi ngày — cùng quy tắc với lúc lưu, gợi ý *Phòng khác còn trống*), Thanh toán (giá mỗi đêm, giá thứ 6–7: chỉ chủ), Ghi chú. Thanh dưới hiện tổng và số còn thu; **Lưu thay đổi**. Khách đã trả phòng → không sửa được.

Quyền: chủ và nhân viên xem, sửa, thu tiền, thêm / bỏ dịch vụ, huỷ, khôi phục, đổi phòng, khai báo lưu trú; giảm giá và hoàn tiền theo quyền; giá mỗi đêm, xoá khoản thu và Lịch sử chỉ chủ. Đặt phòng của cơ sở khác → 404.

## Đặt phòng mới (`/dat-phong/moi`)

| Nhập đặt phòng | Đóng khi đang nhập |
|---|---|
| ![Đặt phòng mới](images/pwa-new-booking-phone.png) | ![Bỏ đặt phòng](images/pwa-new-booking-discard-phone.png) |

Mở từ **+ Đặt phòng** ở Hôm nay hoặc bấm ô trống trên Lịch phòng (phòng và ngày điền sẵn).

- **Khách:** số điện thoại và tên (bắt buộc, thiếu → lỗi đỏ khi lưu), số khách. Gõ số điện thoại của khách đã từng ở → dải xanh **Khách cũ: tên · đã ở N lần** (và lưu ý nếu có), **Dùng thông tin** điền tên.
- **Lưu trú:** ngày nhận / trả (đổi ngày nhận qua ngày trả thì ngày trả tự lùi 1 ngày). **Phòng · N phòng trống**: chỉ chọn được phòng trống cả các đêm đó; phòng đã có khách hoặc bảo trì bị gạch, không bấm được. Hết phòng → *Không còn phòng trống trong các ngày này. Thử đổi ngày.*
- **Thanh toán:** giá mỗi đêm (chỉ chủ; để trống = giá phòng lúc lưu, giá T6–T7 của phòng), **Đã cọc** + hình thức (ghi thành khoản thu đầu tiên), ghi chú. Cọc lớn hơn tiền phòng → lỗi đỏ ngay khi gõ.
- **Thanh dưới:** tổng tiền, số đêm (× giá với chủ), **còn thu**; **Lưu đặt phòng**. Tổng và phòng trống tính lại ngay khi đổi ngày, phòng, giá hoặc tiền cọc.
- **✕ Đóng** khi đã nhập gì đó → *Bỏ đặt phòng đang nhập?* (**Bỏ và thoát** / **Tiếp tục nhập**).
- Lưu xong → **Đã lưu đặt phòng DP-0143**: khách, phòng, ngày ở, tổng tiền, đã cọc, còn phải thu; khối **Gửi trang thông tin cho khách** (link, Sao chép, Gửi qua Zalo cho <tên khách>, giống Chi tiết đặt phòng, không có Tạo link mới); **Xem trên lịch**, **Đặt phòng khác**, **Mở đặt phòng**.
- Phòng trùng lịch gửi lên vẫn bị từ chối khi lưu, có thông báo trùng đêm nào với ai.

Quyền: chủ và nhân viên đều đặt phòng; nhân viên không thấy / không nhập giá. Phòng của cơ sở khác → 404.

## Phòng (`/phong`)

| Danh sách | Tình trạng phòng | Sửa phòng | Ảnh phòng |
|---|---|---|---|
| ![Phòng](images/pwa-rooms-phone.png) | ![Tình trạng](images/pwa-room-sheet-phone.png) | ![Sửa phòng](images/pwa-room-form-phone.png) | ![Ảnh phòng](images/pwa-room-photos-phone.jpg) |

Tab **Phòng**: các phòng của cơ sở đang chọn, chia theo tầng, với tình trạng hôm nay (nguồn `RoomDay`).

- **Thanh trên:** số phòng · số tầng; **+ Thêm phòng** (chỉ chủ).
- **Tìm** theo số phòng hoặc tên khách (bấm Enter). **Lọc:** Tất cả · Có khách · Cần dọn · Sẵn sàng · Bảo trì, kèm số phòng.
- Mỗi dòng: **Có khách** (tên khách, ngày đi / *Trả phòng hôm nay* / *Quá hạn*, còn thu), **Cần dọn** (nút **Đã dọn**), **Sẵn sàng** (*Trống*, khách sắp đến), **Bảo trì** (lý do · đến ngày), **Tạm ngưng** (phòng tắt nhận đặt).
- Bấm một phòng → bảng dưới: **Mở đặt phòng của …**, **Tình trạng** (Sẵn sàng đón khách / Cần dọn / Bảo trì + lý do + dự kiến xong; phòng có khách không bảo trì được), **Lưu tình trạng**, **Đặt phòng …** (phòng chưa có khách), **Sửa thông tin phòng** (chủ).

**Thêm / sửa phòng** (chỉ chủ): Số phòng, Tầng, Loại phòng, Số khách tối đa, Giá mỗi đêm + Thứ 6, thứ 7, Tiện nghi, **Wi‑Fi và mã cửa** (#327: tên, mật khẩu Wi‑Fi, mã cửa nếu có, nhắc *Đổi mã sau mỗi lượt khách*; khách chỉ thấy trên trang thông tin sau khi nhập 4 số cuối điện thoại, từ ngày nhận phòng; không hiện ở danh sách phòng, Nhật ký hay thông báo), **Nhận đặt phòng mới** (tắt = tạm ngưng), Ghi chú nội bộ. Lưu xong về danh sách với thông báo (đặt phòng sắp tới giữ giá cũ, giá cuối tuần thấp hơn, khách nhiều hơn số tối đa mới). **Xoá phòng** chỉ được với phòng chưa từng có đặt phòng.

**Ảnh phòng** ([#187](https://github.com/trungle1612/hueni-api/issues/187), chỉ chủ, trên Thêm và Sửa phòng): **Thêm ảnh** chọn một hoặc nhiều ảnh (thư viện hoặc máy ảnh), lưu cùng lúc bấm *Lưu thay đổi* / *Thêm phòng*; ảnh đã lưu hiện thành lưới, nút **×** xoá từng ảnh (hỏi lại, không hoàn tác). Bấm một ảnh → xem toàn màn hình, vuốt (hoặc nút ‹ ›, phím ← →) sang ảnh khác, *3 / 8*; **×** hoặc Esc để đóng ([ảnh](images/pwa-room-gallery.jpg)). Tối đa **10 ảnh mỗi phòng**, JPEG / PNG / WebP / HEIC, mỗi ảnh tối đa 5 MB (ảnh lớn được điện thoại thu nhỏ còn 1600px trước khi gửi, nên ảnh chụp từ máy ảnh vẫn lên được, gửi nhanh hơn); vượt → *Ảnh phòng tối đa 10 ảnh mỗi phòng* (hoặc sai loại / quá lớn), phòng không lưu. hueni chỉ giữ bản thu nhỏ (cạnh dài 1600px, WebP), **đã xoá EXIF và vị trí GPS**. Ảnh công khai trên hueni.me (`https://hueni.me/images/places/{cơ sở}/rooms/{phòng}/….webp`, API `GET /v1/places/:slug/photos` cho các phòng đang mở có ảnh, mỗi phòng có `id` và `bookable` = trang đặt phòng đang mở và loại phòng đang hiện, khách đặt được đúng phòng đó, #290); xoá ảnh hoặc xoá phòng là xoá tệp. Thứ tự = thứ tự tải lên. Chưa sao lưu tệp ảnh.

Quyền: chủ và nhân viên xem, Đã dọn, đổi tình trạng; thêm / sửa / xoá phòng chỉ chủ (nhân viên → 403). Phòng của cơ sở khác → 404.

## Báo cáo (`/bao-cao`)

| Tháng này | 7 ngày |
|---|---|
| ![Báo cáo tháng](images/pwa-report-phone.png) | ![Báo cáo 7 ngày](images/pwa-report-week-phone.png) |

Tab **Báo cáo**: số liệu của cơ sở đang chọn, **cùng số với Zalo Mini App** (cùng `Report`).

- **Kỳ:** 7 ngày · Tháng này · tháng trước; ở chế độ tháng có **‹ Tháng trước / Tháng sau ›**. Tháng đang chạy tính đến hôm nay.
- **4 ô:** Doanh thu (số đêm có khách), Công suất phòng (đêm có khách / tổng đêm), Giá TB mỗi đêm, Còn phải thu (số đặt phòng). Dưới đó: *Đã đặt trước N đêm … đến cuối tháng*.
- **Biểu đồ** doanh thu (triệu đồng): theo ngày cho 7 ngày, theo tuần (1–7, 8–14, 15–21, 22–cuối tháng) cho tháng. Cột cao nhất tô màu; bấm cột khác để xem số của cột đó.
- **Theo nguồn đặt:** doanh thu và Thực nhận (trừ % hoa hồng ở Kênh OTA) mỗi nguồn.
- **Công nợ chưa thu:** đặt phòng trực tiếp còn tiền phải thu — *Thu khi nhận / trả phòng*, *Quá hạn N ngày* (đỏ). Bấm để mở đặt phòng.
- **Theo phòng / 5 phòng doanh thu cao nhất**, phòng chưa có giá hiện *Chưa có giá*.
- **Lượt khách đến:** đã xác nhận, đã huỷ, OTA đã huỷ, tỉ lệ huỷ, số đêm ở trung bình.
- **Xuất CSV:** mỗi dòng một đặt phòng.

Quyền: chủ, hoặc nhân viên được bật **Xem báo cáo**; nhân viên khác → trang *Bạn chưa có quyền* (403).

## Tìm đặt phòng (`/tim`)

| Kết quả | Không có kết quả |
|---|---|
| ![Tìm đặt phòng](images/pwa-search-phone.png) | ![Không có kết quả](images/pwa-search-none-phone.png) |

Mở bằng kính lúp trên **Hôm nay** hoặc **Lịch phòng**. Tìm trong tất cả đặt phòng của mọi cơ sở bạn là thành viên (cùng quy tắc với Zalo Mini App).

- Gõ **tên** (có dấu hay không dấu), **số điện thoại** (ít nhất 3 số, mọi cách viết: `0905 123`, `+84905…`) hoặc **mã** (`DP-0142`, `dp142`), bấm Tìm. Ít hơn 2 ký tự → *Nhập ít nhất 2 ký tự.*
- Kết quả chia **Đang ở · Sắp đến · Đã qua và đã huỷ** (nhóm cuối tối đa 30, mới nhất trước). Mỗi dòng: tên, mã · phòng · ngày (· cơ sở khi có nhiều cơ sở), nhãn Đang ở / Sắp đến / Đã trả / Đã qua / Đã huỷ. Bấm → Chi tiết đặt phòng.
- Không khớp → *Không có đặt phòng khớp “…”* với **+ Đặt phòng mới** và **Xoá tìm kiếm**.

Quyền: chủ và nhân viên. Đặt phòng của cơ sở khác không bao giờ hiện, mở trực tiếp → 404.

## Giới thiệu (`/gioi-thieu`)

Trang công khai cho chủ homestay chưa dùng hueni ([#271](https://github.com/trungle1612/hueni-api/issues/271)): link để đăng trong nhóm Facebook và để Google tìm thấy.

| Máy tính | Điện thoại |
|---|---|
| ![Giới thiệu trên máy tính](images/pwa-intro-desktop.png) | ![Giới thiệu trên điện thoại](images/pwa-intro-phone.png) |

- Không cần đăng nhập. Nội dung: việc mỗi ngày ở homestay trước / sau khi dùng hueni, Lịch phòng, Thu tiền, Báo cáo, Hôm nay, Phòng, Kênh bán phòng, Nhân viên, hỏi đáp (cài app ra màn hình chính, tiền khách, Booking.com / Agoda, đăng ký). Chưa có bảng giá.
- **Đăng ký bằng Zalo** → màn *Đăng ký* (`/dang-ky`) như nút trên trang Đăng nhập. Đã đăng nhập: nút thành **Vào app** (→ Hôm nay).
- Dán link vào Facebook / Zalo hiện tiêu đề, mô tả và ảnh (`/gioi-thieu.png`).
- `robots.txt` chỉ cho máy tìm kiếm đọc Giới thiệu và Điều khoản; `sitemap.xml` liệt kê hai trang này. Trang Đăng nhập có link *hueni là gì? Xem giới thiệu*.

## Thêm (`/them`), Tài khoản, Điều khoản (`/dieu-khoan`)

| Thêm | Xoá tài khoản | Điều khoản |
|---|---|---|
| ![Thêm](images/pwa-more-phone.png) | ![Xoá tài khoản](images/pwa-delete-account-phone.png) | ![Điều khoản](images/pwa-legal-phone.png) |

- **Đổi cơ sở:** nút tên cơ sở trên thanh trên → bảng *Chọn cơ sở*.
- **Menu:** chỉ các màn đã có trong ứng dụng — Tìm đặt phòng; Danh sách phòng, Cài đặt cơ sở, Hiển thị trên hue-ni, Nhân viên và nhật ký (chủ); *Mở trang quản lý* cho các mục chưa có. Các phân hệ chưa làm (khai báo lưu trú, giao ca, buồng phòng, kênh bán…) chưa hiện.
- **Tài khoản:** tên, vai trò (Chủ cơ sở / Lễ tân) · số điện thoại; Điều khoản và quyền riêng tư; **Đăng xuất**; **Xoá tài khoản**.
- **Xoá tài khoản** (giống Mini App, #192): bảng xác nhận nói rõ: tên, số điện thoại, liên kết Zalo bị xoá, rời mọi cơ sở; cơ sở vẫn giữ đặt phòng, tiền thu và nhật ký, ghi tên *Người dùng đã xoá*. Nếu bạn là **chủ duy nhất** của cơ sở nào, bảng ghi tên cơ sở đó: đặt phòng, tiền thu và hồ sơ khách của cơ sở đó cũng bị xoá, phòng và cài đặt vẫn giữ. Không hoàn tác được.
- **Điều khoản và quyền riêng tư:** hai tab Điều khoản sử dụng / Chính sách bảo mật (cùng nội dung và phiên bản với Mini App), tóm tắt, các mục bấm để mở; dòng *Bạn đã đồng ý phiên bản … lúc …* theo ghi nhận hiện có; nút **Gọi hỗ trợ**. Trang này công khai (#271): chưa đăng nhập vẫn xem được, không có dòng đồng ý.

Quyền: chủ và nhân viên.

## Cài đặt cơ sở (`/cai-dat`)

| Cài đặt cơ sở | Sửa dịch vụ | Đưa đón sân bay |
|---|---|---|
| ![Cài đặt cơ sở](images/pwa-settings-phone.png) | ![Sửa dịch vụ](images/pwa-service-sheet-phone.png) | ![Đưa đón sân bay](images/pwa-settings-transfer-phone.png) |

Mở từ **Thêm → Thiết lập · chủ cơ sở → Cài đặt cơ sở**, cho cơ sở đang chọn.

- **Tài khoản chuyển khoản:** Ngân hàng, Số tài khoản (tối đa 30 ký tự), Chủ tài khoản → **Lưu tài khoản**. Hiện cho lễ tân ở **Thu tiền** khi khách chuyển khoản (nội dung = mã đặt phòng, ví dụ DP0142).
- **Đưa đón sân bay** (#307): **Nhận đặt xe đón, đưa sân bay Phú Bài** (bật thì khách chọn được khi gửi yêu cầu trên hue-ni), **Giá mỗi chuyến** (mặc định 200.000đ, gõ 250k được; chuyến đã đặt giữ giá cũ), **Số tài xế đối tác** (10 số, hiện cho lễ tân với Gọi / Nhắn Zalo ở yêu cầu và đặt phòng có đưa đón) → **Lưu đưa đón**. Khách trả tiền mặt cho tài xế, không tính vào tiền phòng.
- **Dịch vụ:** danh sách tên · giá / đơn vị. **+ Thêm dịch vụ** hoặc bấm một dòng → bảng Tên dịch vụ, Giá (gõ 30000 hiện 30.000, hoặc 30k), Đơn vị (để trống nếu tính một lần); **Xoá dịch vụ** trong bảng sửa. Tên trùng (không phân biệt hoa thường) bị từ chối. Đổi giá hoặc xoá không làm đổi đặt phòng đã có dịch vụ đó.

Quyền: chỉ chủ. Nhân viên mở → *Bạn chưa có quyền*; dịch vụ của cơ sở khác → 404. Khi làm phân hệ Loại phòng và giá, phần Dịch vụ chuyển sang đó.

## Hiển thị trên hue-ni (`/hien-thi-hue-ni`)

![Hiển thị trên hue-ni](images/pwa-listing-phone.png)

Mở từ **Thêm → Thiết lập · chủ cơ sở → Hiển thị trên hue-ni**, cho cơ sở đang chọn. Nơi duy nhất trong PWA bật / tắt nhận yêu cầu đặt phòng từ hueni.me.

- **Công tắc** *Đang hiện và nhận yêu cầu* / *Đang tạm dừng nhận yêu cầu*. Còn thiếu mục nào trong Thông tin cần có thì công tắc bị khoá: *Hoàn thành các mục còn thiếu bên dưới để bật hiển thị.* Tạm dừng: hue-ni ghi *Liên hệ để hỏi phòng*.
- **Thông tin cần có** (*N / 3 đã xong*, hoặc *N / 4* khi Cọc > 0, mục thiếu đánh dấu **!** kèm điều còn thiếu): Ảnh homestay (mỗi loại phòng hiển thị có ít nhất 1 ảnh phòng → mở Phòng), Vị trí trên bản đồ (lấy từ hue-ni, thiếu thì gọi hỗ trợ hue-ni), Giờ nhận, trả phòng (bảng sửa ngay trên trang, quy định và **Hướng dẫn đường đến** không bắt buộc; đường đến, ví dụ *Kiệt nhỏ, ô tô dừng ở đầu kiệt*, chỉ hiện trên trang thông tin của khách, #327), Tài khoản nhận cọc (→ Cài đặt cơ sở; chỉ hiện khi Cọc > 0, và không tăng Cọc được khi chưa có tài khoản).
- **Loại phòng mở trên hue-ni:** công tắc từng loại, giá đêm nay rẻ nhất, *Còn N phòng trống tối nay*. Tắt hết khi đang hiện → bị từ chối. **Sửa giá** → Phòng.
- **Cách nhận yêu cầu:** *Tôi duyệt từng yêu cầu* / *Tự nhận khi còn phòng*, Thời hạn trả lời (15 phút / 30 phút / 2 giờ), Nhận yêu cầu đến (18:00 / 20:00 / 22:00 ngày đến), Cọc trước, Giữ phòng chờ cọc, *Báo khách số điện thoại và Zalo* (chỉ sau khi nhận).
- **Khách thấy trên hue-ni:** thẻ mô phỏng theo cài đặt đã lưu (Còn phòng / Hết phòng / Liên hệ để hỏi phòng, Giá từ, nút *Gửi yêu cầu đặt phòng* hoặc *Đặt phòng*).
- **Yêu cầu đặt phòng:** số chờ trả lời, số yêu cầu và đã nhận trong tháng → mở trang Yêu cầu đặt phòng.
- **Lưu thay đổi** → *Đã cập nhật. hue-ni hiển thị thay đổi trong vài phút.*

Quyền: chỉ chủ. Nhân viên mở → *Bạn chưa có quyền*.

## Yêu cầu đặt phòng (`/yeu-cau-dat-phong`)

| Chờ trả lời | Nhận | Hoàn tác | Từ chối |
|---|---|---|---|
| ![Yêu cầu đặt phòng](images/pwa-requests-phone.png) | ![Nhận](images/pwa-requests-accept-phone.png) | ![Hoàn tác](images/pwa-requests-undo-phone.png) | ![Từ chối](images/pwa-requests-decline-phone.png) |

Khi cơ sở chọn *Tôi duyệt từng yêu cầu*, khách gửi yêu cầu từ hueni.me và cơ sở trả lời ở đây, rồi **tự gọi hoặc nhắn Zalo cho khách** (hueni không gửi tin cho khách; dòng dưới tiêu đề: *Khách đang chờ bạn gọi hoặc nhắn Zalo*). Mở từ thông báo / push *Yêu cầu đặt phòng từ hue-ni* (vào thẳng Chờ trả lời), **Thêm → Vận hành hằng ngày → Yêu cầu đặt phòng** (*N chờ trả lời*; hiện khi đang hiện trên hue-ni hoặc đã có yêu cầu), hoặc dòng Yêu cầu đặt phòng trên Hiển thị trên hue-ni. Nút ⚙ (chủ) mở Hiển thị trên hue-ni.

- **Tab** *Chờ trả lời · N* (hạn gần nhất trước) / *Đã nhận · N* / *Từ chối, hết hạn · N*; giữ 30 ngày.
- **Thẻ:** tên khách, nhãn hue-ni, giờ gửi, mã YC-…, ngày · số đêm, loại phòng · số khách, **Khách chọn · Phòng 203** khi khách đặt đúng phòng trên hue-ni (#290), Tạm tính (giá phòng khách chọn, hoặc rẻ nhất của loại phòng), lời nhắn của khách, **Số của khách** với **Gọi** / **Nhắn Zalo** (mở zalo.me; chỉ ở Chờ trả lời và Đã nhận, không hiện khi đã từ chối / hết hạn), **Còn N phút** (vàng khi còn ≤ 10 phút, tự đếm; hết giờ → chuyển sang Hết hạn, khách được báo trên hue-ni).
- **Còn phòng:** *Phòng đôi: còn N phòng trống những ngày này* → **Từ chối** / **Nhận**. **Hết phòng:** *Phòng đôi: hết phòng từ ngày 30/11 (đã có khách đặt qua Airbnb)* hoặc *không phòng nào trống suốt những ngày này* (đêm nào cũng còn phòng nhưng không phòng nào trống cả kỳ) → **Xem lịch** / **Từ chối, gợi ý ngày khác**.
- **Nhận:** chọn phòng (phòng đã có khách hoặc đang *Giữ cho yêu cầu khác* trên hue-ni bị khoá; chọn sẵn phòng khách chọn, phòng đó không còn trống thì báo đỏ *báo khách khi xếp phòng khác*), **Cọc** Không cọc / 30% / 50% / 100% (bắt buộc chọn; mặc định theo cài đặt; chưa có tài khoản chuyển khoản thì chỉ Không cọc), **Tin nhắn soạn sẵn · dán vào Zalo khi nhắn khách** với nút **Sao chép** (link zalo.me không điền sẵn tin được), nhắc *Sau khi nhận, hãy gọi hoặc nhắn Zalo cho khách ngay: khách được báo là homestay sẽ liên hệ trong N phút* (N = thời hạn trả lời) → **Nhận yêu cầu** = tạo đặt phòng online (có cọc thì giữ phòng chờ cọc), chuyển sang Đã nhận với **Xem đặt phòng**. Phòng vừa bị đặt mất (OTA, khách vãng lai) → báo lỗi, yêu cầu vẫn chờ.
- **Từ chối:** bắt buộc chọn lý do — Hết phòng loại này (khi loại phòng đã kín: kèm ngày gần nhất trong 14 ngày sau, cùng số đêm, mà hue-ni còn nhận — trừ phòng đang giữ cho yêu cầu khác và sau giờ chốt; khách thấy gợi ý) / Không nhận khách những ngày này / Không phù hợp quy định của cơ sở. Trang yêu cầu của khách hiện lý do đã chọn; nên gọi hoặc nhắn khách một câu để họ kịp tìm nơi khác.
- **Hoàn tác** (trong thông báo *Đã nhận, đã tạo đặt phòng. Gọi hoặc nhắn … ngay* / *Đã từ chối và báo khách*, 10 phút, trước hạn trả lời): yêu cầu về lại Chờ trả lời, khách lại thấy *đang chờ*. Sau Nhận: đặt phòng vừa tạo bị xoá hẳn (không ghi Nhật ký, không tính huỷ trong Báo cáo, không thông báo Đặt phòng bị huỷ); không hoàn tác được khi đã yêu cầu cọc (khách đã thấy số tài khoản) hoặc đặt phòng đã có gì trong Lịch sử (sửa, thu tiền kể cả đã xoá, dịch vụ, nhận phòng, huỷ).
- **Đưa đón sân bay** (#307, cơ sở đối tác): khi khách đặt xe trên hue-ni, thẻ và trang Chi tiết đặt phòng có khối *Đưa đón sân bay*: **Đón ở sân bay Phú Bài** (ngày · giờ máy bay đến · chuyến bay) và/hoặc **Đưa ra sân bay Phú Bài** (ngày trả phòng), giá *200.000đ khách trả tiền mặt* (trả thẳng cho tài xế, không tính vào tiền phòng), trạng thái *Chờ đón / Chờ đưa / Đã đón / Đã đưa / Đã huỷ*, và **Tài xế đối tác** với **Gọi** / **Nhắn Zalo** khi còn chuyến chờ. Cơ sở tự báo tài xế (tài xế không có tài khoản). Sau Nhận, chủ hoặc lễ tân bấm **Đã đón · đã thu tiền mặt** / **Đã đưa · đã thu tiền mặt** trên Chi tiết đặt phòng, từ ngày của chuyến (hỏi xác nhận, không hoàn tác được; đã đón thì yêu cầu cũng không Hoàn tác được nữa). Từ chối / hết hạn / huỷ đặt phòng → *Đã huỷ*; đổi ngày đến huỷ chuyến đón (đặt lại bằng tay), đổi ngày đi thì chuyến đưa theo ngày mới. Bật đưa đón, giá và số tài xế: chủ cơ sở ở Cài đặt cơ sở.

  | Thẻ yêu cầu | Chi tiết đặt phòng |
  |---|---|
  | ![Đưa đón trên yêu cầu](images/pwa-requests-transfer-phone.png) | ![Đưa đón trên đặt phòng](images/pwa-booking-transfer-phone.png) |
- **Đã nhận:** phòng · chờ cọc X đến HH:MM (kèm ngày nếu sang hôm sau) / hết hạn giữ chỗ / đã xác nhận / không cọc / đặt phòng đã huỷ. **Từ chối:** lý do · ngày đã gợi ý. **Hết hạn:** *Hết hạn sau 30 phút không trả lời*.

Quyền: chủ và lễ tân. Yêu cầu của cơ sở khác → 404. Ngoài trang chờ trên hue-ni, hueni không gửi gì cho khách (Zalo / ZNS / SMS: #171).

## Nhân viên và nhật ký (`/nhan-vien`, `/nhat-ky`)

| Nhân viên | Sửa quyền | Gửi link | Nhật ký |
|---|---|---|---|
| ![Nhân viên](images/pwa-staff-phone.png) | ![Sửa quyền](images/pwa-staff-sheet-phone.png) | ![Gửi link](images/pwa-staff-link-phone.png) | ![Nhật ký](images/pwa-log-phone.png) |

Mở từ **Thêm → Thiết lập · chủ cơ sở → Nhân viên và nhật ký** (dòng phụ: số tài khoản · số yêu cầu chờ duyệt). Hai tab **Nhân viên** / **Nhật ký**, cho cơ sở đang chọn. Cùng quy tắc với Zalo Mini App.

- **Chờ duyệt** (trên cùng, khi có): *Xin hoàn 200.000đ · chuyển khoản*, ai gửi lúc nào, mã đặt phòng, khách, phòng, đã thu, lý do. **Duyệt hoàn tiền** = ghi khoản hoàn vào đặt phòng (tên người xin); **Từ chối** = tiền giữ lại. Cả hai ghi vào Nhật ký.
- **Danh sách:** chủ trước, mỗi dòng tên, vai trò (Chủ cơ sở / Lễ tân) · *bạn* / *hoạt động hôm qua 23:10* / *chưa dùng app*; nhãn **Đã khoá**, **Chờ nhận lời mời** (chưa liên kết Zalo).
- **+ Mời nhân viên:** Tên, Số điện thoại, Vai trò, Quyền thêm → **Thêm và lấy link**. Bảng *Gửi link cho …* mở ngay: link dùng một lần, hết hạn sau 7 ngày, chỉ hiện một lần; **Gửi qua Zalo** (bảng chia sẻ của điện thoại) hoặc **Sao chép link**. Số đã có tài khoản → *Số điện thoại này đã được dùng. Nhờ quản trị viên thêm vào homestay.* (không nói số của ai).
- **Bấm một người:** Vai trò + **Quyền thêm** (Giảm giá đến 10%, Hoàn tiền không cần duyệt, Xem báo cáo; chủ có mọi quyền) → **Lưu**; **Khoá tài khoản** (đăng xuất mọi thiết bị, mất quyền vào cơ sở, dữ liệu giữ nguyên; không khoá được chủ) / **Mở khoá**; **Tạo link liên kết mới** (mất máy, đổi Zalo: huỷ liên kết cũ; chỉ cho người mà mọi cơ sở của họ đều do bạn làm chủ); **Xoá khỏi cơ sở**. Dòng của bạn: **Rời cơ sở**. Cơ sở luôn còn ít nhất một chủ (*Homestay cần ít nhất một chủ.*).
- **Nhật ký:** mới nhất trước, lọc **Tất cả · Huỷ · Giá · Tiền**; mỗi dòng: việc · phòng, chi tiết, ai · lúc nào; **Xem cũ hơn** (50 dòng mỗi lần). Chỉ thay đổi của cơ sở này. Không sửa, không xoá được.

Quyền: chỉ chủ. Nhân viên mở → *Bạn chưa có quyền*; thành viên / yêu cầu của cơ sở khác → 404. Chưa có: vai trò Quản lý / Buồng phòng, quyền Sửa giá và mùa, giới hạn tài khoản, chuyển quyền chủ, mã mời do chủ tạo (Mã mời vẫn do quản trị viên tạo).

## Kênh bán phòng (`/kenh`)

| Kênh bán phòng | Bảng một kênh |
|---|---|
| ![Kênh bán phòng](images/pwa-channels-phone.png) | ![Bảng một kênh](images/pwa-channel-sheet-phone.png) |

Mở từ **Thêm → Vận hành hằng ngày → Kênh bán phòng (OTA)**, cho cơ sở đang chọn. Dòng dưới tiêu đề: số link lỗi · *tự đồng bộ mỗi giờ*.

- **Kênh đã thiết lập:** Booking.com, Agoda, Airbnb, iCal (khác). Mỗi dòng: số phòng đã kết nối · số đặt phòng của kênh có ngày đến trong tháng · hoa hồng; nhãn **Đang chạy** / **Lỗi** / **Chưa kết nối** (*Chưa nhập link lịch*). iCal chỉ đồng bộ phòng trống / đã đặt, không đồng bộ giá.
- **Bấm một kênh → bảng:** từng phòng đã kết nối (chỉ hiện tên miền của link, không bao giờ hiện cả link vì có mã của kênh), *Đã đồng bộ hôm nay 10:22* hoặc *Lỗi … · thành công lần cuối …* kèm cách xử lý bằng lời (link hết hạn / không đọc được / không tải được, tự thử lại mỗi giờ). **Đồng bộ ngay** / **Thử lại** (1 lần mỗi phút; link đã hết hạn thì không có, cách xử lý là thêm link mới); **Ngắt kết nối** (xoá đặt phòng của kênh đó khỏi phòng).
- **Kết nối:** chọn Phòng (phòng chưa có link của kênh này), dán **Link lịch của kênh** → hueni đọc lịch ngay và báo kết quả (*Agoda đã đọc được lịch phòng Garden* hoặc lỗi). Link phải là http(s) trên máy chủ công khai.
- **Hoa hồng (%)** cho Booking.com, Agoda, Airbnb (0–100, ví dụ 15,5; để trống = xoá) → **Lưu hoa hồng**. Dùng cho *Thực nhận* trong Báo cáo.
- **Lần đồng bộ gần đây:** 5 lần mới nhất: kênh, phòng, kết quả (đặt phòng mới / đổi ngày / huỷ / không có thay đổi / lỗi bằng lời), lúc nào.
- **Đồng bộ ngay** (dưới cùng): xếp hàng đồng bộ mọi link chưa đồng bộ trong 1 phút qua (*Đang đồng bộ 2 link. Tải lại trang sau ít phút.*).

Quyền: xem và đồng bộ: chủ và nhân viên. Kết nối, Ngắt kết nối, Hoa hồng: chỉ chủ (nhân viên → *Bạn chưa có quyền*); phòng / link của cơ sở khác → 404. Chưa có: Xử lý trùng phòng (Hôm nay đã báo), link lịch của hueni để dán vào kênh, đồng bộ giá, Trang đặt phòng riêng.

## Thông báo (`/thong-bao`) và thông báo đẩy

| Danh sách | Cài đặt thông báo | Tin của hueni |
|---|---|---|
| ![Thông báo](images/pwa-notifications-phone.png) | ![Cài đặt thông báo](images/pwa-notification-settings-phone.png) | ![Tin của hueni](images/pwa-announcement-phone.png) |

Mở bằng 🔔 trên Hôm nay, cho cơ sở đang chọn. Cùng hộp thư với Thông báo của Mini App (`Notification.for`): những gì **người khác** làm ở cơ sở trong 30 ngày (đặt phòng mới / huỷ, OTA đã huỷ, thu tiền, chốt ca lệch, dọn xong, báo hỏng, yêu cầu hoàn tiền), trùng lịch OTA hôm nay, nhắc khai báo lưu trú lúc 08:00 / 21:00, link kênh đang lỗi, tin của hueni (Tính năng mới / Bảo trì).

- Nhóm **Hôm nay / Hôm qua / Trước đó**; thông báo chưa đọc in đậm, nền hồng, có chấm. Dòng dưới: giờ (hoặc ngày) · ai làm / nguồn.
- Lọc **Tất cả · Chưa đọc · Cần xử lý** (trùng lịch, lỗi kênh, nhắc lưu trú, hoàn tiền chờ duyệt chưa đọc). **Đọc hết** → thông báo ở dưới 6 giây với **Hoàn tác**.
- Bấm một thông báo: đánh dấu đã đọc và mở đúng chỗ: Chi tiết đặt phòng, Kênh bán phòng, Phòng, Nhân viên (Chờ duyệt), Hôm nay. Tin của hueni mở bảng nội dung (**Đã hiểu** / **Để sau**).
- **Cài đặt thông báo** (nút bên phải tiêu đề), cho tài khoản này: bật / tắt từng loại (*Trùng phòng và lỗi kênh* luôn bật), **Giờ yên lặng 22:00 – 06:00** (thông báo đẩy không rung, không chuông, trừ trùng phòng / lỗi kênh). Áp dụng cả cho Mini App.
- **Thông báo trên điện thoại này**: bấm công tắc → trình duyệt hỏi quyền → bật. Từ đó mỗi thông báo mới (đặt phòng, tiền, dọn phòng…) hiện trên điện thoại kể cả khi không mở app; bấm vào mở đúng cơ sở và đúng chỗ. Nội dung đẩy đúng bằng dòng trong hộp thư, không thêm thông tin khách.
  - **Android (Chrome):** bật được ngay trong trình duyệt hoặc app đã cài.
  - **iPhone (iOS 16.4+):** chỉ bật được khi đã **Thêm vào MH chính** và mở hueni từ biểu tượng đó; trong Safari màn này hướng dẫn cách làm.
  - Đã chặn thông báo → hướng dẫn mở cài đặt trình duyệt.
  - Đăng xuất, bị khoá, tạo link đăng nhập mới hoặc xoá tài khoản → điện thoại đó thôi nhận. Đăng nhập tài khoản khác trên cùng máy → máy nhận thông báo của tài khoản mới.
  - Có thông báo đẩy cho sự kiện (đặt phòng, tiền, dọn phòng…) và **tin của hueni** ([#262](https://github.com/trungle1612/hueni-api/issues/262)); trùng lịch, nhắc lưu trú và lỗi kênh chỉ hiện trong hộp thư.
  - Tin của hueni: quản trị viên viết ở `/admin/thong-bao`; đến giờ **Hiện từ** thì đẩy **một lần** đến điện thoại của chủ và nhân viên đã bật (trừ ai tắt *Tính năng mới và bảo trì*). Hẹn giờ trước được; đổi giờ khi chưa gửi thì gửi theo giờ mới; sửa sau khi đã gửi không gửi lại. Bấm vào mở tin đó.

Quyền: chủ và nhân viên; tiền và yêu cầu chờ duyệt chỉ chủ thấy (cả khi đẩy). Thông báo của cơ sở khác không mở được.

Vận hành: máy chủ cần biến môi trường `VAPID_KEY` (tạo bằng `bin/rails push:key`, lưu vào GitHub Actions secret `VAPID_KEY`); thiếu thì công tắc không hiện và không đẩy gì. Đổi khoá → mọi điện thoại phải bật lại.
