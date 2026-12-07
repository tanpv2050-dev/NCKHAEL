# Triển khai AEL Research 2.3
1. Google Drive → tạo Google Sheet mới tên "AEL2026". Không dùng workbook cũ vì trùng tên sheet `Students`.
2. Extensions → Apps Script → xoá mã mặc định → dán toàn bộ `backend/Code.gs` → Save.
3. Project Settings → Script properties → thêm `TEACHER_KEY` (mã giáo viên, tự đặt, đủ dài), `GEMINI_KEY` (khoá Gemini, tuỳ chọn; thiếu thì AI Coach báo chưa cấu hình). Tuỳ chọn: `MODEL`, `MIN_SECS_PER_ITEM`.
4. Deploy → New deployment → Web app → Execute as: Me; Who has access: Anyone → Authorize → chép URL kết thúc `/exec`. Mỗi lần sửa Code.gs phải chọn "New deployment" hoặc "Manage deployments → Edit → New version".
5. Mở `frontend/js/config.js`, thay `PASTE_APPS_SCRIPT_WEB_APP_URL` bằng URL vừa chép.
6. Đẩy lên GitHub. Cloudflare (Workers/Pages): Output directory = `frontend`. Không cần build command.
7. Mở `/teacher.html`, nhập TEACHER_KEY → tab "Cấu hình & dữ liệu" → nhập danh sách học sinh (`addstu`: mã,lớp,nhóm mỗi dòng) → "Học liệu" tải bài Word/PDF theo file mẫu trong `frontend/mau/`.
8. Thử bằng một học sinh: `login.html` → làm bài xếp Level → vào Trang học: bài vừa đăng hiện theo Level.
Trình duyệt cũ còn bản cũ: mở site một lần, `sw.js` sẽ tự gỡ cache; nếu vẫn thấy giao diện cũ, nhấn Ctrl+F5.
Xem dữ liệu demo: chạy `seedDemo()` trong trình soạn Apps Script; xoá bằng `clearDemo()`.
