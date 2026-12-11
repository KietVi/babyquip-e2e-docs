# Flows — Danh mục luồng test

Mỗi file = 1 luồng chạy được độc lập. Luồng mới = copy `_template.md`.

| Flow | File | Trạng thái | Lần chạy cuối | Prerequisite |
|---|---|---|---|---|
| Login (OTP) | [login.md](login.md) | ✅ PASS | 2026-12-09 | Tài khoản test |
| Checkout happy path | [checkout.md](checkout.md) | ✅ PASS | 2026-12-09 | Login + thẻ test Stripe |
| Auth sign-in (email/pw + OTP + social, TC 1–9) | [auth-signin.md](auth-signin.md) | 🚧 DRAFT | — | Tài khoản test; GG/FB test cho TC 8–9 |
| Auth signup + verify email (TC 10–12) | [auth-signup-verify.md](auth-signup-verify.md) | 🚧 DRAFT | — | Email mới + quyền đọc inbox |
| Auth password reset (TC 13–14) | [auth-password-reset.md](auth-password-reset.md) | 🚧 DRAFT | — | Email test + quyền đọc inbox |
| Log out + guest order view (TC 15–16) | [auth-session.md](auth-session.md) | 🚧 DRAFT | — | TC 15: đã login; TC 16: guest + Order ID |

Nguồn DRAFT set: bảng TC "Customer Authentication" do user cung cấp 2026-12-11 (16 TC, đánh số 1–16 theo thứ tự bảng gốc).

**Quy ước:**
- Luồng = dãy bước, mỗi bước trỏ tới screen doc trong `screens/` — KHÔNG lặp lại chi tiết selector nếu screen doc đã có
- Trạng thái: ✅ PASS / ⚠️ FAIL (ghi issue) / 🚧 DRAFT (chưa chạy thật)
- Sau mỗi lần chạy: cập nhật "Lần chạy cuối" + kết quả vào file luồng, commit + push
- Bẫy kỹ thuật chung (đặt tên file không thuộc luồng nào) → `knowledge/agent-cheatsheet.md`
