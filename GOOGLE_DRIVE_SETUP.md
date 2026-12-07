# Cấu hình đăng nhập Google và Google Drive

1. Trong đúng Google Cloud project, mở **APIs & Services → Library** và bật **Google Drive API**.
2. Cấu hình màn hình đồng ý OAuth (Google Auth Platform). Nếu ứng dụng đang ở chế độ **Testing**, thêm tài khoản Google dùng để thử vào danh sách **Test users**.
3. Mở **APIs & Services → Credentials → Create credentials → OAuth client ID** và chọn **Web application**.
4. Trong **Authorized JavaScript origins**, thêm đúng các gốc dùng để mở ứng dụng:
   - `https://hmhflow.github.io` cho GitHub Pages. URL của trang là `https://hmhflow.github.io/CashFlow/`, nhưng origin chỉ gồm scheme + hostname — không thêm `/CashFlow/`.
   - `http://localhost:PORT` nếu thử cục bộ; thay `PORT` bằng đúng cổng mà máy chủ phát triển đang dùng. Scheme và cổng phải trùng chính xác với thanh địa chỉ.
5. Đảm bảo Client ID của Web application trong `google-config.js` thuộc project vừa cấu hình. Đây là Client ID công khai dùng cho trình duyệt; không đặt OAuth client secret trong ứng dụng tĩnh.
6. Mở `https://hmhflow.github.io/CashFlow/`, cho phép cửa sổ bật lên nếu trình duyệt yêu cầu, rồi đăng nhập.

Ứng dụng sử dụng quyền `drive.appdata`. File dữ liệu được lưu trong vùng riêng ẩn của ứng dụng (`appDataFolder`) và không xuất hiện như một file thông thường trong Drive.

Nếu màn hình đăng nhập báo không tải được dịch vụ Google, kiểm tra kết nối tới `accounts.google.com` và trình chặn nội dung. Nếu Google từ chối yêu cầu hoặc báo lỗi origin, xác nhận Client ID thuộc đúng project, origin đã được thêm chính xác, tài khoản thử đã nằm trong Test users (khi đang Testing), và Google Drive API đã bật. Thay đổi ở Google Cloud Console có thể mất vài phút để áp dụng.
