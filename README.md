<p align="center"><img src="images/logo.png" width="420" alt="Nhất Phương - Xe điện"></p>

# NP Battery – Xem pin xe điện trên điện thoại

App Android của **Nhất Phương** để xem pin xe điện qua Bluetooth: % pin, dung lượng còn lại, thời gian sạc đầy, lịch sử sạc, điện áp từng cell.

## 📥 Tải app

**[⬇️ Tải NP Battery (Android)](../../releases/latest/download/NP_Battery.apk)**

Hoặc vào mục **[Releases](../../releases/latest)** để tải bản mới nhất.

> App chỉ dùng cho **Android**. Điện thoại **iPhone** xem bằng trang web Wi-Fi, xem mục [iPhone](#-iphone--không-cài-app) ở dưới.

## 🎬 Video hướng dẫn

Xem video ngắn (khoảng 1 phút): **[Huong_dan_NP_Battery.mp4](../../releases/latest/download/Huong_dan_NP_Battery.mp4)**

---

## Bước 1. Cài app

1. Bấm link **Tải NP Battery** ở trên, hoặc quét mã QR trên hộp.
2. Mở file `NP_Battery.apk` vừa tải về.
3. Nếu máy hỏi *"Cho phép cài ứng dụng từ nguồn này"*, bấm **Cho phép**.
4. Nếu Play Protect cảnh báo, chọn **Vẫn cài đặt**. Cảnh báo này hiện ra vì app không tải từ cửa hàng Play.

## Bước 2. Mở app, cho phép Bluetooth

- Bật khóa xe và đứng gần xe.
- Khi máy hỏi quyền **Thiết bị lân cận / Bluetooth**, bấm **Cho phép**.

## Bước 3. Chọn đúng xe của bạn

Mỗi xe có một **mã 4 ký tự** (ví dụ `A1F3`), hiện ở **góc phải dưới màn hình xe** lúc vừa bật khóa. Bấm vào dòng có đúng mã đó.
Bạn chỉ cần chọn **1 lần**, lần sau app tự kết nối đúng xe này.

<img src="images/1_chon_xe.png" width="300">

## Bước 4. Xem pin

Màn hình chính hiện % pin và dung lượng còn lại, cùng điện áp, dòng điện, công suất, nhiệt độ, số chu kỳ sạc và tuổi thọ pin (SOH).

<img src="images/2_xem_pin.png" width="300">

## Khi cắm sạc

App tự hiện khung **ĐANG SẠC**, có:
- **Thời gian ước tính đến khi đầy.** Đây chỉ là ước tính, gần đầy pin sẽ sạc chậm lại.
- Lần sạc này đã nạp bao nhiêu kWh và tốn bao nhiêu tiền điện.

<img src="images/3_dang_sac.png" width="300">

## Biểu đồ, lịch sử sạc, từng cell

- **Biểu đồ:** % pin hoặc điện áp theo thời gian. Biểu đồ chỉ ghi khi app đang mở.
- **Lịch sử sạc:** 10 lần sạc gần nhất. Mạch tự ghi lại, kể cả khi bạn không mở app.
- **Điện áp từng cell:** cell lệch nhiều được tô cam hoặc đỏ.

<img src="images/4_lich_su_cell.png" width="300">

## Cài đặt

Bấm **dấu 3 chấm ở góc trên bên phải**, chọn **Cài đặt thiết bị**:
- **Đổi tên** xe, ví dụ "Xe Feliz anh Hòa".
- **Đặt mật khẩu** (4–8 số). Điện thoại khác phải nhập đúng mật khẩu mới xem được.
- Nhập **dung lượng pin (Ah)** và **giá điện** để app tính số Ah còn lại và tiền điện cho đúng.
- **Đảo dấu dòng sạc:** bật lên nếu cắm sạc mà app không hiện "Đang sạc".

<img src="images/5_cai_dat.png" width="300"> <img src="images/6_mat_khau.png" width="300">

Muốn đổi sang xe khác: bấm **dấu 3 chấm**, chọn **Đổi xe**.

## 📱 iPhone / không cài app

1. Vào Cài đặt Wi-Fi, bắt mạng **`VINFAST_BMS_xxxx`** (xxxx là mã xe), mật khẩu **`12345678`**.
2. Mở Safari hoặc Chrome, gõ **`192.168.4.1`**.

Trang web có đủ thông tin như app. Lưu ý: trong lúc nối Wi-Fi của xe, điện thoại sẽ không vào được 4G.

<img src="images/7_trang_web.png" width="300">

## ❓ Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| App không tìm thấy xe | Bật khóa xe, bật Bluetooth, đứng gần xe. Kiểm tra app đã được cấp quyền *Thiết bị lân cận*. |
| Thoát app rồi mở lại không kết nối | Chờ vài giây rồi mở lại app. |
| Cắm sạc nhưng không hiện "Đang sạc" | Vào Cài đặt, bật **Đảo dấu dòng sạc**. |
| Quên mật khẩu | Liên hệ Nhất Phương. |

---

<p align="center"><b>NHẤT PHƯƠNG · XE ĐIỆN</b></p>
