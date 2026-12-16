# Flow — Auth Sign-in (email/password + OTP + social)

> Nguồn: TC set "Customer Authentication" từ user (2026-12-11, cập nhật 2026-12-11: **TC1 = Create account** — bảng gốc 17 TC). File này chứa các TC sign-in (TC2–10); TC1 nằm trong [auth-signup-verify.md](auth-signup-verify.md).

**Trạng thái:** 🚧 DRAFT (chưa chạy)
**Prerequisite:** Tài khoản test `kiettest1401@gmail.com` đã tồn tại; OTP staging = `000000`; (TC 9–10) tài khoản Google/Facebook test + credentials
**Chi tiết màn hình:** [screens/01-sign-in.md](../screens/01-sign-in.md)

## Trạng thái từng TC

| TC | Tên | Kết quả mong đợi | Trạng thái |
|---|---|---|---|
| 2 | Check email availability | Lỗi nếu email sai định dạng HOẶC là disposable email | ✅ PASS 2026-12-11 (runtime: cả 2 case đều báo lỗi đúng) |
| 3 | Sign in email + password (đúng) | Sign-in hoàn tất | ✅ PASS 2026-12-11 — password đúng là `Password1234@K` (`Password1234@` cũ bị từ chối; xem OBS-06) |
| 4 | Sign in email + password SAI | Hiện error message | ✅ PASS 2026-12-11 ("Error signing in. Please try again.") |
| 5 | Request sign-in OTP | OTP gửi về email đã nhập | ✅ PASS 2026-12-11 (request thành công, có OTP để verify) |
| 6 | Sign in với OTP ĐÚNG | Sign-in hoàn tất sau verify | ✅ PASS (2026-12-09 & 2026-12-11, xem flows/login.md) |
| 7 | Sign in với OTP SAI | Hiện error message | ✅ PASS 2026-12-11 ("Incorrect code. Please try again.") |
| 8 | Clear OTP state (Back) | Bấm **Back** → OTP cũ invalid; chỉ OTP mới (lần login 2) mới vào được | ⏸ WAITING-INPUT / behavior conflict: source chỉ xoá UI state; cần mã OTP email thật để test runtime trên staging |
| 9 | Sign in với Google | Login hoàn tất bằng GG account | 🚧 chưa chạy (cần GG account test) |
| 10 | Sign in với Facebook | Login hoàn tất bằng FB account | 🟡 PASS phần kiểm tra nút 2026-12-11 — "Log In with Facebook" + "Log In with Google" đều hiển thị |

⚠️ Lỗi chính tả trong TC gốc: expected result của TC 9 ghi "GG account" — đúng ra là "FB account".

## Ghi chú triển khai (cho agent)

- TC 5 đã có quy trình chuẩn trong [flows/login.md](login.md) (OTP phải gõ phím thật, không set `.value`).
- TC 7: nhập `111111` (runtime staging OTP test = `000000`) và verify error message.
- TC 8: source `clearSignInOtpState` chỉ xoá `sign_in_otp_state`; source vẫn giữ OTP DB/session đến expiry hoặc max attempts. Runtime staging cần OTP email thật để xác nhận behavior.
- TC 10 (Facebook): runtime staging đã verify nút hiển thị; flow OAuth chưa chạy thành công.
- TC 9 (Google): chưa chạy thành công; browser automation bị Google từ chối trong lần thử trước.
- Email/domain cases đã chạy runtime; danh sách blocked domain được định nghĩa trong source `BlockedEmailDomainChecker`.
- Password path dùng `#password-input` + `#btn-sign-in-password`; runtime TC3/TC2 đã chạy.

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
