# 02 — Dashboard & Tìm kiếm

**URL:** `https://staging.babyquip.com/dashboard`

## Thành phần quan trọng

| Selector | Vai trò |
|---|---|
| `#search_address_body-interior` | Ô "Where?" — **jQuery UI autocomplete**, KHÔNG phải Google Places |
| `#display-dates` | Ô "When?" — mở daterangepicker |
| `form#search_form_header_interior` | Form search (chứa nhiều hidden input gợi ý địa điểm) |
| `.drp-calendar.left` | Lịch tháng hiện tại trong date picker |
| `.daterangepicker td.available` | Các ô ngày chọn được |
| Nút **Apply** (`.applyBtn`) | Chốt khoảng ngày |
| `.cart-icon` | Icon giỏ hàng (badge con bên trong) |

## Luồng thao tác

### 1. Nhập địa điểm
- `fill_input` **không ăn** với ô này → phải click thật vào toạ độ rồi gõ qua CDP:
  ```py
  click_at_xy(x, y)          # toạ độ từ getBoundingClientRect, ~y=40 trên dashboard
  cdp('Input.insertText', text='Austin')
  ```
- Chọn gợi ý đầu tiên trong `.ui-autocomplete li` bằng `mousedown` + `mouseup` + `click`

### 2. Chọn ngày
- Click `#display-dates` → daterangepicker mở (2 tháng)
- Click `td.available` trong `.drp-calendar.left` (ngày bắt đầu) rồi ngày kết thúc
- Click **Apply** → verify `#display-dates` = `"Dec 11 - Dec 14"`

### 3. Submit search
- **KHÔNG có nút Search** ở header!
- Dùng:
  ```js
  document.querySelector('#search_form_header_interior').requestSubmit()
  ```
- Hidden inputs (`searchCoordinate`, `searchStartDay`, `searchEndDay`...) đã được autocomplete + datepicker tự điền

## Xác minh thành công

- URL = `/partners/location-search?searchAddress=...&searchStartDay=...&searchEndDay=...`
- Title: `Browse rental gear`
- Hidden input `#search_start_day-interior-hidden` có giá trị ISO `2026-12-11`
