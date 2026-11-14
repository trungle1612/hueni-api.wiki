# Ứng dụng PMS (PWA)

Ứng dụng quản lý homestay cho **chủ** và **nhân viên**, chạy trên điện thoại như một app (thêm vào màn hình chính), không cần Zalo Mini App. Thiết kế theo bộ màn hình *Simple PMS* (EPIC [#227](https://github.com/trungle1612/hueni-api/issues/227), ADR-002). `/admin` và `/api/v1` vẫn chạy như cũ.

> Trạng thái: khung app, Đăng nhập ([#228](https://github.com/trungle1612/hueni-api/issues/228)) ✅ · **Hôm nay** ([#229](https://github.com/trungle1612/hueni-api/issues/229)) ✅ (sau khi merge) · các màn khác đang làm (Lịch, Chi tiết đặt phòng, Đặt phòng mới, Phòng, Báo cáo, Tìm, Thêm, Thông báo).

Mã nguồn: [`app/controllers/pms/`](https://github.com/trungle1612/hueni-api/tree/main/app/controllers/pms), [`app/views/pms/`](https://github.com/trungle1612/hueni-api/tree/main/app/views/pms), [`app/models/today.rb`](https://github.com/trungle1612/hueni-api/blob/main/app/models/today.rb).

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
- Bấm vào dòng khách hoặc **Lịch** tạm mở trang `/admin` (Sửa đặt phòng, Lịch phòng) cho đến khi PWA có các màn đó (#230, #231).

Quyền: chủ và nhân viên đều nhận / trả phòng; chỉ chủ hoàn tác. Đặt phòng / phòng của cơ sở khác → 404; nhân viên bấm Hoàn tác → 403.
