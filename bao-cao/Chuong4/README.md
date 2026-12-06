# Chương 4. Tương tác giao diện

Rạp Nhà là website đồ án mô phỏng trải nghiệm khám phá và xem phim trực tuyến của học phần IE106. Chương 3 giới thiệu giao diện từng trang. Chương 4 trình bày các thao tác tìm phim, bắt đầu xem và quản lý danh sách cá nhân, cùng phản hồi của website ở từng bước.

Nhóm dựng website bằng HTML, CSS và JavaScript. Các hình Figma cho thấy người dùng bấm ở đâu và màn hình thay đổi thế nào sau đó. Nhóm dùng hiệu ứng chuyển cảnh trên Figma làm tham chiếu.

## 4.1. Các luồng tương tác chính

Nhóm minh họa năm luồng sử dụng website.

- **Khách truy cập** có thể duyệt phim trên trang chủ, tìm theo tên, đọc thông tin và dùng trình phát mô phỏng.
- **Xác thực tài khoản** gồm đăng nhập, đăng ký, xác nhận OTP và đặt lại mật khẩu.
- **Thành viên** dùng menu tài khoản để mở các trang cá nhân hoặc đăng xuất.
- **Chọn và xem phim** bắt đầu ở trang giới thiệu. Từ đây, người dùng có thể mở trailer, chọn tập hoặc bắt đầu xem. Thành viên có thể theo dõi phim và gửi đánh giá.
- **Quản lý tài khoản** gồm sửa tên hiển thị, xem lại tiến độ, bỏ theo dõi phim và đổi cài đặt.

![Năm điểm bắt đầu và màn hình mở đầu của luồng khách truy cập](anh/01-tong-quan-5-luong.png)

*Hình 4.1. Năm điểm bắt đầu và màn hình mở đầu của luồng khách truy cập (Figma).*

Ngoài trang chủ dành cho khách, bốn luồng còn lại bắt đầu lần lượt từ biểu mẫu **Đăng nhập**, trang chủ của thành viên, trang giới thiệu phim và **Trang cá nhân**.

![Màn hình khởi đầu của bốn luồng xác thực, thành viên, chọn và xem phim, quản lý tài khoản](anh/02-bon-luong-chinh-flow2-den-flow5.png)

*Hình 4.2. Màn hình khởi đầu của bốn luồng xác thực, thành viên, chọn và xem phim, quản lý tài khoản (Figma).*

## 4.2. Điều hướng từ đầu trang

Bấm logo **Rạp Nhà** hoặc mục **Trang chủ** để về trang chủ. Hai mục **Phim lẻ** và **Phim bộ** mở danh mục tương ứng. Bấm **Thể loại** để mở danh sách ngay. Danh sách cũng mở khi người dùng dừng con trỏ trên mục này một lát. Khoảng chờ ngắn giúp danh sách không bật lên khi con trỏ chỉ lướt qua. Chọn một thể loại để xem các phim thuộc nhóm đó.

Sau khi đăng nhập, người dùng bấm nút tài khoản để mở menu có các mục **Trang cá nhân**, **Lịch sử xem**, **Theo dõi** và **Cài đặt**. Chọn **Đăng xuất** để trở về trạng thái khách. Ô tìm kiếm cũng nằm trên thanh đầu trang. Mục 4.5 mô tả cách tìm và chọn phim từ ô này.

Trong Hình 4.3, ảnh trên cho thấy danh sách mở dưới mục **Thể loại**. Ở ảnh dưới, gợi ý xuất hiện ngay dưới ô tìm kiếm sau khi nhập **Hai Phượng**.

![Vị trí của menu Thể loại ở ảnh trên và danh sách gợi ý tìm kiếm ở ảnh dưới](anh/03-dau-trang-the-loai-va-tim-kiem.png)

*Hình 4.3. Vị trí của menu Thể loại ở ảnh trên và danh sách gợi ý tìm kiếm ở ảnh dưới (Figma).*

![Danh sách Thể loại, gợi ý tìm kiếm và menu tài khoản](anh/04-ba-lop-phu-dau-trang-o1-o2-o3.png)

