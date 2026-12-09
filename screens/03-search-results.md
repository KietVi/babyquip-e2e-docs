# 03 — Kết quả tìm kiếm & Add vào giỏ

**URL:** `https://staging.babyquip.com/partners/location-search?searchAddress=...`

## Thành phần quan trọng

| Selector | Vai trò |
|---|---|
| Nút **Add** / **+ Add** trên card sản phẩm | Thêm vào giỏ |
| `.shop-popup` | Popup onboarding "How It Works" — CHẶN màn hình |
| `.shop-popup .close` | Nút X đóng popup |
| `.cart-icon` | Icon giỏ — badge số lượng nằm trong parent |
| `.wrap-cart-mobile-new` | Drawer giỏ hàng (trượt ra khi có item) |
| `.closeCartItemMobile` | Nút đóng drawer |

## Luồng thao tác

1. Click **Add** trên card (ví dụ "Full-Size Crib, From $15/day")
2. **Lần đầu chỉ mở popup onboarding** → đóng bằng `.shop-popup .close` → click Add lần nữa
3. Xác minh: `POST /cart/add-cart-gear` được gọi + badge giỏ = `1` + drawer hiện item

## ⚠️ Bẫy

- Popup onboarding có thể mở lại ở lần Add tiếp theo tùy trạng thái — luôn check `.shop-popup` hiển thị trước khi bấm Add
- Click Add bằng toạ độ phải `scrollIntoView({block:'center'})` trước — card nằm ngoài viewport thì click hụt im lặng
- Xác nhận "đã add" bằng **network**, không phải UI:
  ```js
  // wrap trước khi click
  XMLHttpRequest.prototype.open = function(m, u) { window.__reqs.push(m + ' ' + u); ... };
  ```

## Xác minh thành công

- `window.__reqs` chứa `POST /cart/add-cart-gear`
- Badge trên `.cart-icon` parent = số item
- Drawer `.wrap-cart-mobile-new` hiện: tên sản phẩm + nút **"Select a Provider"**
