# VCS Checklist Must-Do — 10 bước chuẩn bị mở quán F&B

Trang web tĩnh, một file duy nhất (`index.html`), dùng làm bảng kiểm tương tác cho học viên VCS trước khi mở quán F&B. Không cần build step, không cần server — mở thẳng bằng trình duyệt hoặc deploy tĩnh.

## Nội dung

- 10 bước rà nền móng theo tinh thần VCS: concept, khảo sát thị trường, tài chính, thiết kế không gian, menu, vận hành, nhân sự, pháp lý, khai trương, cải tiến sau mở bán.
- Theo dõi tiến độ, ghi chú theo từng bước, lưu trạng thái vào `localStorage` của trình duyệt.
- Liên kết tới các khóa học và tài nguyên của Học viện Concepts (VCS).

## Deploy lên Cloudflare Pages qua GitHub

1. Tạo repo GitHub mới, đẩy toàn bộ nội dung thư mục này lên (đã đổi tên file thành `index.html` để Cloudflare Pages tự nhận làm trang gốc).
2. Trên Cloudflare Pages: **Create a project → Connect to Git** → chọn repo vừa tạo.
3. Build settings: để trống (không cần build command, không cần framework preset) — vì đây là HTML tĩnh, thư mục output là `/`.
4. Deploy. Cloudflare sẽ tự động serve `index.html` làm trang chủ.

## Cấu trúc thư mục bàn giao

```
index.html      # Trang chính (đổi tên từ 2_vcs_checklist_10_buoc_mo_quan_fnb_VCS_LOCKED_NO_SOURCE.html)
README.md       # Tài liệu này
.gitignore      # Loại trừ file hệ thống/tạm không cần đưa lên Git
```
