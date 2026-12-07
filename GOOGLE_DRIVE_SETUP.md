# Cấu hình đăng nhập Google và Google Drive

1. Trong đúng Google Cloud project, mở **APIs & Services → Library** và bật **Google Drive API**.
2. Cấu hình màn hình đồng ý OAuth (Google Auth Platform). Nếu ứng dụng đang ở chế độ **Testing**, thêm tài khoản Google dùng để thử vào danh sách **Test users**.
3. Mở **APIs & Services → Credentials → Create credentials → OAuth client ID** và chọn **Web application**.
4. Trong **Authorized JavaScript origins**, thêm đúng các gốc dùng để mở ứng dụng:
   - `https://hmhflow.github.io` cho GitHub Pages. URL của trang là `https://hmhflow.github.io/CashFlow/`, nhưng origin chỉ gồm scheme + hostname — không thêm `/CashFlow/`.
   - `http://localhost:PORT` nếu thử cục bộ; thay `PORT` bằng đúng cổng mà máy chủ phát triển đang dùng. Scheme và cổng phải trùng chính xác với thanh địa chỉ.
5. Đảm bảo Client ID của Web application trong `google-config.js` thuộc project vừa cấu hình. Đây là Client ID công khai dùng cho trình duyệt; không đặt OAuth client secret trong ứng dụng tĩnh.
6. Mở `https://hmhflow.github.io/CashFlow/`, cho phép cửa sổ bật lên nếu trình duyệt yêu cầu, rồi đăng nhập.

Ứng dụng chỉ lưu dữ liệu giao dịch và danh mục trong vùng riêng ẩn `appDataFolder` của Google Drive. Sau khi đăng nhập, CashFlow đợi tải dữ liệu Drive xong mới mở ứng dụng; nếu đã có file thì file đó là nguồn dữ liệu duy nhất và không bị ghi đè bởi dữ liệu trên thiết bị. Mọi thay đổi được tự động lưu lên file Drive, không có nút đồng bộ/tải thủ công.

CashFlow yêu cầu các scope `openid email profile https://www.googleapis.com/auth/drive.appdata`; scope `drive.appdata` được thêm bắt buộc kể cả khi cấu hình `scopes` bị thay đổi. Ứng dụng không cần quyền Drive rộng hơn để liệt kê và cập nhật file trong `appDataFolder`.

Nếu chưa có file Drive, ứng dụng tạo file mới với danh mục mặc định và danh sách giao dịch trống. Nếu phát hiện dữ liệu CashFlow cũ trong `localStorage`, ứng dụng chỉ hỏi chuyển dữ liệu đó lên Drive trong trường hợp này. Dữ liệu cũ không gắn với tài khoản Google; chỉ chọn **OK** nếu dữ liệu đúng với tài khoản đang đăng nhập. Chọn **Hủy** để bắt đầu bằng dữ liệu trống. Bản cũ trên thiết bị chỉ bị xóa sau khi file Drive được tạo thành công. Nếu đã có file Drive, ứng dụng tải file đó làm nguồn chính và không đề nghị nhập/ghi đè từ thiết bị.

Dữ liệu giao dịch/danh mục không được đọc hoặc ghi vào `localStorage` trong hoạt động bình thường; chỉ trạng thái giao diện (ví dụ trang đang mở) có thể được giữ tại đó. Access token chỉ nằm trong bộ nhớ của trang.

Nếu ứng dụng báo `ACCESS_TOKEN_SCOPE_INSUFFICIENT`, hãy bấm **Cấp lại quyền Drive** trong CashFlow và chấp thuận quyền `drive.appdata`. Nếu đang ở màn hình đăng nhập, hãy thu hồi kết nối CashFlow trong **Google Account → Security → Your connections to third-party apps and services**, tải lại trang rồi đăng nhập và cấp quyền lại. Việc này làm mới grant/token cũ; ứng dụng sẽ giữ dữ liệu chưa lưu trong tab và tự thử lưu lại sau khi quyền được cấp.

Nếu màn hình đăng nhập báo không tải được dịch vụ Google, kiểm tra kết nối tới `accounts.google.com` và trình chặn nội dung. Nếu Google từ chối yêu cầu hoặc báo lỗi origin, xác nhận Client ID thuộc đúng project, origin đã được thêm chính xác, tài khoản thử đã nằm trong Test users (khi đang Testing), và Google Drive API đã bật. Thay đổi ở Google Cloud Console có thể mất vài phút để áp dụng.
