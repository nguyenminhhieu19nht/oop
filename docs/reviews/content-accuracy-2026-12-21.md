# Rà soát độ chính xác nội dung OOP Study

- **Ngày:** 2026-12-21
- **Phạm vi:** Nội dung hiển thị bởi `site/index.html` và `site/app.js`: 10 nhóm chủ đề, 10 bản ghi bài học (mỗi nhóm một bài), 7 mục thư viện thuật ngữ, 9 câu trắc nghiệm sau chỉnh sửa, 3 đề bài/rubric, trang luyện tập và các tuyên bố về kỳ thi. `app.js` ở gốc được đồng bộ với `site/app.js`.
- **Tiêu chuẩn:** Mỗi quy tắc Java được đối chiếu với JLS hoặc API Java SE chính thức. Mỗi khẳng định riêng của môn học cần nguồn môn học sở hữu; metadata của PDF không được coi là bằng chứng nội dung.
- **Kết luận:** Không tìm thấy lỗi kiến thức cốt lõi trong phần lớn ví dụ Java đã rà. Đã sửa các điểm sai/mơ hồ có thể xử lý bằng bằng chứng kỹ thuật. Không thể kết luận các chủ đề hoặc cấu trúc kỳ thi phản ánh đề cương TDTU vì các PDF hiện chỉ được kiểm kê, chưa rà nội dung và nguồn sở hữu.

## Thay đổi đã thực hiện

1. Sửa câu hỏi `Student` để nêu rõ constructor có tham số và truyền đúng đối số; bản cũ gọi constructor rỗng dù ví dụ lớp `Student` chỉ khai báo constructor hai tham số.
2. Làm rõ quy tắc override/overload; overload không thể chỉ khác kiểu trả về.
3. Sửa ví dụ lớp lồng để câu lệnh tạo đối tượng nằm trong `main`, thay vì đứng ngoài thân lớp như một khai báo biến top-level không hợp lệ.
4. Thêm câu trắc nghiệm mẫu cho mảng và interface; bộ hiện có 9 câu, phủ c1–c7 nhưng không có câu cho c8–c10.
5. Cụ thể hóa kiểu trường, tham số, thứ tự in và điều kiện lỗi trong các bài tập Student/Wallet; bổ sung hành vi mong đợi cho bài đa hình.
6. Gỡ nhãn giữa kỳ/cuối kỳ khỏi từng chương khi chưa có bằng chứng. Đổi nhóm thành “Nhóm học tập tạm thời · phạm vi thi chưa xác minh”; bỏ bộ lọc kỳ có thể gây ấn tượng rằng phạm vi đã được xác nhận.
7. Nêu rõ trang thi thử có giờ chỉ chạy năm câu trắc nghiệm mẫu trong 25 phút, không có phần code tay và không đại diện blueprint chính thức. Phạm vi giữa kỳ cũng được ghi là chưa xác minh.
8. Đổi “ý nhỏ” thành một bài mẫu hiển thị cho mỗi chủ đề, đổi hoàn thành “chương” thành đã đọc bài mẫu, và đổi đường dẫn fallback thành thông báo bài đang biên soạn.
9. Cập nhật mô tả “ôn câu đã sai” để nói rõ cần có câu sai trước khi dùng.

## Những nội dung Java đã đối chiếu