*Hình 4.4. Danh sách Thể loại, gợi ý tìm kiếm và menu tài khoản (Figma).*

Bấm bất kỳ chỗ nào trên nút **VI | EN** để đổi ngôn ngữ. Nhãn **VI** hoặc **EN** được tô nền để báo ngôn ngữ đang dùng. Website cũng hiện thông báo xác nhận. Trang giữ nguyên vị trí cuộn để người dùng có thể đọc tiếp. Ngôn ngữ vừa chọn cũng được cập nhật trong **Cài đặt**.

![Nút đổi ngôn ngữ hai chiều ở bên trái và thông báo xác nhận tương ứng ở bên phải](anh/05-chuyen-ngu-ic5-va-ic9.png)

*Hình 4.5. Nút đổi ngôn ngữ hai chiều ở bên trái và thông báo xác nhận tương ứng ở bên phải (Figma).*

## 4.3. Đăng nhập, đăng ký và khôi phục tài khoản

### 4.3.1. Nhập thông tin và xử lý lỗi biểu mẫu

Người dùng nhập email và mật khẩu, rồi có thể bấm biểu tượng con mắt để xem lại mật khẩu. Nếu thông tin chưa đúng, biểu mẫu báo lỗi để người dùng sửa. Sau khi đăng nhập thành công, website mở trang chủ hoặc trang người dùng định truy cập.

Ở trang **Đăng ký**, người dùng điền thông tin và đánh dấu đồng ý **Điều khoản sử dụng** trước khi bấm **Tiếp tục**. Biểu mẫu báo lỗi nếu hai mật khẩu không khớp hoặc người dùng chưa đồng ý điều khoản. Khi thông tin hợp lệ, website chuyển sang bước xác nhận OTP.

![Các hướng đi giữa đăng nhập, đăng ký, xác nhận OTP và khôi phục mật khẩu](anh/06-tong-quan-cum-2-xac-thuc.png)

*Hình 4.6. Các hướng đi giữa đăng nhập, đăng ký, xác nhận OTP và khôi phục mật khẩu (Figma).*

Viền sáng cho biết người dùng đang nhập vào ô nào. Hình 4.7 minh họa bằng dữ liệu mẫu trên Figma.

![Ô email đang nhập, mật khẩu khi ẩn hoặc hiện và các bước điền sáu ô OTP](anh/07-bo-o-nhap-lieu-ic6.png)

*Hình 4.7. Ô email đang nhập, mật khẩu khi ẩn hoặc hiện và các bước điền sáu ô OTP (Figma).*

![Biểu mẫu đăng ký và phản hồi khi chưa đồng ý Điều khoản sử dụng](anh/09-dang-ky-06a-va-loi-dieu-khoan-06b.png)

*Hình 4.8. Biểu mẫu đăng ký và phản hồi khi chưa đồng ý Điều khoản sử dụng (Figma).*

### 4.3.2. Xác nhận OTP và đặt lại mật khẩu

Màn hình **Xác nhận OTP** hiển thị email đã nhập và sáu ô để điền mã. Người dùng có thể gõ từng số hoặc dán cả mã. Nhập đúng mã để hoàn tất đăng ký. Nếu nhập sai, biểu mẫu báo lỗi để người dùng thử lại. Khi hết thời gian chờ, người dùng có thể bấm **Gửi lại mã**. Website hiện thông báo xác nhận. Cả đăng ký và khôi phục tài khoản đều dùng mã OTP mẫu.

![Bước xác nhận email với sáu ô nhập mã OTP](anh/10-xac-nhan-otp-dang-ky-07a.png)

*Hình 4.9. Bước xác nhận email với sáu ô nhập mã OTP (Figma).*

Từ **Quên mật khẩu**, người dùng nhập email tài khoản, xác nhận mã rồi đặt mật khẩu mới. Nếu email chưa được đăng ký, hộp thoại **Không tìm thấy tài khoản** nhắc người dùng kiểm tra lại địa chỉ. Nếu nhập sai mã, chọn **Thử lại** để nhập lại. Website hiện **Đang tải** trong lúc kiểm tra email hoặc lưu mật khẩu mới. Sau khi đặt lại thành công, bấm **Về đăng nhập** để đăng nhập bằng mật khẩu mới.

