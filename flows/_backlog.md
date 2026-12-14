# Backlog — Flow CHƯA có trong TC set (gap analysis vs source code, 2026-12-12)

> Đối chiếu 17 TC "Customer Authentication" + 2 luồng đã test (login, checkout) với flow map từ source. Danh sách flow cần bổ sung TC, xếp theo ưu tiên.

## Ưu tiên CAO (tiền/nguy cơ bảo mật)

| # | Flow thiếu | Vì sao ưu tiên | Ghi chú từ code |
|---|---|---|---|
| 1 | **Airbnb webview checkout** (guest checkout không account, JWE token, guest order → account linking) | Code review cũ của dev đã tìm thấy **IDOR** ở guest order + bug Stripe return URL — vùng rủi ro nhất | Route `/airbnb?token=...` → `/checkout-airbnb/*`; chỉ bật ở dev env |
| 2 | **Session management** (xem device sessions, revoke có OTP, broker cookie) | Security review cũ flag session fixation + revoke bypass; OTP login tạo cookie persistent | `Api/Customer/SessionsController` |
| 3 | **Reservations: modify / cancel / reorder** | Đụng tiền, có CFAR increase; guest có thể vào qua `guest_view_orders` | ReservationsController |
| 4 | **Guest view-order security** (edge: email sai, đơn transferred, brute-force ID) | Code cho phép access chỉ bằng email+order ID, **không rate limit** | guests flow |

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

## Edge cases từ code mà 17 TC chưa phủ (nên thêm vào auth-signin/auth flows)

1. **OTP sai 10 lần** → code hết hiệu lực, message "Code expired or too many attempts"; counter reset khi gửi code mới
2. **OTP hết hạn 10 phút** → phải gửi code mới
3. **Password yếu (< 12 ký tự / thiếu hoa-thường/số/ký tự đặc biệt)** ở signup + reset → phải bị từ chối
4. **Signup email sai format** → code hiện KHÔNG validate format ở signup (chỉ length + domain) — case này có thể hiện ra **bug**, cần chạy thử
5. **Reset password với email không tồn tại** → trả message chung chung (anti-enumeration); NHƯNG email social-only → hiện lỗi lộ "use Facebook/Google" — inconsistency cần verify
6. **Account chưa verify + password login** → bị chặn + forced logout; nhưng OTP login lại tự verify — inconsistency
7. **Logout rồi vào lại đơn guest-viewed trong cùng session** → code KHÔNG xoá `guest_view_orders` khi logout — có thể là bug bảo mật, cần verify
8. **Brute-force password login** → code không có rate limit/lockout — cần confirm đây là chấp nhận rủi ro hay thiếu sót
9. **Gửi OTP không giới hạn** → rate limit send bị comment out hoàn toàn trong code
10. **Remember-me 30 ngày** → set sau khi session start, có thể không áp dụng — exploratory
