# Cheatsheet — Bẫy kỹ thuật khi auto-test BabyQuip bằng AI browser

Ghi chú kỹ thuật cấp thấp cho agent: những gì KHÔNG hoạt động và cách làm đúng. Đọc trước khi chạy bất kỳ luồng nào.

## 1. Ô OTP / form nhập riêng lẻ

| ❌ Sai | ✅ Đúng |
|---|---|
| `el.value = '0'; el.dispatchEvent(new Event('input'))` | focus + keydown/keypress + value + input + keyup + change từng ô |
| Kết quả: "Error verifying code. Please try again." | Form nghe sự kiện bàn phím thật, không phải `change` |

Bất kỳ component nào có class riêng (`otp-box`) nên nghi ngờ nó validate qua keydown/keyup.

## 2. Input autocomplete / framework JS

| Hiện tượng | Nguyên nhân | Cách đúng |
|---|---|---|
| `fill_input` set xong `el.value` vẫn `''` | Input nằm trong element bị ẩn/chưa mount | Tìm đúng input đang `offsetParent !== null` (vd `#search_address_body-interior`, không phải `#search_address_body`) |
| Google Places không mở `.pac-container` | Site dùng **jQuery UI autocomplete** (`.ui-autocomplete`), không phải Places | Gõ qua CDP: `click_at_xy` + `cdp('Input.insertText')`, chọn `.ui-autocomplete li` |
| Gợi ý không hiện | Event không đủ | mousedown + mouseup + click cả 3 lên `li` |

## 3. Submit form không có nút

- Form search header **không có nút Search/submit**
- Synthesized `KeyboardEvent('Enter')` không trigger handler jQuery
- ✅ Dùng `form.requestSubmit()` — kích hoạt cả submit handler lẫn điều hướng

## 4. Click bị "nuốt" — không lỗi, không hiệu ứng

Nguyên nhân phổ biến và cách xử lý:

1. **Popup/modal onboarding** (`.shop-popup`) mở chặn sau click đầu → đóng (`.close`) rồi click lại
2. **Drawer/overlay che target** (drawer giỏ hàng) → đóng `.closeCartItemMobile` TRƯỚC khi click
3. **Toạ độ hết hạn** — trang re-render (danh sách provider đổi thứ tự) → tìm lại element theo text mỗi lần, không cache toạ độ
4. **Click ngoài viewport** — viewport ~762×428px; getBoundingClientRect trả toạ độ viewport-relative, y>428 là click hụt im lặng → `scrollIntoView({block:'center'})` trước

## 5. Iframe cross-origin (Stripe)

- KHÔNG DOM được từ trang chính — chỉ fill được bằng toạ độ + `cdp('Input.insertText')`
- **Toạ độ dịch sau mỗi lần điền** (layout đổi khi điền card, khi lỗi hiện/hết) → đo lại bằng screenshot sau mỗi bước, KHÔNG hardcode
- Click hụt → chữ rơi vào trang chính không báo lỗi → verify bằng screenshot là bắt buộc
- Nhận diện iframe: `iframe[title="Secure payment input frame"]` (~735×746px); các iframe `__privateStripeController*` kích thước 0 là điều khiển, bỏ qua

## 6. Xác minh "bước thành công" — nguồn sự thật

UI có thể deceive; API call là bằng chứng:

```js
// wrap TRƯỚC khi click
window.__reqs = [];
const origOpen = XMLHttpRequest.prototype.open;
XMLHttpRequest.prototype.open = function(m, u) { window.__reqs.push(m + ' ' + u); return origOpen.apply(this, arguments); };
const origFetch = window.fetch;
window.fetch = function(u, o) { window.__reqs.push('FETCH ' + (typeof u === 'string' ? u : u.url)); return origFetch.apply(this, arguments); };
```

API map của luồng checkout:

| Bước | API xác nhận |
|---|---|
| Add gear | `POST /cart/add-cart-gear` |
| Chọn provider | `POST /cart/confirm-provider` |
| Load trang checkout | `GET .../js/libphonenumber-js.min.js` + `message_char_counter.js` |

**Click "thành công" ≠ bước thành công.** Xác minh bằng: API call + trạng thái mới (badge/URL/điều hướng) + screenshot.

## 7. Vận hành screenshot & evidence

- `capture_screenshot()` **ghi đè cùng 1 file** → copy ngay ra file đặt tên: `shutil.copy(shot, r'...\bq_XX_mota.png')`
- Screenshot chỉ chụp viewport → nội dung cần verify phải nằm trong màn hình
- Trang SPA load chậm: `document.body` có thể `null` ngay sau điều hướng → sleep 2–4s rồi đọc lại

## 8. Môi trường

- Trỏ browser vào `https://staging.babyquip.com/` — fetch trực tiếp (không qua browser) bị **403 WAF**; chỉ tương tác bằng browser thật
- Đăng nhập giữ session qua các tab/điều hướng; redirect sau login thường là `/dashboard`
- Viewport mặc định hẹp → site dùng layout mobile-ish; vẫn thao tác được nhưng cần scroll nhiều
