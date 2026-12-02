# rustyfiles desktop 1.0.6-custom.1

Bản Windows x64 dựa trên `gelenmedya/rustyfiles` v1.0.6. Mã phiên bản trong ứng dụng vẫn là 1.0.6. Các thay đổi dưới đây dùng cho trình quản lý tệp desktop.

## Thanh thao tác và chọn tệp

Thanh phím tắt nằm ở đáy cửa sổ. Có thể bấm nút hoặc dùng phím tương ứng.

| Phím | Thao tác |
| --- | --- |
| ↑ / ↓ | Di chuyển dòng hiện tại trong khung tệp và giữ các mục đã đánh dấu. |
| Space | Đánh dấu hoặc bỏ dấu dòng hiện tại khi dùng hai khung tệp. |
| Esc | Bỏ toàn bộ dấu trong khung đang thao tác và giữ vị trí dòng hiện tại. |
| F3 | Xem nhanh mục tại dòng hiện tại. |
| F4 | Mở tệp tại dòng hiện tại trong trình soạn thảo khi dùng hai khung. |
| F5 | Sao chép các mục đã đánh dấu sang thư mục của khung còn lại. |
| F6 | Di chuyển các mục đã đánh dấu sang khung còn lại. Khi dùng một khung, F6 đổi tên. |
| F7 | Tạo thư mục. |
| F8 | Xóa các mục đã chọn theo cài đặt xác nhận của ứng dụng. |
| Alt+F4 | Đóng cửa sổ. |

Dòng hiện tại có viền riêng. Các mục đã đánh dấu vẫn được tô khi di chuyển sang dòng khác. Hai khung giữ lựa chọn riêng.

## Chuyển khung và dùng cây thư mục

- Tab đi theo thứ tự thanh bên → khung trái → khung phải. Shift+Tab đi ngược. Khi thanh bên ẩn, Tab chuyển giữa hai khung tệp.
- Ctrl+Tab từ khung tệp đưa focus vào cây thư mục nếu thanh bên đang hiển thị. Lần đầu dùng phím này có thể bật cây trong cài đặt. Nếu thanh bên thu gọn thành dải biểu tượng, focus chuyển đến danh sách lối tắt đang hiển thị.
- Trong cây, ↑/↓ chọn dòng. ←/→ duyệt nhánh. Space mở hoặc thu gọn nhánh dưới con trỏ, kể cả các ổ đĩa ở gốc cây. Enter mở thư mục trong khung tệp đang thao tác.
- Ctrl+R làm mới. Ctrl+F6 chuyển thẳng giữa hai khung. Ctrl+PageDown chuyển sang tab kế tiếp.

## Xác nhận sao chép và di chuyển

F5 và F6 hiển thị số mục và thư mục đích trước khi thực hiện. Khi gặp tên trùng, thanh hỏi tự nhận focus. Dùng ←/→ để chọn **Replace**, **Skip**, **Keep both** hoặc **Choose…**, rồi nhấn Enter. Sau khi xử lý câu hỏi, focus trở về vị trí trước đó nếu người dùng chưa chuyển focus sang nơi khác.

## Bản portable và kiểm tra

Giải nén toàn bộ ZIP vào một thư mục rồi chạy `Start-RustyFiles.cmd`. Bộ chạy gồm `rustyfiles.exe`, `directlook.exe`, trình khởi chạy và giấy phép. Cấu hình của bản portable lưu trong thư mục `data` cạnh bộ chạy.

Bản release được biên dịch bằng `cargo +stable build --release --locked -p rf-app --bin rustyfiles`. Nội dung từng file trong ZIP đã được đối chiếu bằng SHA-256. SHA-256 của ZIP:

`BA2266F94984A1321DE56CA1A54FCFE40F5C1D92F51740F9335F7935BF6C8543`

Đã thử trực tiếp thao tác ↑/↓, Space và Esc trong khung tệp. Đã thử F5 và F6 với tệp mẫu trùng tên, dùng ←/→ và Enter để chọn Skip, rồi kiểm tra nội dung tệp nguồn và đích. Vòng Tab qua ba vùng, Ctrl+Tab và Space trong cây thư mục chưa được xác nhận trực tiếp trên giao diện bản phát hành.
