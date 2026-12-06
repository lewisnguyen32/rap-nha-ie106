# Chương 4. Tương tác giao diện

Sau khi hoàn thiện giao diện các màn hình ở Chương 3, nhóm xây dựng hệ thống tương tác trên Figma để người dùng có thể bấm thử trực tiếp từng thao tác giống như đang sử dụng website thật. Từ việc mở trang chủ, tìm phim, xem trailer, dùng trình phát cho đến đăng nhập và quản lý danh sách cá nhân, mỗi hành động đều có phản hồi rõ ràng và nhịp chuyển cảnh thống nhất.

Toàn bộ bản mẫu gồm 123 màn hình và hộp thoại được chia gọn thành bảy cụm chức năng, kết nối qua năm luồng trải nghiệm chính cùng mười lăm nhóm thành phần tái sử dụng. Cách tổ chức này giúp các trang có chung cách phản hồi khi bấm nút, rê chuột, cuộn danh sách hay hiện thông báo, đồng thời tránh trùng lặp và không có liên kết bị đứt quãng.

## 4.1. Tổng quan bản mẫu tương tác và năm luồng sử dụng chính

Trên giao diện trình chiếu của Figma, nhóm sắp xếp năm luồng khởi đầu tương ứng với từng giai đoạn sử dụng website. Người xem có thể chọn trực tiếp bất kỳ luồng nào ở thanh bên trái để kiểm tra riêng từng kịch bản mà không phải đi lại từ đầu (Hình 4.1 và Hình 4.2).

- **Luồng Khách:** Bắt đầu từ trang chủ ở trạng thái chưa đăng nhập. Người dùng có thể lướt banner, cuộn các hàng phim, xem nhanh thông tin, lọc danh mục, mở trang chi tiết và nhận hộp thoại nhắc đăng nhập khi bấm **Theo dõi**.
- **Luồng Đăng nhập và xác nhận OTP:** Bắt đầu từ trang **Đăng nhập**, nối liền các bước đăng ký tài khoản, nhập mã xác nhận sáu chữ số, kiểm tra lỗi nhập liệu, khôi phục mật khẩu và màn hình **Đang tải** trước khi vào tài khoản.
- **Luồng Thành viên:** Bắt đầu từ trang chủ sau khi đã đăng nhập với tài khoản mẫu Minh Quân. Nút **Đăng nhập** ở góc phải được thay bằng biểu tượng đại diện **MQ** để mở nhanh các trang cá nhân hóa.
- **Luồng Chi tiết và Xem phim:** Bắt đầu từ trang giới thiệu phim của thành viên, thể hiện đầy đủ thao tác mở trình phát, xem trailer, theo dõi phim, chọn sao gửi bình luận, đổi phần phim bộ và điều khiển trình phát.
- **Luồng Quản lý Tài khoản:** Bắt đầu từ **Trang cá nhân**, liên kết qua lại giữa **Lịch sử xem**, **Theo dõi**, **Cài đặt** và các thanh thông báo ngắn sau mỗi thao tác.

![Danh sách năm luồng tương tác chính trên Figma và màn hình khởi đầu của luồng Khách](anh/01-tong-quan-5-luong.png)

*Hình 4.1. Danh sách năm luồng tương tác chính trên Figma và màn hình khởi đầu của luồng Khách.*

![Màn hình khởi đầu của bốn luồng còn lại: Đăng nhập, Thành viên, Chi tiết phim và Quản lý Tài khoản](anh/02-bon-luong-chinh-flow2-den-flow5.png)

*Hình 4.2. Màn hình khởi đầu của bốn luồng còn lại: Đăng nhập, Thành viên, Chi tiết phim và Quản lý Tài khoản.*

Nhằm tạo cảm giác chuyển động tự nhiên và không làm gián đoạn việc đọc nội dung, nhóm thống nhất bốn mức hiệu ứng cơ bản dùng xuyên suốt toàn bộ bản mẫu như tóm tắt ở Bảng 4.1.

*Bảng 4.1. Quy ước hiệu ứng chuyển cảnh dùng chung trên bản mẫu Rạp Nhà.*

| Kiểu hiệu ứng | Thời lượng | Mục đích sử dụng chính |
| --- | --- | --- |
| Mờ dần nhẹ | 0,12 – 0,22 giây | Chuyển giữa các trang, đóng mở menu thả xuống, bật hộp thoại và ô xem nhanh. |
| Chuyển động mượt | 0,16 – 0,28 giây | Đổi ảnh banner, gạt công tắc, chuyển ngôn ngữ, mở câu hỏi thường gặp, dồn thẻ khi xóa và phóng toàn màn hình. |
| Cuộn mượt | 0,36 – 0,40 giây | Trượt ngang từng hàng phim khi bấm mũi tên và đưa trang về đầu khi bấm nút **Lên đầu trang**. |
| Tự chuyển sau độ trễ | 0,50 – 2,20 giây | Mô phỏng gõ tìm kiếm (0,5 giây), điền ô nhập (0,55 giây), ẩn dấu tua ±10 giây (0,7 giây), rời màn hình chờ (0,7 giây) và tự tắt thông báo ngắn (2,2 giây). |

## 4.2. Tương tác thanh đầu trang và chuyển đổi ngôn ngữ

Thanh đầu trang luôn bám cố định ở mép trên màn hình khi người dùng cuộn xuống, giúp việc chuyển mục hoặc tìm phim khác luôn nằm trong tầm tay. Logo **Rạp Nhà** và mục **Trang chủ** đưa người dùng quay về đầu trang chủ; mục đang mở được đánh dấu bằng một gạch đỏ mảnh bên dưới. Riêng ở các trang đăng nhập hoặc khu vực tài khoản, vạch đỏ này tự ẩn để người dùng không nhầm lẫn với các trang duyệt phim.

Bên cạnh sự thay đổi giữa nút **Đăng nhập** (khi là khách) và biểu tượng **MQ** (khi là thành viên), thanh đầu trang hỗ trợ bốn nhóm tương tác dùng chung trên toàn bộ website (Hình 4.3, Hình 4.4 và Hình 4.5):

- **Mở danh sách Thể loại:** Khi người dùng bấm vào mục **Thể loại** hoặc giữ chuột lên đó khoảng 0,2 giây, mũi tên nhỏ bên cạnh xoay ngược lên trên và đổi sang sắc đỏ hồng, đồng thời danh sách mười hai thể loại xổ xuống ngay bên dưới. Bấm vào một thể loại sẽ mở trang danh mục tương ứng; rời chuột ra vùng trống hoặc bấm ra ngoài thì danh sách tự thu lại gọn gàng.
- **Tìm kiếm nhanh kèm danh sách gợi ý:** Khi bấm vào ô **Tìm tên phim...**, viền ô sáng lên để báo đang nhập liệu; sau nửa giây, danh sách gợi ý hiện ngay bên dưới với poster nhỏ, tên phim, năm phát hành và vạch đỏ bên trái dòng đang chọn. Người dùng bấm vào dòng phim để vào thẳng trang giới thiệu, hoặc chọn **Xem tất cả kết quả** để mở danh sách đầy đủ.
- **Mở menu tài khoản từ biểu tượng đại diện:** Sau khi đăng nhập, bấm vào biểu tượng **MQ** sẽ xoay mũi tên hướng lên và mở menu gọn gồm tên, email cùng bốn lối vào **Trang cá nhân**, **Lịch sử xem**, **Theo dõi**, **Cài đặt**. Dòng **Đăng xuất** ở cuối có sắc đỏ trầm nổi bật khi rê chuột để tách biệt với các mục mở trang, giúp người dùng trở về trạng thái khách.
- **Chuyển đổi ngôn ngữ hai chiều Tiếng Việt và Tiếng Anh:** Bấm vào nút **VI | EN**, phần nền đỏ trượt mượt sang ngôn ngữ còn lại trong khoảng 0,18 giây và toàn bộ nhãn trên trang đổi theo. Một thông báo ngắn hiện cố định ở góc dưới bên phải (*"Switched to English."* hoặc *"Đã chuyển sang Tiếng Việt."*) rồi tự tắt sau 2,2 giây. Nhóm tách riêng trạng thái sau khi đổi ngôn ngữ về tiếng Việt để khi mở trang bình thường sẽ không bị hiện nhầm thông báo.

![Thanh đầu trang khi mở danh sách mười hai Thể loại (trên) và khi hiện gợi ý tìm kiếm nhanh (dưới)](anh/03-dau-trang-the-loai-va-tim-kiem.png)

*Hình 4.3. Thanh đầu trang khi mở danh sách mười hai Thể loại (trên) và khi hiện gợi ý tìm kiếm nhanh (dưới).*

![Ba bảng thả xuống trên thanh đầu trang: danh sách Thể loại (trái), gợi ý tìm kiếm (giữa) và menu tài khoản (phải)](anh/04-ba-lop-phu-dau-trang-o1-o2-o3.png)

*Hình 4.4. Ba bảng thả xuống trên thanh đầu trang: danh sách Thể loại (trái), gợi ý tìm kiếm (giữa) và menu tài khoản (phải).*

![Nút chuyển ngôn ngữ VI | EN hai chiều (trái) và thanh thông báo tự ẩn sau khi đổi ngôn ngữ (phải)](anh/05-chuyen-ngu-ic5-va-ic9.png)

