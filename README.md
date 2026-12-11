# Study Assistant (Android HUD v2.0)

Trợ lý học tập Android với giao diện **HUD v2.0 siêu gọn**: khởi động chỉ với **1 nút `Bắt đầu` / `Dừng lại`**, icon trạng thái nhỏ gọn cạnh đồng hồ `12:30`, dải cảm ứng rìa trong suốt không chiếm Focus của ứng dụng bên dưới, trả đáp án nhanh dạng **`1.B`**, và tạo **lời giải chi tiết** ngay trong **Lịch sử phân tích**.

> **Tải file cài đặt (APK):** Truy cập mục **[Releases](../../releases/latest)** để tải `StudyAssistant-v2.0.0-release.apk` (khuyên dùng) hoặc `StudyAssistant-v2.0.0-debug.apk`.

---

## 1. Hướng dẫn cài đặt trên điện thoại Android

1. Tải file **`StudyAssistant-v2.0.0-release.apk`** từ trang **Releases** về điện thoại.
2. Mở file `.apk` vừa tải → nếu Android hỏi **"Cài đặt ứng dụng không rõ nguồn gốc"**, hãy cho phép trình duyệt/trình quản lý tệp cài đặt.
3. Nếu Google Play Protect hiện hộp thoại nhắc xác nhận ứng dụng cài ngoài Play Store, chọn **"Vẫn cài đặt"**.
4. Mở ứng dụng **Study Assistant**.

---

## 2. Cấu hình AI, Fetch Models & Kiểm thử (Settings)

Mặc định khi mới cài đặt, app bật sẵn **Demo Mock (Offline)** để bạn trải nghiệm ngay toàn bộ cử chỉ và thông báo `1.B`.

Khi kết nối AI thật (**OpenAI-compatible**, **Google Gemini**, hoặc **Custom HTTP Gateway**):
1. Vào **Cài đặt AI, Cử chỉ & Quyền riêng tư**.
2. Chọn nhà cung cấp AI → nhập **Gateway URL** (bắt buộc `https://`) và **API Key** (được mã hóa cục bộ bằng Android Keystore AES-256-GCM).
3. Bấm **`Fetch Models`**:
   - Nếu Gateway URL hoặc API Key không hợp lệ, danh sách model sẽ bị ẩn và báo lỗi rõ ràng.
   - Khi hợp lệ, toàn bộ danh sách model sẽ hiển thị kèm **ô tìm kiếm realtime** để bạn lọc và chọn nhanh 1 chạm.
4. Bấm **`Test`** để kiểm tra trực tiếp model vừa chọn và xem độ trễ (`ms`).
5. Bấm **`Áp dụng thay đổi`** để lưu cấu hình.
6. Trong Cài đặt, bạn cũng có thể chuyển đổi tức thì **Giao diện Sáng / Tối (`Light / Dark`)** và **Ngôn ngữ `Tiếng Việt (VI)` / `English (EN)`**.

---

## 3. Quy trình 7 bước & Bảng cử chỉ HUD rìa trong suốt

1. Nhấn **`Bắt đầu`** trên màn hình chính và xác nhận hộp thoại MediaProjection của Android.
2. **Icon nhỏ của Study Assistant** sẽ xuất hiện ngay bên cạnh đồng hồ **`12:30`** trên thanh trạng thái suốt thời gian chia sẻ (tự động biến mất khi bấm **`Dừng lại`** hoặc dùng cử chỉ `3 ngón 3s`).
3. Dải cảm ứng rìa trong suốt (`16–32dp`, tùy chỉnh vị trí **Trái / Phải / Đáy** trong Cài đặt) hoạt động với cờ `FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCH_MODAL`, nên **không làm mất Foreground** của K12Online, Azota hay ứng dụng học tập bên dưới. Vòng tròn HUD `64dp` chỉ hiện thoáng qua khi đang giữ ngón tay rồi mờ dần (`180ms`).