- **Lớp, đối tượng, constructor (c1):** Constructor được gọi lúc tạo đối tượng; constructor mặc định chỉ được sinh khi lớp không khai báo constructor nào. Hai đối tượng tạo riêng có trạng thái instance riêng. Ví dụ khai báo biến là mảnh code cần đặt trong phương thức/initializer.
- **Phương thức (c2):** Kiểu trả về đứng trước tên phương thức; ví dụ tính phí trả 6000 khi `hours == 3` với số học `int` không tràn.
- **Đóng gói (c3):** `private` giới hạn truy cập theo quy tắc truy cập Java; ví dụ dùng phương thức kiểm tra trước khi sửa trạng thái. Cách diễn đạt cho người mới là giản lược, không mô tả đầy đủ quy tắc nestmate.
- **Mảng (c4):** Chỉ số bắt đầu từ 0, `length` là số phần tử, chỉ số cuối là `length - 1`; truy cập quá giới hạn ném `ArrayIndexOutOfBoundsException`; ép `total` sang `double` trước phép chia giữ phần thập phân.
- **Kế thừa/ghi đè/đa hình (c5):** Ví dụ instance method override có chữ ký phù hợp; lời gọi qua tham chiếu kiểu cha dùng implementation theo đối tượng thực tế. Quy tắc override gồm tương thích chữ ký/kiểu trả về/quyền truy cập.
- **Interface (c6):** Lớp cụ thể phải cài đặt các phương thức trừu tượng còn thiếu hoặc tự khai báo `abstract`.
- **Ngoại lệ/tệp (c7):** `IOException` là checked exception; `try-with-resources` đóng đối tượng resource phù hợp `AutoCloseable`. `Path.of` yêu cầu Java 11 trở lên. `readLine()` có thể trả `null` ở cuối tệp, và in giá trị đó là hợp lệ.
- **ArrayList/generics (c8):** Generic giúp kiểm tra kiểu lúc biên dịch trong sử dụng có kiểm kiểu thông thường; `null` vẫn được phép trong `ArrayList`.
- **Lớp lồng (c9):** Static nested class không cần instance bao ngoài; inner class không static cần instance bao ngoài theo cú pháp tạo tương ứng.
- **Dò code (c10):** Vòng lặp `i = 1..3` cộng và in lần lượt `1 3 6`; giá trị cuối của `total` là `6`.
- **Câu hỏi:** Các đáp án đã rà đều có một đáp án dự kiến duy nhất sau khi sửa điều kiện constructor c1-02. Câu mới c4-01 và c6-01 lần lượt có đáp án `values[2]` và “cài đặt hoặc khai báo abstract”.
- **Rubric:** Sau sửa, các điều kiện đầu vào và kết quả cần quan sát ở ba bài tập được nêu đủ cụ thể để người học tự rà.

## Nguồn sơ cấp đã mở

- [Java Language Specification, Java SE 21, Chapter 8: Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html): constructor mặc định §8.8.9; override §8.4.8.1 và §8.4.8.3; overload §8.4.9; static nested class §8.1.1.4.
- [JLS Chapter 10: Arrays](https://docs.oracle.com/javase/specs/jls/se21/html/jls-10.html): độ dài, chỉ số và truy cập phần tử mảng.
- [JLS §6.6: Access Control](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6): truy cập thành viên.
- [JLS §14.4: Local Variable Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.4): ngữ cảnh khai báo biến cục bộ.
- [JLS §14.20.3: try-with-resources](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.3) và [JLS §11.2: Compile-Time Checking of Exceptions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html#jls-11.2).
- [Java SE 21 `ArrayList`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html): danh sách cho phép cả `null`.
- [Java SE 21 `Files.newBufferedReader`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html#newBufferedReader(java.nio.file.Path)): API đọc tệp và ngoại lệ.
- [Java SE 21 `AutoCloseable`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/AutoCloseable.html): hợp đồng đóng resource.
- [JLS §15.12.4.4: Locate Method to Invoke](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.4.4): chọn implementation khi gọi phương thức instance.

## Còn thiếu chứng cứ

- Chưa xác minh thứ tự chương, phân chia giữa kỳ/cuối kỳ, hình thức giữa kỳ, thời lượng thi và tỷ trọng ngoài thông tin cuối kỳ do người học cung cấp.
- Chưa có đối chiếu từng khẳng định Java với bài giảng TDTU; phần Java hiện chỉ được xác nhận theo JLS/API Java SE 21.
- 53 PDF trong `content/sources.json` có trạng thái `inventory-only`; danh mục không có trích dẫn trang/đoạn hoặc quan hệ giữa nguồn và claim. Một PDF scan không có lớp chữ đọc được. Không dùng các tệp ôn tập bên thứ ba để kết luận blueprint thi.
- Bộ câu hỏi có 9 câu nhưng chưa phủ c8–c10; ba bài code cũng chưa phủ phần lớn chủ đề. Đây là bộ mẫu, không phải ngân hàng ôn thi đầy đủ.
- Chương c4 có chủ đề cả mảng và chuỗi nhưng bài mẫu hiện chỉ dạy mảng; các bài mẫu cũng không đủ thay thế nội dung đầy đủ của 3–5 ý nhỏ từng được khai báo trước đây.

## Ghi chú kiểm tra bản public

`site/app.js` được chép từ `app.js` sau thay đổi. Đã chạy `node --check` trên cả hai tệp, kiểm tra có 9 bản ghi câu hỏi và mọi chỉ số đáp án nằm trong dải 0–3, và xác nhận SHA-256 hai tệp trùng nhau. `git diff --check` không còn lỗi khoảng trắng. Chưa chạy test hoặc kiểm tra trình duyệt trong đợt này.
