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

## OBS-08: [CẦN XÁC MINH] Signup validator không có email-format rule

- `UserValidator::validatorCustomerUser` (src/Model/Validation/UserValidator.php) có length + blocked domain + uniqueness nhưng không có format rule; `sendSignInOtp` có `FILTER_VALIDATE_EMAIL` riêng. Đây là quan sát source, **chưa chứng minh** email hỏng được tạo account trên staging.
- Blocked domain list: `BlockedEmailDomainChecker.php` (~65 domain, exact-match, không wildcard) — gồm cả domain thật như duck.com, pm.me (người dùng alias privacy hợp pháp bị từ chối).

## OBS-09: [CẦN XÁC MINH] FB login staging có thể phụ thuộc env

- Source render nút FB và đọc env config; nếu env thiếu thì flow có thể fail. Runtime mới chỉ verify nút hiển thị, chưa xác định nguyên nhân flow không chạy.

## OBS-10: [CẦN XÁC MINH] Rate-limit behavior theo source

- Source có các đoạn rate-limit/captcha bị comment trong `sendSignInOtp`, có counter OTP 10 attempts; password/guest rate-limit behavior cần runtime hoặc security review để kết luận.

## OBS-11: [CẦN XÁC MINH] Logout và `guest_view_orders`

- Source `CommonComponent::customerLogout` không xoá key này; tuy nhiên access thực tế sau logout chưa được test. Chưa kết luận đây là bug.

## OBS-12: [CẦN XÁC MINH] "Back" và OTP invalidation

- Source `clearSignInOtpState` chỉ xoá `sign_in_otp_state`; source không cho thấy action này xoá OTP DB/session. Đây là khác biệt với expected TC, nhưng runtime chưa xác nhận việc nhập lại cùng code.

---

## Test evidence

Screenshot từng bước trong [evidence/](../evidence/): `bq_01_logged_in.png` → `bq_24_confirmed.png`; auth: `auth_tc1_invalid_email.png` → `auth_tc16_guest_order.png`