*Hình 4.5. Nút chuyển ngôn ngữ VI | EN hai chiều (trái) và thanh thông báo tự ẩn sau khi đổi ngôn ngữ (phải).*

## 4.3. Tương tác luồng xác thực tài khoản

Toàn bộ thao tác đăng nhập, đăng ký, xác nhận mã OTP và lấy lại mật khẩu được gom thành một cụm liền mạch gồm mười bốn màn hình và hộp thoại (Hình 4.6). Mỗi bước giữ bố cục một cột đặt giữa màn hình tối để người dùng tập trung điền thông tin từ trên xuống dưới, đồng thời luôn có lối quay về trang chủ hoặc chuyển qua lại giữa đăng nhập và đăng ký.

![Tổng quan luồng xác thực tài khoản gồm đăng nhập, đăng ký, nhập mã OTP, báo lỗi, khôi phục mật khẩu và các hộp thoại phản hồi](anh/06-tong-quan-cum-2-xac-thuc.png)

*Hình 4.6. Tổng quan luồng xác thực tài khoản gồm đăng nhập, đăng ký, nhập mã OTP, báo lỗi, khôi phục mật khẩu và các hộp thoại phản hồi.*

### 4.3.1. Nhập liệu trên biểu mẫu, đăng nhập và đăng ký

Để người dùng thử được cảm giác nhập liệu trực tiếp trên Figma, các ô **Email**, **Mật khẩu** và sáu ô mã **OTP** được thiết kế chuyển trạng thái ngay khi bấm vào: ô đổi viền sáng mô phỏng đang gõ rồi tự điền dữ liệu mẫu sau khoảng 0,55 giây (Hình 4.7). Riêng ô mật khẩu có thêm biểu tượng con mắt cho phép bấm để ẩn hoặc hiện ký tự trước khi gửi.

![Các trạng thái nhập liệu mô phỏng trên ô Email, Mật khẩu (kèm nút ẩn hiện) và sáu ô nhập mã OTP](anh/07-bo-o-nhap-lieu-ic6.png)

*Hình 4.7. Các trạng thái nhập liệu mô phỏng trên ô Email, Mật khẩu (kèm nút ẩn hiện) và sáu ô nhập mã OTP.*

Ở trang **Đăng nhập** (Hình 4.8), sau khi điền thông tin và bấm **Đăng nhập**, luồng đi qua màn hình **Đang tải** rồi vào trang chủ thành viên. Nếu thông tin chưa đúng, lời báo lỗi màu đỏ hiện ngay bên dưới biểu mẫu để người dùng sửa lại mà không bị đẩy sang trang khác. Tương tự, trang **Đăng ký** thu thập tên hiển thị, email, mật khẩu và yêu cầu đánh dấu đồng ý **Điều khoản sử dụng**; khi người dùng bỏ quên ô xác nhận điều khoản hoặc nhập lại mật khẩu chưa khớp, thông báo đỏ hiện ngay tại chỗ để sửa trước khi sang bước tiếp theo (Hình 4.9).

![Trang Đăng nhập với liên kết Về trang chủ, ô nhập liệu và các lối sang Quên mật khẩu, Đăng ký](anh/08-man-hinh-dang-nhap-05a.png)

*Hình 4.8. Trang Đăng nhập với liên kết Về trang chủ, ô nhập liệu và các lối sang Quên mật khẩu, Đăng ký.*

![Trang Đăng ký tài khoản (trái) và trạng thái báo lỗi tại chỗ khi chưa đồng ý Điều khoản sử dụng (phải)](anh/09-dang-ky-06a-va-loi-dieu-khoan-06b.png)

*Hình 4.9. Trang Đăng ký tài khoản (trái) và trạng thái báo lỗi tại chỗ khi chưa đồng ý Điều khoản sử dụng (phải).*

### 4.3.2. Xác nhận mã OTP, khôi phục mật khẩu và màn hình chờ

Khi biểu mẫu đăng ký hợp lệ và người dùng bấm **Tiếp tục**, màn hình **Xác nhận mã OTP** mở ra với email vừa nhập, sáu ô tách biệt cho từng chữ số và đồng hồ đếm ngược thời gian gửi lại mã (Hình 4.10). Khi bấm **Gửi lại mã**, một thanh thông báo ngắn (*"Đã gửi lại mã xác nhận."*) hiện lên rồi tự đóng sau 2,2 giây. Nếu nhập sai mã, màn hình báo lỗi và hộp thoại **Mã xác nhận chưa đúng** xuất hiện với nút **Thử lại** để người dùng quay lại nhập tiếp (Hình 4.11).

![Trang xác nhận mã OTP sáu ô trong luồng đăng ký kèm đồng hồ đếm ngược gửi lại mã](anh/10-xac-nhan-otp-dang-ky-07a.png)

*Hình 4.10. Trang xác nhận mã OTP sáu ô trong luồng đăng ký kèm đồng hồ đếm ngược gửi lại mã.*

![Thông báo ngắn khi gửi lại mã xác nhận (trái) và hộp thoại báo lỗi khi nhập sai mã OTP (phải)](anh/11-toast-otp-h4k-va-loi-m3b.png)

*Hình 4.11. Thông báo ngắn khi gửi lại mã xác nhận (trái) và hộp thoại báo lỗi khi nhập sai mã OTP (phải).*

Trong trường hợp quên mật khẩu, người dùng đi lần lượt qua ba bước gọn gàng: nhập email tài khoản, nhập mã sáu số xác nhận (có nút **Đổi email** nếu cần sửa lại địa chỉ) và đặt mật khẩu mới (Hình 4.12). Nếu email chưa được đăng ký, hộp thoại **Không tìm thấy tài khoản** sẽ hướng dẫn kiểm tra lại; khi lưu mật khẩu mới thành công, hộp thoại xác nhận xuất hiện với nút **Về đăng nhập** đưa người dùng trở lại biểu mẫu đăng nhập (Hình 4.13).

![Ba bước khôi phục tài khoản: nhập email (trái), xác nhận mã OTP kèm lối đổi email (giữa) và đặt mật khẩu mới (phải)](anh/12-luong-khoi-phuc-mat-khau-08a-09-10a.png)

*Hình 4.12. Ba bước khôi phục tài khoản: nhập email (trái), xác nhận mã OTP kèm lối đổi email (giữa) và đặt mật khẩu mới (phải).*

![Hộp thoại báo không tìm thấy tài khoản (trái) và hộp thoại xác nhận đặt lại mật khẩu thành công (phải)](anh/13-hop-thoai-m3a-va-m4b.png)

*Hình 4.13. Hộp thoại báo không tìm thấy tài khoản (trái) và hộp thoại xác nhận đặt lại mật khẩu thành công (phải).*

Cuối quy trình đăng nhập hoặc xác nhận đăng ký, màn hình **Đang tải** hiện biểu tượng rút gọn của Rạp Nhà trong vòng xoay màu đỏ khoảng 0,7 giây rồi tự chuyển vào trang chủ thành viên (Hình 4.14). Nút **Quay lại đăng nhập** ở bên dưới giúp người dùng chủ động thoát khỏi màn hình chờ khi cần. Các tương tác chính của phần đầu trang và xác thực được tóm tắt tại Bảng 4.2.

![Màn hình chờ Đang tải tự chuyển vào tài khoản sau 0,7 giây, kèm nút Quay lại đăng nhập](anh/14-man-hinh-cho-11-loading.png)

*Hình 4.14. Màn hình chờ Đang tải tự chuyển vào tài khoản sau 0,7 giây, kèm nút Quay lại đăng nhập.*

*Bảng 4.2. Tóm tắt các tương tác chính của thanh đầu trang và luồng xác thực.*

| Khu vực | Thao tác của người dùng | Phản hồi của giao diện |
| --- | --- | --- |
| Menu Thể loại | Bấm nút hoặc giữ chuột 0,2 giây; rời chuột hoặc bấm ra ngoài | Mũi tên xoay lên màu đỏ hồng, mở danh sách 12 thể loại; tự đóng sau 0,12 giây khi rời chuột. |
| Ô tìm kiếm | Bấm ô nhập; chọn dòng gợi ý hoặc Xem tất cả kết quả | Chuyển trạng thái gõ (0,16 giây), hiện gợi ý sau 0,5 giây; bấm mở trang phim hoặc danh sách kết quả. |
| Menu tài khoản | Bấm biểu tượng MQ; chọn mục hoặc Đăng xuất | Mở bốn lối vào khu vực cá nhân; bấm Đăng xuất trở về trạng thái khách. |
| Đổi ngôn ngữ | Bấm nút VI \| EN | Trượt mượt sang ngôn ngữ còn lại (0,18 giây), hiện thông báo xác nhận và tự tắt sau 2,2 giây. |
| Ô nhập biểu mẫu | Bấm vào ô Email, Mật khẩu hoặc OTP; bấm biểu tượng mắt | Mô phỏng điền dữ liệu sau 0,55 giây; bật hoặc tắt hiển thị mật khẩu. |
| Xác nhận và chờ | Bấm Gửi lại mã, nhập sai mã, đặt lại mật khẩu hoặc hoàn tất đăng nhập | Hiện thông báo ngắn tự tắt sau 2,2 giây, hộp thoại Thử lại / Về đăng nhập; màn hình Đang tải tự chuyển sau 0,7 giây. |

## 4.4. Tương tác trên trang chủ

