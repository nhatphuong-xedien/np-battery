<p align="center"><img src="logo.png" width="420" alt="Nhất Phương - Xe điện"></p>

# NP Battery – App xe điện Nhất Phương

App Android của **Nhất Phương** dùng chung cho các mạch Nhất Phương, kết nối qua Bluetooth:

| Mạch Nhất Phương | Dùng được trong app |
|---|---|
| **Mạch báo % pin** (màn LCD trên xe) | Tab **Pin**: % pin, thời gian sạc đầy, lịch sử sạc, từng cell |
| **Mạch báo giờ Evo Grand** | Tab **Đồng hồ**: chỉnh giờ, 12h/24h, km/mile · Tab **Pin** |
| **Tool pin** (đọc / xóa lỗi pin VinFast) | Tab **Công cụ pin**: đọc pin, đọc lỗi, xóa lỗi · Tab **Pin** |

Mạch nào không có chức năng thì app báo *"Mạch này không hỗ trợ chức năng này"*.

## 📥 Tải app

**[⬇️ Tải NP Battery (Android)](../../releases/latest/download/NP_Battery.apk)**

Hoặc vào mục **[Releases](../../releases/latest)** để tải bản mới nhất.

> App chỉ dùng cho **Android**. Điện thoại **iPhone** xem bằng trang web Wi-Fi, xem mục [iPhone](#-iphone--không-cài-app) ở dưới.

## 🎬 Video hướng dẫn (có giọng đọc)

**[▶️ Xem video Huong_dan_NP_Battery.mp4](../../releases/latest/download/Huong_dan_NP_Battery.mp4)**

---

## Bước 1. Cài app

1. Bấm link **Tải NP Battery** ở trên, hoặc quét mã QR trên hộp.
2. Mở file `NP_Battery.apk` vừa tải về.
3. Nếu máy hỏi *"Cho phép cài ứng dụng từ nguồn này"*, bấm **Cho phép**.
4. Nếu Play Protect cảnh báo, chọn **Vẫn cài đặt**. Cảnh báo này hiện ra vì app không tải từ cửa hàng Play.

Đã có bản cũ thì cài đè lên, không cần gỡ.

## Bước 2. Mở app, cho phép Bluetooth

- Bật khóa xe (hoặc cắm nguồn cho tool pin) và đứng gần.
- Khi máy hỏi quyền **Thiết bị lân cận / Bluetooth**, bấm **Cho phép**.

## Bước 3. Chọn đúng mạch

Mỗi mạch có một **mã 4 ký tự**, ví dụ `A1F3`. Mạch báo % pin hiện mã này ở **góc phải dưới màn hình xe** lúc vừa bật khóa.
Tên mặc định của mạch:

- `VF-BMS`: mạch báo % pin.
- `EVO-GRAND`: mạch báo giờ.
- `TOOL-PIN`: tool pin.

Bạn chỉ cần chọn **1 lần**, lần sau app tự kết nối đúng mạch đó.

<img src="1_chon_xe.png" width="300">

Kết nối xong, phía dưới app có 3 tab: **Pin · Công cụ pin · Đồng hồ**.

---

## 🔋 Tab Pin – xem pin

Tab này hiện % pin, dung lượng còn lại, điện áp, dòng điện, công suất, nhiệt độ, số chu kỳ sạc và tuổi thọ pin (SOH).

<img src="2_xem_pin.png" width="300">

**Khi cắm sạc,** app tự hiện khung **ĐANG SẠC**:

- thời gian ước tính đến khi đầy (gần đầy pin sạc chậm lại);
- số kWh đã nạp và tiền điện của lần sạc này.

<img src="3_dang_sac.png" width="300">

**Biểu đồ, lịch sử sạc, từng cell:**

- Biểu đồ % pin hoặc điện áp theo thời gian.
- Lịch sử 10 lần sạc gần nhất. Mạch tự ghi lại, kể cả khi không mở app.
- Điện áp từng cell. Cell lệch nhiều được tô cam hoặc đỏ.

<img src="4_lich_su_cell.png" width="300">

---

## 🛠️ Tab Công cụ pin – đọc pin, đọc lỗi, xóa lỗi

Dùng với **tool pin Nhất Phương**, cho pin VinFast **LFP** và **B1 (LG 14S)**. Gồm 3 mục:

**Đọc pin.** Chọn loại pin: *Tự nhận / LFP / B1*. Mục này hiện:

- % pin, dung lượng Ah;
- điện áp, dòng, công suất, lệch cell;
- nhiệt độ từng cảm biến và FET;
- từng cell, phiên bản BMS, số S/N.

**Đọc lỗi.** Mục này hiện:

- trạng thái 14 mục bảo vệ (OK, Cảnh báo hoặc Lỗi), kèm số lần đã bị;
- lỗi phần cứng của pin LFP (FET, cầu chì, rơ-le).

**Xóa lỗi.**

1. App kiểm tra trước: cell thấp nhất ≥ 2.0 V, nhiệt độ cell trong khoảng -10..65 °C.
2. Đủ điều kiện thì nút **XÓA LỖI** chuyển màu xanh. Bấm nút, app hỏi lại, bấm **XÓA LỖI** lần nữa.
3. Tool chạy 7 bước. Bước nào pin xác nhận thì hiện dấu ✔.

<img src="8_doc_pin.png" width="250"> <img src="9_doc_loi.png" width="250"> <img src="10_xoa_loi.png" width="250">

> ⚠️ Xóa lỗi chỉ xóa lỗi đã lưu trong BMS. Nếu cell hỏng thật, lỗi sẽ báo lại. Hãy kiểm tra pin trước khi xóa.

**Pin B1 đang ngủ:** bấm nút SOC trên pin cho đèn sáng. Trong lúc app đang kết nối, tool tự giữ pin thức.

---

## 🕗 Tab Đồng hồ – cài giờ Evo Grand

Dùng với **mạch báo giờ Evo Grand**. Tab này có:

- giờ đang chạy trên mạch;
- nút **Lấy giờ từ điện thoại**: bấm 1 lần là đúng giờ;
- **Đặt giờ thủ công**: chọn ngày giờ rồi bấm đặt;
- **Kiểu giờ**: 12h (AM/PM) hoặc 24h;
- **Đơn vị**: km hoặc mile. Đồng hồ xe tự lưu, chỉ cần bấm 1 lần.

<img src="11_dong_ho.png" width="300">

---

## ⚙️ Cài đặt

Bấm **dấu 3 chấm ở góc trên bên phải**, chọn **Cài đặt thiết bị**:

- **Đổi tên** mạch, ví dụ "Xe Feliz anh Hòa".
- **Đặt mật khẩu** (4–8 số). Điện thoại khác phải nhập đúng mật khẩu mới xem và chỉnh được.
- Nhập **dung lượng pin (Ah)** và **giá điện** để app tính đúng Ah còn lại và tiền điện.
- **Đảo dấu dòng sạc:** bật lên nếu cắm sạc mà app không hiện "Đang sạc".

<img src="5_cai_dat.png" width="300"> <img src="6_mat_khau.png" width="300">

Muốn đổi sang xe hoặc mạch khác: bấm **dấu 3 chấm**, chọn **Đổi xe**.

---

## 📱 iPhone / không cài app

Mỗi mạch có trang web riêng, xem được trên mọi điện thoại:

| Mạch | Wi-Fi | Mật khẩu | Địa chỉ |
|---|---|---|---|
| Mạch báo % pin | `VINFAST_BMS_xxxx` | `12345678` | `192.168.4.1` |
| Mạch báo giờ Evo Grand | `EvoGrand-...` | `12345678` | `192.168.4.1` |
| Tool pin | `TOOL_PIN_xxxx` | `12345678` | `192.168.4.1` |

Cách vào: bắt Wi-Fi của mạch, rồi mở Safari hoặc Chrome và gõ `192.168.4.1`. Trong lúc nối Wi-Fi của mạch, điện thoại sẽ không vào được 4G.

<img src="7_trang_web.png" width="300">

Trang web của tool pin cũng có 3 mục Đọc pin, Đọc lỗi, Xóa lỗi:

<img src="12_web_tool_pin.png" width="700">

---

## ❓ Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| App không tìm thấy mạch | Bật khóa xe (hoặc cắm nguồn tool), bật Bluetooth, đứng gần. Kiểm tra app đã được cấp quyền *Thiết bị lân cận*. |
| Thoát app rồi mở lại không kết nối | Chờ vài giây rồi mở lại app. |
| Báo "Mạch này không hỗ trợ chức năng này" | Mạch đang nối không có chức năng đó. Ví dụ mạch báo % pin không có tab Đồng hồ. |
| Tool pin không đọc được pin B1 | Bấm nút SOC trên pin cho đèn sáng, kiểm tra 2 dây CAN H / CAN L. |
| Nút XÓA LỖI màu xám | Xem dòng chữ vàng trên nút, ví dụ cell dưới 2.0 V hoặc nhiệt độ quá cao. |
| Cắm sạc nhưng không hiện "Đang sạc" | Vào Cài đặt, bật **Đảo dấu dòng sạc**. |
| Quên mật khẩu | Liên hệ Nhất Phương. |

---

<p align="center"><b>NHẤT PHƯƠNG · XE ĐIỆN</b></p>