![Ba bước khôi phục tài khoản từ nhập email đến đặt mật khẩu mới](anh/12-luong-khoi-phuc-mat-khau-08a-09-10a.png)

*Hình 4.10. Ba bước khôi phục tài khoản từ nhập email đến đặt mật khẩu mới (Figma).*

![Hộp thoại khi không tìm thấy tài khoản và khi đặt lại mật khẩu thành công](anh/13-hop-thoai-m3a-va-m4b.png)

*Hình 4.11. Hộp thoại khi không tìm thấy tài khoản và khi đặt lại mật khẩu thành công (Figma).*

Hình 4.12 cho thấy màn hình **Đang tải** trong bản mẫu Figma, với nút **Quay lại đăng nhập** bên dưới.

![Màn hình Đang tải và nút Quay lại đăng nhập trong bản mẫu](anh/14-man-hinh-cho-11-loading.png)

*Hình 4.12. Màn hình Đang tải và nút Quay lại đăng nhập trong bản mẫu (Figma).*

## 4.4. Duyệt phim trên trang chủ

### 4.4.1. Chuyển phim nổi bật

Người dùng bấm mũi tên hoặc chọn dấu chấm bên dưới banner để chuyển giữa ba phim nổi bật. Các nút **Chi tiết** và **Xem trailer** giữ vị trí khi phim thay đổi. Nếu bấm **Chi tiết**, website mở trang giới thiệu của phim đang hiện. Nếu bấm **Xem trailer**, hộp thoại mở ngay trên trang chủ để người dùng có thể đóng và tiếp tục duyệt.

![Ba trạng thái của banner khi người dùng đổi phim nổi bật](anh/15-ba-slide-banner-trang-chu.png)

*Hình 4.13. Ba trạng thái của banner khi người dùng đổi phim nổi bật (Figma).*

### 4.4.2. Cuộn hàng phim, xem nhanh và mở danh mục

Bấm mũi tên ở hai bên để cuộn ngang và xem các phim còn khuất trong hàng. Hình 4.14 lấy hàng **Top 10 phim gần đây** làm ví dụ.

![Vùng cuộn ngang riêng của hàng Top 10 phim gần đây trên trang chủ](anh/17-cuon-ngang-hang-phim-film-strip.png)

*Hình 4.14. Vùng cuộn ngang riêng của hàng Top 10 phim gần đây trên trang chủ (Figma).*

Ở hàng **Top 10 phim gần đây**, bấm **Xem tất cả** để mở danh mục Top 10 và dùng các bộ lọc.

![Nút Xem tất cả và liên kết đến danh mục Top 10 phim gần đây](anh/18-lien-ket-xem-tat-ca-220ms.png)

*Hình 4.15. Nút Xem tất cả và liên kết đến danh mục Top 10 phim gần đây (Figma).*

Trên máy tính, ô xem nhanh mở cạnh poster khi người dùng dừng con trỏ trên thẻ phim hoặc dùng phím **Tab** để chuyển đến thẻ. Đưa con trỏ ra ngoài cả thẻ phim và ô xem nhanh để đóng ô. Bấm thẻ để mở trang giới thiệu. Trong bản mẫu Figma, người dùng cũng có thể bấm vào ô xem nhanh để mở trang phim.

![Thẻ phim trước và sau khi mở ô xem nhanh](anh/19-o-xem-nhanh-ic14.png)

*Hình 4.16. Thẻ phim trước và sau khi mở ô xem nhanh (Figma).*

![Rời chuột để đóng ô xem nhanh hoặc bấm vào ô để mở trang phim](anh/20-lop-phu-xem-nhanh-h1.png)

*Hình 4.17. Rời chuột để đóng ô xem nhanh hoặc bấm vào ô để mở trang phim (Figma).*

Sau khi duyệt các hàng phim phía dưới, người dùng có thể bấm **Lên đầu trang** để quay lại banner.

