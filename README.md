# vietview-scan

Máy quét vé QR bằng camera điện thoại cho Ban tổ chức **HumberVSA — Movie Night: Jingle & Mingle**.

- Trang này chỉ là giao diện quét. Mọi dữ liệu và việc check-in nằm ở Google Apps Script Web App của BTC.
- Mở trang bằng nút **📷 Mở máy quét camera** trên trang check-in của BTC, để trang tự nhận địa chỉ Web App.
- Muốn check-in phải có **PIN của BTC**. Trang không chứa dữ liệu khách hay thông tin bí mật.
- Đọc QR: dùng `BarcodeDetector` có sẵn của trình duyệt nếu có (Android Chrome), nếu không thì dùng [jsQR](https://github.com/cozmo/jsQR) (Apache-2.0) tải qua jsDelivr.

Trang được đặt ở đây vì từ tháng 2/2026 Google chặn camera bên trong trang Apps Script.
