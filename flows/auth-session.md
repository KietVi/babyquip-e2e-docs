# Flow — Session: Log out & Guest order view

> Nguồn: TC set "Customer Authentication" (2026-12-11, bảng 17 TC), TC số 16–17.

**Trạng thái:** 🚧 DRAFT (chưa chạy)
**Prerequisite:** TC 16: đã đăng nhập; TC 17: **KHÔNG đăng nhập** + 1 mã reservation cũ (vd `E5256B10` từ run checkout 2026-12-09)

## Trạng thái từng TC

| TC | Tên | Kết quả mong đợi | Trạng thái |
|---|---|---|---|
| 16 | Log out | Customer logout thành công | ✅ PASS 2026-12-11 (link `/customers/logout` → trang `?logout=1` + "You have logged out."; link nằm ẩn trong menu — cần mở/hover menu user icon) |
| 17 | View order as guest (đơn cũ, qua confirmation mail) | Trang login hiện section cho guest nhập **Order ID** để xem đơn | 🟡 NỬA ĐƯỜNG 2026-12-11 — form "Look up a reservation" nhận email + `E5256B10`, "New code sent" về email; hoàn tất cần đọc mail (chưa có App Password) |

## Ghi chú triển khai (cho agent)

- TC 15: tìm nút logout trong menu avatar/hamburger (không thấy trong DOM dump trước — có thể nằm trong menu mở); verify: về trang guest + session cookie hết → `/dashboard` redirect về login
- TC 16: trang sign-in đã có sẵn form guest lookup: `#guest-lookup-email` + `#guest-lookup-order-number` (placeholder "Reservation Number") + form `customer-guest-email` — điền cả hai rồi submit
- Order ID cho TC 16: mã xác nhận đơn `E5256B10` (confirmation number từ run checkout) — verify đơn hiển thị đúng crib/provider/ngày; nếu cần đơn cũ hơn, xem `/dashboard` → `VIEW DETAILS` lấy reservation number
- Case nên thêm TC 16: Order ID SAI → error message rõ ràng

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