### 4.4.1. Chuyển phim trên banner nổi bật

Ở đầu trang chủ, banner phim nổi bật luân phiên giới thiệu ba tựa phim là **Tết ở Làng Địa Ngục**, **Hai Phượng** và **Thám Tử Kiên: Kỳ Án Không Đầu** trên cả hai phiên bản dành cho khách và thành viên (Hình 4.15). Người dùng có thể chủ động chuyển qua lại giữa ba phim bằng hai nút mũi tên ở góc phải hoặc ba dấu chấm chỉ báo ở góc trái bên dưới.

Mỗi khi bấm nút mũi tên, banner chuyển mượt sang phim kế tiếp trong khoảng 0,28 giây (và 0,25 giây khi bấm trực tiếp vào dấu chấm chọn, Hình 4.16). Vị trí hai nút **Chi tiết** và **Xem trailer** được giữ cố định giữa cả ba phim để tay chuột không phải dịch chuyển. Bấm **Chi tiết** sẽ mở thẳng trang giới thiệu của đúng bộ phim đang hiện, còn bấm **Xem trailer** mở hộp thoại xem trước ngay trên nền trang chủ.

![Ba trạng thái luân phiên trên banner trang chủ (Tết ở Làng Địa Ngục, Hai Phượng và Thám Tử Kiên) với cụm nút giữ nguyên vị trí](anh/15-ba-slide-banner-trang-chu.png)

*Hình 4.15. Ba trạng thái luân phiên trên banner trang chủ (Tết ở Làng Địa Ngục, Hai Phượng và Thám Tử Kiên) với cụm nút giữ nguyên vị trí.*

![Liên kết tương tác trên banner trang chủ (trên) và thiết lập chuyển động mượt 0,28 giây khi bấm mũi tên đổi phim (dưới)](anh/16-banner-day-noi-va-smart-animate-280ms.png)

*Hình 4.16. Liên kết tương tác trên banner trang chủ (trên) và thiết lập chuyển động mượt 0,28 giây khi bấm mũi tên đổi phim (dưới).*

### 4.4.2. Cuộn ngang sáu hàng phim và mở danh mục đầy đủ

Bên dưới banner là sáu hàng phim theo từng chủ đề gồm **Top 10 phim gần đây**, **Phim chiếu rạp**, **Phim Việt Nam**, **Phim Hàn Quốc**, **Rạp Nhà tuyển chọn** và **Điểm cao từ nhà phát hành**. Toàn bộ trang cho phép cuộn dọc tự nhiên, trong khi mỗi hàng poster được thiết lập cuộn ngang độc lập ngay trong khung của hàng đó (Hình 4.17).

Người dùng có thể kéo ngang trực tiếp trên dải poster hoặc bấm hai mũi tên tròn ở hai mép để hàng phim trượt mượt trong khoảng 0,36 giây. Ở góc trên bên phải mỗi tiêu đề hàng, liên kết **Xem tất cả** chuyển sang trang danh mục tương ứng bằng hiệu ứng mờ dần nhẹ trong 0,22 giây (Hình 4.18), giúp duyệt nhiều phim cùng lúc và dùng thêm bộ lọc.

![Thiết lập cuộn ngang độc lập trên dải poster của từng hàng phim trang chủ](anh/17-cuon-ngang-hang-phim-film-strip.png)

*Hình 4.17. Thiết lập cuộn ngang độc lập trên dải poster của từng hàng phim trang chủ.*

![Liên kết Xem tất cả chuyển sang danh mục Top 10 phim gần đây bằng hiệu ứng mờ dần 0,22 giây](anh/18-lien-ket-xem-tat-ca-220ms.png)

*Hình 4.18. Liên kết Xem tất cả chuyển sang danh mục Top 10 phim gần đây bằng hiệu ứng mờ dần 0,22 giây.*

### 4.4.3. Ô xem nhanh phim và nút Lên đầu trang

Khi người dùng giữ chuột trên một thẻ phim khoảng 0,25 giây, một ô xem nhanh tự mở ngay cạnh poster bằng hiệu ứng mờ dần nhẹ (0,15 giây) mà không cản trở việc cuộn trang (Hình 4.19). Ô này hiển thị tên phim, năm phát hành, thời lượng hoặc số tập, điểm đánh giá, tóm tắt ngắn và thể loại để người xem cân nhắc nhanh trước khi mở trang chi tiết. Khi rời chuột khỏi thẻ (sau khoảng 0,12 giây), ô xem nhanh tự thu gọn; bấm trực tiếp lên thẻ hoặc lên khung xem nhanh sẽ mở ngay trang giới thiệu phim (Hình 4.20).

![Bốn trạng thái chuyển đổi tại chỗ của thẻ phim giữa mặc định và mở ô xem nhanh cho khách và thành viên](anh/19-o-xem-nhanh-ic14.png)

*Hình 4.19. Bốn trạng thái chuyển đổi tại chỗ của thẻ phim giữa mặc định và mở ô xem nhanh cho khách và thành viên.*

![Khung ô xem nhanh dạng lớp phủ tự đóng khi rời chuột (0,22 giây) và mở trang giới thiệu phim khi bấm vào](anh/20-lop-phu-xem-nhanh-h1.png)

*Hình 4.20. Khung ô xem nhanh dạng lớp phủ tự đóng khi rời chuột (0,22 giây) và mở trang giới thiệu phim khi bấm vào.*

Do trang chủ và các trang danh mục kéo dài theo chiều dọc, nhóm bố trí thêm nút tròn **Lên đầu trang** neo cố định ở góc dưới bên phải (Hình 4.21). Dù đang ở cuối trang, người dùng chỉ cần bấm một lần vào nút này để màn hình cuộn mượt về lại đầu trang trong khoảng 0,4 giây, tiện mở lại ô tìm kiếm hay thanh điều hướng.

![Nút Lên đầu trang neo cố định ở góc dưới bên phải và thiết lập cuộn mượt về đầu trang trong 0,4 giây](anh/21-nut-len-dau-trang-h3-400ms.png)

*Hình 4.21. Nút Lên đầu trang neo cố định ở góc dưới bên phải và thiết lập cuộn mượt về đầu trang trong 0,4 giây.*

## 4.5. Tương tác trên trang khám phá và bộ lọc

### 4.5.1. Đóng mở và chọn tiêu chí trên thanh bộ lọc

Từ các mục **Phim lẻ**, **Phim bộ**, **Thể loại** ở đầu trang hoặc nút **Xem tất cả** trên trang chủ, người dùng được đưa đến trang **Khám phá**. Thanh bộ lọc ngang gồm sáu ô chọn quen thuộc: **Loại phim**, **Thể loại**, **Năm phát hành**, **Quốc gia**, **Điểm đánh giá** và **Sắp xếp**. Cả sáu ô đều thống nhất kiểu danh sách thả xuống nền tối giống trình duyệt thực tế, có viền hồng nổi bật khi mở và nền xám sáng đánh dấu lựa chọn hiện hành (Hình 4.22).

Khi bấm vào một ô lọc, danh sách lựa chọn mở xuống nhẹ nhàng trong 0,12 giây (Hình 4.23). Nếu người dùng bấm ra vùng trống bên ngoài, danh sách tự đóng lại. Ngay khi bấm chọn một tiêu chí cụ thể, lưới phim cập nhật tức thì sang trạng thái đã lọc (0,2 giây) mà không cần thêm thao tác bấm nút áp dụng.

![Hệ thống sáu bộ lọc đóng mở của trang Khám phá cho cả trạng thái khách và thành viên](anh/22-bo-loc-da-dieu-kien-ic7-24-bien-the.png)

*Hình 4.22. Hệ thống sáu bộ lọc đóng mở của trang Khám phá cho cả trạng thái khách và thành viên.*

![Thiết lập mở danh sách tùy chọn khi bấm vào ô Sắp xếp bằng hiệu ứng mờ dần 0,12 giây](anh/23-tuong-tac-mo-bo-loc-ic7-120ms.png)

*Hình 4.23. Thiết lập mở danh sách tùy chọn khi bấm vào ô Sắp xếp bằng hiệu ứng mờ dần 0,12 giây.*

### 4.5.2. Khóa phạm vi quốc gia, gỡ thẻ lọc và trạng thái không có kết quả

Để người dùng luôn biết mình đang duyệt phạm vi phim nào và dễ dàng mở rộng lại danh sách, trang Khám phá xử lý rõ ba tình huống phổ biến:

- **Giữ cố định quốc gia trên danh mục Phim Việt Nam:** Khi mở từ hàng **Phim Việt Nam**, ô thứ tư hiện nhãn **Quốc gia · Cố định** với giá trị **Việt Nam** và không cho đổi sang nước khác (Hình 4.24). Nhờ đó người dùng có thể lọc thêm theo phim lẻ, thể loại hay năm phát hành mà không lo thoát khỏi nhóm phim Việt.
- **Gỡ từng thẻ điều kiện hoặc xóa tất cả bộ lọc:** Khi bật nhiều tiêu chí cùng lúc, từng điều kiện hiện thành một thẻ nhỏ có dấu **×** ngay dưới thanh lọc, đi kèm nút **Xóa tất cả bộ lọc** bên phải (Hình 4.25). Bấm dấu **×** trên một thẻ hoặc bấm nút xóa tất cả sẽ gỡ điều kiện và đưa lưới phim về danh sách đầy đủ trong 0,2 giây.
- **Hướng dẫn khi không tìm thấy phim:** Nếu từ khóa hoặc tổ hợp lọc không trả về kết quả nào, trang vẫn giữ đường dẫn **Trang chủ > Khám phá**, hiển thị thông báo **Chưa tìm thấy phim** cùng lời gợi ý giảm bộ lọc và nút **Khám phá tất cả phim** (Hình 4.26). Bấm nút này sẽ đưa người dùng về lại toàn bộ danh mục để tránh rơi vào ngõ cụt.

