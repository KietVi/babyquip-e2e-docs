# BabyQuip Staging — E2E Checkout Test Docs

> **Disclaimer:** Đây là repo tài liệu QA (test cases, quy trình test e2e, bug notes) cho môi trường **staging** của BabyQuip. Các credentials xuất hiện trong docs **chỉ là tài khoản test trên staging** (không phải production), dùng cho mục đích kiểm thử nội bộ. Nếu bạn là chủ dự án: đổi credentials này định kỳ và không dùng chúng trên production.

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
| [RULES.md](RULES.md) | ⚠️ Quy tắc vận hành do user bổ sung — agent đọc trước mỗi lần chạy |
| [flows/](flows/) | ⭐ Danh mục luồng test — chạy độc lập từng luồng (`login.md`, `checkout.md`, template cho luồng mới) |
| [flows/_backlog.md](flows/_backlog.md) | ⭐ Flow CHƯA có TC — gap analysis vs source code, xếp ưu tiên |
| [screens/](screens/) | Chi tiết thao tác từng màn hình (8 file) — khối lắp ghép dùng chung cho các luồng |
| [knowledge/agent-cheatsheet.md](knowledge/agent-cheatsheet.md) | ⭐ Cheatsheet bẫy kỹ thuật (OTP, autocomplete, iframe Stripe, click bị nuốt...) |
| [knowledge/platform-flows.md](knowledge/platform-flows.md) | Flow map toàn platform từ review source (nghiệp vụ, không code) |
| [bugs/known-issues.md](bugs/known-issues.md) | 4 vấn đề đã phát hiện |
| [evidence/](evidence/) | Screenshot từng bước (`bq_*.png`) |

## Quy tắc chung khi auto-test

1. **Wrap XHR/fetch trước khi click** để phân biệt "UI đổi" và "API đã gọi thật"
2. **Copy screenshot ra file đặt tên ngay** sau mỗi bước (file tạm bị ghi đè)
3. **`scrollIntoView` trước khi click** — viewport ~762x428px, click hụt ngoài màn hình không báo lỗi
4. **"Click thành công" ≠ "bước thành công"** — luôn xác minh bằng trạng thái mới (badge, URL, API call)
