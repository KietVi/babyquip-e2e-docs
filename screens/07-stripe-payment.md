# 07 — Thanh toán Stripe

**Vị trí:** iframe nhúng trong trang checkout — `iframe[title="Secure payment input frame"]`, **cross-origin** (không truy cập DOM được từ trang chính).

## Đặc điểm

- 1 iframe lớn (~735×746px) chứa nguyên form: Card number, Expiry, CVC, Country, ZIP, checkbox save-card
- Có hàng "Secure, fast checkout with Link" (Stripe Link) ở đầu form
- Country mặc định theo IP (thử nghiệm: Vietnam)

## Cách điền (không có DOM access)

Fill bằng **toạ độ viewport + CDP keyboard**:

```py
# 1. Chụp screenshot, dùng vision đo toạ độ tâm từng ô
# 2. Click vào ô → gõ
click_at_xy(x_card, y_card)
cdp('Input.insertText', text='5555555555554444')
click_at_xy(x_exp, y_exp)
cdp('Input.insertText', text='1231')   # MM/YY → "12 / 31"
click_at_xy(x_cvc, y_cvc)
cdp('Input.insertText', text='123')
```

Test card: `5555 5555 5555 4444` (Mastercard test) — logo Mastercard hiện ra khi số hợp lệ.

## ⚠️ Bẫy (quan trọng nhất của cả luồng)

1. **Toạ độ DỊCH sau mỗi lần điền**: ban đầu Card number là hàng 1 full-width và Expiry/CVC ở hàng dưới; sau khi điền card, layout đổi. → **Đo lại toạ độ bằng screenshot sau MỖI lần điền**, không hardcode.
2. **Trang có cột phải (Reservation Details/Order Summary)** — `scrollIntoView` iframe trước, nếu không screenshot chụp nhầm cột kia.
3. Click hụt iframe = `insertText` đi vào trang chính, **không có lỗi nào** → luôn verify bằng screenshot trước khi submit.
4. Lỗi validation (viền đỏ "incomplete") chỉ hiện sau lần submit đầu — dùng nó để biết Stripe đã mount.

## Xác minh trước khi submit

- Card number: đủ 16 số + logo Mastercard
- Expiry: `12 / 31` (hoặc mốc tương lai)
- CVC: 3 số
- **Không còn viền đỏ / lỗi đỏ nào**
- Thanh Total hiển thị đúng ($123.55)
