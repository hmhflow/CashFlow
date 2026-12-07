# Cấu hình Google Drive cho GitHub Pages

1. Mở Google Cloud Console → APIs & Services → Library.
2. Bật **Google Drive API**.
3. Mở Credentials → Create Credentials → OAuth client ID → Web application.
4. Thêm Authorized JavaScript origins:
   - `https://hmhflow.github.io`
   - `http://localhost` nếu chạy thử local.
5. Client ID đã được cấu hình trong `google-config.js`.
6. Khi deploy GitHub Pages, mở `https://hmhflow.github.io/CashFlow/` và nhấn **Đăng nhập Google**.

Ứng dụng sử dụng quyền `drive.appdata`. File dữ liệu được lưu trong vùng riêng ẩn của ứng dụng (`appDataFolder`) và không xuất hiện như một file thông thường trong Drive.
