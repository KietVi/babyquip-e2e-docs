# Flow — Auth Sign-in (email/password + OTP + social)

> Nguồn: TC set "Customer Authentication" từ user (2026-12-11, cập nhật 2026-12-11: **TC1 = Create account** — bảng gốc 17 TC, luồng này giữ TC1 + TC11–13). Đường chính theo nghiệp vụ: nhập email hợp lệ — **email chưa tồn tại → tạo tài khoản mới**; **email đã tồn tại → đăng nhập**.

**Trạng thái:** 🚧 DRAFT (chưa chạy)
**Prerequisite:** Tài khoản test `kiettest1401@gmail.com` đã tồn tại; OTP staging = `000000`; (TC 9–10) tài khoản Google/Facebook test + credentials
**Chi tiết màn hình:** [screens/01-sign-in.md](../screens/01-sign-in.md)

## Trạng thái từng TC

| TC | Tên | Kết quả mong đợi | Trạng thái |
|---|---|---|---|
| 2 | Check email availability | Lỗi nếu email sai định dạng HOẶC là disposable email | ✅ PASS 2026-12-11 (cả 2 case đều báo lỗi đúng) |
| 3 | Sign in email + password (đúng) | Sign-in hoàn tất | ✅ PASS 2026-12-11 — password đúng là `Password1234@K` (`Password1234@` cũ bị từ chối; xem OBS-06) |
| 4 | Sign in email + password SAI | Hiện error message | ✅ PASS 2026-12-11 ("Error signing in. Please try again.") |
| 5 | Request sign-in OTP | OTP gửi về email đã nhập | ✅ PASS 2026-12-11 (request thành công, có OTP để verify) |
| 6 | Sign in với OTP ĐÚNG | Sign-in hoàn tất sau verify | ✅ PASS (2026-12-09 & 2026-12-11, xem flows/login.md) |
| 7 | Sign in với OTP SAI | Hiện error message | ✅ PASS 2026-12-11 ("Incorrect code. Please try again.") |
| 8 | Clear OTP state (Back) | Bấm **Back** → OTP cũ invalid; chỉ OTP mới (lần login 2) mới vào được | ⛔ ko test được trên staging (OTP hardcode) |
| 9 | Sign in với Google | Login hoàn tất bằng GG account | 🚧 chưa chạy (cần GG account test) |
| 10 | Sign in với Facebook | Login hoàn tất bằng FB account | 🟡 PASS phần kiểm tra nút 2026-12-11 — "Log In with Facebook" + "Log In with Google" đều hiển thị |

⚠️ Lỗi chính tả trong TC gốc: expected result của TC 9 ghi "GG account" — đúng ra là "FB account".

## Ghi chú triển khai (cho agent)

- TC 5 đã có quy trình chuẩn trong [flows/login.md](login.md) (OTP phải gõ phím thật, không set `.value`)
- TC 6: nhập `111111` (staging OTP thật = `000000`), chờ error message — verify bằng text lỗi hiển thị, KHÔNG navigate
- TC 7: click **Back** từ màn OTP → về màn email → gửi OTP lần 2 → thử OTP của lần 1 phải bị từ chối
  - **Xác nhận của dev (2026-12-11): staging OTP = `000000` hardcode** → TC 7 **không test được tự động trên staging** (OTP mới == OTP cũ). Trên prod OTP random; theo dev, hiện tượng "báo lỗi OTP cũ" xảy ra khi dùng OTP gửi qua mail thật
  - Đánh dấu TC 7 = ⛔ không tự động test được trên staging, chuyển sang kiểm thử thủ công trên prod/UAT
- TC 9 (Facebook): **dev xác nhận FB login trên staging chưa dùng được** — chỉ verify **nút login Facebook hiển thị**, chờ update mới
- TC 8 (Google): test được nếu có GG account — nhưng lưu ý Google chặn login từ browser automation ("This browser or app may not be secure")
- TC 1: cần biết site dùng list disposable email nào — test bằng email sai format (`abc@`, `abc@x`) trước, case disposable cần email từ service như mailinator.com
- TC 2–3: màn hình có form password riêng (`#password-input`, `#btn-sign-in-password`) — đã thấy trong DOM nhưng luồng OTP bỏ qua; nếu OTP bắt buộc thì case password cần path khác (xác nhận với dev)
- TC 8–9: OAuth popup — browser có thể chặn popup; cần credentials GG/FB test từ user

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
