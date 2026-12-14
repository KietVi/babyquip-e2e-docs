# Known Issues — phát hiện khi test checkout (2026-12-09)

Môi trường: `https://staging.babyquip.com/` — luồng "thanh toán thành công 1 đơn hàng".

---

## BUG-01: Bấm "Add" lần đầu không thêm vào giỏ, chỉ mở popup onboarding

- **Mức độ:** Trung bình (UX)
- **Màn hình:** Kết quả tìm kiếm (`/partners/location-search`)
- **Bước tái hiện:** Đăng nhập → search → click "Add" trên card sản phẩm
- **Kỳ vọng:** Item vào giỏ + có phản hồi (toast/badge)
- **Thực tế:** Chỉ mở popup "How It Works" chặn toàn màn hình. Phải đóng popup rồi bấm Add lần nữa mới `POST /cart/add-cart-gear`. Không có toast, không có badge ngay lập tức.
- **Ghi chú:** Có thể là chủ đích onboarding, nhưng thiếu phản hồi rõ → user dễ tưởng đã thêm vào giỏ.

## BUG-02: Nút "Proceed to Checkout" ở /cart/view không hoạt động

- **Mức độ:** Cao
- **Màn hình:** Cart (`/cart/view`)
- **Bước tái hiện:** Có item trong giỏ → click text link "Proceed to Checkout"
- **Kỳ vọng:** Chuyển tới `/p/<id>/checkout`
- **Thực tế:** Không điều hướng, không gọi API, không lỗi hiển thị. Chỉ nút lớn "Check Out" (teal) hoạt động.
- **Gợi ý fix:** Kiểm tra handler/`href` của link này.

## BUG-03: Drawer giỏ hàng nuốt click ở trang chọn provider

- **Mức độ:** Trung bình (tác động cả auto-test lẫn user thật có thể gặp)
- **Màn hình:** `/partners/choose`
- **Bước tái hiện:** Mở drawer giỏ → click nút "Select" của provider nằm dưới drawer
- **Thực tế:** Click bị drawer chặn, không có request `POST /cart/confirm-provider`, không có lỗi nào báo ra.
- **Gợi ý:** Overlay nên có `pointer-events` nhất quán hoặc cảnh báo.

## BUG-04: Trang confirmed hiển thị khối "Confirm to Buy $14.11" gây nhầm

- **Mức độ:** Thấp (UX/trust)
- **Màn hình:** `/checkout/confirmed/<token>`
- **Thực tế:** Đơn đã "Your reservation has been confirmed" nhưng ngay dưới là khối CFAR "Subtotal $14.11 ... Confirm to Buy" — nhìn như đơn chưa thanh toán xong.
- **Gợi ý:** Ghi nhãn rõ "Optional: add Cancel For Any Reason protection ($14.11)".

## OBS-05 (bảo mật): OTP đúng = bỏ qua bước mật khẩu

- **Màn hình:** `/customers/sign-in`
- **Thực tế:** Nhập email + OTP đúng → vào thẳng `/dashboard`, không bao giờ hỏi password.
- **Câu hỏi QA:** Đây là thiết kế (passwordless) hay lỗ hổng bypass? Nếu account có mật khẩu mà OTP một mình đủ để login, cần xem lại chính sách.

---

## OBS-06: [ĐÃ GIẢI QUYẾT 2026-12-11] Password account test cũ bị từ chối

- **Diễn biến:** `Password1234@` bị báo "Incorrect password"; user xác nhận mật khẩu mới là `Password1234@K` → **TC 2 PASS** (`POST /customers/login` thành công, vào dashboard)
- **Nguyên nhân:** mật khẩu account đã được đổi (cần cập nhật docs/skill theo mật khẩu mới)
- **Bài học QC:** lỗi message không nhất quán — cùng sai password có lúc hiện "Incorrect password. Please try again." có lúc "Error signing in. Please try again." — nên thống nhất (đã note, chưa fix)

## OBS-07: Guest lookup order cần verification code qua email

- **Mức độ:** Cần xác minh — **code KHÔNG gửi email code** (access = email + order ID khớp), nhưng quan sát staging 2026-12-11 thấy "New code sent" sau khi Find reservation → có thể staging chạy phiên bản khác source này, hoặc text là của luồng khác. Cần đối chiếu phiên bản staging.
- **Màn hình:** `/customers/sign-in?logout=1` → tab "Look up a reservation"

## OBS-08: [từ review code 2026-12-12] Signup không validate format email

- `UserValidator::validatorCustomerUser` (src/Model/Validation/UserValidator.php) chỉ check length 6–255 + blocked domain + uniqueness — **không có rule format email** → email kiểu `abc@x` (đủ dài) có thể pass signup validator. `sendSignInOtp` có check `FILTER_VALIDATE_EMAIL` riêng nhưng signup path thì không. Cần chạy thử trên staging để xác nhận là bug thật.
- Blocked domain list: `BlockedEmailDomainChecker.php` (~65 domain, exact-match, không wildcard) — gồm cả domain thật như duck.com, pm.me (người dùng alias privacy hợp pháp bị từ chối).

## OBS-09: [từ review code] FB login trên staging hỏng khả năng cao do thiếu env, không phải code gate

- Nút FB render vô điều kiện; `FACEBOOK_APP_ID`/`FACEBOOK_APP_SECRET` mặc định `'none'` khi thiếu env → nút hiện nhưng mọi token bị Graph từ chối (appsecret_proof HMAC với chuỗi 'none') + config đọc `graph_version` mà file config chỉ định nghĩa `default_graph_version` (prefix rỗng). → Kiểm tra env staging trước khi báo bug "FB không dùng được".

## OBS-10: [từ review code] Không có rate limit ở các điểm nhạy cảm

- Gửi OTP: limit IP (20/4h) + reCAPTCHA **đã bị comment out toàn bộ** trong `CustomersController::sendSignInOtp`
- Password login: **không có** rate limit/lockout (chỉ `checkEmail` có 10/IP)
- Guest order lookup: không rate limit (space đoán = order ID × email)
- OTP attempt limit: 10 lần (DB-backed cho account cũ — reset khi gửi code mới; session-scoped cho email mới — xoá cookie bỏ qua)

## OBS-11: [từ review code] Logout không xoá `guest_view_orders`

- `CustomersController::logout` xoá SSO token + `Auth.Customer` + cart session nhưng giữ nguyên `guest_view_orders` → đơn guest đã xem vẫn truy cập được sau logout trong cùng session. Cần verify trên staging (lưu ý: quan sát thực tế 2026-12-11 khi logout rồi ở lại trang sign-in không thấy quyền còn, nhưng chưa test truy cập `/reservations/view/:id` sau logout).

## OBS-12: [từ review code] "Back" KHÔNG invalidates OTP — TC8 mâu thuẫn với code

- `clearSignInOtpState` chỉ xoá UI state (`sign_in_otp_state`); OTP trong DB/session vẫn còn giá trị đến khi hết hạn 10 phút hoặc sai 10 lần. Bấm Back rồi nhập lại CÙNG code vẫn vào được.
- **TC8 (bảng gốc: "Back → OTP cũ invalid") mâu thuẫn với code** → cần dev xác nhận intended behavior: sửa TC hay sửa code. Trên staging không test được vì OTP hardcode (nhưng nếu cho phép OTP mail thật thì test được chính xác mâu thuẫn này).

---

## Test evidence

Screenshot từng bước trong [evidence/](../evidence/): `bq_01_logged_in.png` → `bq_24_confirmed.png`; auth: `auth_tc1_invalid_email.png` → `auth_tc16_guest_order.png`