![Ô Quốc gia được giữ cố định ở lựa chọn Việt Nam khi mở danh mục Phim Việt Nam](anh/24-quoc-gia-co-dinh-02c-vietnam.png)

*Hình 4.24. Ô Quốc gia được giữ cố định ở lựa chọn Việt Nam khi mở danh mục Phim Việt Nam.*

![Tương tác gỡ thẻ lọc Thể loại: Hành động trên bản khách (trên) và giao diện danh mục đã lọc của thành viên (dưới)](anh/25-the-loc-chips-02b-va-02k.png)

*Hình 4.25. Tương tác gỡ thẻ lọc Thể loại: Hành động trên bản khách (trên) và giao diện danh mục đã lọc của thành viên (dưới).*

![Trang danh sách trống kèm đường dẫn Trang chủ (trái) và thiết lập nút Khám phá tất cả phim quay về danh mục đầy đủ (phải)](anh/26-danh-sach-trong-02e-va-thong-so.png)

*Hình 4.26. Trang danh sách trống kèm đường dẫn Trang chủ (trái) và thiết lập nút Khám phá tất cả phim quay về danh mục đầy đủ (phải).*

*Bảng 4.3. Tóm tắt các tương tác chính trên trang chủ và trang khám phá.*

| Khu vực | Thao tác của người dùng | Phản hồi của giao diện |
| --- | --- | --- |
| Banner nổi bật | Bấm mũi tên trái/phải, ba dấu chấm, Chi tiết hoặc Xem trailer | Chuyển mượt giữa ba phim (0,25 – 0,28 giây), giữ cố định nút; mở trang chi tiết hoặc hộp thoại trailer. |
| Sáu hàng phim | Kéo ngang, bấm mũi tên hai mép hoặc bấm Xem tất cả | Cuộn ngang trong từng hàng (0,36 giây) hoặc mở trang danh mục đầy đủ (0,22 giây). |
| Ô xem nhanh | Giữ chuột trên thẻ phim 0,25 giây; rời chuột hoặc bấm vào thẻ | Hiện ô tóm tắt ngay cạnh poster (0,15 giây); tự đóng khi rời chuột; bấm mở trang giới thiệu phim. |
| Lên đầu trang | Bấm nút mũi tên neo ở góc dưới bên phải | Cuộn mượt về lại đầu trang trong 0,4 giây. |
| Thanh sáu bộ lọc | Bấm mở ô lọc, chọn giá trị hoặc bấm ra ngoài | Mở hoặc đóng danh sách trong 0,12 giây; chọn tiêu chí cập nhật ngay lưới phim (0,2 giây). |
| Thẻ lọc và danh sách trống | Bấm dấu × trên thẻ, Xóa tất cả bộ lọc hoặc Khám phá tất cả phim | Gỡ điều kiện lọc và quay về danh sách phim đầy đủ (0,2 giây); riêng Phim Việt Nam khóa cố định quốc gia. |

## 4.6. Tương tác trang giới thiệu phim, đánh giá và hộp thoại

### 4.6.1. Mở trình phát, chọn tập và chuyển phần phim bộ

Trang giới thiệu phim là điểm trung gian trước khi người dùng bắt đầu xem, áp dụng cho cả phim lẻ và phim bộ ở hai vai trò khách và thành viên. Ngay dưới phần thông tin phim, bấm nút **Xem ngay** (hoặc **Xem tiếp** kèm số tập nếu đã có tiến độ) sẽ chuyển sang trang xem phim bằng hiệu ứng mờ dần 0,22 giây (Hình 4.27).

Với phim bộ một phần như **Tết ở Làng Địa Ngục**, toàn bộ 12 tập được bày theo lưới ngay dưới khối giới thiệu để người dùng bấm chọn trực tiếp tập muốn mở (Hình 4.28). Vì bộ phim này nằm sẵn trong danh sách theo dõi của tài khoản mẫu, nút **Theo dõi** hiển thị ngay trạng thái đã lưu có dấu tích màu đỏ hồng. Với phim bộ nhiều phần như **Khi Cuộc Đời Cho Bạn Quả Quýt**, thanh chọn phần cho phép bấm chuyển trực tiếp giữa **Phần 1** (Tập 1 đến 4) và **Phần 4** (Tập 13 đến 16) ngay trên trang mà không làm mất ngữ cảnh (Hình 4.29).

![Thao tác bấm nút Xem ngay trên trang giới thiệu phim chuyển sang trang trình phát (0,22 giây)](anh/27-chi-tiet-03b-xem-ngay-220ms.png)

*Hình 4.27. Thao tác bấm nút Xem ngay trên trang giới thiệu phim chuyển sang trang trình phát (0,22 giây).*

![Trang giới thiệu phim bộ Tết ở Làng Địa Ngục với nút Theo dõi ở trạng thái đã lưu (dấu tích) và lưới chọn 12 tập](anh/28-chi-tiet-phim-bo-03j-tet-o-lang-dia-nguc.png)

*Hình 4.28. Trang giới thiệu phim bộ Tết ở Làng Địa Ngục với nút Theo dõi ở trạng thái đã lưu (dấu tích) và lưới chọn 12 tập.*

![Chuyển danh sách tập giữa Phần 1 (trái) và Phần 4 (phải) trên trang giới thiệu phim bộ nhiều phần](anh/29-chuyen-phan-phim-bo-03f-va-03e.png)

*Hình 4.29. Chuyển danh sách tập giữa Phần 1 (trái) và Phần 4 (phải) trên trang giới thiệu phim bộ nhiều phần.*

### 4.6.2. Xem trailer và thao tác theo dõi theo vai trò người dùng

Bấm nút **Trailer** cạnh nút xem hoặc bấm vào khung **Trailer chính thức** ở cột phải sẽ mở hộp thoại phát trailer ngay trên nền tối phủ mờ (0,15 – 0,18 giây, Hình 4.30). Khi đóng hộp thoại bằng nút dấu **×** hoặc bấm ra vùng nền xung quanh, người dùng trở về đúng vị trí đang đọc trên trang phim.

Riêng nút **Theo dõi** có phản hồi khác nhau tùy người dùng đã đăng nhập hay chưa. Khi khách bấm **Theo dõi**, hộp thoại **Đăng nhập để theo dõi** mở ngay trên trang phim kèm nút **Đăng nhập ngay** (dẫn sang trang đăng nhập) và nút **Để sau** (đóng hộp thoại để tiếp tục xem thông tin, Hình 4.31). Khi thành viên bấm **Theo dõi**, nút đổi trạng thái ngay tại chỗ từ biểu tượng dấu trang sang dấu tích **✓ Theo dõi** màu đỏ hồng trên nền đậm, đồng thời hiện thông báo ngắn *"Đã thêm vào danh sách theo dõi."* rồi tự tắt sau 2,2 giây (Hình 4.32). Bấm thêm lần nữa sẽ bỏ lưu phim, hiện thông báo *"Đã bỏ theo dõi phim."* và đưa nút trở lại trạng thái ban đầu.

![Bấm nút Trailer mở hộp thoại phát trailer ngay trên trang phim (trái) và giao diện hộp thoại trailer (phải)](anh/30-mo-trailer-03b-va-modal-m1.png)

*Hình 4.30. Bấm nút Trailer mở hộp thoại phát trailer ngay trên trang phim (trái) và giao diện hộp thoại trailer (phải).*

![Khách bấm nút Theo dõi mở hộp thoại nhắc đăng nhập (trái) và chi tiết hai lựa chọn trong hộp thoại (phải)](anh/31-theo-doi-khach-03a-va-modal-m2.png)

*Hình 4.31. Khách bấm nút Theo dõi mở hộp thoại nhắc đăng nhập (trái) và chi tiết hai lựa chọn trong hộp thoại (phải).*

![Bốn trạng thái chuyển đổi của nút Theo dõi khi thêm hoặc bỏ phim khỏi danh sách, kèm thanh thông báo tự ẩn sau 2,2 giây](anh/32-nut-theo-doi-ic11-cap-nhat.png)

*Hình 4.32. Bốn trạng thái chuyển đổi của nút Theo dõi khi thêm hoặc bỏ phim khỏi danh sách, kèm thanh thông báo tự ẩn sau 2,2 giây.*

### 4.6.3. Chấm điểm sao, gửi bình luận và duyệt phim cùng thể loại

