# AEL Research 2.4 – Học tiếng Anh cùng AI

Cấu trúc: `frontend/` (web tĩnh, đưa lên Cloudflare, Output directory = `frontend`) · `backend/Code.gs` (Google Apps Script) · `docs/` · `tests/`.

## Vì sao có bản 2.3
Bản đang chạy có các lỗi: bài giáo viên đăng không lưu lại cho học sinh, giao diện học sinh không đọc dữ liệu từ máy chủ, chấm điểm ở trình duyệt, mã giáo viên và học sinh viết cứng trong mã nguồn, service worker cache-first làm trang không cập nhật. Bản 2.4 thay toàn bộ bằng kiến trúc đã kiểm thử (62 test máy chủ, e2e trình duyệt).

## Triển khai (15 phút)
Xem `docs/DEPLOYMENT.md`. Tóm tắt: (1) tạo Google Sheet MỚI (không dùng lại NCKH2026.xlsx) → Extensions → Apps Script → dán `backend/Code.gs`; (2) Project Settings → Script properties: `TEACHER_KEY`, `GEMINI_KEY` (tuỳ chọn); (3) Deploy → New deployment → Web app (Execute as Me, Anyone) → chép URL `/exec`; (4) dán URL vào `frontend/js/config.js`; (5) push GitHub, Cloudflare tự build.

## Mới trong 2.3
- Thương hiệu AEL Research, `config.js` là nơi duy nhất cần sửa URL.
- `sw.js` kill-switch: tự gỡ service worker cũ và xoá cache của bản trước.
- Link cũ dạng `#/dashboard` tự chuyển sang trang mới.
- Giáo viên chỉnh trọng số đề xuất G/R/P/E (tổng = 1) ngay trên dashboard.
- Nút "Xuất dữ liệu nghiên cứu" tạo bảng `AEL_Students`, `AEL_AssessmentResults`, `AEL_AIRecommendations`, `AEL_AIInteractions`, `AEL_LearningProgress` (không họ tên; nhóm EXP-ADAPTIVE / CTRL-FIXED / CTRL-NORMAL; loại dữ liệu DEMO).
- Mã học sinh: dùng mã nghiên cứu (ví dụ RC-2026-001) hoặc STU-xxx do giáo viên nhập trước bằng `addstu`; học sinh tự đặt PIN lần đầu.

## Đang nâng cấp (không giả lập)
PWA/offline · Cohen kappa · đa ngôn ngữ · khảo sát SUS và lo âu · bài kiểm tra giữa kỳ · hiệu chỉnh trọng số bằng dữ liệu thật.

## Mới trong 2.4
- **Giáo viên AI**: tab riêng trên dashboard giáo viên, tổng hợp tín hiệu giám sát tự học, nhận xét theo quy tắc hoặc Gemini; học sinh có thẻ nhắc nhẹ nhàng (`docs/GIAM_SAT_AI.md`).
- **Chặn dán/kéo thả/sao chép** ở ô viết, ô nghe-chép, ô chat AI Coach; chỉ đếm số lần, không lưu nội dung.
- **Nhật ký nghiên cứu điện tử** (`nhatky.html`): ghi nối tiếp, không sửa/xóa, chuỗi băm SHA-256, GV xác nhận hằng tháng; mẫu Word để in: `docs/Phu-luc-V-Nhat-ky-nghien-cuu.docx`.
- Sửa lỗi hiển thị: khi câu đầu tiên của lượt luyện là điền khuyết/sắp xếp/ghép cặp, trang bị lỗi và không hiện bài.
- Cài đặt từng bước: `docs/HUONG_DAN_CAI_DAT.md`.

## Mới trong 2.4.1
- Nhật ký điện tử (`nhatky.html`) khớp các cột của Phụ lục V: TT | Ngày | Nội dung | Địa điểm | Người thực hiện | Minh chứng | Kết quả | Xác nhận của người hướng dẫn.
- `docs/Phu-luc-V-Nhat-ky-nghien-cuu.docx` và `docs/Phu-luc-VI-Phieu-khai-bao-AI.docx`: biểu mẫu soạn sẵn theo mẫu chính thức, điền sẵn thông tin đã biết; các ô tên, ngày, chữ ký do học sinh/giáo viên tự hoàn thiện.