![Nút Lên đầu trang và thao tác cuộn về đầu trang chủ](anh/21-nut-len-dau-trang-h3-400ms.png)

*Hình 4.18. Nút Lên đầu trang và thao tác cuộn về đầu trang chủ (Figma).*

## 4.5. Tìm kiếm, danh mục và bộ lọc

### 4.5.1. Từ gợi ý đến kết quả tìm kiếm

Khi nhập **Hai Phượng**, người dùng có thể chọn dòng gợi ý để mở thẳng trang giới thiệu phim. Nếu muốn xem danh sách đầy đủ, người dùng bấm **Xem tất cả kết quả** ngay dưới các gợi ý như ở Hình 4.3. Trang kết quả hiển thị từ khóa và số phim tìm được. Tại đây, người dùng có thể lọc hoặc đổi cách sắp xếp.

### 4.5.2. Gỡ điều kiện lọc và tìm lại khi không có kết quả

Bấm vào ô lọc để xem các lựa chọn. Người dùng cũng có thể mở ô **Sắp xếp** để đổi thứ tự phim.

![Các ô lọc ở trạng thái mở và thao tác mở danh sách Sắp xếp](anh/23-tuong-tac-mo-bo-loc-ic7-120ms.png)

*Hình 4.19. Các ô lọc ở trạng thái mở và thao tác mở danh sách Sắp xếp (Figma).*

Khi người dùng chọn bộ lọc, website cập nhật danh sách phim và hiện thẻ cho biết đang lọc theo tiêu chí nào. Bấm dấu **×** trên thẻ để bỏ riêng tiêu chí đó. Nút **Xóa tất cả bộ lọc** bỏ các tiêu chí đã chọn và giữ từ khóa, danh mục cùng cách sắp xếp. Khi duyệt **Phim Việt Nam**, ô **Quốc gia** vẫn hiển thị **Việt Nam** ngay cả khi người dùng bỏ lọc **Phim lẻ**.

![Ô Quốc gia giữ giá trị Việt Nam khi duyệt danh mục Phim Việt Nam](anh/24-quoc-gia-co-dinh-02c-vietnam.png)

*Hình 4.20. Ô Quốc gia giữ giá trị Việt Nam khi duyệt danh mục Phim Việt Nam (Figma).*

![Các thẻ điều kiện và thao tác gỡ một bộ lọc](anh/25-the-loc-chips-02b-va-02k.png)

*Hình 4.21. Các thẻ điều kiện và thao tác gỡ một bộ lọc (Figma).*

Nếu không tìm thấy phim phù hợp, website gợi ý nhập tên khác hoặc bỏ bớt bộ lọc. Bấm **Khám phá tất cả phim** để về danh mục chung.

![Phản hồi khi không có kết quả và lối trở về danh mục chung](anh/26-danh-sach-trong-02e-va-thong-so.png)

*Hình 4.22. Phản hồi khi không có kết quả và lối trở về danh mục chung (Figma).*

## 4.6. Tương tác trên trang giới thiệu phim

### 4.6.1. Bắt đầu xem hoặc chọn tập

Nút **Xem ngay** mở phim lẻ hoặc tập đầu của phim bộ. Nếu đang xem dở, bấm **Xem tiếp** để trở lại chỗ đã dừng. Với phim bộ, người dùng cũng có thể chọn phần rồi chọn tập muốn xem. Ví dụ, ở **Khi Cuộc Đời Cho Bạn Quả Quýt**, đổi từ **Phần 1** sang **Phần 4** sẽ thay danh sách từ tập 1–4 sang tập 13–16. Hai trạng thái được đặt cạnh nhau ở Hình 4.23. Khi bấm **Tập 13**, website mở trình phát của tập đó như ở Hình 4.24.

![Danh sách tập khi chọn Phần 1 ở bên trái và Phần 4 ở bên phải](anh/29-chuyen-phan-phim-bo-03f-va-03e.png)

*Hình 4.23. Danh sách tập khi chọn Phần 1 ở bên trái và Phần 4 ở bên phải (Figma).*

![Trang xem Tập 13 sau khi chọn tập](../anh/26-xem-phim-bo.png)

