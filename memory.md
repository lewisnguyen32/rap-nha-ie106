# Bàn giao frontend Rạp Nhà

## Trạng thái hiện tại

- Nhận diện Rạp Nhà dùng biểu tượng mái nhà nối với nút phát. Đầu trang và chân trang dùng logo đầy đủ từ `dist/assets/logo.svg`. Favicon và màn hình chờ dùng biểu tượng từ `dist/assets/icon.svg`.
- Trang **404** dùng cùng nền tối với màn hình **Đang tải**. Logo đầy đủ, số lỗi và nút **Về trang chủ** nằm ở giữa vùng nội dung.
- Trang chủ có sáu hàng phim, gồm **Top 10 phim gần đây**, **Phim chiếu rạp**, **Phim Việt Nam**, **Phim Hàn Quốc**, **Rạp Nhà tuyển chọn** và **Điểm cao từ nhà phát hành**. Top 10 xếp theo thời điểm phát hành, lấy năm khi thiếu ngày. Nút **Xem tất cả** giữ thứ hạng khi mở danh mục.
- `bindShelf` trong `dist/app.js` điều khiển các hàng phim. Hai nút mũi tên tròn, viền mảnh nằm ở mép trái và phải, căn giữa theo chiều cao poster. Mỗi lần bấm cuộn vòng hai ô. Hàng phim cũng hỗ trợ vuốt và tôn trọng tùy chọn giảm chuyển động. Banner lớn dùng điều khiển riêng và chuyển từng phim.
- Các slide banner dùng chung chiều cao từng hàng để vị trí nút và mục Top 10 ổn định khi đổi phim. Tiêu đề chỉ giảm cỡ chữ khi vượt hai dòng, tối đa 20%. Mô tả trên banner hiển thị tối đa ba dòng.
- Nhãn phim nổi bật hiển thị bằng chữ, tiêu đề hàng phim dùng chữ thuần. Thẻ Top 10 đặt số hạng cạnh tên phim. Poster ở trang chủ bỏ viền mặc định. Thẻ vẫn có viền focus khi dùng bàn phím và poster sáng nhẹ khi rê chuột.
- Trên desktop, giữ chuột trên thẻ phim hoặc dùng Tab để mở ô xem nhanh cạnh poster. Ô dùng mô tả và thông tin của phim từ danh mục, tự đổi phía theo khoảng trống và đóng bằng Escape.
- Tất cả 23 tựa dùng trình phát mô phỏng bằng ảnh tĩnh với phát, tạm dừng, tua, toàn màn hình, âm lượng mô phỏng và lưu tiến độ. Trailer dùng YouTube. **Khi Cuộc Đời Cho Bạn Quả Quýt** có bốn phần, mỗi phần bốn tập, giữ đường dẫn và số tập liên tục từ 1 đến 16.
- Hai nút tua trên thanh điều khiển và phím **← / →** tua lùi hoặc tới 10 giây khi đang phát hoặc tạm dừng. Trình phát hiện số giây đã tua trên khung hình và lưu vị trí mới.
- Menu cài đặt trình phát có phụ đề tiếng Việt/tiếng Anh, chất lượng và thuyết minh. Lựa chọn được lưu trong trình duyệt.
- 60 ảnh của trình phát nằm trong `dist/assets/films/player/` và có kích thước 1920 × 1080. Banner Thám Tử Kiên dùng lại ảnh không chữ trong thư mục này. Các thẻ tập dùng ảnh thu nhỏ riêng.
- Trang giới thiệu phim bộ đặt danh sách tập ngay sau thông tin phim. Nút **Trailer** nằm cạnh nút xem.
- Đầu trang dùng một nút **VI | EN** nhỏ, bo góc. Bấm bất kỳ vị trí nào trên nút để đổi ngôn ngữ và trượt nền đỏ trầm sang nhãn đang dùng. Lựa chọn đồng bộ với trang Cài đặt. Nút **Lên đầu trang** (Back to Top) xuất hiện ở góc dưới phải khi cuộn quá 300px.
- Menu **Thể loại** mở sau khi giữ chuột trên mục điều hướng 300 ms. Mũi tên nhích xuống khi rê chuột và xoay lên khi menu mở. Bấm nút hoặc dùng bàn phím để mở ngay. Danh sách trượt nhẹ lúc mở, nhanh hơn menu avatar.
- Menu avatar co theo nội dung và mở bằng nút sau khi đăng nhập. Mũi tên đổi đỏ và nhích nhẹ khi rê chuột, xoay lên khi mở và xoay xuống khi đóng. Danh sách trượt nhẹ lúc mở và đóng ngay khi bấm lại, bấm ra ngoài hoặc nhấn Escape. Nút **Đăng xuất** có nền đỏ trầm khi rê chuột hoặc chọn bằng bàn phím.
- Liên kết **Xem tất cả** nằm ở đầu mỗi hàng phim và sáng nhẹ khi rê chuột. Danh mục hỗ trợ đồng bộ 5 thẻ tag điều kiện lọc (`Loại phim`, `Thể loại`, `Năm`, `Quốc gia`, `Điểm đánh giá`) kèm nút **Xóa tất cả bộ lọc**, khóa tự động ô `Quốc gia` ở danh mục cố định (`Phim Việt Nam`, `Phim Hàn Quốc`), và giữ các phim chưa có điểm ở cuối khi sắp xếp theo **Điểm từ nhà phát hành**.
- Trang giới thiệu phim chia hai cột trên desktop, với poster và thông tin bên trái, trailer và thông tin nhanh bên phải. Phim bộ in đậm tổng số tập và ghi số phần ở dòng thông tin. Nút **Xem tiếp** cần tiến độ xem dở, còn **Xem ngay** mở phim hoặc tập đầu. Hai danh sách tập hiện tổng số tập và nhãn **Tập x**. Trang xem đặt nhãn tập ngay dưới khung phát. Cả hai trang có khu vực **Đánh giá & Bình luận** và hàng **Phim cùng thể loại**.
- Cụm xác thực có liên kết **`← Về trang chủ`** ở đầu thẻ, checkbox **Ghi nhớ mật khẩu** cạnh **Quên mật khẩu?** ở Đăng nhập (đã gỡ các nút **Dùng tài khoản mẫu**, **Dùng email mẫu** và ghi chú **Mã OTP dùng thử**), checkbox bắt buộc đồng ý **Điều khoản sử dụng** ở Đăng ký, và **6 ô vuông nhập OTP tách biệt** (tự nhảy ô, Backspace lùi ô, hỗ trợ paste 6 số) tại `#/xac-nhan-otp` (và `#/otp`, `#/quen-mat-khau/xac-nhan`).
- Trang **Cài đặt** gồm 4 khối: **Ngôn ngữ & Giao diện**, **Trình phát** (tự động phát, chất lượng mặc định, phụ đề mặc định), **Thông báo** và **Đổi mật khẩu** (3 trường). Trang **Lịch sử xem** hiển thị tổng số lượng phim đã xem đồng bộ với trang **Theo dõi**.
- Bổ sung trang **Hướng dẫn sử dụng** (`#/huong-dan`) gắn ở chân trang và biểu mẫu **Gửi phản hồi & báo lỗi nhanh** kèm hộp thoại xác nhận cùng nhãn **Địa chỉ liên hệ** tại trang **Liên hệ** (`#/gioi-thieu/lien-he`). Các nhãn "minh họa" và "Chất lượng mẫu / Thuyết minh mẫu" đã được chuẩn hóa tự nhiên cho cả VI và EN.
- Tài khoản mẫu **Minh Quân** dùng email `minhquan@example.com`, mật khẩu mặc định `rapnha123` (đổi được trong Cài đặt hoặc Quên mật khẩu), OTP xác nhận là `123456`. Các khóa lưu trữ tài khoản mẫu trước đây được dùng lại để giữ dữ liệu đã lưu.

