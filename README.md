# BabyQuip Staging — E2E Checkout Test Docs

Tài liệu E2E testing luồng checkout trên `https://staging.babyquip.com/` — ghi lại selector, cách thao tác và bẫy kỹ thuật tại từng màn hình, do AI agent (Hermes) chạy và ghi nhận.

## Kết quả lần chạy gần nhất (2026-12-09)

- Luồng: **Đăng nhập → Tìm kiếm → Add gear → Chọn provider → Cart → Checkout → Stripe → Confirmed** — ✅ PASS
- Confirmation number: `E5256B10` (Full Size Folding Crib, provider Alex J., 11–14/12/2026, thẻ -4444)
- Tổng đơn: $123.55

## Tài khoản test

- Email: `kiettest1401@gmail.com` / OTP: `000000`
- Stripe test card: `5555 5555 5555 4444` (MM/YY bất kỳ tương lai, CVC bất kỳ)

> ⚠️ Chỉ dùng trên staging. KHÔNG test luồng thanh toán trên production.

## Cấu trúc tài liệu

| File | Nội dung |
|---|---|
| [screens/01-sign-in.md](screens/01-sign-in.md) | Đăng nhập + OTP |
| [screens/02-dashboard-search.md](screens/02-dashboard-search.md) | Thanh search + chọn ngày |
| [screens/03-search-results.md](screens/03-search-results.md) | Kết quả + Add vào giỏ |
| [screens/04-provider-choose.md](screens/04-provider-choose.md) | Chọn provider |
| [screens/05-cart.md](screens/05-cart.md) | Trang giỏ hàng |
| [screens/06-checkout.md](screens/06-checkout.md) | Form checkout |
| [screens/07-stripe-payment.md](screens/07-stripe-payment.md) | Điền thẻ Stripe |
| [screens/08-confirmation.md](screens/08-confirmation.md) | Xác nhận đơn |
| [bugs/known-issues.md](bugs/known-issues.md) | 4 vấn đề đã phát hiện |
| [evidence/](evidence/) | Screenshot từng bước (`bq_*.png`) |

## Quy tắc chung khi auto-test

1. **Wrap XHR/fetch trước khi click** để phân biệt "UI đổi" và "API đã gọi thật"
2. **Copy screenshot ra file đặt tên ngay** sau mỗi bước (file tạm bị ghi đè)
3. **`scrollIntoView` trước khi click** — viewport ~762x428px, click hụt ngoài màn hình không báo lỗi
4. **"Click thành công" ≠ "bước thành công"** — luôn xác minh bằng trạng thái mới (badge, URL, API call)
