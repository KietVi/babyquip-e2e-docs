# 06 — Form Checkout

**URL:** `https://staging.babyquip.com/p/<provider_id>/checkout`

## Thành phần quan trọng

| Thành phần | Vai trò |
|---|---|
| Radio `name="rental_type"` (Hotel / Vacation Rental / Private Residence) | **Bắt buộc** — Property type |
| Radio `name="terms_signature"` giá trị `1`/`0` | CFAR protection: `1` = Yes ($14.11), `0` = No |
| Radio "Myself" / "Someone else" | Người chịu trách nhiệm thuê |
| `#terms_agree_term` | **Checkbox bắt buộc** — đồng ý điều khoản |
| Nút **Complete Reservation** | Submit → render Stripe fields |
| `#gc-checkbox` | "Use a gift card" |
| `#delivery-details`, `#gear-preferences` | Textarea ghi chú (tuỳ chọn) |
| Tip: 15% / 18% / 20% / Other | Tuỳ chọn |

## Luồng thao tác

1. Chọn radio: Property type (vd Hotel), CFAR = `0` (No protection), Myself
2. Tick `#terms_agree_term`
3. Click **Complete Reservation** (lần 1)
4. Stripe fields render → sang [07-stripe-payment.md](07-stripe-payment.md)

## ⚠️ Bẫy

- **CFAR là bẫy UX**: radio giá trị `0`/`1` nằm trong nhóm `terms_signature` — không phải checkbox "đồng ý điều khoản". Đọc kỹ nhãn trước khi tick.
- Sau click lần 1, các section thu gọn thành "Edit" + hiện lỗi Stripe `"Your card number is incomplete."` — **đây là bình thường**, không phải bug; nghĩa là Stripe Elements đã sẵn sàng để điền.
- Nút Complete Reservation là `<a>`, phải tìm theo text không theo tag button.
- Tổng tiền hiển thị ở Order Summary (Subtotal + Taxes) — đối chiếu với trang cart trước khi submit.

## Order summary tham chiếu

```
Subtotal        $72.00
Delivery fee     ...
Taxes            ...
Total          $123.55  (1 item)
```
