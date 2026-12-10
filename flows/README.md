# Flows — Danh mục luồng test

Mỗi file = 1 luồng chạy được độc lập. Luồng mới = copy `_template.md`.

| Flow | File | Trạng thái | Lần chạy cuối | Prerequisite |
|---|---|---|---|---|
| Login (OTP) | [login.md](login.md) | ✅ PASS | 2026-12-09 | Tài khoản test |
| Checkout happy path | [checkout.md](checkout.md) | ✅ PASS | 2026-12-09 | Login + thẻ test Stripe |

**Quy ước:**
- Luồng = dãy bước, mỗi bước trỏ tới screen doc trong `screens/` — KHÔNG lặp lại chi tiết selector nếu screen doc đã có
- Trạng thái: ✅ PASS / ⚠️ FAIL (ghi issue) / 🚧 DRAFT (chưa chạy thật)
- Sau mỗi lần chạy: cập nhật "Lần chạy cuối" + kết quả vào file luồng, commit + push
- Bẫy kỹ thuật chung (đặt tên file không thuộc luồng nào) → `knowledge/agent-cheatsheet.md`
