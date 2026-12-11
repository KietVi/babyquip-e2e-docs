# Flow — Auth Password Reset & Change

> Nguồn: TC set "Customer Authentication" (2026-12-11, bảng 17 TC), TC số 14–15.

**Trạng thái:** 🚧 DRAFT (chưa chạy)
**Prerequisite:** Email test có sẵn trong hệ thống; **quyền đọc inbox**: agent tự đọc mail `testuser20kiet@gmail.com` — hiện cần user tạo **App Password** (IMAP mật khẩu thường bị Gmail từ chối; Gmail web chặn browser automation)
**Màn hình liên quan:** `/customers/sign-in` (form reset/change password nằm trong DOM của trang này)

## Trạng thái từng TC

| TC | Tên | Kết quả mong đợi | Trạng thái |
|---|---|---|---|
| 14 | Request password reset | Gửi request → hệ thống gửi email reset | 🚧 chưa chạy |
| 15 | Change password | Submit password mới qua reset flow → cập nhật account, login được bằng password mới | 🚧 chưa chạy |

## Ghi chú triển khai (cho agent)

- Trong DOM trang sign-in đã thấy các form liên quan: input `email` + `password` "Enter Your Password", `username` + `password`, `business_email` + `username`/`password` (nhiều form cho customer/provider/affiliate) — phải chọn đúng form **customer**
- **Điểm nghẽn automation như flow signup**: TC 13–14 cần đọc email reset → 2 cách: user copy link vào chat, hoặc kết nối IMAP (hỏi user trước)
- TC 14 thay đổi password THẬT của account test → ⚠️ sau khi chạy, password cũ trong docs/skill không còn đúng — **bắt buộc cập nhật lại credentials** trong `flows/` + báo user, hoặc dùng account test riêng cho luồng này
- Case nên thêm: reset với email KHÔNG tồn tại → response (không lộ email tồn tại hay không — bảo mật)

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| 2026-12-11 | 🚧 DRAFT | tạo file từ TCs user cung cấp, chưa chạy |
