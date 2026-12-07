# Hướng dẫn cài đặt AEL Research 2.4 (khoảng 20 phút)

Chuẩn bị: tài khoản Google, tài khoản GitHub, tài khoản Cloudflare (đã có), khóa Gemini (tùy chọn, lấy ở aistudio.google.com).

## Bước 1. Tạo Google Sheet mới
1. Vào Google Drive → Mới → Google Trang tính → đặt tên `AEL2026`. Không dùng lại file NCKH2026 cũ (trùng tên tab `Students`).
2. File → Nhập → Tải lên → chọn `docs/AEL2026_Sheet.xlsx` → "Thay thế bảng tính". Giữ nguyên tên các tab.

## Bước 2. Dán máy chủ (Apps Script)
1. Trong Sheet: Tiện ích mở rộng → Apps Script. Xóa mã mặc định, dán toàn bộ `backend/Code.gs`, bấm Lưu.
2. Biểu tượng bánh răng (Cài đặt dự án) → Thuộc tính tập lệnh → Thêm:
   - `TEACHER_KEY` = mã giáo viên (tự đặt, dài, không chia sẻ cho học sinh)
   - `DIARY_KEY` = mã nhật ký (chỉ đưa cho 2 học sinh nghiên cứu; khác TEACHER_KEY)
   - `GEMINI_KEY` = khóa Gemini (thiếu thì AI Coach và nhận xét AI báo chưa cấu hình, phần còn lại vẫn chạy)
   - `MODEL` = gemini-2.0-flash (tùy chọn)
3. Triển khai → Tùy chọn triển khai mới → loại "Ứng dụng web"; Thực thi dưới tên: Tôi; Quyền truy cập: Bất kỳ ai → Triển khai → cấp quyền → sao chép URL kết thúc bằng `/exec`.
4. Mỗi lần sửa Code.gs sau này: Triển khai → Quản lý bản triển khai → biểu tượng bút → Phiên bản mới.

## Bước 3. Cấu hình giao diện và đưa lên GitHub
1. Mở `frontend/js/config.js`, thay `PASTE_APPS_SCRIPT_WEB_APP_URL` bằng URL `/exec`.
2. Đẩy toàn bộ thư mục `frontend` (và `backend`, `docs`) lên repo GitHub (thay nội dung cũ).
3. Cloudflare: dự án Workers/Pages đang nối GitHub sẽ tự build lại. Cài đặt: Output directory = `frontend`, không có build command.
4. Mở trang một lần trên điện thoại và máy tính; `sw.js` mới sẽ tự gỡ bản cũ. Nếu vẫn thấy giao diện cũ: Ctrl+F5.

## Bước 4. Nhập danh sách và học liệu
1. Mở `/teacher.html` → nhập TEACHER_KEY → tab "Cấu hình & dữ liệu" → ô nhập học sinh: mỗi dòng `mã,lớp,nhóm` (nhóm TN1, TN2 hoặc DC). Dùng cột "Dòng nhập addstu" của tab ConsentTracker trong Sheet.
2. Tab "Học liệu": tải bài học/bài tập Word/PDF theo file mẫu trong `frontend/mau/`.
3. Học sinh vào `login.html`, nhập mã + lớp + tự đặt PIN lần đầu.

## Bước 5. Kiểm tra trước khi cho học sinh dùng (bắt buộc)
- Đăng nhập 1 học sinh mỗi nhóm; làm bài xếp Level; vào trang học: bài giáo viên đăng hiện đúng Level.
- Thử dán vào ô viết: phải bị chặn, hiện thông báo.
- Tab "Giáo viên AI" hiện học sinh vừa thử.
- Trang `nhatky.html`: nhập DIARY_KEY, ghi thử một mục, xem chuỗi băm ✔; xóa dữ liệu thử bằng cách bắt đầu nhật ký thật ở Sheet mới hoặc ghi mục đính chính (không xóa được mục đã ghi).
  Lưu ý: không dùng mục nhật ký thử trong hồ sơ thật; hãy tạo Sheet nhật ký mới cho đợt chính thức hoặc ghi rõ "mục thử" trong nội dung.
- Dữ liệu minh họa: chạy `seedDemo()` trong Apps Script; xóa bằng `clearDemo()`.

## Xử lý sự cố nhanh
- "Chưa cấu hình địa chỉ máy chủ": `config.js` chưa dán URL.
- Trang trả HTML thay vì dữ liệu: chưa chọn "Bất kỳ ai" hoặc chưa triển khai phiên bản mới.
- "Sai mã nhật ký": DIARY_KEY chưa đặt hoặc nhập sai.
