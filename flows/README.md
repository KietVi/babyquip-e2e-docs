# Flows — Danh mục luồng test

Mỗi file = 1 luồng chạy được độc lập. Luồng mới = copy `_template.md`.

> ⚠️ **AGENT ĐỌC [RULES.md](../RULES.md) TRƯỚC MỖI LẦN CHẠY** — đặc biệt R1: case chờ mã từ bên thứ 3 (Gmail/FB...) phải ⏸ WAITING-INPUT và yêu cầu user lấy mã, không được skip.

| Flow | File | Trạng thái | Lần chạy cuối | Prerequisite |
|---|---|---|---|---|
| Login (OTP) | [login.md](login.md) | ✅ PASS | 2026-12-09 | Tài khoản test |
| Checkout happy path | [checkout.md](checkout.md) | ✅ PASS | 2026-12-09 | Login + thẻ test Stripe |
| Auth sign-in (email/pw + OTP + social, TC 2–10) | [auth-signin.md](auth-signin.md) | 🟡 7/9 PASS (TC2 ✅ sau khi cập nhật password) | 2026-12-11 | TC9 cần GG test |
| Auth signup + create/verify (TC 1, 11–13) | [auth-signup-verify.md](auth-signup-verify.md) | 🟡 TC1 nửa đường | 2026-12-11 | Cần App Password đọc mail |
| Auth password reset (TC 14–15) | [auth-password-reset.md](auth-password-reset.md) | 🚧 DRAFT | — | Cần App Password đọc mail |
| Log out + guest order view (TC 16–17) | [auth-session.md](auth-session.md) | 🟡 TC16 PASS, TC17 nửa đường | 2026-12-11 | TC17 cần đọc mail |

Nguồn DRAFT set: bảng TC "Customer Authentication" do user cung cấp 2026-12-11 — **17 TC, TC1 = Create account** (user bổ sung); đánh số theo bảng gốc sau khi bổ sung.

**Quy ước:**
- Luồng = dãy bước, mỗi bước trỏ tới screen doc trong `screens/` — KHÔNG lặp lại chi tiết selector nếu screen doc đã có
- Trạng thái: ✅ PASS / ⚠️ FAIL (ghi issue) / 🚧 DRAFT (chưa chạy thật)
- Sau mỗi lần chạy: cập nhật "Lần chạy cuối" + kết quả vào file luồng, commit + push
- Bẫy kỹ thuật chung (đặt tên file không thuộc luồng nào) → `knowledge/agent-cheatsheet.md`
