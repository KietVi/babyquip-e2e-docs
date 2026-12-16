# Flow — Auth Signup & Email Verification

> Nguồn: TC set "Customer Authentication" (2026-12-11, bảng 17 TC), TC1 và TC11–13.
> Đường chính nghiệp vụ: email hợp lệ **chưa có trong hệ thống → tạo tài khoản mới** + gửi email verification.

**Trạng thái:** 🚧 DRAFT (chưa chạy)
**Prerequisite:** Một email test CHƯA tồn tại trong staging (nên tạo email mới mỗi lần chạy, vd `testuser20kiet+<tag>@gmail.com` dạng alias); **quyền đọc inbox**: agent tự đọc mail `testuser20kiet@gmail.com` — hiện bị chặn: IMAP cần App Password (2FA), Gmail web từ chối browser automation. Cần user tạo **App Password** để agent đọc được mail.
**Màn hình liên quan:** Sign-up form trên `/customers/sign-in` (có form signup: `input[name="email"]`, `#password`, `#confirm_password`, checkbox `#cbx`)

## Trạng thái từng TC

| TC | Tên | Kết quả mong đợi | Trạng thái |
|---|---|---|---|
| 1 | Create account | Nhập email hợp lệ **chưa tồn tại** ở màn "Log in or sign up" → tạo account với email đó | 🟡 NỬA ĐƯỜNG 2026-12-11 — hệ thống gửi code confirm về email mới; hardcode `000000` KHÔNG ăn với account mới ("Error verifying code"); hoàn tất cần đọc mail |
| 11 | Sign up account with password (qua refer friend link) | Gửi verification email nếu email + password hợp lệ | 🚧 chưa chạy |
| 12 | Verify account email | Mở verification link + submit → hiện kết quả verify | 🚧 chưa chạy |
| 13 | Resend verification link | Yêu cầu gửi lại → email chứa link mới được gửi | 🚧 chưa chạy |

## Ghi chú triển khai (cho agent)

### Phát hiện từ chạy thử TC1 (2026-12-11) — QUAN TRỌNG
- Nhập email mới (`testuser20kiet+tc1@gmail.com`) ở màn "Log in or sign up" → **không tạo account ngay**; sang bước "Confirm it's you" + gửi code về email mới + 6 ô OTP
- **User xác nhận (2026-12-14): staging OTP `000000` dùng được cho mọi email, gồm cả email mới.** Để tạo account mới mà không trùng account cũ, dùng Gmail alias `testuser20kiet+<n>@gmail.com`; mail vẫn về mailbox gốc `testuser20kiet@gmail.com`.
- Runtime TC1 trước đó chưa hoàn tất do agent dùng nhầm assumption rằng account mới cần OTP email thật. Cần chạy lại bằng alias chưa từng tạo account và OTP `000000`.
- Option **"Use a password instead"** với email mới = chỉ POST `/customers/login` (thử đăng nhập account chưa tồn tại) → "Incorrect password" — **KHÔNG tạo account**
- TC1 không bắt buộc mailbox nếu staging bypass `000000` đang hoạt động; TC11–13 (signup password, verification link, resend) vẫn cần mailbox/link theo đúng flow.

### Các ghi chú còn lại
- Luồng "qua refer friend link" (TC11): vào staging qua link `/r/<code>` (referral code test: `d214bef9`) rồi đăng ký — form signup đã thấy trong DOM: `input#email`, `input#password` ("Create Password"), `input#confirm_password`, checkbox `#cbx`
- Mỗi lần chạy signup tạo account mới thật trong staging DB — dùng email alias (`+tag`) để không rác hoá data

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
