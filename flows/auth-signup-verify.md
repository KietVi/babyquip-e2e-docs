# Flow — Auth Signup & Email Verification

> Nguồn: TC set "Customer Authentication" (2026-12-11), TC số 10–12.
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
- **OTP hardcode `000000` chỉ áp dụng cho LOGIN account cũ** — với account mới bị từ chối: `"Error verifying code. Please try again."` → **TC1 KHÔNG hoàn tất được trên staging nếu không đọc được email thật** (chờ App Password)
- Option **"Use a password instead"** với email mới = chỉ POST `/customers/login` (thử đăng nhập account chưa tồn tại) → "Incorrect password" — **KHÔNG tạo account**
- Kết luận: tạo account trên staging nhất định phải có code từ email → cả TC1, TC12, TC13 phụ thuộc mailbox

### Các ghi chú còn lại
- Luồng "qua refer friend link" (TC11): vào staging qua link `/r/<code>` (referral code test: `d214bef9`) rồi đăng ký — form signup đã thấy trong DOM: `input#email`, `input#password` ("Create Password"), `input#confirm_password`, checkbox `#cbx`
- Mỗi lần chạy signup tạo account mới thật trong staging DB — dùng email alias (`+tag`) để không rác hoá data

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