*Hình 4.24. Trang xem Tập 13 sau khi chọn tập (website).*

### 4.6.2. Mở trailer và theo dõi phim

Bấm **Trailer** cạnh nút xem để mở hộp thoại ngay trên trang phim. Người dùng có thể đóng hộp thoại để đọc tiếp. Khung **Trailer chính thức** cũng phát trailer trực tiếp qua YouTube.

Khi người dùng chưa đăng nhập bấm **Theo dõi**, hộp thoại hiện tên phim. Chọn **Để sau** để đóng hộp thoại hoặc **Đăng nhập ngay** để mở biểu mẫu. Đăng nhập xong, website quay lại đúng trang phim và thêm phim vào danh sách theo dõi. Nếu người dùng đã đăng nhập, bấm **Theo dõi** sẽ lưu được phim ngay. Nút hiện dấu tích và website báo đã lưu. Bấm lại nút để bỏ theo dõi.

![Hộp thoại yêu cầu đăng nhập khi khách muốn theo dõi Hai Phượng](../anh/55-yeu-cau-dang-nhap.png)

*Hình 4.25. Hộp thoại yêu cầu đăng nhập khi khách muốn theo dõi Hai Phượng (website).*

![Phản hồi của nút Theo dõi khi thêm hoặc bỏ phim khỏi danh sách](anh/32-nut-theo-doi-ic11-cap-nhat.png)

*Hình 4.26. Phản hồi của nút Theo dõi khi thêm hoặc bỏ phim khỏi danh sách (Figma).*

### 4.6.3. Chấm sao và gửi đánh giá

Người dùng có thể đọc bình luận, lọc theo số sao và sắp xếp theo thời gian. Để gửi đánh giá, thành viên chọn số sao, viết nhận xét rồi bấm **Gửi đánh giá**. Các sao đã chọn đổi màu để người dùng thấy mức điểm của mình. Khi gửi thành công, website cập nhật điểm trung bình và thêm bài đánh giá vào danh sách. Người chưa đăng nhập có thể đăng nhập ngay từ phần đánh giá. Sau đó, website đưa họ về đúng phần đánh giá của phim đang mở.

![Trạng thái chọn sao và kết quả sau khi gửi đánh giá](anh/33-chon-sao-ic4-va-gui-danh-gia-03b-03g.png)

*Hình 4.27. Trạng thái chọn sao và kết quả sau khi gửi đánh giá (Figma).*

## 4.7. Tương tác với trình phát mô phỏng

### 4.7.1. Phát, tua và chỉnh tùy chọn

Trình phát dùng ảnh tĩnh. Khi người dùng bấm **Phát**, đồng hồ và thanh tiến độ bắt đầu chạy. Bấm **Tạm dừng** để dừng ở vị trí đang xem. Người dùng có thể kéo thanh tiến độ hoặc bấm một trong hai nút tua lùi, tua tới. Khi tua đủ 10 giây, dấu **−10s** hiện ở bên trái hoặc dấu **+10s** hiện ở bên phải khung hình. Website lưu lại vị trí đã xem để người dùng có thể xem tiếp.

![Hai trạng thái trước và sau khi bấm Phát](anh/34-phat-tam-dung-04a-04b-150ms.png)

*Hình 4.28. Hai trạng thái trước và sau khi bấm Phát (Figma).*

![Dấu tua lùi ở bên trái và dấu tua tới ở bên phải khung hình](../anh/24-phan-hoi-tua-10-giay.png)

*Hình 4.29. Dấu tua lùi ở bên trái và dấu tua tới ở bên phải khung hình (website).*

Người dùng có thể thử kéo thanh âm lượng hoặc bấm biểu tượng loa để tắt tiếng. Bấm nút bánh răng rồi mở mục **Phụ đề**, **Chất lượng** hoặc **Thuyết minh** để chọn ngay trong trình phát.

![Trạng thái mở từng mục Phụ đề, Chất lượng và Thuyết minh trong trình phát](anh/35-thanh-dieu-khien-trinh-phat-ic10.png)