- Khi đổi **VI | EN**, đầu trang giữ nguyên vị trí ô điều hướng, gạch đỏ khớp với nhãn đang dùng và trang giữ vị trí cuộn.
- Bốn trang tài khoản dùng cùng vị trí menu bên trái trên desktop. **Lịch sử xem** và **Theo dõi** đặt số đếm in đậm và bộ lọc hoặc ô sắp xếp cạnh tiêu đề. Nút **Xem tiếp** có nền đỏ trầm và chuyển màu nhẹ khi rê chuột. Thùng rác nằm ngoài mép phải thẻ, hiện dần khi rê chuột qua hàng hoặc điều hướng bằng bàn phím. Gợi ý tìm kiếm có vạch đỏ khi chọn bằng phím và bộ lọc lịch sử có dấu tích.
- Khi khách bấm **Theo dõi**, hộp thoại trên trang phim có nút **Đăng nhập ngay** và **Để sau**. Đăng nhập thành công đưa người dùng về phim và lưu phim. Phần **Đánh giá & Bình luận** cho khách đọc, lọc theo số sao và sắp xếp theo thời gian. Đăng nhập từ phần này sẽ quay về đúng phim hoặc tập. Người đã đăng nhập dùng tên hồ sơ và phải chọn sao trước khi gửi. **Phim cùng thể loại** dùng hàng cuộn với mũi tên khi có thẻ khuất.
- Trên desktop, mép phải thẻ **Lịch sử xem** thẳng hàng với nút **Đã xem xong**. Thanh tiến độ có thể dài tới 390 px. Nút **Xóa khỏi lịch sử** nằm ngoài thẻ.
- FAQ cho phép mở nhiều câu cùng lúc và giữ trạng thái khi đổi ngôn ngữ. **Hướng dẫn sử dụng** có ảnh bìa và sáu mục theo tác vụ. **Điều khoản sử dụng** gồm bốn nhóm nội dung cho bản demo.

## Ghi chú còn mở

- Banner đang chuyển thủ công. Tự động chuyển là một phương án cần đánh giá thêm.
- Có thể bổ sung hiệu ứng mở và thu câu trả lời trong mục Câu hỏi thường gặp.
- Nếu chỉnh hàng phim, kiểm tra cả hai chiều qua điểm nối cuối–đầu, kiểm tra hai ô mỗi lượt bấm và thao tác vuốt trên màn hình hẹp.
