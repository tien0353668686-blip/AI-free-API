# Hướng dẫn bộ mã nguồn FreeLLMAPI

Đây là mã nguồn gốc kèm workflow build Windows, chưa phải bản giao diện ChatGPT hay đăng nhập Google.
Chưa chạy kiểm thử build trên Windows.

## Tạo EXE trên GitHub
1. Đăng nhập GitHub, tạo repository riêng (private).
2. Giải nén gói này, tải toàn bộ nội dung thư mục freellmapi-main lên repository (bao gồm .github).
3. Vào Actions, bật workflows nếu GitHub yêu cầu.
4. Chọn Build Windows > Run workflow > Run workflow.
5. Khi hoàn tất màu xanh, mở lần chạy, tải artifact FreeLLMAPI-Windows.
6. Giải nén artifact để lấy EXE. Nếu đỏ, xem log bước lỗi. Có thể phát sinh phí Actions tùy hạn mức tài khoản.
7. Chỉ chạy file bạn tin cậy. Bản tự build có thể chưa ký số.

## Sử dụng
Mở ứng dụng, chọn ngôn ngữ tiếng Việt trong cài đặt nếu có. Xem README.vi.md và docs trong mã nguồn để cấu hình nhà cung cấp.
Đăng ký API key tại nhà cung cấp AI, thêm vào mục Keys. Giữ khóa bí mật, không tải khóa lên GitHub.
Chọn model và dùng Playground để chat. Các hạn mức miễn phí do từng nhà cung cấp quyết định.
Không có chức năng đăng nhập Google mới được bổ sung trong gói này. Đăng nhập Google cần cấu hình OAuth và kiểm thử riêng.
Không có giao diện sao chép ChatGPT 100% hoặc chức năng tạo video mới trong gói này.
