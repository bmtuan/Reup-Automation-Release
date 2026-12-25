# Changelog

## v0.4.8 — 2026-12-25

- Thêm âm thanh: thêm tab **Lịch tự động**. Tạo lịch cho cả nhóm kênh hoặc từng kênh, chạy theo tần suất (ví dụ 4 giờ 1 lần) hoặc vào giờ cố định mỗi ngày (ví dụ 06:00 và 20:00). Mỗi lịch có cấu hình riêng; danh sách lịch cho bật/tắt, chạy ngay, dừng, sửa, xóa và xem kết quả lượt gần nhất. Lịch chỉ chạy khi app đang mở, lượt bị lỡ được chạy bù một lần khi mở lại app.
- Thêm âm thanh: khi "Chạy từng kênh", kênh quét bị lỗi (ví dụ cookie hết hạn) nay được ghi rõ trong dòng kết quả của kênh đó.

## v0.4.7 — 2026-12-24

- Kênh: sửa lỗi cookie hết hạn sau khoảng 2 giờ (Google bắt đầu gắn phiên đăng nhập với trình duyệt từ 18/12). Sau khi cập nhật cần **quét lại tài khoản một lần** để lấy cookie mới. Các kênh cùng một tài khoản nay dùng chung bộ cookie mới nhất, làm mới một kênh không còn khiến kênh khác báo hết hạn.

## v0.4.6 — 2026-12-22

- License: sửa lỗi bị văng key mỗi lần bật VPN (fake IP) hoặc đổi mạng Wi-Fi ↔ dây. App nay ghi nhớ mã máy lúc kích hoạt nên không còn bị tính thành thiết bị mới. Lần đầu mở sau khi cập nhật nên tắt VPN.

## v0.4.5 — 2026-12-17

- Lên lịch: tạo thumbnail bằng **ChatGPT**. Khi bật "Tạo thumbnail" có thêm ô chọn công cụ vẽ ảnh (Google Flow hoặc ChatGPT); cả hai kiểu "Prompt từ tiêu đề" và "Giống ảnh Google" đều dùng được với ChatGPT.
- Tài khoản: thêm tab **Tài khoản AI** chứa tài khoản Flow và tài khoản ChatGPT, tách khỏi danh sách kênh YouTube. Thêm tài khoản ChatGPT bằng cách đăng nhập trong cửa sổ Chrome app mở ra rồi đóng cửa sổ đó. Có nhiều tài khoản thì app dùng xoay vòng, tự bỏ qua tài khoản vừa hết lượt tạo ảnh.

## v0.4.4 — 2026-12-13

- Lên lịch: sửa lỗi không tạo được thumbnail bằng Flow ("app không gửi RPC") sau khi Google Flow đổi cách sinh ảnh. Model ảnh mặc định nay là **Nano Banana 3**, hết lượt thì tự chuyển sang Nano Banana 2.1 rồi 2 Lite.
- Lên lịch: AI viết tiêu đề / mô tả tự gọi lại khi model dùng hết token lúc suy luận, và báo rõ lý do nếu vẫn không viết xong thay vì báo "Phản hồi AI không đúng định dạng".

## v0.4.3 — 2026-12-07

- Thêm âm thanh: bộ lọc lượt xem nay tính theo **lượt xem trong 48 giờ gần nhất** (số Thời gian thực của Studio) thay cho tổng lượt xem. Ngưỡng mặc định 1.000, mỗi video hiển thị kèm lượt xem 48h.
- Thêm âm thanh: câu tổng kết sau khi quét báo rõ kênh nào bị lỗi (ví dụ cookie hết hạn) thay vì chỉ báo không tìm thấy video.

## v0.4.2 — 2026-12-05

- Thêm âm thanh: sửa bộ lọc **Chỉ giữ video từ X lượt xem** — trước đây mọi video bị coi là 0 lượt xem nên bị loại hết.

## v0.4.1 — 2026-12-04

- Thêm âm thanh: thêm tuỳ chọn **Chỉ giữ video từ X lượt xem** (mặc định 10.000, có thể chỉnh) ở bước Quét video. Bảng video hiện thêm số lượt xem.

## v0.4.0 — 2026-12-03

Phiên bản mới được xây dựng lại hoàn toàn trên nền tảng mới, giao diện và cách dùng giữ nguyên như cũ.

- Dữ liệu cũ (kênh, nhóm kênh, tài khoản, cài đặt, lịch sử âm thanh) được dùng tiếp, không cần làm lại.
- Thêm trang **Nhật ký**: xem lại những việc các tác vụ đã làm (lên lịch, thêm âm thanh, xóa - back, kiểm tra…), lọc riêng cảnh báo và lỗi.
- Lên lịch: tự bật kiếm tiền và chèn quảng cáo khi lên lịch video.
- Xóa - Back: lưu file nhật ký .txt cho từng kênh.
- Từ bản này, ứng dụng tự kiểm tra và cập nhật ở trang **Cài đặt**.
- Bỏ trang Studio thống kê kênh.

Lưu ý: sau khi cài, có thể gỡ bản Reup Automation cũ trong Windows (Cài đặt → Ứng dụng). Không cần gỡ trước khi cài.