Khu vực **Đánh giá & Bình luận** cho phép cả khách và thành viên đọc, lọc bình luận theo số sao và sắp xếp theo thời gian bằng cùng kiểu ô chọn nền tối. Với khách, nút **Đăng nhập** đặt cạnh bảng điểm dẫn về trang đăng nhập. Với thành viên, người dùng bấm chọn từ 1 đến 5 ngôi sao; số sao đã chọn sáng màu vàng ngay lập tức và cập nhật nhãn tương ứng (Hình 4.33, trái). Sau khi viết cảm nhận và bấm **Gửi đánh giá**, trang cập nhật điểm trung bình (ví dụ tăng từ 4,5 lên 4,7), hiện bình luận mới của Minh Quân ngay đầu danh sách kèm thông báo xác nhận (Hình 4.33, phải). Bên dưới cùng, hàng **Phim cùng thể loại** giữ cùng thao tác cuộn ngang và nút **Xem tất cả**.

![Bộ chọn từ 1 đến 5 sao đổi màu ngay khi bấm (trái) và kết quả sau khi gửi đánh giá mới lên danh sách bình luận (phải)](anh/33-chon-sao-ic4-va-gui-danh-gia-03b-03g.png)

*Hình 4.33. Bộ chọn từ 1 đến 5 sao đổi màu ngay khi bấm (trái) và kết quả sau khi gửi đánh giá mới lên danh sách bình luận (phải).*

## 4.7. Tương tác trang xem phim và trình phát mô phỏng

### 4.7.1. Phát, tạm dừng, tua nhanh, chỉnh âm lượng và cài đặt trình phát

Trên trang xem phim, khung phát tỉ lệ 16:9 đặt ở đầu trang, phía dưới có tên phim, nút **Trailer**, đường dẫn quay về trang giới thiệu và danh sách tập (với phim bộ). Bấm nút phát lớn giữa khung hình hoặc nút phát/tạm dừng ở góc dưới trái sẽ chuyển qua lại giữa hai trạng thái tạm dừng và đang phát bằng hiệu ứng mờ dần 0,15 giây (Hình 4.34). Với phim bộ, người dùng chuyển tập nhanh bằng nút **Tập trước**, **Tập tiếp theo** hoặc bấm trực tiếp vào thẻ tập bên dưới.

![Bấm nút phát giữa màn hình chuyển trình phát từ trạng thái tạm dừng sang đang phát (0,15 giây)](anh/34-phat-tam-dung-04a-04b-150ms.png)

*Hình 4.34. Bấm nút phát giữa màn hình chuyển trình phát từ trạng thái tạm dừng sang đang phát (0,15 giây).*

Ngay trên thanh điều khiển dưới đáy khung phát, nhóm xây dựng đầy đủ các thao tác quen thuộc mà không cần rời khỏi màn hình xem:

- **Tua lùi hoặc tua tới 10 giây và mở cài đặt trình phát:** Người dùng bấm vào hai nút tua ±10 giây hoặc nhấn phím mũi tên trái/phải trên bàn phím; dấu hiệu **-10s** hoặc **+10s** hiện thoáng qua khung hình (0,12 giây) rồi tự biến mất sau 0,7 giây. Bấm biểu tượng bánh răng sẽ mở bảng **Cài đặt trình phát** gồm ba mục **Phụ đề**, **Chất lượng** và **Thuyết minh**; bấm vào từng mục sẽ xổ các lựa chọn tương ứng và tự đóng khi bấm ra ngoài khung cài đặt (Hình 4.35).
- **Điều chỉnh âm lượng và tắt tiếng nhanh:** Thanh âm lượng hỗ trợ bốn mức minh họa (100%, 65%, 30% và tắt tiếng). Người dùng bấm dọc thanh trượt để đổi mức âm, hoặc bấm vào biểu tượng loa hay nhấn phím **M** trên bàn phím để tắt và bật tiếng ngay lập tức với chuyển động mượt 0,16 giây (Hình 4.36).

![Các trạng thái của thanh điều khiển trình phát gồm tua ±10 giây và menu cài đặt Phụ đề, Chất lượng, Thuyết minh](anh/35-thanh-dieu-khien-trinh-phat-ic10.png)

*Hình 4.35. Các trạng thái của thanh điều khiển trình phát gồm tua ±10 giây và menu cài đặt Phụ đề, Chất lượng, Thuyết minh.*

![Bốn mức điều chỉnh âm lượng cùng thao tác tắt tiếng nhanh bằng nút loa hoặc phím M](anh/36-thanh-am-luong-ic12-phim-m.png)

*Hình 4.36. Bốn mức điều chỉnh âm lượng cùng thao tác tắt tiếng nhanh bằng nút loa hoặc phím M.*

### 4.7.2. Phóng toàn màn hình và thoát về đúng phim đang xem

Khi bấm vào nút phóng toàn màn hình ở góc dưới cùng bên phải thanh điều khiển, khung phát mở rộng mượt trong 0,25 giây sang chế độ toàn màn hình (Hình 4.37). Nhóm tách riêng vùng bấm toàn màn hình theo từng bộ phim (chẳng hạn phim lẻ thông thường và nhánh riêng của **Hai Phượng**, Hình 4.39) để khi phóng to luôn hiển thị đúng khung hình đang xem.

Ở chế độ toàn màn hình, người dùng có thể bấm nút thu nhỏ ở góc dưới bên phải hoặc nhấn phím **Esc** trên bàn phím để quay trở lại chính xác trang xem phim trước đó, ngay cả khi trước lúc phóng to vừa mở bảng cài đặt hoặc vừa tua nhanh (Hình 4.38). Các thông số chính của trang giới thiệu phim và trình phát được tổng hợp tại Bảng 4.4.

![Bấm nút Toàn màn hình phóng khung phát sang chế độ toàn màn hình bằng chuyển động mượt 0,25 giây](anh/37-toan-man-hinh-hit-fullscreen-04a-04g.png)

*Hình 4.37. Bấm nút Toàn màn hình phóng khung phát sang chế độ toàn màn hình bằng chuyển động mượt 0,25 giây.*

![Hai cách thoát chế độ toàn màn hình về đúng trang trước đó: nhấn phím Esc (trên) hoặc bấm nút thu nhỏ (dưới)](anh/38-thoat-toan-man-hinh-esc-va-nut-thu-nho.png)

*Hình 4.38. Hai cách thoát chế độ toàn màn hình về đúng trang trước đó: nhấn phím Esc (trên) hoặc bấm nút thu nhỏ (dưới).*

![Trang xem phim lẻ Hai Phượng (trái) và chế độ toàn màn hình tương ứng của cùng bộ phim (phải)](anh/39-nhanh-xem-va-toan-man-hinh-hai-phuong-04l-04n.png)

*Hình 4.39. Trang xem phim lẻ Hai Phượng (trái) và chế độ toàn màn hình tương ứng của cùng bộ phim (phải).*

*Bảng 4.4. Tóm tắt các tương tác chính của trang giới thiệu phim và trình phát.*

| Khu vực | Thao tác của người dùng | Phản hồi của giao diện |
| --- | --- | --- |
| Mở phim và đổi phần | Bấm Xem ngay, Xem tiếp, chọn tập hoặc đổi Phần 1 / Phần 4 | Chuyển sang trình phát tương ứng (0,22 giây) hoặc cập nhật ngay lưới tập của phần được chọn. |
| Xem trailer | Bấm nút Trailer hoặc khung Trailer chính thức; bấm dấu × | Mở hộp thoại trailer trên nền tối mờ (0,15 – 0,18 giây) và đóng về đúng vị trí đang đọc. |
| Theo dõi phim | Bấm nút Theo dõi (khách và thành viên) | Khách nhận hộp thoại nhắc đăng nhập; thành viên đổi nút sang ✓ Theo dõi kèm thông báo tự tắt sau 2,2 giây. |
| Đánh giá và bình luận | Bấm chọn 1–5 sao, lọc bình luận và bấm Gửi đánh giá | Ngôi sao sáng ngay khi bấm; gửi xong cập nhật điểm trung bình và thêm bình luận mới lên đầu danh sách. |
| Phát, tua và cài đặt | Bấm phát/tạm dừng, tua ±10s (hoặc phím ← / →), bấm bánh răng | Đổi trạng thái phát (0,15 giây); hiện dấu ±10s trong 0,7 giây; mở menu chọn Phụ đề, Chất lượng, Thuyết minh. |
| Âm lượng và toàn màn hình | Bấm thanh âm lượng, phím M; bấm toàn màn hình, nút thu nhỏ hoặc Esc | Chỉnh bốn mức âm hoặc tắt tiếng mượt (0,16 giây); phóng toàn màn hình (0,25 giây) và thoát về đúng trang gốc. |

## 4.8. Tương tác khu vực quản lý tài khoản

### 4.8.1. Điều hướng chung giữa các trang tài khoản

Khu vực quản lý tài khoản tập hợp bốn trang dành riêng cho thành viên sau khi đăng nhập gồm **Trang cá nhân**, **Lịch sử xem**, **Theo dõi** và **Cài đặt**, đi kèm hệ thống mười một thanh thông báo ngắn dùng chung toàn website (Hình 4.40 và Hình 4.41).

![Tổng quan khu vực quản lý tài khoản (phần 1: Trang cá nhân, Lịch sử xem, Theo dõi, Cài đặt và các thanh thông báo ngắn)](anh/40-tong-quan-cum-5-phan-1.png)

*Hình 4.40. Tổng quan khu vực quản lý tài khoản (phần 1: Trang cá nhân, Lịch sử xem, Theo dõi, Cài đặt và các thanh thông báo ngắn).*

![Tổng quan khu vực quản lý tài khoản (phần 2: các trạng thái lọc, trạng thái trống của Lịch sử xem và bản chuyển ngôn ngữ của trang Cài đặt)](anh/41-tong-quan-cum-5-phan-2.png)

