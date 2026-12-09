# 08 — Xác nhận đơn hàng

**URL sau submit:**
1. `https://staging.babyquip.com/p/<id>/checkout/survey/<token>` — trang survey
2. → **Finish** → `https://staging.babyquip.com/p/<id>/checkout/confirmed/<token>`

## Thành phần quan trọng

| Thành phần | Vai trò |
|---|---|
| Radio "How did you hear about us?" | Survey (Internet Search, ChatGPT/AI search, ...) |
| Nút **Finish** | Hoàn tất survey |
| Nút **View Order** | Xem chi tiết đơn |
| Khối "Protect your reservation?" | Upsell CFAR sau khi confirmed |

## Chuẩn xác minh thành công

```js
const t = document.body.innerText;
{
  confirmed: /has been confirmed/i.test(t),        // "Your reservation has been confirmed."
  confirmation: t.match(/Confirmation number:\s*([A-Z0-9]+)/)?.[1],
  gear: /Full Size Folding Crib/i.test(t),
  provider: /Alex J/i.test(t),
}
```

Kết quả tham chiếu lần chạy: `E5256B10`

## ⚠️ Bẫy

- **Trang confirmed vẫn hiển thị khối CFAR "Subtotal $14.11 / Confirm to Buy"** ngay dưới phần đơn đã xác nhận — gây nhầm là đơn chưa thanh toán. Đây chỉ là offer CFAR ($14.11 = phí CFAR), KHÔNG phải tổng đơn. → Đã ghi vào bugs/known-issues.md
- Survey là bước bắt buộc trong đường dẫn (redirect qua), nhưng có thể bỏ qua không chọn gì — chỉ cần bấm Finish.
- Sau confirmed, nên verify thêm dữ liệu thật ở `/dashboard` → `VIEW DETAILS` (`/reservations/view/<id>`) để chắc đơn đã ghi DB.
