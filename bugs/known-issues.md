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

## OBS-06: Password tài khoản test bị từ chối ở đường "Sign in with password"

- **Mức độ:** Cao (chặn TC 2)
- **Màn hình:** `/customers/sign-in` → "Sign in with password"
- **Bước tái hiện:** Nhập email `kiettest1401@gmail.com` → click "Sign in with password" → nhập `Password1234@` (mật khẩu được cấp cho account này) → submit
- **Kỳ vọng:** Đăng nhập thành công
- **Thực tế:** `"Incorrect password. Please try again."` — lặp lại 2 lần (2026-12-11). Trong khi login bằng OTP cùng account vẫn OK.
- **Cần xác minh:** (a) mật khẩu account đã bị đổi bởi ai/test nào, hay (b) đường sign-in-with-password có bug so khớp password
- **Ghi chú:** Message lỗi chung chung "Error signing in" (case sai password) trong khi case này hiện đúng "Incorrect password" — 2 message khác nhau cho cùng tình huống, nên thống nhất

## OBS-07: Guest lookup order cần verification code qua email

- **Mức độ:** Thông tin (thiết kế)
- **Màn hình:** `/customers/sign-in?logout=1` → tab "Look up a reservation"
- **Thực tế:** Điền email + Reservation Number (`E5256B10`) → "Find reservation" → "New code sent" về email — guest phải nhập code trước khi xem đơn (không thấy được đơn ngay)

---

## Test evidence

Screenshot từng bước trong [evidence/](../evidence/): `bq_01_logged_in.png` → `bq_24_confirmed.png`; auth: `auth_tc1_invalid_email.png` → `auth_tc16_guest_order.png`
