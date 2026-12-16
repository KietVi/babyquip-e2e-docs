# RULES — Quy tắc vận hành test (user bổ sung)

> File này là nơi user bổ sung quy tắc cho agent khi chạy test. Agent đọc file này TRƯỚC MỖI lần chạy.
> Cách bổ sung: thêm dòng mới vào section phù hợp (hoặc tạo section mới). Mỗi rule đánh số R-xx để traceability.

## R1 — Case phụ thuộc mã từ bên thứ 3: YÊU CẦU USER LẤY MÃ, KHÔNG SKIP (user, 2026-12-11)

Khi một TC không chạy tiếp được vì cần mã/thao tác từ bên thứ 3 (OTP Gmail, code confirm Facebook, Google account, SMS...):

1. **KHÔNG** đánh dấu skip / "không chạy được" rồi dừng — agent phải **dừng đúng điểm chờ mã** và **yêu cầu user thực hiện lấy mã** (user mở mail/OAuth/app lấy code, dán vào chat)
2. Trong flow file, đánh trạng thái **⏸ WAITING-INPUT** (không phải ⛔/🚧) kèm ghi rõ: đang chờ cái gì, của bên thứ 3 nào
3. Khi user cung cấp mã: agent nhập tiếp, chạy nốt case từ điểm dừng, rồi mới báo kết quả
4. Chỉ xếp ⛔ "không test được" khi ĐÃ qua vòng yêu cầu user mà vẫn không có đầu vào (vd: staging hardcode làm case vô nghĩa như TC8-OTP-cũ)

**Ví dụ đang áp dụng:** TC1 (create account — chờ OTP Gmail cho email mới), TC12–13 (verify/resend), TC14–15 (reset password), TC17 (guest lookup code) → khi tới điểm đó, agent hỏi user: *"Cần mã OTP đã gửi về testuser20kiet@gmail.com — bạn lấy giúp mình và dán vào đây"*

## R2 — Mỗi case trong test report phải có screenshot (user, 2026-12-11)

Mỗi TC khi báo kết quả (report trong chat hoặc docs) phải đính kèm **ít nhất 1 screenshot** của trạng thái/thời điểm xác minh để báo cáo trực quan:

1. Chụp ngay tại bước verify của từng case (không dùng chung 1 ảnh cho nhiều case trừ khi chúng xác minh cùng một trạng thái — khi đó ghi rõ ảnh dùng chung)
2. Đặt tên file theo case: `evidence/<flow>_tc<so>_<mo-ta>.png` (vd `auth_tc6_wrong_otp.png`)
3. Báo cáo dạng bảng thì thêm cột "Screenshot" hoặc liệt kê ảnh ngay dưới từng dòng kết quả
4. Ảnh đẩy lên repo `evidence/` + nhúng trực tiếp trong report chat (MEDIA:) để xem được ngay

## R3 — Source code KHÔNG đưa lên GitHub (user, 2026-12-11)

Source code của dự án BabyQuip là tài liệu bảo mật — **tuyệt đối không commit/push lên repo GitHub** (`babyquip-e2e-docs` hay repo nào khác), kể cả repo private:

1. Source chỉ nằm trên máy (agent đọc trực tiếp từ đường dẫn user cung cấp)
2. Chỉ **ghi nhớ nội bộ**: vị trí source + hiểu biết về flow/requirement rút ra từ code → ghi vào skill nội bộ hoặc các file docs (screens/flows/bugs) dưới dạng **hiểu biết nghiệp vụ**, KHÔNG kèm đoạn code nguyên văn/mật khẩu/key trong docs bị push
3. Bug report từ việc review code chỉ mô tả hành vi + vị trí hàm (tên file/hàm), không trích code

## R4 — OTP phải đối chiếu đúng email và giữ nguyên browser session (agent, 2026-12-14)

Khi chạy case có OTP/email code:

1. Trước khi request code, agent phải ghi rõ **case + email đích** trong report/log. Không được dùng mailbox của account khác.
2. Sau khi request, agent phải xác minh trên UI/API email đích là email nào; nếu UI nói email A thì chỉ chấp nhận code lấy từ email A.
3. Không được suy ra "OTP đúng" chỉ vì login thành công nếu code được lấy từ mailbox khác với email đang test. Nếu xảy ra mismatch, case phải đánh dấu **INVALID RUN / cần chạy lại**, không PASS.
4. Dùng một browser session cố định có tên theo run/case; không gọi `new_tab()` hoặc tạo session mới trong lúc đang chờ user lấy mã. Nếu session chết, phải báo rõ và chạy lại từ bước request OTP, không dùng code cũ.
5. Mỗi OTP request phải có evidence ghi email đích, timestamp/run session và kết quả. OTP cũ sau resend không được dùng cho request mới.

## R5 — Không kết thúc full regression khi còn case chưa có kết quả

Khi user yêu cầu "chạy hết":

1. Lập checklist tất cả official TCs + edge candidates trong report trước khi chạy.
2. Chạy tuần tự đến khi mỗi case có đúng một trạng thái: **PASS, FAIL, INCONCLUSIVE, WAITING-INPUT** hoặc **BLOCKED-BY-ENV**.
3. `WAITING-INPUT` là trạng thái tạm dừng, không phải kết thúc run. Sau khi user cung cấp mã/thao tác, tiếp tục từ case đó.
4. Chỉ báo full run hoàn tất khi checklist đã được đối chiếu và không còn case chưa có trạng thái.
5. Không được ghi "đã chạy hết" nếu còn TC1/TC9/TC11–15 hoặc edge candidate chưa thực thi; phải báo rõ số còn lại và nguyên nhân.

## R6 — Edge candidate phải được chạy hoặc ghi lý do cụ thể

Khi user yêu cầu chạy cả edge cases, mỗi candidate trong `flows/_backlog.md` phải được đưa vào checklist riêng. Nếu chưa chạy được, ghi trạng thái + blocker cụ thể; không gộp chung thành một dòng "edge cases chưa chạy".

---
*User bổ sung rule mới: thêm mục R-xx tiếp theo, ghi nguồn + ngày. Agent cập nhật trạng thái các flow file theo rule sau mỗi lần sửa file này.*
