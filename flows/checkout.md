# Playbook — Luồng Checkout (Happy Path) — CHẠY LẠI ĐƯỢC NGAY

Quy trình chuẩn để AI agent (Hermes) chạy lại e2e "thanh toán thành công 1 đơn hàng" trên `https://staging.babyquip.com/`. Mỗi bước ghi rõ: thao tác → cách xác minh → xử lý khi lỗi.

**Đầu vào:** tài khoản test `kiettest1401@gmail.com` / OTP `000000`; thẻ Stripe `5555 5555 5555 4444`.

---

## Bước 1 — Đăng nhập bằng OTP

1. Mở `/customers/sign-in`, điền `#sign-in-email-input` = email → click `#btn-send-otp`
2. Điền `000000` vào 6 ô `.otp-box`:
   - ❌ KHÔNG set `.value` đơn thuần → lỗi "Error verifying code"
   - ✅ Mô phỏng gõ phím từng ô: focus + keydown/keypress + set value + input + keyup + change
3. Click `#btn-verify-otp` (check không còn class `invisible`)

**Verify:** URL = `/dashboard` + banner "You have successfully logged in."
**Nếu lỗi verify:** vào lại bước gửi OTP, điền lại bằng cách gõ phím thật.

---

## Bước 2 — Tìm kiếm địa điểm + ngày

1. Trên `/dashboard`, lấy toạ độ `#search_address_body-interior` (getBoundingClientRect, ~y=40)
2. `click_at_xy(x, y)` → `cdp('Input.insertText', text='Austin')`
   - ❌ `fill_input` KHÔNG ăn với ô này (jQuery UI autocomplete)
3. Chọn gợi ý đầu `.ui-autocomplete li` (mousedown + mouseup + click)
4. Click `#display-dates` → daterangepicker → click ngày bắt đầu rồi ngày kết thúc trong `.drp-calendar.left td.available` → **Apply**
5. Submit: **không có nút Search** → `form#search_form_header_interior.requestSubmit()`

**Verify:** URL `/partners/location-search?...searchStartDay=...` + title "Browse rental gear"
**Hidden inputs phải có giá trị:** `searchCoordinate`, `searchStartDay` (ISO), `searchEndDay`.

---

## Bước 3 — Add gear vào giỏ

1. Chuẩn bị listener network: wrap `XMLHttpRequest.open` + `window.fetch` vào `window.__reqs`
2. Click nút **Add** trên card (vd "Full-Size Crib") — `scrollIntoView` trước
3. **Lần đầu sẽ chỉ mở popup `.shop-popup` ("How It Works")** → đóng bằng `.shop-popup .close` → click Add lần nữa
4. Có thể popup mở lại lần 2 — cứ đóng rồi bấm Add tới khi thấy POST

**Verify:** `window.__reqs` có `POST /cart/add-cart-gear` + badge `.cart-icon` parent = `1` + drawer hiện item + "Select a Provider"

---

## Bước 4 — Chọn provider

1. **Đóng drawer trước** (`.closeCartItemMobile`) — nếu không click "Select" bị nuốt, không có lỗi
2. Tìm lại card provider **theo tên** (danh sách re-render, thứ tự đổi) → `el.click()` nút **Select**
3. Modal upsell "Need anything else?" mở → click `.recommendItemContinue` (**Continue to Checkout**)

**Verify:** `POST /cart/confirm-provider` trong `__reqs` → điều hướng `/cart/view`

---

## Bước 5 — Cart → Checkout

1. Đọc Order Summary, đối chiếu tổng tiền (tham chiếu: $123.55 với crib $72 + delivery + thuế)
2. Click nút lớn teal **"Check Out"** (`<button>`, text đúng "Check Out")
   - ❌ Text link "Proceed to Checkout" CHẾT — không dùng
**Verify:** URL = `/p/<id>/checkout`

---

## Bước 6 — Điền form checkout

1. Radio property type (vd Hotel), CFAR radio `terms_signature` = `0` (No), "Myself"
2. Tick checkbox `#terms_agree_term`
3. Click **Complete Reservation** (lần 1)

**Verify:** Section thu gọn + lỗi đỏ `"Your card number is incomplete."` → Stripe đã mount (đây là tín hiệu tốt, không phải bug)

---

## Bước 7 — Điền thẻ Stripe (iframe cross-origin)

1. `scrollIntoView` iframe `[title="Secure payment input frame"]`
2. Chụp screenshot → đo toạ độ tâm từng ô bằng vision
3. Click ô Card → `cdp('Input.insertText', '5555555555554444')`
4. **CHỤP LẠI SCREENSHOT — toạ độ đã dịch** → đo lại vị trí Expiry/CVC
5. Click ô Expiry → insertText `1231` → đo lại → Click CVC → insertText `123`
6. Chụp ảnh verify: đủ 16 số + logo Mastercard, `12 / 31`, `123`, không còn lỗi đỏ

⚠️ Click hụt iframe thì insertText rơi vào trang chính, KHÔNG có lỗi → bắt buộc verify bằng ảnh trước bước 8.

---

## Bước 8 — Submit & xác nhận

1. Click **COMPLETE RESERVATION** (nút teal đáy trang)
2. Chờ redirect `/p/<id>/checkout/survey/<token>`
3. (Tuỳ chọn) Chọn "How did you hear about us?" → **Finish**
4. Trang `/checkout/confirmed/<token>`:

**Verify cuối:**
```js
const t = document.body.innerText;
({
  confirmed: /has been confirmed/i.test(t),
  confirmation: t.match(/Confirmation number:\s*([A-Z0-9]+)/)?.[1],  // vd E5256B10
})
```
5. Verify dữ liệu thật: `/dashboard` → `VIEW DETAILS` (`/reservations/view/<id>`) — đơn phải xuất hiện trong danh sách reservations

---

## Tổng thời gian ước tính nếu chạy theo playbook: ~15 phút (so với ~1 giờ khám phá lần đầu)