*Hình 4.41. Tổng quan khu vực quản lý tài khoản (phần 2: các trạng thái lọc, trạng thái trống của Lịch sử xem và bản chuyển ngôn ngữ của trang Cài đặt).*

Cả bốn trang dùng chung một cột điều hướng nằm cố định bên trái. Khi người dùng bấm sang mục khác, nội dung bên phải đổi mượt mà và vạch nổi bật dịch sang đúng trang đang mở (Hình 4.42). Đường dẫn **Trang chủ > Tài khoản** phía trên tiêu đề cho phép quay nhanh về trang chủ bất cứ lúc nào.

![Luồng chuyển đổi giữa bốn trang tài khoản từ cột điều hướng bên trái trên Trang cá nhân](anh/42-luong-dieu-huong-flow-5.png)

*Hình 4.42. Luồng chuyển đổi giữa bốn trang tài khoản từ cột điều hướng bên trái trên Trang cá nhân.*

### 4.8.2. Xem và chỉnh sửa thông tin trên trang cá nhân

Mặc định, **Trang cá nhân** hiển thị tên hiển thị, email và ngày tham gia ở dạng chỉ đọc để tránh người dùng vô tình chạm nhầm làm đổi thông tin. Khi bấm nút **Chỉnh sửa**, trường **Tên hiển thị** chuyển sang ô nhập liệu ngay tại chỗ mà không cần bật hộp thoại riêng hay tải lại trang (Hình 4.43). Sau đó, người dùng bấm **Hủy** để giữ nguyên tên cũ, hoặc bấm **Lưu thay đổi** để quay lại chế độ xem kèm thông báo ngắn *"Đã cập nhật thông tin."*.

![Chuyển đổi hai chiều giữa chế độ xem hồ sơ (trái) và chế độ chỉnh sửa tên hiển thị tại chỗ (phải) trên Trang cá nhân](anh/43-trang-ca-nhan-12a-12b.png)

*Hình 4.43. Chuyển đổi hai chiều giữa chế độ xem hồ sơ (trái) và chế độ chỉnh sửa tên hiển thị tại chỗ (phải) trên Trang cá nhân.*

### 4.8.3. Lọc trạng thái, rê chuột và xóa từng mục trong Lịch sử xem

Ở đầu trang **Lịch sử xem**, ba nút lọc **Tất cả**, **Đang xem** và **Đã xem xong** cho phép thu hẹp danh sách theo tiến độ (Hình 4.44). Nút đang chọn luôn đi kèm dấu tích (**✓**) bên cạnh màu nền riêng để người dùng dễ phân biệt trạng thái, kể cả khi nhìn lướt nhanh.

![Chuyển đổi giữa ba bộ lọc Tất cả, Đang xem, Đã xem xong và màn hình trạng thái trống của Lịch sử xem](anh/44-bo-loc-lich-su-xem-13a-13d.png)

*Hình 4.44. Chuyển đổi giữa ba bộ lọc Tất cả, Đang xem, Đã xem xong và màn hình trạng thái trống của Lịch sử xem.*

Khi người dùng rê chuột lên một hàng phim bất kỳ trong danh sách, kích thước hàng vẫn giữ nguyên, viền sáng nhẹ hơn và nút **Xóa khỏi lịch sử** (biểu tượng thùng rác) hiện ra tách biệt ở ngoài mép phải thẻ (Hình 4.45 và Hình 4.46). Khi rời chuột khỏi hàng, nút tự ẩn đi nhẹ nhàng (0,12 giây). Cách đặt nút xóa ở ngoài mép thẻ giúp tách riêng thao tác xóa khỏi nút **Xem tiếp** hoặc **Mở lại**, giảm khả năng bấm nhầm khi người dùng chỉ muốn mở lại phim.

Khi bấm vào nút xóa, chỉ riêng mục đó biến mất khỏi danh sách; các hàng phía dưới trượt lên mượt mà (0,2 giây) và số lượng mục hiển thị phía trên tự giảm theo (từ 3 xuống 2 rồi xuống 1). Nếu xóa hết mục cuối cùng, trang tự chuyển sang màn hình lịch sử trống kèm nút **Khám phá phim** dẫn về danh mục. Ngoài ra, bấm **Xem tiếp** hoặc **Mở lại** trên từng hàng sẽ đưa người dùng thẳng tới trình phát của đúng phim đó.

![Mạng chuyển đổi các trạng thái rê chuột và xóa từng hàng phim trên danh sách Lịch sử xem](anh/45-bang-lich-su-ic13-day-tuong-tac.png)

*Hình 4.45. Mạng chuyển đổi các trạng thái rê chuột và xóa từng hàng phim trên danh sách Lịch sử xem.*

![Thiết lập chuyển động khi xóa một mục khỏi lịch sử (trái) và khi rời chuột khỏi hàng phim (phải)](anh/46-thong-so-tuong-tac-ic13.png)

*Hình 4.46. Thiết lập chuyển động khi xóa một mục khỏi lịch sử (trái) và khi rời chuột khỏi hàng phim (phải).*

### 4.8.4. Sắp xếp và bỏ theo dõi từng phim trên trang Theo dõi

Trang **Theo dõi** tập hợp bốn tựa phim thành viên đã lưu để xem sau (**Thám Tử Kiên**, **Mai**, **Tết ở Làng Địa Ngục**, **Tears of Steel**). Ở phía trên lưới phim, ô sắp xếp cho phép chuyển giữa thứ tự theo năm phát hành mới nhất hoặc mới thêm vào theo dõi, với kiểu thả xuống nền tối đồng bộ cùng trang Khám phá. Bấm trực tiếp vào poster hoặc tên phim sẽ mở trang giới thiệu tương ứng (Hình 4.47).

![Liên kết mở trang giới thiệu phim từ từng thẻ trên trang Theo dõi (trái) và nút Khám phá phim ở trạng thái trống (phải)](anh/47-trang-theo-doi-14a-14b.png)

*Hình 4.47. Liên kết mở trang giới thiệu phim từ từng thẻ trên trang Theo dõi (trái) và nút Khám phá phim ở trạng thái trống (phải).*

Ở góc trên bên phải mỗi thẻ có nút **Bỏ theo dõi** mang dấu **×**. Khi rê chuột tới nút này, nền nút đổi sang đỏ đặc trong 0,14 giây để cảnh báo rõ thao tác gỡ phim. Nhờ thiết kế đầy đủ mười lăm tổ hợp còn lại của bốn thẻ phim (Hình 4.48), người dùng trên bản mẫu có thể bấm bỏ bất kỳ phim nào theo bất kỳ thứ tự nào: chỉ riêng phim đó biến mất, các thẻ còn lại dồn mượt sang trái (0,22 giây) và bộ đếm phía trên tự giảm từ 4 xuống 3, 2, 1. Khi gỡ nốt phim cuối cùng, giao diện tự chuyển sang trang theo dõi trống kèm nút **Khám phá phim**.

![Mười lăm trạng thái xóa từng phim theo mọi thứ tự trên lưới Theo dõi (trái) và nút Bỏ theo dõi đổi nền đỏ khi rê chuột (phải)](anh/48-luoi-theo-doi-ic15-va-nut-xoa-ic1.png)

*Hình 4.48. Mười lăm trạng thái xóa từng phim theo mọi thứ tự trên lưới Theo dõi (trái) và nút Bỏ theo dõi đổi nền đỏ khi rê chuột (phải).*

### 4.8.5. Tùy chỉnh trên trang Cài đặt và hệ thống thông báo ngắn

Trang **Cài đặt** gom các tùy chọn về ngôn ngữ, trình phát, thông báo và đổi mật khẩu. Người dùng có thể đổi giữa Tiếng Việt và Tiếng Anh ngay trong phần **Ngôn ngữ hiển thị** hoặc bằng nút **VI | EN** ở đầu trang (Hình 4.49). Khi chuyển sang tiếng Anh, toàn bộ nhãn trang Cài đặt đổi sang tiếng Anh kèm thanh thông báo góc dưới phải; khi chuyển ngược về tiếng Việt, trang hiện thông báo *"Đã chuyển sang Tiếng Việt."* rồi tự ẩn sau 2,2 giây.

![Luồng chuyển đổi ngôn ngữ hai chiều trên trang Cài đặt giữa tiếng Việt và tiếng Anh kèm thông báo xác nhận](anh/49-cai-dat-chuyen-ngu-15-21c-switchedvi.png)

*Hình 4.49. Luồng chuyển đổi ngôn ngữ hai chiều trên trang Cài đặt giữa tiếng Việt và tiếng Anh kèm thông báo xác nhận.*

Ba công tắc gạt cho phép bật hoặc tắt tự động phát tập tiếp theo và các thông báo phim mới bằng chuyển động trượt mượt trong 0,16 giây; ba ô chọn thả xuống giữ chung kiểu nền tối để chỉnh ngôn ngữ, chất lượng mặc định và phụ đề mặc định (Hình 4.50). Ở khối **Đổi mật khẩu**, bấm nút xác nhận sẽ hiện dòng *"Đã lưu mật khẩu mới."* rồi tự trở về trạng thái bình thường sau 2,2 giây (Hình 4.51).