*Hình 4.30. Trạng thái mở từng mục Phụ đề, Chất lượng và Thuyết minh trong trình phát (Figma).*

Với phim bộ, chọn **Tập trước**, **Tập tiếp theo** hoặc bấm thẻ của tập muốn xem.

### 4.7.2. Mở và thoát toàn màn hình

Bấm **Toàn màn hình** để mở rộng khung phát. Bấm nút thu nhỏ hoặc nhấn **Esc** để trở lại trang xem của phim hoặc tập đang mở.

![Trang xem Hai Phượng trước và sau khi mở toàn màn hình](anh/39-nhanh-xem-va-toan-man-hinh-hai-phuong-04l-04n.png)

*Hình 4.31. Trang xem Hai Phượng trước và sau khi mở toàn màn hình (Figma).*

![Hai cách thoát toàn màn hình bằng phím Esc ở ảnh trên và nút thu nhỏ ở ảnh dưới](anh/38-thoat-toan-man-hinh-esc-va-nut-thu-nho.png)

*Hình 4.32. Hai cách thoát toàn màn hình bằng phím Esc ở ảnh trên và nút thu nhỏ ở ảnh dưới (Figma).*

## 4.8. Quản lý tài khoản và danh sách cá nhân

### 4.8.1. Điều hướng tài khoản và sửa hồ sơ

Menu tài khoản có bốn mục **Trang cá nhân**, **Lịch sử xem**, **Theo dõi** và **Cài đặt**. Trên máy tính, menu bên trái trong khu vực tài khoản đánh dấu trang đang mở và cho phép chuyển sang các trang còn lại.

![Điều hướng từ Trang cá nhân sang Lịch sử xem, Theo dõi và Cài đặt](anh/42-luong-dieu-huong-flow-5.png)

*Hình 4.33. Điều hướng từ Trang cá nhân sang Lịch sử xem, Theo dõi và Cài đặt (Figma).*

Trên **Trang cá nhân**, bấm **Chỉnh sửa** để sửa tên hiển thị. Bấm **Hủy** để giữ tên cũ hoặc **Lưu thay đổi** để cập nhật tên. Sau khi lưu, trang hiển thị tên mới và hiện thông báo xác nhận.

![Xem thông tin và sửa tên hiển thị tại Trang cá nhân](anh/43-trang-ca-nhan-12a-12b.png)

*Hình 4.34. Xem thông tin và sửa tên hiển thị tại Trang cá nhân (Figma).*

### 4.8.2. Tìm lại hoặc xóa mục trong Lịch sử xem

Trang **Lịch sử xem** có ba lựa chọn **Tất cả**, **Đang xem** và **Đã xem xong**. Bấm **Xem tiếp** để xem từ chỗ đã dừng. Với nội dung đã xem xong, chọn **Xem lại**. Nếu chỉ mới mở phim hoặc tập mà chưa xem, chọn **Mở lại**.

Trên máy tính, nút xóa hiện bên ngoài mép phải khi người dùng rê chuột lên hàng phim hoặc dùng phím **Tab** để chuyển đến một nút hay liên kết trong hàng. Khi rê chuột lên nút xóa, nền nút chuyển đỏ. Nút nằm cách nút xem để giảm nguy cơ bấm nhầm. Sau khi xóa, mục đó biến mất và số mục giảm. Nếu danh sách trống, bấm **Khám phá phim** để chọn phim khác.

![Chọn bộ lọc theo tiến độ và xem phản hồi khi danh sách trống](anh/44-bo-loc-lich-su-xem-13a-13d.png)

*Hình 4.35. Chọn bộ lọc theo tiến độ và xem phản hồi khi danh sách trống (Figma).*

![Các trạng thái của danh sách Lịch sử xem khi hiện nút xóa và khi đã gỡ một mục](anh/45-bang-lich-su-ic13-day-tuong-tac.png)

*Hình 4.36. Các trạng thái của danh sách Lịch sử xem khi hiện nút xóa và khi đã gỡ một mục (Figma).*

### 4.8.3. Sắp xếp và bỏ theo dõi phim

