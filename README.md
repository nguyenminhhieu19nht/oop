# OOP Study · TDTU

Web học và ôn môn Lập trình hướng đối tượng bằng Java. Giao diện ưu tiên người mới, bài học ngắn, luyện câu hỏi, rubric code tay và báo cáo tiến độ.

## Trạng thái đầu vào

- Nguồn đã tải: PDF riêng trong `Lý thuyết/` (chưa công khai trong web; xem danh mục đã làm sạch ở `content/sources.json`).
- Giữa kỳ: hình thức và phạm vi chưa xác minh theo nguồn môn học.
- Cuối kỳ: 30% trắc nghiệm trên máy tính + 70% code tay trên giấy, thi tập trung (thông tin người học cung cấp).
- Phân chương và ranh giới giữa kỳ/cuối kỳ đang chờ đối chiếu đề cương chính thức. Nội dung có nhãn “mẫu/chưa đối chiếu” chưa phải ngân hàng đề đã thẩm định.

## Chạy local và GitHub Pages

Đây là website tĩnh, không cần build. Dùng một static server local để chạy, ví dụ `python -m http.server 8000 --directory site`, rồi mở `http://localhost:8000`. Workflow Pages chỉ xuất bản `site/`; PDF riêng và công cụ kiểm kê ở ngoài thư mục public.

Tiến độ và sự kiện học được lưu mặc định trong `localStorage` theo namespace `oop-study.v1` trên trình duyệt hiện tại. Không có đăng nhập, Firebase hay gửi sự kiện ra ngoài. GitHub Pages không có backend nên không thể tổng hợp lượt truy cập hoặc tiến độ giữa nhiều người học; mỗi thiết bị chỉ xem được dữ liệu của chính nó. Có thể xuất JSON hoặc xóa dữ liệu trong Cài đặt.

## Nội dung và nguồn

Chạy `python tools/inventory_sources.py` để cập nhật tên tệp, số trang, SHA-256 và metadata tối thiểu. Không đưa PDF nguồn, đường dẫn máy cá nhân, tên người tải hay nội dung nguyên văn lên Pages. Trước khi nhập câu hỏi cần: kiểm tra quyền/credit; trích câu với trang; xác định trùng và biến thể; tự giải độc lập; rà đáp án; viết lời giải dễ hiểu; gắn ID, mức độ, phạm vi và trạng thái kiểm chứng.

## Compiler

Giữa kỳ có thi code trên máy, nên compiler hữu ích cho luyện tập. Chưa tích hợp trình chạy mã trong bản khung: dịch vụ chạy mã ngoài cần đánh giá bảo mật, giới hạn tài nguyên và quyền riêng tư; compiler native không chạy trực tiếp trong GitHub Pages. Phần cuối kỳ code tay ưu tiên viết và dò code trên giấy. Không gửi mã sinh viên đến API compiler công cộng.

## Kiểm chứng nội dung

Đợt rà soát ngày 2026-12-21 đã kiểm tra các bài mẫu, thư viện thuật ngữ, 9 câu trắc nghiệm, 3 đề bài/rubric và lời giới thiệu phạm vi thi. Kết quả, thay đổi và nguồn Java chính thức được ghi trong [`docs/reviews/content-accuracy-2026-12-21.md`](docs/reviews/content-accuracy-2026-12-21.md). Nội dung Java đã được rà theo đặc tả/ngữ nghĩa ngôn ngữ và API JDK; điều này không xác nhận rằng nội dung nằm trong đề cương hay đề thi TDTU.

Danh mục nguồn kiểm kê 53 PDF; kiểm kê tên, hash và số trang không có nghĩa là đã đọc hay thẩm định nội dung. PDF `Lý thuyết/Elib/503005.pdf` là scan không có lớp chữ máy đọc được. Không dùng tên file tài liệu ôn tập bên thứ ba làm bằng chứng về phạm vi thi. Phân chương, ranh giới kỳ, thời lượng và blueprint đề vẫn cần nguồn chính thức của môn học.

## Quản lý skills

`skill-router` chọn bộ skill tối thiểu theo giai đoạn; `superpowers` điều phối tiến trình. UI dùng `apple-hig` cho nguyên tắc trải nghiệm và `ui-ux-pro-max` cho hệ thống UI web. Xem `AGENTS.md` để tiếp tục đúng ranh giới nội dung và quyền riêng tư.
