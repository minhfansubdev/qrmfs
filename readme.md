# 🔍 QR Lens

**Quét mã QR, tải ảnh & phân tích thông minh ngay trên trình duyệt**

[HTML5](https://www.google.com/search?q=https%3A%2F%2Fdeveloper.mozilla.org%2Fdocs%2FWeb%2FHTML)
[Tailwind CSS](https://www.google.com/search?q=https%3A%2F%2Ftailwindcss.com%2F)
[JavaScript](https://www.google.com/search?q=https%3A%2F%2Fdeveloper.mozilla.org%2Fdocs%2FWeb%2FJavaScript)
[GSAP](https://www.google.com/search?q=https%3A%2F%2Fgsap.com%2F)
[jsQR](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fcozmo%2FjsQR)


*Ứng dụng web một tệp (single-file) kết hợp hiệu ứng mở đầu **3D Cyber Vault Door** và bộ công cụ giải mã, phân tích bảo mật mã QR hoàn toàn cục bộ trên trình duyệt.*

&lt;/div&gt;

---

## ✨ Giới thiệu tổng quan

**QR Lens** (`qrlens-intro.html`) là ứng dụng web chạy trực tiếp trên trình duyệt mà không cần cài đặt máy chủ hay backend. Toàn bộ quá trình quét ảnh, đọc camera, phân tích cấu trúc dữ liệu và lưu lịch sử đều diễn ra **cục bộ trên thiết bị của người dùng** — hình ảnh và nội dung không bao giờ được gửi đi máy chủ bên ngoài.

Điểm nhấn khác biệt của phiên bản này là màn hình mở đầu **3D Cyber Vault Door** dựng bằng CSS 3D kết hợp **GSAP 3.12.5**, mô phỏng cửa kho bảo mật gồm hai cánh cửa thép, thanh đồng bộ tiến trình, khóa cơ khí thủy lực trung tâm, dải ánh sáng laser và âm thanh tổng hợp qua **Web Audio API**.

---

## 🚀 Tính năng nổi bật

### 1. Hiệu ứng mở đầu 3D Cyber Vault Door
- Hai cánh cửa 3D mang thương hiệu **Minh Fansub** xoay mở theo trục đối xứng kèm hiệu ứng đẩy góc nhìn camera (*Camera Push-In*).
- Mô-đun khóa cơ khí trung tâm với vòng xoay điện tử, chốt ngàm hai bên rút mở và đổi trạng thái đèn LED từ `LOCKED` sang `UNLOCKED`.
- Âm thanh đồng bộ bằng **Web Audio API** (chime xác thực, tiếng mở chốt kim loại) kết hợp hiệu ứng âm thanh mở cửa MP3.
- Có cơ chế dự phòng an toàn: tự động bỏ qua màn intro nếu thư viện GSAP không tải được, và phát âm thanh ở lần tương tác đầu tiên nếu trình duyệt chặn autoplay.

### 2. Ba phương thức nhập dữ liệu linh hoạt
- **Tải ảnh lên:** Hỗ trợ kéo thả, chọn tệp (`PNG`, `JPG`, `WEBP`, `GIF`) hoặc dán ảnh trực tiếp từ clipboard (`Ctrl+V`). Quét theo 3 lớp để tăng độ chính xác:
  1. `jsQR` ở độ phân giải hiển thị (tối đa `1600px`, thử cả ảnh gốc lẫn ảnh đảo màu `attemptBoth`).
  2. `jsQR` ở kích thước thu gọn (`640px`) cho ảnh độ phân giải cao hoặc nhiễu.
  3. `BarcodeDetector` gốc của trình duyệt làm lớp dự phòng.
  - Tự động vẽ khung xanh lá đánh dấu vị trí mã QR phát hiện được trên ảnh xem trước.
- **Camera trực tiếp:** Quét thời gian thực bằng `getUserMedia`, có khung quét laser chuyển động, chống quét trùng lặp trong `2,5 giây`, hỗ trợ **đổi camera trước/sau**, bật/tắt **đèn flash (`torch`)** trên thiết bị hỗ trợ và tự gợi ý chuyển sang tải ảnh nếu thiếu quyền hoặc không có camera.
- **Nhập tay:** Dán trực tiếp liên kết, đường dẫn, chuỗi VietQR, cấu hình Wi-Fi hoặc văn bản bất kỳ; hỗ trợ phím tắt `Ctrl+Enter` / `Cmd+Enter`.

### 3. Nhận diện & phân tích chuyên sâu 12 loại dữ liệu

| Loại dữ liệu | Mã định danh | Khả năng phân tích & thao tác hỗ trợ |
| :--- | :--- | :--- |
| Liên kết Web | `url` | Tách giao thức, host, port, từng đoạn path, `#hash`, query params; chấm điểm rủi ro an toàn; nút mở liên kết |
| Đường dẫn tệp | `path` | Nhận diện Windows Path / POSIX / `file://`; tách tên tệp, phần mở rộng, độ sâu thư mục; cảnh báo bảo mật tệp cục bộ |
| VietQR / Thanh toán | `vietqr` | Giải mã chuẩn **EMVCo TLV**: phân biệt QR tĩnh/động, tra cứu 37 ngân hàng/ví Việt Nam theo mã BIN, số tài khoản, số tiền (VND), tiền tệ, quốc gia, nội dung chuyển khoản, mã hóa đơn và CRC |
| Cấu hình Wi-Fi | `wifi` | Tách SSID, chuẩn bảo mật, mật khẩu (có nút **Hiện/Ẩn** và sao chép) và trạng thái mạng ẩn |
| Danh bạ vCard | `vcard` | Trích xuất họ tên, chức vụ, tổ chức, nhiều SĐT/email, website, địa chỉ và ghi chú |
| Email | `email` | Giải mã `mailto:` và `MATMSG:` gồm người nhận, tiêu đề, nội dung; nút mở ứng dụng Email |
| Số điện thoại | `tel` | Hiển thị số máy, nút **Gọi ngay** và sao chép nhanh |
| Tin nhắn SMS | `sms` | Tách số nhận và nội dung tin nhắn (`sms:` / `smsto:`) |
| Vị trí địa lý | `geo` | Tách vĩ độ / kinh độ; nút mở trực tiếp trên **Google Maps** |
| Sự kiện lịch | `event` | Nhận diện chuỗi `BEGIN:VEVENT` và hiển thị thống kê văn bản chi tiết |
| Dữ liệu JSON | `json` | Kiểm tra hợp lệ, đếm phần tử mảng hoặc số trường đối tượng, định dạng đẹp (indent 2 khoảng trắng) |
| Văn bản thuần | `text` | Thống kê ký tự, từ, dòng, byte UTF-8; biểu đồ tỷ lệ chữ cái/số/ký hiệu/khoảng trắng; gợi ý chuỗi Base64; tự trích xuất URL, Email và SĐT Việt Nam (`+84`/`0`) |

### 4. Kiểm tra an toàn URL tự động
Hệ thống chấm điểm rủi ro (`safe` / `warn` / `danger`) trực tiếp trên trình duyệt dựa trên các dấu hiệu:
- Giao thức mã hóa `HTTPS` so với `HTTP` không mã hóa hoặc giao thức lạ.
- Tên miền là địa chỉ **IP trực tiếp**, chứa ký tự **Punycode (`xn--`)** hoặc ký tự **`@`** che giấu tên miền đích.
- Liên kết qua **dịch vụ rút gọn** phổ biến (`bit.ly`, `tinyurl.com`, `t.co`, `zalo.me`, ...).
- Từ khóa nhạy cảm thường gặp trong lừa đảo (`login`, `verify`, `otp`, `bank`, `dangnhap`, `xacminh`, ...).
- Tham số chuyển hướng (`redirect`, `next`, `return`, `url`, `goto`) trỏ sang URL khác.
- Đường dẫn quá dài (`> 180` ký tự) hoặc dùng **cổng không tiêu chuẩn** (khác `80` / `443`).

### 5. Lịch sử, dữ liệu mẫu & trải nghiệm người dùng
- **6 mẫu thử nhanh** tích hợp sẵn: *Liên kết Web*, *URL cảnh báo*, *Wi-Fi*, *VietQR*, *Danh bạ* và *Văn bản & JSON*.
- **Lịch sử quét cục bộ:** Lưu tối đa **50 mục** trong `localStorage` (`qr_lens_history_v1`), tự động khử trùng lặp, hỗ trợ tìm kiếm theo nội dung hoặc loại dữ liệu, mở lại nhanh, xóa từng mục hoặc xóa toàn bộ qua hộp thoại xác nhận.
- **Tiện ích bổ trợ:** Bật/tắt âm báo khi quét thành công, thông báo toast, nút sao chép nhanh trên từng trường dữ liệu và giao diện responsive tối ưu cho cả máy tính lẫn điện thoại.

---

## 🛠️ Công nghệ & thư viện sử dụng

| Thành phần | Phiên bản / Nguồn | Vai trò |
| :--- | :--- | :--- |
| HTML5 / CSS3 / Vanilla JS | ES6+ | Cấu trúc, giao diện, toàn bộ logic giải mã và phân tích |
| Tailwind CSS | `3.4.17` (Play CDN) | Thiết kế giao diện hiện đại, responsive |
| Lucide Icons | `0.460.0` (unpkg) | Hệ thống icon SVG trong ứng dụng chính |
| jsQR | `1.4.0` (jsDelivr) | Giải mã QR từ ảnh và khung hình camera |
| BarcodeDetector API | Native Web API | Lớp dự phòng quét mã QR trên trình duyệt hỗ trợ |
| GSAP | `3.12.5` (cdnjs) | Điều phối chuỗi chuyển động mở đầu 3D Cyber Vault Door |
| Font Awesome | `6.5.1` (cdnjs) | Biểu tượng ổ khóa và huy hiệu trên màn mở đầu |
| Google Fonts | `Inter`, `JetBrains Mono`, `Plus Jakarta Sans` | Bộ phông chữ giao diện và chữ kỹ thuật |
| Web Audio API | Native Web API | Tổng hợp âm báo quét và âm thanh mở chốt cơ khí |

---

## 📂 Cấu trúc dự án

```text
.
├── qrlens-intro.html   # Toàn bộ mã nguồn ứng dụng (HTML, CSS, JS, Intro 3D & QR Lens)
└── README.md           # Tài liệu giới thiệu dự án
```

---

## ⚡ Hướng dẫn sử dụng

1. **Mở trực tiếp:** Tải hoặc mở tệp `qrlens-intro.html` bằng trình duyệt hiện đại (Chrome, Edge, Firefox, Safari) để sử dụng ngay tính năng **Tải ảnh**, **Nhập tay**, **Dữ liệu mẫu** và **Lịch sử**.
2. **Dùng Camera trực tiếp:** Các trình duyệt yêu cầu ngữ cảnh bảo mật (`HTTPS` hoặc `localhost`) để cấp quyền camera. Bạn có thể chạy nhanh máy chủ cục bộ bằng Python:

```bash
python3 -m http.server 8000
```

Sau đó truy cập `http://localhost:8000/qrlens-intro.html` trên trình duyệt.

> **Lưu ý về mạng:** Ứng dụng chạy hoàn toàn không cần backend, nhưng lần đầu mở trang cần kết nối internet để tải các thư viện CDN (Tailwind CSS, Lucide, jsQR, GSAP, Font Awesome, Google Fonts). Nếu GSAP không tải được, trang sẽ tự bỏ qua màn intro để vào thẳng QR Lens.

---

## 🏦 Danh sách ngân hàng & ví hỗ trợ VietQR

Ứng dụng tích hợp sẵn bảng tra cứu **37 mã BIN ngân hàng và ví điện tử Việt Nam** (`VN_BANKS`), bao gồm Vietcombank, Techcombank, MB Bank, BIDV, VietinBank, ACB, VPBank, TPBank, Sacombank, Agribank, HDBank, VIB, SHB, MSB, OCB, LPBank, SeABank, Eximbank, Nam A Bank, PVcomBank, Bac A Bank, BVBank / Timo, UOB Vietnam, Shinhan Bank, Public Bank, OceanBank, ABBank, VietBank, VietABank, BaoViet Bank, DongA Bank, SaigonBank, Co-opBank, KienlongBank, PGBank, Cake by VPBank và Ubank by VPBank.

---

## ⚠️ Lưu ý kỹ thuật & quyền riêng tư

- **Bảo mật dữ liệu:** Ảnh tải lên, khung hình camera và lịch sử quét chỉ được xử lý và lưu trong trình duyệt của bạn (`localStorage`).
- **Giới hạn kiểm tra URL:** Tính năng chấm điểm an toàn phân tích **cấu trúc chuỗi URL** cục bộ, không gọi API kiểm tra danh sách đen trực tuyến — người dùng vẫn nên cẩn trọng với các đường dẫn lạ.
- **Xác nhận giao dịch VietQR:** Luôn đối chiếu lại tên người nhận và số tiền hiển thị trên ứng dụng ngân hàng trước khi xác nhận chuyển khoản.
- **Tương thích trình duyệt:** Tính năng đèn flash (`torch`) và `BarcodeDetector` chỉ hoạt động trên các thiết bị/trình duyệt hỗ trợ (chủ yếu Chromium trên di động).

---

## 👨‍💻 Tác giả & Liên hệ

&lt;div align=&quot;center&quot;&gt;

**Phạm Bình Minh** — *Minh Fansub Dev Studio*  
📍 Yên Thắng, Tam Điệp, Ninh Bình, Việt Nam  

[Website](https://www.google.com/search?q=https%3A%2F%2Fzyo.lol%2Fminhfansub)
[](mailto:minhfansub@gmail.com)