Xuyên suốt toàn bộ Rạp Nhà, nhóm dùng chung mười một thanh thông báo ngắn cho các thao tác thành công như thêm hoặc bỏ theo dõi, lưu cài đặt, cập nhật hồ sơ, gửi bình luận, đăng xuất, xóa lịch sử, đổi mật khẩu, đổi ngôn ngữ và gửi lại mã OTP (Hình 4.52). Tất cả đều hiện ở góc dưới phải mà không che vùng làm việc chính và tự tắt sau 2,2 giây nên người dùng không cần mất thêm thao tác bấm đóng.

![Công tắc gạt bật tắt trên trang Cài đặt (trái) và các ô chọn thả xuống ngôn ngữ, chất lượng, phụ đề (phải)](anh/50-cong-tac-ic3-va-dropdown-ic8.png)

*Hình 4.50. Công tắc gạt bật tắt trên trang Cài đặt (trái) và các ô chọn thả xuống ngôn ngữ, chất lượng, phụ đề (phải).*

![Phản hồi xác nhận ngay cạnh nút Đổi mật khẩu (trái) và thiết lập tự trở về trạng thái chờ sau 2,2 giây (phải)](anh/51-doi-mat-khau-ic11-va-after-delay.png)

*Hình 4.51. Phản hồi xác nhận ngay cạnh nút Đổi mật khẩu (trái) và thiết lập tự trở về trạng thái chờ sau 2,2 giây (phải).*

![Mười một thanh thông báo ngắn dùng chung toàn website (trái) và thiết lập tự đóng sau 2,2 giây (phải)](anh/52-he-thong-11-toast-h4a-h4k.png)

*Hình 4.52. Mười một thanh thông báo ngắn dùng chung toàn website (trái) và thiết lập tự đóng sau 2,2 giây (phải).*

## 4.9. Tương tác chân trang và các trang thông tin, hỗ trợ

### 4.9.1. Chân trang và trang báo lỗi 404

Chân trang xuất hiện cố định ở cuối mọi màn hình với năm liên kết **Giới thiệu**, **Liên hệ**, **Hướng dẫn sử dụng**, **Câu hỏi thường gặp** và **Điều khoản** (Hình 4.53). Nhóm thiết kế bốn phiên bản chân trang theo đúng vai trò khách hoặc thành viên và hai ngôn ngữ, nên khi người dùng mở các trang hỗ trợ, trạng thái đăng nhập và ngôn ngữ hiện tại vẫn được giữ nguyên. Nếu người dùng mở phải một đường dẫn không tồn tại, trang lỗi **404** thông báo ngắn gọn và đặt nút **Về trang chủ** ngay giữa màn hình để quay lại đúng trang chủ hiện hành.

![Tổng quan các liên kết từ chân trang tới năm trang thông tin, hỗ trợ và trang báo lỗi 404 cho cả khách lẫn thành viên](anh/53-tong-quan-cum-6-footer-404.png)

*Hình 4.53. Tổng quan các liên kết từ chân trang tới năm trang thông tin, hỗ trợ và trang báo lỗi 404 cho cả khách lẫn thành viên.*

### 4.9.2. Trang Giới thiệu & Liên hệ và Điều khoản sử dụng

Trên trang **Giới thiệu & Liên hệ**, sau khi điền góp ý vào biểu mẫu phản hồi nhanh và bấm gửi, một hộp thoại xác nhận **Đã gửi phản hồi thành công** xuất hiện trên nền tối mờ và đóng lại khi bấm **Đóng** hoặc bấm ra ngoài (Hình 4.54). Cột phải đặt sẵn hai lối tắt sang **Hướng dẫn sử dụng** và **Câu hỏi thường gặp**. Ở trang **Điều khoản sử dụng**, người dùng có thể quay về đầu website qua đường dẫn **Trang chủ** hoặc bấm **Liên hệ nhóm** ở cuối trang để mở ngay khối liên hệ.

![Luồng gửi biểu mẫu mở hộp thoại phản hồi thành công trên trang Giới thiệu & Liên hệ và các lối nối chéo sang trang hỗ trợ](anh/54-gioi-thieu-lien-he-16a-m4a-dieu-khoan.png)

*Hình 4.54. Luồng gửi biểu mẫu mở hộp thoại phản hồi thành công trên trang Giới thiệu & Liên hệ và các lối nối chéo sang trang hỗ trợ.*

### 4.9.3. Trang Hướng dẫn sử dụng và cơ chế kiểm tra đăng nhập

Trang **Hướng dẫn sử dụng** có nút **Khám phá Trang chủ** ở đầu trang, liên kết hai chiều với trang **Giới thiệu & Liên hệ** và **Câu hỏi thường gặp** (Hình 4.55), cùng sáu thẻ tác vụ nhanh để người dùng mới bấm vào thử ngay từng chức năng chính.

Điểm đáng chú ý là sáu thẻ này phản ánh đúng cơ chế phân quyền của website (Hình 4.56): khi đã đăng nhập, cả sáu thẻ đều mở thẳng đúng trang đích gồm cả **Theo dõi**, **Lịch sử xem** và **Cài đặt**; còn khi là khách, ba thẻ công khai (tìm phim, lọc danh mục, dùng trình phát) hoạt động bình thường nhưng ba thẻ liên quan đến dữ liệu cá nhân sẽ tự động chuyển hướng sang trang **Đăng nhập**.

![Liên kết qua lại giữa trang Hướng dẫn sử dụng với trang Giới thiệu & Liên hệ và Câu hỏi thường gặp](anh/55-huong-dan-su-dung-17a-dieu-huong.png)

*Hình 4.55. Liên kết qua lại giữa trang Hướng dẫn sử dụng với trang Giới thiệu & Liên hệ và Câu hỏi thường gặp.*

![So sánh ba thẻ tác vụ cá nhân trên trang Hướng dẫn sử dụng: thành viên mở thẳng trang đích (trái) và khách được chuyển sang trang Đăng nhập (phải)](anh/56-bao-ve-tuyen-route-guard-17a-17b.png)

*Hình 4.56. So sánh ba thẻ tác vụ cá nhân trên trang Hướng dẫn sử dụng: thành viên mở thẳng trang đích (trái) và khách được chuyển sang trang Đăng nhập (phải).*

### 4.9.4. Đóng mở câu hỏi trên trang Câu hỏi thường gặp

Trang **Câu hỏi thường gặp** xếp năm câu hỏi thành danh sách đóng mở độc lập. Khi bấm vào tiêu đề một câu hỏi, mũi tên ở mép phải xoay ngược 180 độ, viền thẻ sáng rõ hơn và phần câu trả lời mở ra mượt mà trong 0,18 giây (Hình 4.57). Nhờ tách độc lập từng mục, người dùng có thể mở nhiều câu trả lời cùng lúc để so sánh mà không làm tải lại trang. Bảng 4.5 tóm tắt các tương tác chính của khu vực tài khoản và hỗ trợ.

![Trạng thái đóng mở của từng câu hỏi thường gặp (trái) và thiết lập chuyển động mượt 0,18 giây khi bấm (phải)](anh/57-cau-hoi-thuong-gap-ic2-accordion.png)

*Hình 4.57. Trạng thái đóng mở của từng câu hỏi thường gặp (trái) và thiết lập chuyển động mượt 0,18 giây khi bấm (phải).*

*Bảng 4.5. Tóm tắt các tương tác chính của khu vực tài khoản và các trang hỗ trợ.*

| Khu vực | Thao tác của người dùng | Phản hồi của giao diện |
| --- | --- | --- |
| Điều hướng tài khoản | Bấm chọn mục trên cột trái hoặc Trang chủ | Chuyển mượt giữa bốn trang tài khoản và làm nổi bật trang đang mở. |
| Trang cá nhân | Bấm Chỉnh sửa, sau đó Hủy hoặc Lưu thay đổi | Mở ô đổi tên ngay tại chỗ; lưu xong quay lại chế độ xem kèm thông báo ngắn. |
| Lịch sử xem | Chọn ba nút lọc; rê chuột lên hàng và bấm nút xóa | Bộ lọc hiện dấu tích; nút xóa hiện ở ngoài mép phải; xóa từng mục giảm số đếm mượt (0,2 giây) và chuyển trang trống khi xóa hết. |
| Theo dõi | Đổi cách sắp xếp; rê chuột và bấm dấu × trên thẻ phim | Nút xóa đổi nền đỏ (0,14 giây); xóa riêng từng phim dồn thẻ sang trái (0,22 giây), giảm số đếm và chuyển trang trống khi xóa hết. |
| Cài đặt và Thông báo | Gạt công tắc, chọn danh sách, đổi ngôn ngữ hoặc đổi mật khẩu | Công tắc trượt mượt (0,16 giây); đổi ngôn ngữ hai chiều và mọi thông báo ngắn đều tự tắt sau 2,2 giây. |
| Hỗ trợ và FAQ | Gửi phản hồi; bấm sáu thẻ hướng dẫn; bấm câu hỏi FAQ | Mở hộp thoại xác nhận; thẻ cá nhân tự chuyển sang Đăng nhập nếu là khách; câu hỏi FAQ đóng mở mượt (0,18 giây). |

## 4.10. Tổng hợp thành phần tương tác, phạm vi bản mẫu và đề xuất cải tiến

### 4.10.1. Tổng hợp mười lăm nhóm thành phần tương tác tái sử dụng

