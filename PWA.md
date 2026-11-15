# Ứng dụng PMS (PWA)

Ứng dụng quản lý homestay cho **chủ** và **nhân viên**, chạy trên điện thoại như một app (thêm vào màn hình chính), không cần Zalo Mini App. Thiết kế theo bộ màn hình *Simple PMS* (EPIC [#227](https://github.com/trungle1612/hueni-api/issues/227), ADR-002). `/admin` và `/api/v1` vẫn chạy như cũ.

> Trạng thái: khung app, Đăng nhập ([#228](https://github.com/trungle1612/hueni-api/issues/228)) ✅ · **Hôm nay** ([#229](https://github.com/trungle1612/hueni-api/issues/229)) ✅ · **Lịch phòng** ([#230](https://github.com/trungle1612/hueni-api/issues/230)) ✅ · **Chi tiết / Sửa đặt phòng** ([#231](https://github.com/trungle1612/hueni-api/issues/231)) ✅ · các màn khác đang làm (Đặt phòng mới, Phòng, Báo cáo, Tìm, Thêm, Thông báo).

Mã nguồn: [`app/controllers/pms/`](https://github.com/trungle1612/hueni-api/tree/main/app/controllers/pms), [`app/views/pms/`](https://github.com/trungle1612/hueni-api/tree/main/app/views/pms), [`app/models/today.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/today.rb), [`app/models/room_calendar.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/room_calendar.rb).

## Hôm nay (`/hom-nay`)

Chủ và nhân viên vào thẳng màn này sau khi đăng nhập Zalo (và khi mở `/`); quản trị viên vẫn vào `/admin`.

| Danh sách | Thu tiền khi trả phòng | Hoàn tác |
|---|---|---|
| ![Hôm nay](images/pwa-today-phone.png) | ![Bảng xác nhận](images/pwa-sheet-phone.png) | ![Hoàn tác](images/pwa-toast-phone.png) |

Màn hình đầu tiên sau khi đăng nhập, cho **cơ sở đang chọn** (đổi cơ sở ở Thêm). Danh sách giống hệt Tổng quan trên `/admin` (cùng một nguồn `Today`).

- **Thanh trên:** 🔍 Tìm đặt phòng và **+ Đặt phòng** (tạm mở trang `/admin` cho đến khi PWA có các màn đó).
- **4 ô đếm:** Chờ đến · Chờ đi · Đang ở / số phòng đang mở · Cần dọn (bấm để mở trang homestay, nơi bấm Dọn xong).
- **Cần xử lý** (dải vàng): Trùng lịch OTA, Khách đến mà phòng chưa dọn, Chưa khai báo lưu trú; bên phải là **Xem** / **Khai báo**.
- **Nhận phòng · 1 chờ / 2**, **Trả phòng · 0 chờ / 1**: mỗi dòng có tên phòng, tên khách, số đêm / số khách / kênh OTA, *chưa cọc*, *trễ N ngày*, *quá hạn N ngày*, *OTA đã huỷ*, và **Còn thu X** khi khách còn nợ. Khách đã nhận / trả hôm nay vẫn ở lại danh sách với nhãn **Đã nhận** / **Đã trả**.
- **Nhận** / **Trả**: bấm là xong. Nếu khách còn nợ, phòng chưa dọn hoặc chưa có số khách, hiện bảng xác nhận ở dưới: **Đã thu X, nhận phòng** (ghi một khoản tiền mặt) hoặc **Nhận phòng, ghi nợ**; nhập **Số khách** khi đặt phòng chưa có.
- Sau khi nhận / trả phòng hiện thông báo ở dưới 6 giây; **chủ** có nút **Hoàn tác** (nhân viên không có, như trên `/admin`).
- Không nhận phòng được (phòng còn khách chưa trả, đang bảo trì…) → hiện lý do màu đỏ.
- Trước 06:00 sáng, khách đến muộn của hôm qua vẫn ở danh sách Nhận phòng.
- **Ngày mai**: cùng các nhóm cho ngày mai (Sẽ đến · Sẽ đi · Dự kiến ở · Cần dọn), không có nút.
- **Lịch** mở Lịch phòng của PWA. Bấm vào dòng khách mở **Chi tiết đặt phòng**.

Quyền: chủ và nhân viên đều nhận / trả phòng; chỉ chủ hoàn tác. Đặt phòng / phòng của cơ sở khác → 404; nhân viên bấm Hoàn tác → 403.

## Lịch phòng (`/lich`)

| Tuần này | Bấm vào thanh |
|---|---|
| ![Lịch phòng](images/pwa-calendar-phone.png) | ![Chi tiết thanh](images/pwa-calendar-sheet-phone.png) |

7 ngày × các phòng đang mở của cơ sở đang chọn, bắt đầu từ hôm nay. Cùng đặt phòng và cùng các trùng lịch như Lịch phòng trên `/admin` (một nguồn `RoomCalendar`).

- **Thanh trên:** khoảng ngày và số phòng; **Hôm nay** (khi đang xem tuần khác), 🔍 Tìm, **‹ ›** tuần trước / tuần sau.
- **Thanh đặt phòng** bắt đầu giữa ô (nhận phòng buổi chiều) và kết thúc giữa ô (trả phòng buổi sáng): **Đang ở** (đỏ đậm), **Đã cọc** / Đã thanh toán (xanh), **! Chưa cọc** (vàng), **Trả hôm nay** (viền nét đứt), **Bảo trì** (xám, từ hôm nay đến hết ngày bảo trì).
- Bấm thanh → bảng dưới: trạng thái, nhãn **OTA đã huỷ** / **Trùng lịch**, tên khách, phòng · ngày · số đêm · kênh OTA, **Mở đặt phòng** → Chi tiết đặt phòng.
- Bấm **ô trống** → Đặt phòng mới với phòng và ngày điền sẵn (tạm mở form `/admin` cho đến #232). Ngày đã qua, ngày bảo trì và đêm đã có khách không bấm được.
- **Trùng lịch** (đặt phòng OTA trùng đặt phòng trực tiếp, hoặc đặt phòng rơi vào ngày bảo trì): dải vàng ở trên với **Xem**, thanh có viền đỏ, hai thanh trùng nằm hai hàng. Không bao giờ bị từ chối; chủ tự sửa hoặc huỷ.
- Màn hình hẹp hơn 356px: chỉ lưới lịch cuộn ngang, trang không cuộn ngang.

Quyền: chủ và nhân viên đều xem; không có giá tiền trên lịch.

## Chi tiết đặt phòng (`/dat-phong/:id`) và Sửa đặt phòng (`/dat-phong/:id/sua`)

| Chi tiết | Ghi nhận thanh toán | Huỷ đặt phòng | Sửa |
|---|---|---|---|
| ![Chi tiết](images/pwa-booking-phone.png) | ![Thu tiền](images/pwa-booking-pay-phone.png) | ![Huỷ](images/pwa-booking-cancel-phone.png) | ![Sửa](images/pwa-booking-edit-phone.png) |

Mở từ mọi dòng khách ở Hôm nay, thanh trên Lịch phòng và dải Trùng lịch.

- **Thanh trên:** tên khách, mã DP-0142 · phòng; **Sửa** (chỉ đặt phòng trực tiếp chưa trả phòng).
- **Trạng thái:** Sắp đến (Đến hôm nay / Đến T4 21/10 / Trễ từ…), Đang ở, Quá hạn trả phòng, Đã trả phòng, **Đã huỷ** + lý do. Thêm nhãn *Chưa cọc*, *OTA đã huỷ*.
- **Khách:** điện thoại, số khách, nguồn (Trực tiếp / Đặt online / Airbnb…); **Gọi**, **Nhắn Zalo**.
- **Lưu trú:** ngày nhận / trả (và giờ đã nhận / đã trả), phòng · số đêm.
- **Thanh toán:** chủ thấy từng đêm × giá; nhân viên chỉ thấy *Tiền phòng* (tổng). Dịch vụ (nút ✕ để bỏ), Giảm giá, Tổng, các khoản đã thu / hoàn, **Còn phải thu**. Nút **Ghi nhận thanh toán** (số tiền điền sẵn số còn thu, có thể thu một phần; Tiền mặt / Chuyển khoản / Thẻ, chuyển khoản hiện tài khoản và nội dung DP0142) và **+ Thêm dịch vụ** (từ danh sách dịch vụ của cơ sở). Thu quá số còn nợ → báo lỗi đỏ.
- **Ghi chú**, **Lịch sử** (chỉ chủ).
- **Huỷ đặt phòng…** (chưa nhận phòng): chọn lý do (Khách huỷ / Không đến / Đặt nhầm / Lý do khác); nếu đã cọc: *Giữ lại tiền cọc* hoặc *Hoàn cọc · tiền mặt / chuyển khoản / thẻ* (chủ, hoặc nhân viên có quyền hoàn tiền). Đặt phòng đã huỷ vẫn mở được, nút dưới là **Khôi phục đặt phòng**.
- **Nút dưới cùng** (thay thanh tab): **Nhận phòng** / **Nhận phòng sớm** (phòng trống từ hôm nay) / **Trả phòng**, cùng bảng xác nhận như Hôm nay (thu tiền, phòng chưa dọn, số khách). Sau khi bấm, quay lại đúng trang này với thông báo và **Hoàn tác** (chủ).
- **Đặt phòng OTA** (Airbnb, Booking.com…): chỉ xem, nhận / trả phòng; không Sửa, không thu tiền, không dịch vụ, không huỷ (khách thanh toán qua kênh OTA).

**Sửa đặt phòng:** Khách (số điện thoại, tên, số khách), Lưu trú (ngày nhận / trả, kiểm tra trùng lịch ngay khi đổi ngày — cùng quy tắc với lúc lưu, gợi ý *Phòng khác còn trống*), Thanh toán (giá mỗi đêm, giá thứ 6–7: chỉ chủ), Ghi chú. Thanh dưới hiện tổng và số còn thu; **Lưu thay đổi**. Khách đã trả phòng → không sửa được. Đổi phòng chưa có ở đây (khách đang ở dùng Đổi phòng trên `/admin`).

Quyền: chủ và nhân viên xem, sửa, thu tiền, thêm / bỏ dịch vụ, huỷ, khôi phục; giá mỗi đêm và Lịch sử chỉ chủ. Đặt phòng của cơ sở khác → 404.
