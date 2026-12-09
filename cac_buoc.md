# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi tên trường `owner` thành `assignee` trong mã ứng dụng; giữ nguyên kết quả hai báo cáo | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` | Không in gì |
| 2 | Thêm Ánh vào danh sách nhóm | `node src/app.js 2026-12-11` | Có dòng `- Ánh: 0` sau `- An: 1` |
| 3 | Thêm phần `Việc chưa giao:` cuối báo cáo chung, chỉ gồm việc chưa xong và chưa có người phụ trách | `node src/app.js 2026-12-11` | Hai dòng cuối là tiêu đề và `- Cập nhật thư viện · 10/12` |