Thay vì phải nhân bản rất nhiều màn hình cho từng thay đổi nhỏ như bật công tắc, chọn số sao hay xóa một thẻ phim, nhóm tách toàn bộ phản hồi lặp lại thành mười lăm nhóm thành phần tái sử dụng (tổng cộng 128 trạng thái) đặt tập trung ở cụm riêng, kết hợp cùng thanh đầu trang, chân trang và nút **Lên đầu trang** (Hình 4.58, Hình 4.59 và Hình 4.60). Cách làm này giúp bản mẫu gọn gàng, dễ chỉnh sửa đồng loạt và giữ nhịp chuyển động nhất quán trên mọi màn hình (Bảng 4.6).

![Tổng quan cụm thành phần tương tác tái sử dụng dùng chung cho toàn bộ bản mẫu Rạp Nhà](anh/58-tong-quan-cum-7-ui-kit-ic1-ic14.png)

*Hình 4.58. Tổng quan cụm thành phần tương tác tái sử dụng dùng chung cho toàn bộ bản mẫu Rạp Nhà.*

![Mười chín trạng thái rê chuột và xóa từng mục của bảng Lịch sử xem](anh/59-bien-the-ic13-history-board.png)

*Hình 4.59. Mười chín trạng thái rê chuột và xóa từng mục của bảng Lịch sử xem.*

![Mười lăm trạng thái tổ hợp khi bỏ theo dõi từng phim trên lưới Theo dõi](anh/60-bien-the-ic15-watchlist-board.png)

*Hình 4.60. Mười lăm trạng thái tổ hợp khi bỏ theo dõi từng phim trên lưới Theo dõi.*

*Bảng 4.6. Tổng hợp mười lăm nhóm thành phần tương tác tái sử dụng trên bản mẫu Figma.*

| STT | Nhóm thành phần tương tác | Số trạng thái | Cách phản hồi và vị trí áp dụng |
| --- | --- | --- | --- |
| 1 | Nút Bỏ theo dõi (dấu ×) | 2 | Rê chuột đổi nền đỏ mờ dần (0,14 giây), dùng trên từng thẻ trang **Theo dõi**. |
| 2 | Mục đóng mở Câu hỏi thường gặp | 2 | Bấm đóng mở mượt (0,18 giây), dùng cho năm câu hỏi trên trang **FAQ**. |
| 3 | Công tắc bật tắt Cài đặt | 2 | Bấm trượt mượt (0,16 giây), dùng cho ba tùy chọn trên trang **Cài đặt**. |
| 4 | Bộ chọn điểm từ 1 đến 5 sao | 6 | Bấm đổi màu sao ngay lập tức, dùng trong khung **Viết đánh giá**. |
| 5 | Nút chuyển ngôn ngữ VI \| EN | 2 | Bấm trượt mượt (0,18 giây) trên thanh đầu trang. |
| 6 | Ô nhập Email, Mật khẩu và OTP | 10 | Bấm mô phỏng điền chữ sau 0,55 giây, bật tắt xem mật khẩu ở cụm **Xác thực**. |
| 7 | Thanh sáu bộ lọc danh mục | 24 | Bấm mở hoặc đóng danh sách nền tối (0,12 giây), dùng trên trang **Khám phá**. |
| 8 | Ô chọn thả xuống trong trang | 14 | Bấm mở lựa chọn Ngôn ngữ, Chất lượng, Phụ đề, Sắp xếp và Lọc số sao. |
| 9 | Thông báo đổi ngôn ngữ tự ẩn | 4 | Hiện cố định góc dưới phải và tự tắt sau 2,2 giây khi chuyển **VI ↔ EN**. |
| 10 | Thanh điều khiển trình phát | 14 | Tua ±10 giây bằng nút hoặc phím ← / → (0,7 giây) và mở menu ba mục cài đặt. |
| 11 | Nút hành động kèm thông báo | 6 | Nút **✓ Theo dõi** (trang chi tiết) và **Đổi mật khẩu** (Cài đặt), tự ẩn sau 2,2 giây. |
| 12 | Thanh âm lượng và tắt tiếng | 4 | Chỉnh bốn mức âm hoặc nhấn phím **M** tắt tiếng mượt (0,16 giây) trên trình phát. |
| 13 | Bảng xóa từng hàng Lịch sử xem | 19 | Rê chuột hiện thùng rác ngoài thẻ, bấm xóa dồn hàng mượt (0,2 giây) và giảm số đếm. |
| 14 | Thẻ phim kèm ô xem nhanh | 4 | Giữ chuột 0,25 giây mở ô tóm tắt tại chỗ; rời chuột tự đóng; bấm mở trang phim. |
| 15 | Lưới xóa đa tổ hợp Theo dõi | 15 | Bấm xóa bất kỳ phim nào theo mọi thứ tự, dồn thẻ sang trái (0,22 giây) và giảm số đếm. |

### 4.10.2. Phạm vi mô phỏng của bản mẫu

Trong phạm vi đồ án môn học, Rạp Nhà tập trung thể hiện rõ trải nghiệm giao diện và luồng tương tác trên máy tính với 23 tựa phim thuộc sáu hàng trang chủ. Một số giới hạn của bản mẫu dùng thử được ghi nhận rõ để người dùng dễ theo dõi:

- **Trình phát và các màn hình đại diện:** Các phim chưa có nguồn video bản quyền được minh họa bằng ảnh tĩnh kèm thanh tiến độ chạy thử, nhưng vẫn đủ thao tác phát, tạm dừng, tua ±10 giây, chỉnh âm lượng, cài đặt và toàn màn hình. Trên bản mẫu Figma, một vài tình huống phụ như hộp thoại trailer, hộp thoại nhắc đăng nhập hay trạng thái sau khi gửi bình luận dùng màn hình đại diện thay vì dựng riêng cho cả 23 phim.
- **Trailer chính thức:** Các trailer phát qua khung nhúng YouTube ngay trong hộp thoại; phim nào chưa có nguồn trailer phù hợp đều có chú thích rõ trên giao diện.
- **Tài khoản và dữ liệu cá nhân:** Các bước đăng ký và đặt lại mật khẩu sử dụng mã OTP mẫu cố định (123456). Thông tin tài khoản mẫu, danh sách theo dõi, lịch sử xem, bình luận và cài đặt được lưu trực tiếp trên trình duyệt đang dùng, chưa kết nối máy chủ cơ sở dữ liệu.

### 4.10.3. Đánh giá trải nghiệm tương tác và hướng cải tiến

Qua đối chiếu giữa bản mẫu trên Figma với quá trình dùng thử thực tế trên trình duyệt, nhóm nhận thấy ba điểm tương tác đáng tiếp tục kiểm nghiệm để hoàn thiện hơn ở các phiên bản sau:

- **Bước cuộn ngang trên các hàng phim:** Hiện tại mỗi lần bấm mũi tên sẽ dịch hai thẻ và cuộn vòng. Cách này giúp duyệt nhanh danh mục trên màn hình máy tính rộng sáu cột, nhưng ở màn hình hẹp hơn người xem có thể khó nhận ra thẻ mới vừa xuất hiện. Nhóm đề xuất thử nghiệm so sánh bước cuộn một thẻ với hai thẻ và giảm xuống một thẻ trên màn hình nhỏ.
- **Chuyển cảnh trên banner trang chủ:** Vị trí nút **Chi tiết** và **Xem trailer** đã giữ ổn định giữa ba phim, đồng thời hỗ trợ đủ mũi tên và ba dấu chấm chọn. Tuy nhiên việc chuyển phim hiện vẫn phụ thuộc bấm tay; nhóm đề xuất bổ sung hiệu ứng hòa chuyển ảnh nền êm hơn và tùy chọn tự chuyển phim có tạm dừng khi người dùng rê chuột vào đọc tóm tắt.
- **Hiệu ứng đóng mở trên trang Câu hỏi thường gặp:** Trên bản mẫu Figma, phần câu trả lời mở ra mượt trong 0,18 giây, còn trên bản web hiện nội dung hiện và ẩn tức thì. Nhóm đề xuất bổ sung hiệu ứng mở dần chiều cao trên web trong khi vẫn giữ đầy đủ khả năng di chuyển bằng bàn phím.

Bên cạnh ba định hướng trên, quá trình rà soát thực tế trên máy tính cũng giúp nhóm điều chỉnh nhiều chi tiết thiết thực: bổ sung dấu tích trên bộ lọc **Lịch sử xem**, luôn xếp phim chưa có điểm xuống cuối khi sắp xếp theo điểm, giữ vị trí chọn sau khi đổi bộ lọc, cho phép nhấn phím **Esc** đóng gợi ý tìm kiếm mà không mất từ khóa đang gõ, ghi nhớ tên phim khi khách bấm **Theo dõi** rồi đăng nhập, đồng bộ nút đã lưu thành **✓ Theo dõi** gọn gàng và tự tính lại vị trí ô xem nhanh khi cuộn nhẹ. Những điều chỉnh này giúp trải nghiệm của Rạp Nhà thống nhất giữa bản thiết kế trên Figma và website hoàn chỉnh.

---

Các hình minh họa trong chương này được lấy từ bản mẫu tương tác của Rạp Nhà trên Figma, đối chiếu với phiên bản website chạy trên máy tính. Các màn hình tài khoản sử dụng dữ liệu mẫu lưu trong trình duyệt.
