# Flow — Auth Signup & Email Verification

> Nguồn: TC set "Customer Authentication" (2026-12-11), TC số 10–12.
> Đường chính nghiệp vụ: email hợp lệ **chưa có trong hệ thống → tạo tài khoản mới** + gửi email verification.

**Trạng thái:** 🚧 DRAFT (chưa chạy)
**Prerequisite:** Một email test CHƯA tồn tại trong staging (nên tạo email mới mỗi lần chạy, vd `testuser20kiet+<tag>@gmail.com` dạng alias); **quyền đọc inbox**: agent tự đọc mail `testuser20kiet@gmail.com` — hiện bị chặn: IMAP cần App Password (2FA), Gmail web từ chối browser automation. Cần user tạo **App Password** để agent đọc được mail.
**Màn hình liên quan:** Sign-up form trên `/customers/sign-in` (có form signup: `input[name="email"]`, `#password`, `#confirm_password`, checkbox `#cbx`)

## Trạng thái từng TC

| TC | Tên | Kết quả mong đợi | Trạng thái |
|---|---|---|---|
| 10 | Sign up account with password (qua refer friend link) | Gửi verification email nếu email + password hợp lệ | 🚧 chưa chạy |
| 11 | Verify account email | Mở verification link + submit → hiện kết quả verify | 🚧 chưa chạy |
| 12 | Resend verification link | Yêu cầu gửi lại → email chứa link mới được gửi | 🚧 chưa chạy |

## Ghi chú triển khai (cho agent)

- Luồng "qua refer friend link": vào staging qua link `/r/<code>` (có referral code) rồi đăng ký — referral code test: `d214bef9` (từ account kiettest1401)
- Form signup đã thấy trong DOM: `input#email`, `input#password` (placeholder "Create Password"), `input#confirm_password`, checkbox `#cbx` (add_email_list)
- **TC 11–12 là điểm nghẽn automation**: cần mở link trong email verification → 1 trong 2 cách:
  1. User tự mở mail, copy link gửi cho agent trong chat
  2. Kết nối inbox qua IMAP (skill himalaya) nếu user cấp — hỏi trước khi làm
- Mỗi lần chạysignup tạo account mới thật trong staging DB — nên dùng email alias (`+tag`) để không rác hoá data
- Case phụ nên thêm khi chạy: email đã tồn tại signup → phải báo lỗi/đưa về đăng nhập (nghiệp vụ chính user mô tả)

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
