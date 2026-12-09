# 01 — Đăng nhập (Sign-in)

**URL:** `https://staging.babyquip.com/customers/sign-in`

## Thành phần quan trọng

| Selector | Vai trò |
|---|---|
| `#sign-in-email-input` | Ô nhập email |
| `#btn-send-otp` | Nút Continue — gửi OTP |
| `.otp-box` (×6) | 6 ô nhập OTP, placeholder `-` |
| `#btn-verify-otp` | Nút Continue — verify OTP (có class `invisible` khi chưa điền) |
| `#password-input`, `#btn-sign-in-password` | Bước mật khẩu (bị bỏ qua khi OTP pass) |

## Luồng thao tác

1. Điền email vào `#sign-in-email-input` → click `#btn-send-otp`
2. Điền OTP `000000` vào 6 ô `.otp-box`
3. Click `#btn-verify-otp` → redirect về `/dashboard`

## ⚠️ Bẫy

- **Set `.value` + event input KHÔNG ăn** → báo `"Error verifying code. Please try again."`
- Phải mô phỏng gõ phím thật từng ô:
  ```js
  el.focus();
  el.dispatchEvent(new KeyboardEvent('keydown', {key: d, bubbles: true}));
  el.dispatchEvent(new KeyboardEvent('keypress', {key: d, bubbles: true}));
  el.value = d;
  el.dispatchEvent(new Event('input', {bubbles: true}));
  el.dispatchEvent(new KeyboardEvent('keyup', {key: d, bubbles: true}));
  el.dispatchEvent(new Event('change', {bubbles: true}));
  ```
- Nút verify có class `invisible` khi ô chưa đủ — check trước khi click
- **OTP đúng = vào thẳng dashboard, bỏ qua bước mật khẩu** (ghi nhận bảo mật — xem bugs/known-issues.md)

## Xác minh thành công

- URL = `https://staging.babyquip.com/dashboard`
- Banner xanh "You have successfully logged in."
- Header hiển thị email đăng nhập
