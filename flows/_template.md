# Template — Luồng test mới

> Copy file này thành `flows/<ten-luong>.md` rồi điền. Điền xong mới chạy; sau khi chạy, cập nhật trạng thái vào cả file này và [README.md](README.md) của flows/.

```markdown
# Flow — <Tên luồng>

**Trạng thái:** 🚧 DRAFT
**Prerequisite:** <luồng nào cần chạy trước, dữ liệu gì cần chuẩn bị>
**Case gốc:** <link issue/ticket/từ user yêu cầu — nếu có>

## Scope

<Luồng này bao gồm những gì, kết thúc ở đâu. Cái gì KHÔNG thuộc scope — ghi rõ để lần sau không kéo luồng khác vào.>

## Các bước

1. <Bước> — chi tiết selector: [screens/XX-*.md](../screens/XX-*.md)
2. <Bước>
   - Verify: <cách xác minh bước này: API call / trạng thái UI / URL>
   - Nếu lỗi: <xử lý thay thế hoặc dừng>

## Verify cuối cùng

<Điều kiện "PASS" tổng thể — kết quả đo được được bằng tool, không phải cảm nhận>

## Kết quả các lần chạy

| Ngày | Kết quả | Ghi chú |
|---|---|---|
| YYYY-MM-DD | 🚧 DRAFT | tạo file, chưa chạy |
```

**Sau khi chạy:**
- Bẫy kỹ thuật mới mà không thuộc luồng nào → thêm vào `knowledge/agent-cheatsheet.md`
- Bug sản phẩm → thêm vào `bugs/known-issues.md`
- Screenshot → `evidence/` với tên `bq_<flow>_<nn>_<mota>.png`
- Commit + push