Trên trang **Theo dõi**, người dùng có thể sắp xếp theo năm phát hành hoặc thời điểm thêm phim. Bấm poster hoặc tên phim để mở trang giới thiệu. Khi rê chuột lên dấu **×** ở góc thẻ, nền nút chuyển đỏ. Bấm nút này để bỏ phim khỏi danh sách. Thẻ biến mất và số phim giảm. Khi bỏ phim cuối cùng, trang hiện nút **Khám phá phim**.

![Các trạng thái khi gỡ phim ở bên trái và nút Bỏ theo dõi đổi sang nền đỏ ở bên phải](anh/48-luoi-theo-doi-ic15-va-nut-xoa-ic1.png)

*Hình 4.37. Các trạng thái khi gỡ phim ở bên trái và nút Bỏ theo dõi đổi sang nền đỏ ở bên phải (Figma).*

![Trang Theo dõi khi còn phim đã lưu và khi không còn phim](anh/47-trang-theo-doi-14a-14b.png)

*Hình 4.38. Trang Theo dõi khi còn phim đã lưu và khi không còn phim (Figma).*

### 4.8.4. Lưu tùy chọn

Trong **Cài đặt**, người dùng bấm công tắc để bật hoặc tắt từng tùy chọn. Ngôn ngữ, chất lượng mặc định và phụ đề nằm trong các danh sách thả xuống. Website ghi nhớ lựa chọn cho lần mở sau trên cùng trình duyệt.

![Trạng thái bật tắt của công tắc và các danh sách chọn ngôn ngữ, chất lượng và phụ đề](anh/50-cong-tac-ic3-va-dropdown-ic8.png)

*Hình 4.39. Trạng thái bật tắt của công tắc và các danh sách chọn ngôn ngữ, chất lượng và phụ đề (Figma).*

Để đổi mật khẩu, người dùng nhập mật khẩu hiện tại rồi nhập mật khẩu mới hai lần. Khi đổi thành công, trang hiện thông báo **Đã lưu mật khẩu mới**. Nếu thông tin chưa hợp lệ, biểu mẫu báo lỗi.

![Thông báo sau khi đổi mật khẩu](anh/51-doi-mat-khau-ic11-va-after-delay.png)

*Hình 4.40. Thông báo sau khi đổi mật khẩu (Figma).*

## 4.9. Tìm thông tin và hỗ trợ

Chân trang có liên kết đến **Giới thiệu**, **Liên hệ**, **Hướng dẫn sử dụng**, **Câu hỏi thường gặp** và **Điều khoản**. Nếu mở một đường dẫn không tồn tại, website hiện trang **404**. Người dùng có thể bấm **Về trang chủ** để tiếp tục duyệt.

![Liên kết ở chân trang và nút Về trang chủ trên trang 404](anh/53-tong-quan-cum-6-footer-404.png)

*Hình 4.41. Liên kết ở chân trang và nút Về trang chủ trên trang 404 (Figma).*

Sau khi người dùng gửi góp ý, trang **Liên hệ** hiện hộp thoại xác nhận. Website lưu góp ý ngay trong trình duyệt. Từ **Hướng dẫn sử dụng**, người dùng có thể thử tìm phim hoặc mở danh mục. Nếu chưa đăng nhập mà chọn một mục cá nhân như **Lịch sử xem**, website mở trang đăng nhập trước. Đăng nhập xong, website đưa người dùng đến mục đã chọn.

![Mở tính năng từ Hướng dẫn sử dụng khi đã đăng nhập và khi là khách](anh/56-bao-ve-tuyen-route-guard-17a-17b.png)

*Hình 4.42. Mở tính năng từ Hướng dẫn sử dụng khi đã đăng nhập và khi là khách (Figma).*

Ở trang **Câu hỏi thường gặp**, bấm từng câu hỏi để mở hoặc đóng câu trả lời. Người dùng có thể mở nhiều câu cùng lúc.

![Một câu hỏi thường gặp ở trạng thái đóng và mở](anh/57-cau-hoi-thuong-gap-ic2-accordion.png)

*Hình 4.43. Một câu hỏi thường gặp ở trạng thái đóng và mở (Figma).*
