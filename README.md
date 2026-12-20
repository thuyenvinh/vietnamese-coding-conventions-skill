# Quy ước đặt tên và coding convention tiếng Việt

Một bộ quy ước đặt tên và hướng dẫn thực hành (coding conventions) dành cho các dự án do nhóm phát triển ở Việt Nam sử dụng. Mục tiêu: giúp code nhất quán, dễ đọc và dễ bảo trì khi dùng tiếng Việt cho tên code và nhãn giao diện.

Quy tắc **không phụ thuộc ngôn ngữ/stack cụ thể** — ví dụ minh họa có sẵn cho .NET/ASP.NET Core, Java/Spring Boot, Node.js/TypeScript (NestJS) và frontend (React/Vue), dễ áp dụng tương tự cho các ngôn ngữ/framework khác.

Repo này được đóng gói thành một **Claude Skill** (`SKILL.md`), nhưng nội dung quy ước hoàn toàn không phụ thuộc Claude — dùng được với bất kỳ AI coding assistant hoặc IDE nào.

- Chi tiết đầy đủ, luôn cần khi code: [SKILL.md](SKILL.md)
- Bảng viết tắt chuẩn, ví dụ code, cấu trúc thư mục: [reference.md](reference.md)

## Ai nên dùng

- Thành viên đội backend, ở bất kỳ stack nào (.NET, Java, Node.js/TypeScript, PHP, Python...).
- Frontend dev khi cần thống nhất nội dung hiển thị (label, placeholder, thông báo).
- Người review code và viết tài liệu nội bộ.
- Các bot/AI tạo code cho dự án (áp dụng cùng quy ước).

## Dùng làm Claude Skill

Đặt thư mục này vào nơi Claude Code tìm skill (ví dụ `.claude/skills/vietnamese-coding-conventions/` trong dự án, hoặc thư mục skill cá nhân/marketplace của bạn), giữ nguyên `SKILL.md` và `reference.md` cùng cấp. Claude Code sẽ tự đọc `description` trong frontmatter của `SKILL.md` để biết khi nào cần áp dụng skill này (khi tạo/sửa entity, DTO, database, route, UI text tiếng Việt...).

## Dùng với LLM/AI tool khác

Nội dung trong `SKILL.md`/`reference.md` là hướng dẫn thuần văn bản, không có cú pháp riêng của Claude, nên có thể tái sử dụng nguyên văn cho công cụ khác, ví dụ:

- **Claude Code (dự án khác)**: copy nội dung vào `CLAUDE.md` ở root dự án.
- **Cursor**: đặt vào `.cursor/rules/vietnamese-coding-conventions.mdc`.
- **GitHub Copilot**: đặt vào `.github/copilot-instructions.md`.
- **ChatGPT, Gemini, hoặc LLM khác**: dán nội dung `SKILL.md` (+ `reference.md` khi cần tra bảng viết tắt) vào system prompt hoặc custom instructions.

## Những điểm chính

- Nguyên tắc vàng: nội dung tiếng Việt trên UI CÓ DẤU; tên tiếng Việt trong code/database KHÔNG DẤU. Giữ nguyên thuật ngữ hệ thống và từ quen dùng như `User`, `Role`, `Login`, `Email`, `File`, `Config`, `API`, `ID`; áp dụng casing theo nơi sử dụng, ví dụ `UserRole` → `USER_ROLE`. Một khái niệm dùng một cách gọi nhất quán; tên bắt buộc của framework/hợp đồng tích hợp giữ chính xác. Xem [thuật ngữ giữ nguyên](reference.md#thuật-ngữ-giữ-nguyên).
- Tên class/file/biến/method: PascalCase, KHÔNG DẤU (ví dụ: `NhanVien`, `LayDanhSach()`).
- Tên bảng/cột DB: UPPERCASE KHÔNG DẤU, dùng `_` giữa các nhóm có nghĩa. Ví dụ “Việc làm nhân viên” → `VIECLAM_NHANVIEN` hoặc `VIECLAM_NV`: giữ đầy đủ nhóm chính, cho phép viết tắt nhóm phụ theo bảng chuẩn cả khi tên ngắn. Một nhóm đứng riêng vẫn viết liền: `NHANVIEN`, `HOTEN`.
- Label/button/validation/message UI: Tiếng Việt CÓ DẤU (ví dụ: "Họ và tên", "Lưu").
- Route URL: kebab-case KHÔNG DẤU (ví dụ: `api/nhan-vien`).
- Bảng viết tắt chuẩn được đề xuất (ví dụ: TT, CT, DS, DM, SL, PB, KH, NCC, BC) — dùng thống nhất toàn dự án; tránh tự sáng tạo viết tắt nếu chưa được thống nhất. Xem đầy đủ tại [reference.md](reference.md#bảng-viết-tắt-chuẩn).

## Checklist trước khi commit

- Tên class/file/biến/method: tiếng Việt không dấu hoặc thuật ngữ quen dùng được giữ nguyên, casing theo ngôn ngữ.
- Tên bảng/cột DB: UPPERCASE không dấu, `_` giữa các nhóm có nghĩa; ưu tiên viết tắt nhóm phụ theo bảng chuẩn.
- Tên bảng do dự án tự đặt tối đa **30 ký tự**, gồm cả `_`, tiền tố/hậu tố (hoặc giới hạn ngắn hơn của DB/dự án). Nếu quá dài, bắt buộc viết tắt nhóm phụ trước, nhóm chính sau nếu cần; tên vẫn rõ nghĩa và không trùng. Ví dụ: `CHITIET_VIECLAM_NHANVIEN_PHONGBAN` → `CT_VIECLAM_NV_PB`. Bổ sung viết tắt còn thiếu vào bảng chuẩn trước khi dùng; tên bắt buộc từ framework/hợp đồng tích hợp giữ nguyên.
- UI text (`Display`, validation, placeholder, button, toast): tiếng Việt có dấu, cho phép thuật ngữ quen dùng như “Email”, “file”.
- Thuật ngữ hệ thống dùng nhất quán; tên bắt buộc từ framework/hợp đồng tích hợp giữ chính xác.
- Tên code dài > 30 ký tự đã áp dụng viết tắt theo bảng chuẩn; nhóm phụ trong tên DB được phép viết tắt cả khi tên ngắn.
- Không đổi tên bảng Identity mặc định (`AspNetUsers`, ...).
- Route URL: kebab-case không dấu.
- Comment giải thích logic phức tạp: tiếng Việt có dấu.

## Cập nhật quy ước

1. Sửa file `SKILL.md` hoặc `reference.md` bằng PR.
2. Viết rõ lý do thay đổi trong mô tả PR.
3. Cần ít nhất 1 reviewer duyệt trước khi merge.
4. Sau merge, thông báo cho team (chat/channel nội bộ).

## Góp ý & liên hệ

Mọi góp ý hoặc đề xuất viết tắt mới, sửa quy tắc, vui lòng tạo PR sửa `SKILL.md`/`reference.md` hoặc mở issue trong repository.
