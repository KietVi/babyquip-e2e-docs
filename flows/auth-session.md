# Flow — Session: Log out & Guest order view

> Nguồn: TC set "Customer Authentication" (2026-12-11), TC số 15–16.

**Trạng thái:** 🚧 DRAFT (chưa chạy)
**Prerequisite:** TC 15: đã đăng nhập; TC 16: **KHÔNG đăng nhập** + 1 mã reservation cũ (vd `E5256B10` từ run checkout 2026-12-09)

## Trạng thái từng TC

| TC | Tên | Kết quả mong đợi | Trạng thái |
|---|---|---|---|
| 15 | Log out | Customer logout thành công | 🚧 chưa chạy |
| 16 | View order as guest (đơn cũ, qua confirmation mail) | Trang login hiện section cho guest nhập **Order ID** để xem đơn | 🚧 chưa chạy |

## Ghi chú triển khai (cho agent)

- TC 15: tìm nút logout trong menu avatar/hamburger (không thấy trong DOM dump trước — có thể nằm trong menu mở); verify: về trang guest + session cookie hết → `/dashboard` redirect về login
- TC 16: trang sign-in đã có sẵn form guest lookup: `#guest-lookup-email` + `#guest-lookup-order-number` (placeholder "Reservation Number") + form `customer-guest-email` — điền cả hai rồi submit
- Order ID cho TC 16: mã xác nhận đơn `E5256B10` (confirmation number từ run checkout) — verify đơn hiển thị đúng crib/provider/ngày; nếu cần đơn cũ hơn, xem `/dashboard` → `VIEW DETAILS` lấy reservation number
- Case nên thêm TC 16: Order ID SAI → error message rõ ràng

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
