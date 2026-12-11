# Chính sách Quyền riêng tư — Study Assistant (HUD v2.0)

1. **Chủ động cấp quyền:** Study Assistant không chụp màn hình ngầm, không tự động bật chia sẻ màn hình khi mở app, và chỉ đọc khung hình hoặc văn bản khi bạn chủ động nhấn **Bắt đầu** và giữ cử chỉ trên dải cảm ứng rìa.
2. **Icon trạng thái minh bạch:** Trong suốt phiên chia sẻ MediaProjection, ứng dụng luôn hiển thị icon nhỏ bên cạnh đồng hồ `12:30` trên thanh trạng thái và tự động tắt ngay khi dừng phiên.
3. **Dữ liệu gửi đi:** Snapshot màn hình hoặc văn bản màn hình chỉ được gửi tới **Gateway URL AI do chính bạn cấu hình** qua giao thức bắt buộc **HTTPS**.
4. **Bảo vệ API Key & Snapshot cục bộ:** API Key và các snapshot lưu trong **Lịch sử phân tích** (dùng để tạo lời giải chi tiết theo yêu cầu) được mã hóa cục bộ bằng **Android Keystore (AES-256-GCM)** và không bao giờ xuất hiện trong log hệ thống hay URL query string. Bạn có thể tắt lưu snapshot hoặc xóa toàn bộ lịch sử bất kỳ lúc nào.
5. **Tôn trọng `FLAG_SECURE`:** Ứng dụng xử lý fail-closed với khung hình bị khóa `FLAG_SECURE` (tuyệt đối không vượt bảo vệ hay gửi ảnh đen).
