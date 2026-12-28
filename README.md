# Remote All Device

Điều khiển từ xa giữa PC Windows và điện thoại Android, theo mọi chiều: PC với PC, PC với điện thoại,
điện thoại với PC, điện thoại với điện thoại. Một thiết bị có thể điều khiển nhiều thiết bị cùng lúc.

> Bản đầu tiên (0.2.0) đang được chuẩn bị. Các link tải bên dưới có hiệu lực khi bản này được phát hành.

## Dùng thử trong mạng nội bộ

1. Tải bản mới nhất từ [trang tải](https://github.com/taudomite/remote-all-public/releases/latest):
   - Windows: [bản cài đặt](https://github.com/taudomite/remote-all-public/releases/latest/download/remote-all-device-windows-setup.exe) hoặc [bản chạy ngay, không cần cài](https://github.com/taudomite/remote-all-public/releases/latest/download/remote-all-device-windows-portable.exe)
   - Android: [file APK](https://github.com/taudomite/remote-all-public/releases/latest/download/remote-all-device.apk)
2. Trên một PC, bấm **Dùng máy này làm máy chủ**. Nếu Windows Firewall hỏi, chọn cho phép trong mạng riêng (Private).
3. Mở app trên các thiết bị khác trong cùng Wi-Fi. App tự tìm thấy PC đó và tự kết nối; nếu có nhiều máy chủ, app cho
   bạn chọn. Một số Wi-Fi công cộng hoặc Wi-Fi khách chặn việc này; khi đó vào **Cài đặt > Địa chỉ** và nhập địa chỉ mà
   PC hiển thị, ví dụ `192.168.1.10:8765`.
4. Ở mục **Thiết bị lân cận**, bấm **Ghép nối**. Hai máy hiện cùng một mã 6 số; bấm **Cho phép** trên máy kia là xong. Hoặc
   quét mã QR, hoặc nhập **ID** và **mật khẩu**.

Không có Wi-Fi chung? Cho một máy phát điểm truy cập (hotspot) và máy kia kết nối vào đó.

Android cần thêm hai bước trên máy bị điều khiển:

- Bấm **Chia sẻ màn hình này** và đồng ý. Android bắt buộc hỏi lại ở mỗi phiên.
- Bấm **Bật quyền Trợ năng**. Nếu thiếu quyền này, máy khác chỉ xem được. Trên Android 13 trở lên, app cài từ file APK
  có thể bị chặn quyền; khi đó mở **Cài đặt > Ứng dụng > Remote All Device > ⋮ > Cho phép cài đặt bị hạn chế**.

**Điều khiển nhóm:** đánh dấu nhiều thiết bị trong danh sách đã lưu rồi bấm **Điều khiển**. Nhóm có thể gồm cả PC
lẫn điện thoại. Khi bật **Đồng loạt**, mọi thao tác trên màn hình đang mở được gửi tới tất cả thiết bị đang được đánh dấu.

**Màn hình rộng hơn:** bấm **Rộng nhất** để thu gọn cả thanh nút và danh sách máy. Tay nắm nhỏ ở mép trên mở lại. Khi vào
toàn màn hình, app tự thu gọn như vậy. Muốn chỉ thu gọn danh sách máy, bấm nút ngay trên danh sách.

**Truyền file:** bấm **Gửi file** hoặc kéo thả file vào màn hình đang điều khiển; ở chế độ nhóm, file tới mọi thiết bị đang
chọn. Bấm **Lấy file** để mở hộp chọn file trên thiết bị kia, rồi chọn file muốn lấy. File nhận được nằm trong thư mục
**Tải xuống > Remote All Device**.

**Nhắn tin:** bấm **Nhắn tin** khi đang kết nối; bên nào cũng nhắn trước được, và gửi được cho cả nhóm. Bấm nút kẹp giấy để gửi ảnh hoặc
file; ảnh hiện ngay trong khung chat. Tin đi thẳng giữa hai
máy và chỉ được giữ tới khi đóng app.

**Quét mã QR:** bấm **Mã QR** trên máy muốn điều khiển, rồi bấm **Quét mã QR** trên thiết bị kia.

**Ngôn ngữ:** Việt, Anh, Nhật, Hàn, Trung; đổi trong **Cài đặt > Giao diện**.

**Mật khẩu cố định:** đặt trong **Cài đặt**. Nó dùng song song với mật khẩu tạm và không tự đổi.

**Gõ tiếng Việt:** gõ thẳng vào màn hình đang điều khiển bằng Unikey hoặc EVKey, hoặc bấm **Gõ chữ** để gửi cả câu.

**Task Manager:** Windows chặn app thường điều khiển các cửa sổ quản trị. Nút **Task Manager** mở nó ở chế độ thường để chuột
không bị khóa. Muốn dùng đầy đủ, trên máy bị điều khiển chọn **Cài đặt > Khởi động lại bằng quyền quản trị**.

**Cập nhật:** app tự kiểm tra khi mở và mỗi 6 giờ, rồi tự cài khi không có phiên nào. Có thể tắt trong **Cài đặt**. Bản chạy
ngay chỉ báo có bản mới; Android có thể hỏi lại trước khi cài.

## Giới hạn hiện tại

- Windows: không điều khiển được màn hình khóa, hộp thoại UAC và cửa sổ chạy quyền quản trị (trừ khi app cũng chạy
  quyền quản trị; app báo cho người điều khiển khi gặp trường hợp này).
- Video trên Windows được nén bằng GPU (Media Foundation). Máy không hỗ trợ hoặc driver lỗi thì tự chuyển sang CPU
  (OpenH264); có thể tắt GPU trong **Cài đặt**.
- Âm thanh: chỉ nghe thiết bị đang mở trên màn hình. Android cần bản 10 trở lên và quyền ghi âm (ứng dụng không dùng
  micro); một số ứng dụng như cuộc gọi hoặc phim có bản quyền không cho lấy âm thanh.
- Chưa điều khiển được iPhone, macOS, Linux. File truyền dở không tiếp tục được khi mất kết nối.
