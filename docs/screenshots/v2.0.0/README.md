# Ảnh giao diện — phiên bản 2.0.0 (chụp ngày 26–27/11/2026)

Ảnh chụp từ **ứng dụng thật**: app Windows chạy bằng Electron, trang web chạy trên Microsoft Edge, APK chạy trên máy ảo Android 17 (Pixel 7a).
Cả ba kết nối tới một **máy chủ thử dùng một lần** (PostgreSQL tạm, danh mục DAV thật 55.005 thuốc, ESP32 mô phỏng).

**Dữ liệu trong ảnh là dữ liệu mẫu**, không phải dữ liệu thật trên Mini PC:
- các tài khoản *Quản trị thử nghiệm* và *Người dùng mẫu*;
- 6 thuốc trong tủ với hạn dùng tự đặt;
- 3 lịch nhắc uống thuốc;
- số đo nhiệt độ, độ ẩm của ESP32 mô phỏng.

Ảnh hộp thuốc trước camera là ảnh kiểm thử OCR trong `tests/fixtures/ocr/`. Mã QR ở ảnh Windows 19 là mã minh họa tự tạo, chứa số đăng ký VN-20517-17.

Ảnh tổng hợp: `tong-hop-windows.png`, `tong-hop-web.png` (khung điện thoại), `tong-hop-android.png`.

## Ứng dụng Windows (quản trị) — `windows/`, cửa sổ 1920×1000

| Ảnh | Màn hình |
|---|---|
| 01-dang-nhap | Đăng nhập quản trị (máy chủ tự chọn qua Tailscale, không phải nhập địa chỉ) |
| 02-trang-chu | Trang chủ: khung quét, nhiệt độ/độ ẩm tủ thuốc, cảnh báo |
| 03-quet-thuoc | Quét thuốc bằng webcam, hướng dẫn 3 bước, kết quả gần nhất |
| 04-ket-qua-nhan-dien | Kết quả OCR: ứng viên phù hợp nhất + tối đa 3 ứng viên |
| 05-tu-thuoc | Danh sách thuốc trong tủ |
| 06-chi-tiet-thuoc-trong-tu | Chi tiết một thuốc trong tủ |
| 07-thong-tin-thuoc-danh-muc | Thông tin thuốc trong danh mục Cục Quản lý Dược |
| 08-han-dung | Theo dõi hạn dùng (đã hết hạn, sắp hết hạn, còn hạn) |
| 09-nhac-uong-thuoc | Lịch nhắc uống thuốc theo tuần |
| 10-canh-bao | Cảnh báo hạn dùng, tồn kho thấp, biểu đồ môi trường 24 giờ |
| 11-lich-su | Lịch sử hoạt động |
| 12-quan-tri-thiet-bi-esp32 | Quản trị → Thiết bị ESP32 (trực tuyến, gửi lệnh) |
| 13-quan-tri-tai-khoan | Quản trị → Tài khoản |
| 14-quan-tri-luot-quet | Quản trị → Lượt quét của mọi tài khoản |
| 15-quan-tri-nhat-ky | Quản trị → Nhật ký kiểm toán |
| 16-quan-tri-may-chu | Quản trị → Máy chủ (CSDL, OCR GPU, tài nguyên, dịch vụ) |
| 17-cai-dat | Cài đặt (ngưỡng môi trường, OCR, giọng đọc…) |
| 18-ho-so | Hồ sơ quản trị viên |
| 19-quet-ma-qr-truc-tiep | Camera tự đọc mã QR → tra số đăng ký trong danh mục (không cần AI) |

## Trang web — `web/` (khung điện thoại 390×844 @2x; ảnh 14–15 khung máy tính 1366×768)

| Ảnh | Màn hình |
|---|---|
| 01-khach-quet-thu | Khách chưa đăng nhập: “Còn 5/5 lượt” quét thử |
| 02-dang-nhan-dien | Đang nhận diện ảnh (tiến trình 4 bước) |
| 03-ket-qua-nhan-dien | Kết quả nhận diện, 3 ứng viên |
| 04-thong-tin-thuoc | Chi tiết thuốc (tra từ danh mục) |
| 05-khach-het-luot | Khách đã dùng hết 5 lượt |
| 06-dang-nhap-sau-5-luot | Lượt thứ 6 → màn Đăng nhập kèm thông báo hết lượt |
| 07-dang-ky | Đăng ký tài khoản |
| 08-quet-da-dang-nhap | Đã đăng nhập: quét không giới hạn, có thanh Quét — Lịch sử — Hồ sơ |
| 09-lich-su | Lịch sử quét |
| 10-chi-tiet-lich-su | Xem lại một lượt quét |
| 11-ho-so | Hồ sơ người dùng |
| 12-han-dung-thuoc-trong-tu | Xem và sửa hạn dùng thuốc trong tủ |
| 13-cai-dat | Cài đặt ứng dụng |
| 14-may-tinh-khach-quet-thu | Trang web trên máy tính (khách) |
| 15-may-tinh-ket-qua | Kết quả nhận diện trên máy tính |

## APK Android — `android/` (1080×2400, máy ảo Pixel 7a, Android 17)

| Ảnh | Màn hình |
|---|---|
| 01-dang-nhap | Đăng nhập |
| 02-dang-ky | Đăng ký |
| 03-quet-thuoc | Màn quét (camera ảo mặc định của máy ảo Android hiện cảnh phòng khách) |
| 04-lich-su | Lịch sử quét |
| 05-ket-qua-nhan-dien | Kết quả nhận diện của một lượt quét |
| 06-thong-tin-thuoc | Chi tiết thuốc |
| 07-ho-so | Hồ sơ |
| 08-han-dung-thuoc-trong-tu | Hạn dùng thuốc trong tủ (lọc: hết hạn, sắp hết hạn…) |
| 09-sua-han-dung | Sửa ngày hết hạn (quyền duy nhất của tài khoản Scanner trên tủ thuốc) |
| 10-cai-dat | Cài đặt ứng dụng |
| 11-gioi-thieu | Giới thiệu ứng dụng |

Ở ảnh 10–11, dòng “Máy chủ” là địa chỉ tạm (*.trycloudflare.com) của máy chủ thử, đã tắt sau khi chụp. APK thật kết nối tới Mini PC.