| Cử chỉ trên dải cảm ứng rìa | Chức năng | Kết quả |
| :--- | :--- | :--- |
| **1 ngón giữ 4 giây** *(vòng vàng `#F59E0B`)* | **Accessibility Fallback**: đọc trực tiếp văn bản màn hình khi `FLAG_SECURE` làm frame bị đen | Thông báo `1.B` + lưu văn bản vào Lịch sử |
| **2 ngón giữ 2 giây** *(vòng tím `#7C4DFF`)* | **MediaProjection**: chụp 1 snapshot và gọi prompt siêu nhẹ | Thông báo `1.B` + lưu snapshot mã hóa vào Lịch sử |
| **3 ngón giữ 3 giây** *(vòng đỏ `#EF4444`)* | **Dừng ngay** phiên chia sẻ màn hình, tắt icon cạnh `12:30` & ngưng AI | Dừng phiên tức thì *(ưu tiên cao nhất)* |

---

## 4. Lịch sử phân tích & Lời giải chi tiết

- Để tối ưu tốc độ tối đa khi làm bài, Notification chỉ phát ngắn gọn dạng **`1.B`** và mặc định ẩn nội dung trên màn hình khóa (`VISIBILITY_PRIVATE`).
- Mỗi lượt phân tích đều tự động lưu kín **snapshot đã mã hóa AES-GCM** (hoặc văn bản Accessibility), thời gian, trạng thái và đáp án vào **Lịch sử phân tích**.
- Khi cần xem giải thích sâu: mở **Lịch sử phân tích** → chạm vào mục cần xem → bấm **`Tạo lời giải chi tiết`** để AI phân tích từng bước từ snapshot đã lưu và lưu cache lại ngay trên máy.

---

## 5. Xử lý khi gặp màn hình `FLAG_SECURE`

- Android chặn chụp pixel màn hình có cờ `FLAG_SECURE` (MediaProjection nhận khung hình đen). Study Assistant xử lý **fail-closed** (tuyệt đối không gửi khung hình đen lên AI) và nhắc bạn dùng cử chỉ dự phòng.
- Để dùng **`1 ngón giữ 4s`**: vào **Cài đặt Android → Trợ năng (Accessibility)** và bật **Study Assistant — Dự phòng FLAG_SECURE**, sau đó bật công tắc **Accessibility Fallback** trong Cài đặt app.
## 6. Tự động cập nhật ứng dụng (Global Live Update)

Từ bản **v2.0.0**, Study Assistant tích hợp sẵn cơ chế **Live Update** giúp bạn nhận bản sửa lỗi và tính năng mới trực tiếp ngay trong ứng dụng:
1. **Tự động kiểm tra:** Khi mở app, Study Assistant tự kiểm tra `version.json` (giới hạn tối đa 15 phút/lần) và hiện banner trên Trang chủ cùng hộp thoại gợi ý cập nhật nếu có bản mới.
2. **Kiểm tra thủ công:** Bạn có thể vào **Cài đặt → 4. Cập nhật ứng dụng (Live Update)** và bấm **`Kiểm tra cập nhật`** bất kỳ lúc nào.
3. **An toàn tuyệt đối với SHA-256:** App chỉ tải APK từ nguồn chính thức `github.com/ZitChienThan/StudyAssistant` và kiểm tra khớp mã băm **SHA-256** trước khi cài đặt (tự xóa file nếu sai lệch).
4. **Cài đè giữ nguyên dữ liệu:** Ở lần cập nhật đầu tiên, Android sẽ yêu cầu bật **"Cho phép cài đặt ứng dụng từ nguồn này"** cho Study Assistant (chỉ cần cấp 1 lần). Sau khi xác nhận **`Cập nhật`**, toàn bộ **API Key đã mã hóa** và **Lịch sử phân tích** của bạn vẫn được giữ nguyên 100%.

---

- Xem chi tiết chính sách bảo mật tại [PRIVACY.md](./PRIVACY.md).
