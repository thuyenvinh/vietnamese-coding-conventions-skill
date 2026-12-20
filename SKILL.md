---
name: vietnamese-coding-conventions
description: Use this skill when writing, reviewing, or renaming code, database schema, API routes, or UI text for a project that follows Vietnamese naming conventions. Language/stack-agnostic — applies to any backend or frontend stack (.NET, Java, Node.js/TypeScript, PHP, Python, etc). Covers class/file/method/variable names (Vietnamese without diacritics, casing per the language's own convention), database table/column names (UPPERCASE without diacritics), UI text such as labels/buttons/validation/toast messages (Vietnamese with diacritics), route URLs (kebab-case without diacritics), and the standard Vietnamese abbreviation table for long identifiers. Trigger whenever creating or renaming entities/models, DTOs, ViewModels, database tables/columns, controllers/routes, or Vietnamese UI copy, in any programming language.
---

# Quy ước đặt tên tiếng Việt (Vietnamese Coding Conventions)

Bộ quy tắc đặt tên cho code, database và UI text của dự án tiếng Việt. Các quy tắc **không phụ thuộc ngôn ngữ/stack cụ thể** — áp dụng cho .NET, Java, Node.js/TypeScript, PHP, Python, frontend... và mọi AI/LLM hỗ trợ code (Claude, Copilot, ChatGPT, Cursor...). Ví dụ code cụ thể theo từng stack (trong đó .NET chỉ là một trong nhiều ví dụ) nằm ở [reference.md](reference.md#ví-dụ-theo-từng-stack).

## Nguyên tắc vàng

Nội dung tiếng Việt người dùng cuối nhìn thấy → **CÓ DẤU**. Tên tiếng Việt trong code/database → **KHÔNG DẤU**. Thuật ngữ hệ thống và từ đã quen dùng với người Việt được giữ nguyên theo quy tắc dưới đây.

| Thành phần | Ngôn ngữ | Ví dụ |
|---|---|---|
| Class, file, biến, method, namespace | KHÔNG DẤU, PascalCase | `NhanVien`, `LayDanhSach()` |
| Tên bảng, cột database | UPPERCASE KHÔNG DẤU, `_` giữa các nhóm có nghĩa | `NHANVIEN`, `VIECLAM_NHANVIEN`, `VIECLAM_NV` |
| Label, button, validation, toast, placeholder | CÓ DẤU | `"Họ và tên"`, `"Lưu"` |
| Comment giải thích logic phức tạp | CÓ DẤU | `// Kiểm tra mã nhân viên hợp lệ` |
| Route URL | kebab-case KHÔNG DẤU | `api/nhan-vien` |
| Commit message, PR title | CÓ DẤU hoặc tiếng Anh | `feat: thêm chức năng duyệt đơn hàng` |

## Tên hệ thống và thuật ngữ quen dùng

- Giữ nguyên thuật ngữ hệ thống, kỹ thuật hoặc từ tiếng Anh đã quen dùng với người Việt khi phù hợp ngữ cảnh: `User`, `Role`, `Permission`, `Login`, `Logout`, `Email`, `File`, `Upload`, `Download`, `Log`, `Config`, `Token`, `Cache`, `API`, `ID`, `URL`. Không bắt buộc dịch hoặc phiên âm các từ này sang tiếng Việt.
- Giữ từ gốc, nhưng áp dụng casing theo nơi sử dụng: class `User`, `UserRole`, `EmailConfig`; method `Login()`/`login()`; bảng `USER_ROLE`, `EMAIL_CONFIG`; cột `USER_ID`, `EMAIL`; route `api/users`, `api/login`. Các chữ viết tắt chuẩn như `API`, `ID`, `URL` không chịu ngưỡng 30 ký tự hoặc quy tắc chỉ viết tắt nhóm phụ.
- Với tên do dự án tự đặt, có thể kết hợp thuật ngữ quen dùng và tiếng Việt nếu rõ nghĩa: `GuiEmail()`, `UploadFile()`, `FILE_DINHKEM`, `CONFIG_EMAIL`. Một khái niệm dùng một cách gọi nhất quán trong cùng phạm vi; không luân phiên `User`/`NguoiDung` hoặc `Config`/`CauHinh` cho cùng đối tượng.
- Tên nghiệp vụ còn lại tiếp tục dùng tiếng Việt không dấu: `NhanVien`, `VIECLAM_NV`. Không suy rộng quy tắc giữ thuật ngữ thành việc chuyển toàn bộ tên nghiệp vụ sang tiếng Anh. Danh sách ví dụ ở [reference.md](reference.md#thuật-ngữ-giữ-nguyên) là hướng dẫn mở; ưu tiên cách gọi đã được dùng thống nhất trong dự án.
- UI vẫn dùng câu tiếng Việt có dấu, có thể giữ thuật ngữ quen thuộc trong câu: “Email không hợp lệ”, “Upload file thành công”. Tên trong code không bắt buộc là nhãn UI: `Login()` có thể hiển thị “Đăng nhập”.
- Tên do framework, thư viện hoặc hợp đồng tích hợp quy định phải giữ chính xác, kể cả casing, ví dụ `AspNetUsers`, `OAuth`, trường JSON `access_token`; không áp dụng quy tắc đổi tên database lên các tên này.

## Quy tắc đặt tên database theo nhóm có nghĩa

- Tên bảng/cột do dự án tự đặt viết HOA, tiếng Việt không dấu hoặc giữ thuật ngữ quen dùng như trên. Viết liền các tiếng trong cùng một nhóm có nghĩa; dùng `_` để phân cách các nhóm, không tách từng tiếng máy móc.
- Xác định nhóm chính thể hiện nội dung nghiệp vụ và nhóm phụ bổ nghĩa. Mặc định giữ đầy đủ nhóm chính; nhóm phụ có thể viết tắt theo bảng chuẩn nếu vẫn rõ nghĩa, kể cả khi tên chưa vượt 30 ký tự.
- **Tên bảng do dự án tự đặt không vượt 30 ký tự**, tính cả `_` và tiền tố/hậu tố. Đây là giới hạn quy ước của dự án; nếu DB hoặc dự án quy định ngắn hơn thì dùng giới hạn ngắn hơn. Khi vượt giới hạn, bắt buộc rút gọn bằng viết tắt: nhóm phụ trước, chỉ viết tắt nhóm chính nếu vẫn quá dài. Dùng bảng viết tắt chuẩn, giữ `_` giữa các nhóm và bảo đảm không trùng tên/nhầm nghĩa; không cắt chuỗi tùy tiện hoặc ghép toàn chữ cái đầu khó hiểu. Nếu thiếu viết tắt, bổ sung từ đầy đủ, dạng tắt và ý nghĩa vào `reference.md` trước khi dùng; không giữ tên bảng vượt giới hạn.
- Ví dụ tên dài: `CHITIET_VIECLAM_NHANVIEN_PHONGBAN` → `CT_VIECLAM_NV_PB`. Tên ngắn như `VIECLAM_NV` không cần viết tắt thêm. Giới hạn này cũng áp dụng khi tên chứa thuật ngữ quen dùng như `USER` hoặc `CONFIG`; tên bắt buộc của framework/hợp đồng tích hợp vẫn giữ nguyên.
- Ví dụ “Việc làm nhân viên”: `VIECLAM` là nhóm chính, `NHANVIEN` là nhóm phụ → `VIECLAM_NHANVIEN` hoặc `VIECLAM_NV`. Không dùng `VIEC_LAM_NHAN_VIEN` (tách từng tiếng), `VIECLAMNHANVIEN` (mất ranh giới nhóm) hoặc `VL_NV` (viết tắt cả nhóm chính).
- Một nhóm có nghĩa đứng riêng vẫn viết liền: `NHANVIEN`, `VIECLAM`, `HOTEN`, `NGAYSINH`. Tên cột gồm nhiều nhóm áp dụng tương tự: `MA_NHANVIEN` hoặc `MA_NV`, `SOLUONG_TON` hoặc `SL_TON`.
- Chọn dạng đầy đủ hoặc viết tắt cho từng nhóm phụ và dùng nhất quán trong schema, khóa ngoại, câu SQL và mapping ORM. Không suy ra rằng nhóm luôn là phụ: “Nhân viên” là nhóm chính trong bảng `NHANVIEN`, nên không đổi thành `NV`.
- Tên view dùng tiền tố `VW_`, phần tên còn lại theo cùng quy tắc: `VW_VIECLAM_NV`. Bảng hệ thống mặc định của framework vẫn giữ nguyên tên.

## Quy tắc viết tắt cho tên dài trong code

- Chỉ viết tắt khi tên đầy đủ vượt **30 ký tự** hoặc gây khó đọc.
- Chỉ viết tắt **phần bổ nghĩa**, giữ nguyên từ chính: `CTDonHang` ✅ (tắt "Chi tiết", giữ "DonHang") — không phải `ChiTietDH` ❌.
- Viết tắt phải nằm trong **bảng chuẩn** ở [reference.md § Bảng viết tắt chuẩn](reference.md#bảng-viết-tắt-chuẩn) — không tự sáng tạo viết tắt mới khi chưa cập nhật bảng.
- Với tên code, viết tắt giữ PascalCase: `CTDonHang`, không phải `ctDonHang` hay `CT_DonHang`. Tên database áp dụng quy tắc nhóm có nghĩa ở trên.
- Method/biến ưu tiên giữ tên đầy đủ (IDE đã có autocomplete). Entity/DTO được phép viết tắt nhiều hơn vì xuất hiện lặp lại ở nhiều nơi.

Bảng viết tắt đầy đủ và ví dụ so sánh độ dài tên: xem [reference.md](reference.md#bảng-viết-tắt-chuẩn).

## Entity/Model, DTO, ViewModel, Repository/Service, Controller

Mẫu đặt tên chung dưới đây áp dụng cho mọi stack — chỉ khác cơ chế mapping (attribute/annotation/decorator) và quy ước casing method riêng của từng ngôn ngữ (PascalCase cho C#; camelCase cho Java, JavaScript/TypeScript, PHP, Python...). Tên tiếng Việt không dấu vẫn giữ nguyên bất kể casing.

- **Entity/Model** map trực tiếp DB: tên PascalCase tiếng Việt không dấu (`NhanVien`); tên bảng/cột UPPERCASE không dấu khai báo qua cơ chế mapping của framework (`[Table]`/`[Column]` trong .NET, `@Table`/`@Column` trong Java, decorator `@Entity`/`@Column` trong TypeORM...). Nếu cả team thống nhất, class/property có thể trùng UPPERCASE với schema để dễ dò log/SQL — chọn một cách và dùng nhất quán toàn dự án.
- **Database view**: tên view `VW_` + tên UPPERCASE theo nhóm có nghĩa (`VW_VIECLAM_NV`); model tương ứng có hậu tố `View`, chỉ đọc.
- **DTO** (data transfer object / request-response object): hậu tố `Dto`, 4 biến thể chuẩn: `XDto` (trả về đầy đủ), `TaoXDto` (input tạo mới), `CapNhatXDto` (input cập nhật), `TomTatXDto` (tóm tắt cho dropdown/list).
- **ViewModel/Presenter**: hậu tố `ViewModel` (khuyến nghị) — không trộn lẫn với hậu tố `VM` trong cùng dự án.
- **Repository/Service**: interface `I` + tên + hậu tố (`Repository`/`Service`) khi ngôn ngữ hỗ trợ interface; method giữ tên đầy đủ, casing theo convention chuẩn của ngôn ngữ. Tiền tố chuẩn: `Lay`, `Them`, `CapNhat`, `Xoa`, `KiemTra`, `Tinh`, `Tao`, `Duyet`, `HuyBo`, `XuatFile`, `NhapFile`, `GuiEmail`.
- **Controller/Route handler**: tên `TenController` (hoặc tương đương theo framework); route kebab-case không dấu; action/method theo casing chuẩn của ngôn ngữ.
- **Bảng hệ thống mặc định của framework** (auth/identity, ví dụ ASP.NET Core Identity: `AspNetUsers`, `AspNetRoles`...): TUYỆT ĐỐI KHÔNG đổi tên. Chỉ extend bằng property/field riêng.
- **UI/UX** (bất kỳ framework frontend nào — Razor Pages, Blazor, React, Vue, Angular...): label/button/validation/toast/placeholder/tooltip/breadcrumb đều CÓ DẤU. Tên component vẫn KHÔNG DẤU (`NhanVienList.tsx`, `DonHangForm.vue`).

Ví dụ code đầy đủ theo từng stack (.NET, Java, Node.js/TypeScript): xem [reference.md § Ví dụ theo từng stack](reference.md#ví-dụ-theo-từng-stack).

## Checklist trước khi commit

- [ ] Class/file/biến/method: tiếng Việt không dấu hoặc thuật ngữ quen dùng được giữ nguyên, casing theo ngôn ngữ.
- [ ] Tên bảng/cột DB: UPPERCASE không dấu, `_` giữa các nhóm có nghĩa; ưu tiên giữ đầy đủ nhóm chính, viết tắt theo bảng chuẩn.
- [ ] Tên bảng do dự án tự đặt tối đa 30 ký tự (hoặc giới hạn ngắn hơn của DB/dự án), tính cả tiền tố/hậu tố và `_`; tên quá dài đã rút gọn, rõ nghĩa và không trùng tên.
- [ ] UI text (`Display`, validation, placeholder, button, toast): tiếng Việt có dấu, cho phép giữ thuật ngữ quen dùng.
- [ ] Thuật ngữ hệ thống được dùng nhất quán; tên bắt buộc từ framework/hợp đồng tích hợp giữ chính xác.
- [ ] Tên code dài > 30 ký tự đã viết tắt theo bảng chuẩn (không tự chế viết tắt mới); nhóm phụ trong tên DB được phép viết tắt cả khi tên ngắn.
- [ ] Bảng Identity mặc định giữ nguyên tên.
- [ ] Route URL kebab-case không dấu.
- [ ] Comment giải thích logic phức tạp đã viết tiếng Việt có dấu.

## Khi quy ước chưa đủ

Không tự bịa viết tắt hoặc quy tắc mới. Nếu chưa có trong bảng chuẩn hoặc chưa được tài liệu này bao quát, giữ tên đầy đủ/rõ nghĩa và đề xuất bổ sung vào `reference.md` qua PR — nêu rõ lý do trong mô tả PR, cần ít nhất 1 reviewer duyệt trước khi merge, thông báo team sau khi merge.
