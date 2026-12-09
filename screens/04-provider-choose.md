# 04 — Chọn Provider

**URL:** `https://staging.babyquip.com/partners/choose?searchStartDay=...&searchEndDay=...`

## Thành phần quan trọng

| Selector | Vai trò |
|---|---|
| `.provider-box.select-options` | Card của 1 provider (tên, rating, giá, item) |
| Nút **Select** trong card | Chọn provider đó |
| Link **"N options"** | Mở modal chọn biến thể sản phẩm |
| `.more-option-modal` | Modal "Choose a Full-Size Crib" / upsell |
| `.more-option-modal .continue-btn` | Nút **Confirm Selection** |
| `.recommendItemContinue` | Nút **Continue to Checkout** trong modal upsell "Need anything else?" |
| `#btn-select-provider` (trong drawer) | CTA "Select a Provider" |

## Luồng thao tác

1. **Đóng drawer giỏ trước** (`.closeCartItemMobile`) — nếu không nó che/nuốt click nút Select
2. Tìm card provider mong muốn → `el.click()` nút **Select** trong card
   - Xác minh: `POST /cart/confirm-provider`
3. Modal upsell **"Need anything else?"** mở ra (featured items của provider)
   - Có thể thêm item phụ bằng `.recommend-add-btn`, hoặc bỏ qua
   - Click **Continue to Checkout** (`.recommendItemContinue`) → `/cart/view`

### Chọn biến thể (nếu cần item cụ thể)
- Click link **"5 options"** trên card → modal `.more-option-modal`
- Chọn option (mỗi option có dropdown Qty)
- Click **Confirm Selection** (`.continue-btn`)

## ⚠️ Bẫy

- **Drawer giỏ che nút Select**: click bằng toạ độ khi drawer mở → click rơi vào drawer, không có request nào, không có lỗi
- Danh sách provider **re-render** sau vài thao tác (thứ tự đổi, Alex J. lên đầu) — luôn tìm lại card theo tên trước khi click, không cache toạ độ
- Modal upsell là bước bắt buộc — không có nút nào khác để sang cart

## Xác minh thành công

- `POST /cart/confirm-provider` trong `window.__reqs`
- Modal "Need anything else?" mở, nút Continue to Checkout trỏ `/cart/view`
