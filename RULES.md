# RULES — Quy tắc vận hành test (user bổ sung)

> File này là nơi user bổ sung quy tắc cho agent khi chạy test. Agent đọc file này TRƯỚC MỖI lần chạy.
> Cách bổ sung: thêm dòng mới vào section phù hợp (hoặc tạo section mới). Mỗi rule đánh số R-xx để traceability.

## R1 — Case phụ thuộc mã từ bên thứ 3: YÊU CẦU USER LẤY MÃ, KHÔNG SKIP (user, 2026-12-11)

Khi một TC không chạy tiếp được vì cần mã/thao tác từ bên thứ 3 (OTP Gmail, code confirm Facebook, Google account, SMS...):

1. **KHÔNG** đánh dấu skip / "không chạy được" rồi dừng — agent phải **dừng đúng điểm chờ mã** và **yêu cầu user thực hiện lấy mã** (user mở mail/OAuth/app lấy code, dán vào chat)
2. Trong flow file, đánh trạng thái **⏸ WAITING-INPUT** (không phải ⛔/🚧) kèm ghi rõ: đang chờ cái gì, của bên thứ 3 nào
3. Khi user cung cấp mã: agent nhập tiếp, chạy nốt case từ điểm dừng, rồi mới báo kết quả
4. Chỉ xếp ⛔ "không test được" khi ĐÃ qua vòng yêu cầu user mà vẫn không có đầu vào (vd: staging hardcode làm case vô nghĩa như TC8-OTP-cũ)

**Ví dụ đang áp dụng:** TC1 (create account — chờ OTP Gmail cho email mới), TC12–13 (verify/resend), TC14–15 (reset password), TC17 (guest lookup code) → khi tới điểm đó, agent hỏi user: *"Cần mã OTP đã gửi về testuser20kiet@gmail.com — bạn lấy giúp mình và dán vào đây"*

## R2 — (trống, chờ user bổ sung)

---
*User bổ sung rule mới: thêm mục R-xx tiếp theo, ghi nguồn + ngày. Agent cập nhật trạng thái các flow file theo rule sau mỗi lần sửa file này.*
