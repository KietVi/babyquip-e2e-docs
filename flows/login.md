# Flow — Login (OTP only)

> Dùng khi chỉ cần đăng nhập để chạy các luồng khác, không test đăng nhập.

**Trạng thái:** ✅ PASS (2026-12-09)
**Chi tiết selector & bẫy:** [screens/01-sign-in.md](../screens/01-sign-in.md)

## Các bước

1. Mở `/customers/sign-in`, điền `#sign-in-email-input` = `kiettest1401@gmail.com` → click `#btn-send-otp`
2. Điền OTP `000000` vào 6 ô `.otp-box` — bằng mô phỏng gõ phím thật (keydown/keypress/input/keyup/change), **không** set `.value` thuần
3. Click `#btn-verify-otp`

## Verify

- URL = `/dashboard`
- Banner "You have successfully logged in."
- Header hiển thị email

## Ghi chú

- OTP đúng → bỏ qua bước mật khẩu, vào thẳng dashboard
- Session giữ nguyên khi điều hướng — các luồng khác không cần login lại
