# Backlog — Flow CHƯA có trong TC set (gap analysis vs source code, 2026-12-12)

> Đối chiếu 17 TC "Customer Authentication" + 2 luồng đã test (login, checkout) với flow map từ source code. Đây là **gap candidates**; chỉ trở thành requirement/bug chính thức sau khi có TC/requirement hoặc runtime verification.

## Ưu tiên CAO (tiền/nguy cơ bảo mật)

| # | Flow thiếu | Vì sao ưu tiên | Ghi chú từ code |
|---|---|---|---|
| 1 | **Airbnb webview checkout** (guest checkout không account, JWE token, guest order → account linking) | Flow tồn tại trong source; cần requirement/TC riêng | Route `/airbnb?token=...` → `/checkout-airbnb/*`; behavior chưa runtime-test |
| 2 | **Session management** (xem device sessions, revoke có OTP, broker cookie) | Flow và OTP revoke endpoint có trong source; cần requirement/TC riêng | `Api/Customer/SessionsController`; security notes cần verify, chưa kết luận bug |
| 3 | **Reservations: modify / cancel / reorder** | Đụng tiền, có CFAR increase; guest có thể vào qua `guest_view_orders` | ReservationsController |
| 4 | **Guest view-order security** (edge: email sai, đơn transferred, repeated attempts) | Source có điều kiện email + order ID + `is_transferred=0`; rate-limit behavior chưa runtime-test | guest flow |

## Ưu tiên VỪA

| # | Flow thiếu | Ghi chú |
|---|---|---|
| 5 | Gift cards mua/đổi (Lightrail) | Flow thanh toán riêng |
| 6 | Referral signup + credit $20 | Đã test một phần qua `/r/d214bef9` nhưng chưa có TC riêng |
| 7 | Appointments (đặt lịch dịch vụ) | Có payment riêng |
| 8 | Saved cards / thêm thẻ vào account | CardsController |
| 9 | VRBO webview funnel | Tương tự Airbnb nhưng token/hash riêng |
| 10 | Reviews + tip sau đơn | Có rule mới: giới hạn ký tự review (2026-10-28) |

## Ưu tiên THẤP / theo đợt

| # | Flow thiếu | Ghi chú |
|---|---|---|
| 11 | Partner portal (onboarding, gear CRUD, calendar, payouts, transfer đơn, bank) | Portal lớn nhất còn lại; nên tách nhiều flow file |
| 12 | Affiliate portal (dashboard, Airbnb reporting, marketing assets) | |
| 13 | Superadmin (catalog, promotions, MVR exemption có reason bắt buộc, login-as) | Cần account superadmin test |
| 14 | Party/hub booking | Trang marketing |

## Edge-case candidates từ source; chưa phải requirement/bug đã xác nhận

1. Source constants indicate OTP max wrong attempts = 10 and sign-in OTP expiry = 10 minutes; runtime behavior chưa test.
2. Signup/reset validator source yêu cầu password tối thiểu 12 ký tự + hoa/thường/số/ký tự đặc biệt; runtime chưa test.
3. `validatorCustomerUser` source không có email-format rule, nhưng flow OTP endpoint có `FILTER_VALIDATE_EMAIL`; cần xác định path nào dùng validator và runtime signup behavior. **User xác nhận staging dùng OTP bypass `000000` cho cả email mới; dùng Gmail `+n` alias để bảo đảm email chưa tồn tại.**
4. Reset email không tồn tại, social-only account, unverified account, password login throttling, OTP send throttling, guest access after logout, remember-me: source review chỉ ra điểm cần kiểm chứng; **chưa gọi là bug/requirement**.
