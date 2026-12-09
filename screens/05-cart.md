# 05 — Trang Giỏ hàng (/cart/view)

**URL:** `https://staging.babyquip.com/cart/view`

## Thành phần quan trọng

| Selector | Vai trò |
|---|---|
| Nút lớn màu teal **Check Out** | ✅ Đi tiếp sang checkout (`<button>`) |
| Text link **"Proceed to Checkout"** | ❌ KHÔNG hoạt động (bug) |
| `.vrbo-add-btn.vrb-btn-add.in-cart` | Nút tăng số lượng item trong drawer |
| `.btn-remove-item-cart` | Xoá item khỏi giỏ |
| `"Have a promo code" + #promotion_codes` | Nhập mã giảm giá |
| Radio **Delivery / Self-Pickup** | Chọn hình thức nhận hàng |

## Luồng thao tác

1. (Tuỳ chọn) Đổi Delivery/Self-Pickup, nhập promo code
2. **Click nút lớn "Check Out"** (teal, full-width) → `/p/<provider_id>/checkout`

## ⚠️ Bẫy

- Có **2 nút cùng tên vùng này**: "Check Out" (button, hoạt động) và "Proceed to Checkout" (link, chết). Phải chọn đúng:
  ```js
  [...document.querySelectorAll('button, a')]
    .filter(el => /^check out$/i.test((el.innerText || '').trim()))
  ```
- Trang có section cross-sell "Customers Also Rented" dài — scroll cẩn thận, đừng bấm nhầm nút **+** (thêm item)

## Dữ liệu xác minh lần chạy

- Item: `Full Size Folding Crib- Dream On Me Quinn` — $72
- Provider: Alex J.
- Tổng: **$123.55** (1 item, đã gồm delivery + thuế)
