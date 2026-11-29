# Chương 3. Giao diện website hoàn chỉnh

Rạp Nhà là bản mẫu website khám phá phim của đồ án IE106. Người dùng có thể tìm một tựa phim hoặc duyệt các nhóm phim trên trang chủ, đọc thông tin, mở trailer và thử trình phát. Khi đăng nhập, người dùng có thể lưu phim để xem sau, quay lại nội dung đã xem dở và viết đánh giá. Bản trình diễn dùng ảnh tĩnh để mô phỏng phát phim và lưu dữ liệu tài khoản trên trình duyệt đang dùng. Luồng xác nhận OTP sử dụng mã dùng thử được ghi trong [hướng dẫn trình diễn](../README.md#trình-diễn).

## 3.1. Bộ nhận diện

### 3.1.1. Logo Rạp Nhà

Biểu tượng Rạp Nhà kết hợp hình mái nhà với nút phát. Nhóm dùng hình này cho cả logo ngang và biểu tượng rút gọn để người xem nhận ra Rạp Nhà ngay cả ở những vị trí chỉ đủ chỗ cho biểu tượng.

#### 3.1.1.1. Logo ngang

Logo ngang gồm biểu tượng màu đỏ và tên **Rạp Nhà** màu sáng. Logo xuất hiện ở đầu và chân trang. Từ các trang con, người dùng có thể bấm vào logo để trở về trang chủ.

![Logo ngang Rạp Nhà trên nền tối](anh/01-logo-ngang.png)

*Hình 3.1. Logo ngang của Rạp Nhà.*

#### 3.1.1.2. Biểu tượng rút gọn

Phiên bản rút gọn chỉ giữ nét mái nhà và nút phát. Rạp Nhà dùng biểu tượng này trên tab trình duyệt và ở giữa màn hình chờ. Màu đỏ và hình dáng được giữ lại để người dùng nhận ra cùng một website ngay cả khi chưa nhìn thấy tên đầy đủ.

![Biểu tượng mái nhà và nút phát màu đỏ](anh/02-bieu-tuong.png)

*Hình 3.2. Biểu tượng rút gọn dùng trên tab trình duyệt và màn hình chờ.*

### 3.1.2. Bảng màu

Rạp Nhà dùng nền tối và màu đỏ cho các nút chính. Đây là cách phối màu được 71,6% người tham gia khảo sát lựa chọn. Trong thiết kế của nhóm, nền trang hơi ngả tím, còn biểu mẫu và ô xem nhanh có nền sáng hơn một chút để nổi lên trên nền chung. [Khảo sát Chương 1, câu 9](../PROJECT_CONTEXT.md#khảo-sát-và-quyết-định-thiết-kế)

Trên banner, lớp phủ tối sau tên phim và đoạn giới thiệu giúp chữ sáng dễ đọc trên ảnh. Nút **Chi tiết** có nền đỏ. Trên poster, ngôi sao vàng đi cùng con số để người xem nhận ra điểm đánh giá.

![Bảng màu Rạp Nhà gồm nền, bề mặt, chữ và màu nhấn](anh/03-bang-mau.png)

*Hình 3.3. Các màu chủ đạo và vai trò trong giao diện Rạp Nhà.*

### 3.1.3. Kiểu chữ

Giao diện dùng **Be Vietnam Pro**. Tiêu đề phim có cỡ chữ lớn và đậm để dễ nhận ra trên ảnh nền. Tiêu đề hàng phim, tiêu đề khối và nhãn nút dùng độ đậm vừa phải. Tóm tắt, ngày xem và các thông tin bổ sung dùng cỡ chữ nhỏ hơn. Việc dùng cùng một họ chữ giữ hình thức nhất quán giữa trang khám phá, biểu mẫu và khu vực tài khoản, kể cả khi hiển thị tên phim tiếng Việt có dấu.

![Mẫu Be Vietnam Pro với tiêu đề phim, tiêu đề khối và chữ nội dung](anh/04-kieu-chu.png)

*Hình 3.4. Mẫu phân cấp chữ trên giao diện.*

### 3.1.4. Bộ biểu tượng

Biểu tượng nét đơn được dùng cho các thao tác lặp lại như tìm kiếm, chuyển phim, mở trailer và đóng cửa sổ. Những thao tác cần giải thích rõ dùng biểu tượng kèm chữ, chẳng hạn **Chi tiết** và **Theo dõi**. Các nút chỉ có hình, như mũi tên cuộn, nút **Lên đầu trang** và nút toàn màn hình, có nhãn mô tả để người dùng nhận biết công dụng.

![Các biểu tượng tìm kiếm, lên đầu trang, chuyển phim, chi tiết và trailer](anh/05-bo-bieu-tuong.png)

*Hình 3.5. Một số biểu tượng lấy từ giao diện Rạp Nhà.*

## 3.2. Các trang giao diện

### 3.2.1. Trang chủ

Khi đã biết tên phim, người dùng có thể tìm ngay từ thanh đầu trang. Nếu chưa chọn phim, họ có thể xem tựa đang được giới thiệu trên banner hoặc duyệt các hàng poster bên dưới.

#### 3.2.1.1. Bố cục tổng thể

Logo, các mục điều hướng, ô tìm kiếm và nút tài khoản nằm trên cùng một hàng. Bên dưới banner phim nổi bật là sáu hàng phim xếp dọc. Hai hàng đầu tiên là **Top 10 phim gần đây** và **Phim chiếu rạp**. Từ **Phim Việt Nam**, người dùng có thể cuộn qua ba hàng còn lại đến chân trang, nơi đặt các liên kết giới thiệu và hỗ trợ.

![Phần trên trang chủ có đầu trang, banner và các hàng Top 10 phim gần đây, Phim chiếu rạp](anh/06-trang-chu-phan-tren.png)

*Hình 3.6. Trang chủ từ đầu trang đến hàng Phim chiếu rạp.*

![Phần dưới trang chủ có bốn hàng phim từ Phim Việt Nam đến chân trang](anh/07-trang-chu-phan-duoi.png)

*Hình 3.7. Trang chủ từ hàng Phim Việt Nam đến chân trang.*

Người dùng bấm một lần vào nút **VI | EN** để chuyển sang ngôn ngữ còn lại. Khi chuyển sang tiếng Anh, các mục điều hướng, ô tìm kiếm, nút trên banner và tiêu đề hàng phim hiển thị bằng tiếng Anh. Người dùng có thể bấm lại vào cùng nút để trở về tiếng Việt.

![Trang chủ bằng tiếng Anh với đầu trang, banner phim và hàng Top 10 recent releases](anh/08-trang-chu-en.png)

*Hình 3.8. Trang chủ sau khi chuyển sang tiếng Anh bằng nút VI | EN.*

#### 3.2.1.2. Banner phim nổi bật

Mỗi banner dùng một ảnh ngang làm nền và đặt nội dung ở bên trái. Tên phim là thông tin lớn nhất, bên dưới là năm, thể loại, thời lượng hoặc số tập và đoạn tóm tắt. Nút **Chi tiết** đưa người dùng đến trang giới thiệu. Nút **Xem trailer** mở hộp thoại trailer ngay trên trang chủ.

Khi có điểm đánh giá từ nhà phát hành, banner hiển thị điểm cạnh ngôi sao vàng ngay dưới tên phim. Ví dụ, **Thám Tử Kiên: Kỳ Án Không Đầu** có điểm **8,5** từ 3388 Films. Người dùng có thể tham khảo điểm ngay trên trang chủ trước khi mở trang giới thiệu phim.

Người dùng tự chuyển giữa ba phim bằng các dấu chọn hoặc hai nút mũi tên. Nhóm dùng chữ nhỏ cho nhãn **Phim nổi bật** và giữ vị trí nhóm nút ổn định giữa các phim. Cách này dành phần nổi bật nhất cho tên phim, ảnh và hành động chính.

![Banner thứ ba của Thám Tử Kiên: Kỳ Án Không Đầu, có điểm 8,5 dưới tên phim và hàng Top 10 bên dưới](anh/09-banner.png)

*Hình 3.9. Banner thứ ba giới thiệu Thám Tử Kiên: Kỳ Án Không Đầu trên trang chủ.*

#### 3.2.1.3. Các hàng phim

Các hàng phim được đặt tên theo cách nhóm chọn nội dung. Bên cạnh **Top 10 phim gần đây** và **Phim chiếu rạp**, người dùng có thể duyệt **Phim Việt Nam**, **Phim Hàn Quốc**, **Rạp Nhà tuyển chọn** và **Điểm cao từ nhà phát hành**. Các tiêu đề giúp người dùng nhận ra từng nhóm khi cuộn trang.

Dòng chú thích dưới tiêu đề Top 10 cho biết phim được xếp theo thời điểm phát hành trong danh mục. Nhóm đặt số hạng cạnh tên phim để người xem đọc được thứ tự mà vẫn nhìn trọn poster.

![Ba hàng Top 10 phim gần đây, Phim chiếu rạp và Phim Việt Nam với poster và tiêu đề riêng](anh/10-ba-hang-phim.png)

*Hình 3.10. Ba hàng phim trên trang chủ và cách trình bày thứ hạng Top 10.*

#### 3.2.1.4. Nút cuộn và liên kết Xem tất cả

![Hàng Phim chiếu rạp trên trang chủ gồm sáu thẻ phim, hai mũi tên tròn và liên kết Xem tất cả](anh/11-hang-phim-chieu-rap.png)

*Hình 3.11. Hàng Phim chiếu rạp trên trang chủ.*

Hai mũi tên tròn nằm ở mép trái và phải của hàng phim, ngang giữa các poster. Mỗi lần bấm dịch hai thẻ và hàng có thể cuộn vòng theo cả hai chiều. Liên kết **Xem tất cả** ở bên phải tiêu đề mở danh mục **Phim chiếu rạp** (Hình 3.12). Tại đây, người dùng có thể xem nhiều phim cùng lúc hoặc dùng bộ lọc để thu hẹp danh sách.

![Danh mục Phim chiếu rạp với đầu trang, thanh bộ lọc và lưới poster](anh/12-danh-muc-phim-chieu-rap.png)

*Hình 3.12. Danh mục Phim chiếu rạp sau khi chọn Xem tất cả.*

### 3.2.2. Trang giới thiệu và liên hệ

Trang này giới thiệu Rạp Nhà là bản mẫu của học phần Thiết kế giao diện người dùng và nêu những thao tác có thể thử, gồm tìm phim, mở trailer và dùng trình phát mô phỏng. Trên desktop, cột chính có khối **Về Rạp Nhà** và biểu mẫu **Gửi phản hồi & báo lỗi nhanh**. Cột bên cạnh có địa chỉ email và lối đến **Hướng dẫn sử dụng** và **Câu hỏi thường gặp**.

Hai liên kết ở chân trang dẫn đến phần giới thiệu hoặc đến khối liên hệ trong cùng trang. Người dùng có thể thử điền họ tên, email và nội dung góp ý ngay trên biểu mẫu. Khi gửi thành công, một hộp thoại xác nhận xuất hiện và phản hồi được lưu trong trình duyệt dùng thử. Nút email mở ứng dụng thư của người dùng với địa chỉ liên hệ minh họa đã điền sẵn.

![Bố cục trang Giới thiệu và liên hệ bao gồm biểu mẫu phản hồi, cột email, đầu trang và chân trang](anh/13-gioi-thieu-lien-he.png)

*Hình 3.13. Trang giới thiệu đồ án, biểu mẫu phản hồi và các lối hỗ trợ.*

### 3.2.3. Ô tìm kiếm và danh sách gợi ý

Ô tìm kiếm nằm ở đầu trang, có biểu tượng kính lúp, gợi ý **Tìm tên phim…** và phím tắt **/**. Khi người dùng nhập từ khóa, tối đa năm phim phù hợp xuất hiện ngay bên dưới. Mỗi dòng hiển thị poster nhỏ, tên phim, năm phát hành và loại phim. Khi di chuyển bằng phím mũi tên, một vạch đỏ đánh dấu dòng đang chọn. Chọn một phim sẽ mở trang giới thiệu, còn **Xem tất cả kết quả** mở danh sách đầy đủ. Vị trí sát ô nhập giúp người dùng thấy từ khóa và phản hồi cùng lúc.

Người dùng có thể tìm bằng tên không dấu hoặc tên quốc tế. Chẳng hạn, gõ “hai phuong” sẽ tìm được **Hai Phượng**. Gõ “Furie” sẽ thấy cả **Hai Phượng** (*Furie*) và **Thanh Sói** (*Furies*). Khi hai tên gần giống nhau, poster và tên tiếng Việt giúp người xem chọn đúng phim.

![Từ khóa Furie cho hai gợi ý Hai Phượng và Thanh Sói](anh/14-goi-y.png)

*Hình 3.14. Danh sách gợi ý khi nhập tên quốc tế Furie.*

### 3.2.4. Trang kết quả tìm kiếm

Sau khi nhấn Enter hoặc chọn xem tất cả, trang kết quả nhắc lại từ khóa ngay trong tiêu đề và hiển thị số phim tìm thấy. Chẳng hạn, từ khóa “the” trả về bảy phim vì website tìm theo cả tên hiển thị và tên quốc tế. Người dùng có thể mở một thẻ để đọc thông tin phim hoặc đổi điều kiện lọc ngay trên trang. Khi không có kết quả, trang hướng dẫn thử tên khác hoặc giảm số bộ lọc và có nút **Khám phá tất cả phim**.

Từ khóa và số kết quả nằm ngay trên bộ lọc để người tìm biết mình đang xem danh sách nào. Khi chỉ đổi cách sắp xếp sang **Điểm từ nhà phát hành**, các phim chưa có điểm vẫn xuất hiện ở cuối danh sách.

![Trang kết quả cho từ khóa the với đầu trang, số kết quả, thanh bộ lọc và lưới phim](anh/15-ket-qua.png)

*Hình 3.15. Trang kết quả tìm kiếm cho từ khóa “the”.*

### 3.2.5. Trang danh mục phim

Người dùng có thể vào danh mục từ **Phim lẻ**, **Phim bộ**, **Thể loại** hoặc **Xem tất cả** trên trang chủ. Bộ lọc gồm loại phim, thể loại, năm phát hành, quốc gia và điểm đánh giá, bên cạnh ô sắp xếp. Các điều kiện đã chọn xuất hiện thành nhãn bên dưới, có dấu xóa để người dùng gỡ riêng từng điều kiện.

Ví dụ, khi mở **Phim Việt Nam** và chọn **Phim lẻ**, danh sách chỉ còn các phim lẻ Việt Nam. Ô **Quốc gia** hiển thị **Việt Nam** theo danh mục đang mở. Nút **Xóa tất cả bộ lọc** bỏ các điều kiện đã chọn và giữ lại danh mục, từ khóa nếu có và cách sắp xếp. Người dùng có thể bỏ lọc để xem lại các phim trong phạm vi mình đang duyệt.

![Danh mục Phim Việt Nam từ đầu đến chân trang, có bộ lọc Phim lẻ và quốc gia cố định](anh/16-danh-muc-loc.png)

*Hình 3.16. Danh mục Phim Việt Nam sau khi lọc theo loại phim.*

### 3.2.6. Trang giới thiệu phim

Trên desktop, cột trái gồm poster, tên phim, tóm tắt, thông tin và các nút thao tác. Cột phải đặt **Trailer chính thức** cùng thông tin nhanh về đơn vị phát hành, hình thức và năm. Người xem có thể nhận ra phim qua poster, đọc nội dung rồi quyết định xem hay lưu lại. Với phim bộ, dòng thông tin dưới tên phim in đậm tổng số tập và ghi số phần, chẳng hạn **16 tập** · 4 phần ở Hình 3.17.

Khi chưa có tiến độ xem dở, nút **Xem ngay** mở phim hoặc tập đầu của phim bộ. Khi có tiến độ xem dở đã lưu, nút **Xem tiếp** đưa người dùng về đúng vị trí. Với phim bộ, nút ghi rõ số tập sẽ mở.

![Trang giới thiệu Khi Cuộc Đời Cho Bạn Quả Quýt với 16 tập, 4 phần, nút Xem ngay, trailer và danh sách tập đầu](anh/17-gioi-thieu-phim-phan-tren.png)

*Hình 3.17. Phần giới thiệu, trailer và danh sách tập trên trang phim bộ.*

Với phim bộ, danh sách tập nằm ngay dưới khối giới thiệu và có tổng số tập in đậm ở đầu danh sách. Mỗi thẻ gồm ảnh đại diện, nhãn số tập như **Tập 13**, tên tập và thời lượng. **Khi Cuộc Đời Cho Bạn Quả Quýt** chia 16 tập thành bốn phần. **Tết ở Làng Địa Ngục** có 12 tập trong một phần, hiển thị trực tiếp theo lưới. Số tập được đánh liên tục qua các phần để người dùng dễ tìm.

Khi một tập có tiến độ đã lưu, thanh tiến độ xuất hiện dưới thời lượng trên thẻ. Phần màu đỏ cho biết người dùng đã xem đến đâu. Hình 3.18 minh họa nút **Xem tiếp · Tập 1** và thanh tiến độ của tập đó trong danh sách.

![Trang giới thiệu Khi Cuộc Đời Cho Bạn Quả Quýt với nút Xem tiếp · Tập 1 và thanh tiến độ ở cuối thẻ Tập 1](anh/18-xem-tiep-va-tien-do.png)

*Hình 3.18. Trang giới thiệu phim ở trạng thái xem dở Tập 1.*

Bên dưới danh sách tập là **Đánh giá & Bình luận** và hàng **Phim cùng thể loại**. Ở trang phim lẻ, hai khối này nằm ngay sau phần giới thiệu. Người xem có thể tham khảo ý kiến của người khác hoặc mở phim được gợi ý. Hàng gợi ý có hai mũi tên cuộn khi còn phim khuất ở ngoài khung. Cách đọc và gửi đánh giá được trình bày ở mục 3.2.22.9.

![Nửa dưới trang phim bộ có điểm đánh giá, danh sách bình luận, hàng phim cùng thể loại và chân trang](anh/19-gioi-thieu-phim-phan-duoi.png)

*Hình 3.19. Khu vực Đánh giá & Bình luận và Phim cùng thể loại trên trang giới thiệu phim.*

Người đã chọn được tập có thể mở ngay từ danh sách. Chọn **Phần 4** ở **Khi Cuộc Đời Cho Bạn Quả Quýt** hiển thị các tập 13 đến 16. Nút **Trailer** cạnh nút xem mở trailer trong hộp thoại. Nếu khách chọn **Theo dõi**, website mở hộp thoại yêu cầu đăng nhập ngay trên trang phim (mục 3.2.22.8).

![Phần 4 hiển thị tổng số 16 tập và bốn thẻ từ Tập 13 đến Tập 16](anh/20-chon-phan.png)

*Hình 3.20. Danh sách Khi Cuộc Đời Cho Bạn Quả Quýt khi chọn Phần 4.*

![Tổng cộng 12 tập của Tết ở Làng Địa Ngục, với các thẻ từ Tập 1 đến Tập 12 trong Phần 1](anh/21-phim-12-tap.png)

*Hình 3.21. Danh sách tập của một phim bộ có một phần.*

### 3.2.7. Trang xem phim

Từ trang giới thiệu, người dùng chọn nút xem hoặc một tập phim để mở trình phát. Khung hình 16:9 chiếm phần lớn chiều ngang của trang. Ở góc khung có dòng **Mô phỏng bằng ảnh tĩnh** để người xem biết cách đồ án minh họa nội dung phim. Tên phim và nút **Trailer** nằm ngay bên dưới. Cuối trang có **Đánh giá & Bình luận** và **Phim cùng thể loại**, dùng cùng cách trình bày với trang giới thiệu.

![Toàn bộ trang xem Hai Phượng với đầu trang, trình phát, đánh giá, phim cùng thể loại và chân trang](anh/22-xem-phim-le-toan-trang.png)

*Hình 3.22. Bố cục tổng thể trang xem phim lẻ Hai Phượng.*

Thanh điều khiển cho phép phát, tạm dừng, kéo thanh tiến độ, chỉnh âm lượng minh họa và mở toàn màn hình. Hai nút tua lùi hoặc tới 10 giây hỗ trợ xem lại một đoạn hoặc bỏ qua một đoạn ngắn. Khi bấm, mũi tên và số giây đã tua hiện thoáng qua trên khung hình. Khi tua đủ 10 giây, dấu **−10s** hiện bên trái và dấu **+10s** hiện bên phải. Có thể dùng phím mũi tên trái hoặc phải khi đang thao tác với trình phát. Phần tiến độ đã đi qua được thể hiện bằng màu đỏ và đi kèm đồng hồ thời gian.

![Thanh điều khiển trình phát hiển thị tiến độ, thời gian, âm lượng và các nút tua](anh/23-thanh-dieu-khien.png)

*Hình 3.23. Thanh điều khiển khi trình phát đang mô phỏng phát phim.*

![Hai khung hình trình phát Hai Phượng với dấu trừ 10 giây ở bên trái trong ảnh trên và dấu cộng 10 giây ở bên phải trong ảnh dưới](anh/24-phan-hoi-tua-10-giay.png)

*Hình 3.24. Phản hồi khi bấm tua lùi 10 giây (trên) và tua tới 10 giây (dưới).*

Menu **Cài đặt trình phát** có ba mục **Phụ đề**, **Chất lượng** và **Thuyết minh**. Người xem có thể thử phụ đề tiếng Việt hoặc tiếng Anh ngay trên khung hình. Hình 3.25 minh họa trường hợp chọn phụ đề và thuyết minh tiếng Việt cùng mức chất lượng 720p.

![Menu trình phát mở với phụ đề tiếng Việt, chất lượng 720p và thuyết minh tiếng Việt](anh/25-cai-dat-trinh-phat.png)

*Hình 3.25. Các tùy chọn trong menu cài đặt trình phát.*

Với phim bộ, nhãn **Tập 13** ngay dưới khung phát cho biết tập đang mở. Đầu danh sách in đậm tổng số tập và ghi rõ tập đang chọn. Thẻ của tập đang mở có viền riêng để người xem dễ tìm trong danh sách. Người dùng có thể mở một thẻ hoặc chuyển tuần tự bằng **Tập trước** và **Tập tiếp theo**. Khi đăng nhập, tiến độ của phim hoặc tập được lưu để mở lại từ **Lịch sử xem**.

![Trang xem Tập 13 với đầu trang, thanh điều khiển, nhãn tập bên dưới khung phát và danh sách Phần 4](anh/26-xem-phim-bo.png)

*Hình 3.26. Trình phát và danh sách tập trên trang xem phim bộ.*

### 3.2.8. Trang đăng nhập

Biểu mẫu đặt ở giữa trang trên nền ảnh đã làm tối. Người dùng nhập **Email** và **Mật khẩu**, có thể bật hiển thị mật khẩu để kiểm tra trước khi gửi. Bên dưới có ô **Ghi nhớ mật khẩu** và liên kết **Quên mật khẩu?**. Liên kết **Về trang chủ** nằm ở đầu biểu mẫu, còn **Đăng ký** nằm ở cuối cho người chưa có tài khoản.

Nếu email hoặc mật khẩu chưa đúng, lời báo xuất hiện ngay trong biểu mẫu để người dùng kiểm tra lại thông tin vừa nhập. Khi trình diễn, nhóm nhập thủ công thông tin tài khoản Minh Quân để mở khu vực cá nhân, danh sách theo dõi và lịch sử có sẵn.

![Trang đăng nhập có đầu trang, nền ảnh, biểu mẫu ở giữa và chân trang](anh/27-dang-nhap.png)

*Hình 3.27. Bố cục trang đăng nhập và các lối sang đăng ký, quên mật khẩu.*

### 3.2.9. Quên mật khẩu và đặt lại mật khẩu

Người dùng bắt đầu bằng cách nhập email tài khoản, sau đó nhập mã xác nhận vào sáu ô và đặt mật khẩu mới. Ở bước cuối, người dùng nhập mật khẩu mới ít nhất 8 ký tự và nhập lại để xác nhận. Mỗi màn hình tập trung vào một việc và có lối quay lại bước trước.

Email chưa đăng ký hoặc mã xác nhận chưa đúng sẽ mở hộp thoại có nút **Thử lại**. Nếu hai ô mật khẩu chưa khớp, lời báo xuất hiện ngay trong biểu mẫu. Khi lưu thành công, người dùng chọn **Về đăng nhập** để dùng mật khẩu mới.

![Ba màn hình quên mật khẩu, xác nhận OTP bằng sáu ô và đặt lại mật khẩu](anh/28-quen-mat-khau.png)

*Hình 3.28. Ba bước trong luồng đặt lại mật khẩu.*

### 3.2.10. Trang đăng ký

Trang đăng ký dùng cùng kiểu biểu mẫu với đăng nhập. Người dùng nhập **Tên hiển thị**, **Email**, **Mật khẩu** và **Nhập lại mật khẩu**, đánh dấu đồng ý với **Điều khoản sử dụng**, sau đó chọn **Tiếp tục** để đến bước xác nhận. Gợi ý tối thiểu 8 ký tự nằm trong ô mật khẩu. Các lỗi như email đã dùng hoặc hai mật khẩu chưa khớp được báo trong biểu mẫu để người dùng sửa trước khi sang bước sau.

Bố cục một cột giữ thứ tự đọc từ trên xuống và đặt nút tiếp tục sau các trường cần điền. Liên kết **Về trang chủ** ở đầu biểu mẫu và **Đăng nhập** ở cuối giúp người dùng quay lại màn hình phù hợp.

![Trang đăng ký có đầu trang, nền ảnh, biểu mẫu bốn trường, ô đồng ý điều khoản và chân trang](anh/29-dang-ky.png)

*Hình 3.29. Bố cục trang đăng ký trước khi chuyển sang xác nhận.*

### 3.2.11. Trang xác nhận OTP

Màn hình nhắc lại email đang xác nhận và chia mã thành sáu ô, mỗi ô dành cho một chữ số. Người dùng có thể nhập từng số hoặc dán cả mã một lần. Đồng hồ đếm ngược cho biết còn bao lâu mới có thể chọn **Gửi lại mã**. Trong bản trình diễn, thao tác này hiện lời xác nhận và bắt đầu lại thời gian chờ. Người dùng có thể quay lại biểu mẫu đăng ký hoặc đổi email trong luồng khôi phục nếu cần.

Khi đăng ký, nhập sai mã sẽ hiện lời nhắc kiểm tra và nhập lại ngay trong biểu mẫu. Khi đặt lại mật khẩu, website mở hộp thoại **Mã xác nhận chưa đúng** để hướng dẫn thử lại. Việc tách sáu ô giúp người dùng kiểm tra đã nhập đủ số trước khi xác nhận.

![Trang xác nhận đăng ký với nền ảnh, sáu ô OTP, thời gian gửi lại mã và chân trang](anh/30-xac-nhan-otp.png)

*Hình 3.30. Trang xác nhận OTP trong luồng đăng ký.*

### 3.2.12. Menu avatar

Sau khi đăng nhập, nút tài khoản ở đầu trang hiển thị chữ viết tắt của tên người dùng. Bấm vào nút mở menu có tên và email ở đầu, sau đó là **Trang cá nhân**, **Lịch sử xem**, **Theo dõi**, **Cài đặt** và **Đăng xuất**. Mũi tên cạnh avatar hướng lên khi menu đang mở. Nhóm thu gọn chiều rộng menu theo nội dung và dùng biểu tượng kèm chữ để người dùng nhận ra từng mục.

Khi rê chuột lên **Đăng xuất**, nền của dòng chuyển sang đỏ trầm để phân biệt thao tác rời tài khoản với các lối mở trang.

![Menu của tài khoản mẫu Minh Quân với nút VI và EN bên cạnh và dòng Đăng xuất được trỏ tới](anh/31-menu-avatar.png)

*Hình 3.31. Menu avatar và các lối vào khu vực cá nhân.*

### 3.2.13. Trang cá nhân

Trang cá nhân chia thành cột điều hướng bên trái và khối hồ sơ bên phải. Cột trái giữ các lối vào **Trang cá nhân**, **Lịch sử xem**, **Theo dõi** và **Cài đặt** ở cùng vị trí trên cả bốn trang tài khoản. Mục đang mở có nền và đường viền riêng để người dùng biết mình đang ở đâu.

Khối hồ sơ hiển thị ảnh bìa, avatar chữ viết tắt, tên và email. Bên dưới là **Thông tin tài khoản**, gồm tên hiển thị, email và ngày tham gia. Nút **Chỉnh sửa** mở trường đổi tên tại chỗ để người dùng có thể kiểm tra thông tin và lưu thay đổi trong cùng một màn hình.

![Trang cá nhân Minh Quân với đầu trang, cột điều hướng, hồ sơ và chân trang](anh/32-trang-ca-nhan.png)

*Hình 3.32. Bố cục trang cá nhân của tài khoản mẫu.*

### 3.2.14. Trang cài đặt

Trang cài đặt chia tùy chọn thành bốn khối. **Ngôn ngữ & Giao diện** cho phép đổi ngôn ngữ đồng bộ với nút ở đầu trang. **Trình phát** có tùy chọn tự động phát tập tiếp theo, chất lượng mặc định và phụ đề mặc định. **Thông báo** có hai công tắc cho tập mới của phim đang theo dõi và gợi ý phim cuối tuần.

Khối **Đổi mật khẩu** có ba trường gồm mật khẩu hiện tại, mật khẩu mới và xác nhận. Các nhóm được xếp theo từng việc để người dùng tìm đúng tùy chọn mà mình muốn chỉnh.

![Trang Cài đặt có bốn nhóm tùy chọn, menu tài khoản, đầu trang và chân trang](anh/33-cai-dat.png)

*Hình 3.33. Bố cục trang cài đặt và bốn nhóm tùy chọn.*

### 3.2.15. Trang lịch sử xem

Lịch sử hiển thị từng phim hoặc tập dưới dạng một hàng gồm ảnh, tên, ngày xem, tiến độ nếu có và nút thao tác. Số mục được in đậm cạnh tiêu đề. Ba bộ lọc **Tất cả**, **Đang xem** và **Đã xem xong** giúp thu hẹp danh sách. Dấu tích cho biết bộ lọc đang áp dụng. Với nội dung có tiến độ, nút **Xem tiếp** mở lại từ vị trí đã lưu hoặc **Xem lại** nếu đã hoàn thành. Bản ghi chỉ có trạng thái đã mở dùng nút **Mở lại**.

Thanh tiến độ và nút **Xem tiếp** nằm trong cùng một hàng để người dùng nhìn lại mình đã xem đến đâu rồi mở đúng phim hoặc tập. Hàng phim đầu tiên ngang với mép trên của menu tài khoản.

![Trang Lịch sử xem với số mục, bộ lọc, menu tài khoản, ba hàng phim và chân trang](anh/34-lich-su.png)

*Hình 3.34. Bố cục trang Lịch sử xem của tài khoản mẫu.*

Trên desktop, khi rê chuột qua hàng phim, người dùng thấy nút **Xóa khỏi lịch sử** hiện ở ngoài mép phải thẻ. Nút giữ nền trong suốt ở trạng thái này và cũng hiện khi người dùng điều hướng bằng bàn phím.

![Hàng Tears of Steel khi được rê chuột, với nút thùng rác nền trong suốt ở bên phải](anh/35-hien-nut-xoa-lich-su.png)

*Hình 3.35. Nút Xóa khỏi lịch sử hiện khi người dùng rê chuột lên hàng phim.*

Khi rê chuột trực tiếp lên nút xóa, nền nút chuyển sang đỏ đặc. Vị trí ngoài thẻ giúp tách thao tác xóa khỏi **Xem tiếp** và giảm khả năng bấm nhầm.

![Nút thùng rác có nền đỏ ở ngoài mép phải thẻ Lịch sử xem, tách khỏi nút Xem tiếp](anh/36-nut-xoa-lich-su.png)

*Hình 3.36. Nút Xóa khỏi lịch sử khi người dùng rê chuột trực tiếp lên nút.*

Khi lịch sử còn trống, trang hiện thông báo **Chưa có phim ở đây** và hướng dẫn phát một phim hoặc tập để bắt đầu lưu tiến độ. Nút **Khám phá phim** mở danh mục để người dùng chọn phim.

![Toàn trang Lịch sử xem với số mục bằng 0, lời hướng dẫn và nút Khám phá phim](anh/37-lich-su-trong.png)

*Hình 3.37. Trang Lịch sử xem khi chưa có phim hoặc tập nào trong danh sách.*

### 3.2.16. Trang đang theo dõi

Trang **Theo dõi** tập hợp các phim người dùng đã lưu để xem sau. Phim được trình bày theo lưới, dùng cùng kiểu thẻ với danh mục và có thêm ngày đưa vào danh sách. Số phim được in đậm cạnh ô sắp xếp ở phía trên. Người dùng có thể chọn **Năm phát hành mới nhất** hoặc **Mới thêm vào theo dõi**.

Bố cục lưới giữ poster làm dấu hiệu nhận diện chính. Sắp xếp theo ngày thêm giúp tìm tựa vừa lưu, còn thứ tự theo năm phát hành hỗ trợ khi muốn xem phim mới hơn.

![Trang Theo dõi có số phim, ô sắp xếp, cột tài khoản, lưới phim và chân trang](anh/38-theo-doi.png)

*Hình 3.38. Bố cục trang Theo dõi với các phim được lưu để xem sau.*

Nút **Bỏ theo dõi** có dấu × ở góc trên bên phải của từng thẻ. Khi trỏ vào nút, nền chuyển sang đỏ để làm rõ người dùng đang chọn thao tác bỏ phim khỏi danh sách.

![Hai thẻ Theo dõi, trong đó nút dấu × trên thẻ đầu tiên có nền đỏ](anh/39-nut-bo-theo-doi.png)

*Hình 3.39. Nút Bỏ theo dõi khi được trỏ tới (trái) và ở trạng thái thường (phải).*

Khi chưa lưu phim, trang hiện thông báo **Danh sách theo dõi còn trống** và nhắc người dùng chọn **Theo dõi** ở trang giới thiệu phim. Nút **Khám phá phim** mở danh mục để người dùng tìm phim muốn lưu.

![Toàn trang Theo dõi với số phim bằng 0, lời hướng dẫn và nút Khám phá phim](anh/40-theo-doi-trong.png)

*Hình 3.40. Trang Theo dõi khi chưa có phim nào được lưu.*

### 3.2.17. Trang câu hỏi thường gặp

Câu hỏi được xếp thành danh sách đóng mở. Câu đầu tiên mở sẵn để người dùng thấy cách đọc. Người dùng có thể mở nhiều câu cùng lúc và mỗi câu trả lời xuất hiện ngay dưới câu hỏi tương ứng. Nội dung giải đáp việc xem thông tin khi chưa đăng nhập, đăng ký và xác nhận, tìm lại phim đang xem, sắp xếp theo dõi và đổi ngôn ngữ.

Các câu hỏi ngắn giúp người dùng tìm chủ đề cần đọc. Cuối trang có liên kết **Hướng dẫn sử dụng** để thử các thao tác và **Liên hệ** cho trường hợp cần hỗ trợ thêm.

![Toàn trang Câu hỏi thường gặp có hai câu đang mở, hai lối hỗ trợ và chân trang](anh/41-faq.png)

*Hình 3.41. Trang câu hỏi thường gặp khi mở hai câu trả lời cùng lúc.*

### 3.2.18. Trang điều khoản

Người dùng có thể mở **Điều khoản sử dụng** từ chân trang hoặc từ biểu mẫu đăng ký. Nội dung chia thành bốn phần về phạm vi sử dụng, tài khoản và dữ liệu trên trình duyệt, phim và trailer, đánh giá và phản hồi. Việc đặt tiêu đề cho từng phần giúp người dùng tìm nhanh nội dung liên quan.

Trang giải thích phim và tập dùng ảnh tĩnh để minh họa thao tác phát, còn trailer được phát qua YouTube khi video nguồn khả dụng. Dữ liệu tài khoản và các thao tác dùng thử được lưu trong trình duyệt đang dùng. Người dùng có thể xóa dữ liệu trong cài đặt của trình duyệt hoặc chọn **Liên hệ nhóm** để hỏi thêm về bản trình diễn.

![Trang Điều khoản sử dụng có đủ bốn nhóm nội dung, liên kết Liên hệ nhóm và chân trang](anh/42-dieu-khoan.png)

*Hình 3.42. Bố cục trang Điều khoản sử dụng của bản trình diễn IE106.*

### 3.2.19. Trang không tìm thấy

Khi người dùng mở một đường dẫn không hợp lệ, logo Rạp Nhà và số **404** cỡ lớn xuất hiện ở giữa vùng nội dung. Trang dùng nền tối cùng tông với màn hình **Đang tải**. Bên dưới mã lỗi là tiêu đề **Không tìm thấy trang**, lời nhắc rằng liên kết có thể đã thay đổi và nút **Về trang chủ**. Người dùng cũng có thể chọn một mục điều hướng hoặc tìm phim từ đầu trang.

![Logo Rạp Nhà và số 404 ở giữa trang, cùng nút Về trang chủ, đầu trang và chân trang](anh/43-khong-tim-thay.png)

*Hình 3.43. Bố cục trang 404 khi mở đường dẫn không tồn tại.*

### 3.2.20. Trang đang tải

Màn hình chờ xuất hiện trong vùng nội dung khi Rạp Nhà đang kiểm tra email hoặc lưu mật khẩu mới. Biểu tượng rút gọn đặt giữa vòng chờ. Bên dưới là tiêu đề **Đang tải** và dòng trạng thái cho biết yêu cầu đang được xử lý. Đầu trang và chân trang vẫn thuộc bố cục chung của website.

Thông báo cụ thể giúp người dùng hiểu website đã nhận thao tác và đang ở bước nào. Bản trình diễn có một địa chỉ riêng để mở màn hình này. Ở địa chỉ minh họa, nút **Quay lại đăng nhập** giúp rời màn hình chờ.

![Toàn màn hình Đang tải với biểu tượng Rạp Nhà ở giữa, đầu trang và chân trang](anh/44-dang-tai.png)

*Hình 3.44. Màn hình đang tải ở đường dẫn minh họa.*

### 3.2.21. Trang hướng dẫn sử dụng

Trang hướng dẫn mở từ chân trang, trang **Câu hỏi thường gặp** hoặc **Liên hệ**. Ảnh bìa giới thiệu những việc người dùng có thể thử và có nút **Khám phá Trang chủ**. Bên dưới là sáu mục về tìm phim theo tên, lọc danh mục, dùng trình phát, lưu phim để xem sau, tiếp tục xem dở và đổi ngôn ngữ.

Mỗi mục có một đoạn hướng dẫn ngắn và một liên kết mở đúng màn hình để người dùng có thể thử ngay. Cuối trang có lối đến **Câu hỏi thường gặp** và **Liên hệ nhóm** nếu cần thêm trợ giúp.

![Toàn trang Hướng dẫn sử dụng với ảnh bìa, sáu mục theo tác vụ, khu hỗ trợ và chân trang](anh/45-huong-dan.png)

*Hình 3.45. Bố cục trang Hướng dẫn sử dụng và các lối mở thao tác.*

### 3.2.22. Các thành phần dùng chung

Nhóm dùng lại các thành phần dưới đây để các trang có cách điều hướng, trình bày phim và phản hồi thao tác nhất quán.

#### 3.2.22.1. Đầu trang

Đầu trang có các mục **Trang chủ**, **Phim lẻ**, **Phim bộ** và **Thể loại**. Ô tìm kiếm, nút ngôn ngữ và nút tài khoản nằm bên phải. Thanh này luôn hiện ở mép trên nên người dùng có thể tìm phim khác ngay cả khi đã cuộn xuống cuối danh sách. Mũi tên cạnh **Thể loại** báo hiệu có danh sách con. Danh sách mở khi giữ chuột trên nút trong chốc lát hoặc khi bấm vào nút.

![Đầu trang với logo, điều hướng, ô tìm kiếm, nút VI và EN, cùng danh sách Thể loại đang mở](anh/46-dau-trang.png)

*Hình 3.46. Thanh đầu trang khi người dùng mở danh sách Thể loại.*

Nút **VI | EN** dùng nền đỏ trầm để đánh dấu ngôn ngữ đang hiển thị. Người dùng có thể bấm ở bất kỳ vị trí nào trên nút để đổi sang ngôn ngữ còn lại. Vị trí cuộn được giữ và lựa chọn đồng bộ với trang **Cài đặt**.

![Hai thanh đầu trang ở cùng chiều rộng, một ở tiếng Việt và một ở tiếng Anh](anh/47-ngon-ngu.png)

*Hình 3.47. Đầu trang ở hai trạng thái tiếng Việt và tiếng Anh.*

Khi người dùng cuộn xuống, nút **Lên đầu trang** xuất hiện cố định ở góc dưới bên phải. Nút có hình mũi tên hướng lên và đưa người dùng trở lại đầu trang khi bấm.

![Trang chủ đã cuộn tới các hàng Phim Việt Nam và Phim Hàn Quốc, có nút Lên đầu trang ở góc dưới bên phải](anh/48-len-dau-trang.png)

*Hình 3.48. Nút Lên đầu trang ở trạng thái mặc định sau khi cuộn trang chủ.*

#### 3.2.22.2. Chân trang

Logo và thông tin đồ án nằm bên trái chân trang. Bên phải là năm liên kết **Giới thiệu**, **Liên hệ**, **Hướng dẫn sử dụng**, **Câu hỏi thường gặp** và **Điều khoản**. Các liên kết này xuất hiện ở cùng vị trí trên các trang để người dùng biết tìm thông tin hỗ trợ ở đâu.

![Chân trang có logo, tên đồ án và năm liên kết hỗ trợ](anh/49-chan-trang.png)

*Hình 3.49. Bố cục chân trang trên desktop.*

#### 3.2.22.3. Thẻ phim

Mỗi thẻ có poster, tên phim, năm phát hành và loại phim. Nếu có điểm đánh giá từ nhà phát hành, điểm nằm trên poster cạnh biểu tượng ngôi sao. Thẻ trong danh sách Top 10 còn có số hạng cạnh tên phim. Người dùng có thể đọc nhanh các thông tin này khi duyệt hàng, rồi bấm vào thẻ để mở trang giới thiệu.

![Các thẻ phim với poster, số hạng, tên, năm và loại phim](anh/50-the-phim.png)

*Hình 3.50. Các thông tin dùng để nhận diện phim trên thẻ.*

#### 3.2.22.4. Ô xem nhanh phim

Khi người dùng đặt con trỏ lên thẻ phim hoặc dùng phím Tab để chọn thẻ, một ô thông tin mở cạnh poster. Ô hiển thị tên phim, năm phát hành, thời lượng hoặc số tập, tóm tắt, thể loại và điểm đánh giá nếu có. Người dùng có thể nhấn Escape để đóng ô hoặc nhấn Enter để đọc trang giới thiệu.

Nhóm bổ sung ô xem nhanh để người đang duyệt một hàng phim có thể đọc vài dòng giới thiệu trước khi quyết định mở thẻ.

![Ô xem nhanh của một phim mở cạnh poster trong danh mục](anh/51-o-xem-nhanh.png)

*Hình 3.51. Ô xem nhanh khi người dùng giữ chuột trên thẻ phim.*

#### 3.2.22.5. Trạng thái danh sách trống

Trang **Lịch sử xem** và **Theo dõi** dùng chung bố cục gồm biểu tượng, tiêu đề, hướng dẫn ngắn và nút **Khám phá phim**. Lịch sử trống giải thích cần phát một phim hoặc tập để ghi tiến độ. Danh sách theo dõi trống giải thích cần chọn **Theo dõi** ở trang giới thiệu. Cả hai nút dẫn về danh mục phim.

![Hai trạng thái trống của Lịch sử xem và Theo dõi](anh/52-danh-sach-trong.png)

*Hình 3.52. Lời hướng dẫn riêng của hai trang có danh sách trống.*

#### 3.2.22.6. Thông báo và lỗi biểu mẫu

Thông báo ngắn xuất hiện sau thao tác đã hoàn thành, chẳng hạn sau khi đăng ký thành công hoặc thêm phim vào theo dõi. Dấu tích và nội dung ngắn cho biết kết quả trong khi người dùng vẫn ở màn hình đang làm việc. Với lỗi như sai thông tin đăng nhập, mật khẩu nhập lại chưa khớp hoặc nhập sai mã khi đăng ký, lời báo xuất hiện trong biểu mẫu để người dùng có thể sửa ngay.

![Lỗi mật khẩu nhập lại trong biểu mẫu đăng ký có ô đồng ý điều khoản, cùng thông báo chào sau đăng ký](anh/53-thong-bao-va-loi.png)

*Hình 3.53. Lỗi trong biểu mẫu và thông báo ngắn sau thao tác thành công.*

#### 3.2.22.7. Hộp thoại thành công và thất bại

Luồng đặt lại mật khẩu dùng hộp thoại để nêu kết quả cần người dùng xác nhận. **Không tìm thấy tài khoản** hướng dẫn kiểm tra lại địa chỉ email đã nhập. **Mã xác nhận chưa đúng** yêu cầu kiểm tra và nhập lại mã. Cả hai có nút **Thử lại** để quay về trường nhập. Sau khi lưu thành công, hộp thoại **Đặt lại mật khẩu thành công** có nút **Về đăng nhập**.

Mỗi hộp thoại có tiêu đề, biểu tượng, lời giải thích và một hành động rõ ràng. Biểu tượng và chữ cho phép phân biệt kết quả ngay cả khi người dùng gặp khó khăn với việc nhận biết màu sắc.

![Hai hộp thoại báo email chưa đăng ký, mã sai và một hộp thoại đặt lại mật khẩu thành công](anh/54-hop-thoai-ket-qua.png)

*Hình 3.54. Hộp thoại báo chưa tìm thấy tài khoản, mã sai và đặt lại mật khẩu thành công.*

#### 3.2.22.8. Hộp thoại yêu cầu đăng nhập

Khi khách bấm **Theo dõi**, hộp thoại **Đăng nhập để theo dõi** xuất hiện ngay trên trang phim. Tên phim được in đậm trong lời nhắc để người dùng biết mình đang lưu phim nào. Lớp phủ làm tối nhẹ phần nền nên vẫn nhìn thấy trang phim phía sau.

Nút **Đăng nhập ngay** đưa người dùng đến biểu mẫu đăng nhập. Khi đăng nhập thành công, website quay lại trang phim và thêm phim vào danh sách theo dõi. Người dùng cũng có thể chọn **Để sau** để đóng hộp thoại và tiếp tục đọc thông tin phim.

![Hộp thoại Đăng nhập để theo dõi Hai Phượng với hai nút Đăng nhập ngay và Để sau trên trang phim](anh/55-yeu-cau-dang-nhap.png)

*Hình 3.55. Hộp thoại yêu cầu đăng nhập khi khách chọn Theo dõi.*

#### 3.2.22.9. Đánh giá & Bình luận

Khối **Đánh giá & Bình luận** xuất hiện trên trang giới thiệu và trang xem phim. Điểm trung bình và số lượt ở từng mức sao được đặt bên trái. Đây là điểm do người xem chấm theo thang 5, khác với điểm theo thang 10 từ nhà phát hành trên thẻ phim. Bên dưới, người dùng có thể lọc bình luận theo số sao và sắp xếp từ mới nhất hoặc cũ nhất.

Khách vẫn có thể đọc và lọc bình luận. Ở bên phải khối điểm, nút **Đăng nhập** mở biểu mẫu đăng nhập và sau đó đưa người dùng về phần bình luận của đúng phim hoặc tập đang mở. Khi đã đăng nhập, chỗ này hiển thị biểu mẫu đánh giá. Người dùng chọn từ 1 đến 5 sao và nhập bình luận. Nhãn **Chưa chọn** giúp họ nhận ra cần chấm điểm trước khi gửi. Bình luận gửi thành công hiển thị theo tên hồ sơ.

![Khối Đánh giá và Bình luận của Hai Phượng với điểm trung bình, phân bố sao, biểu mẫu, bộ lọc và bình luận](anh/56-danh-gia-binh-luan.png)

*Hình 3.56. Khu vực Đánh giá & Bình luận sau khi đăng nhập.*

---

Các hình minh họa được lấy từ bản thiết kế Rạp Nhà trên máy tính. Các màn hình tài khoản sử dụng dữ liệu mẫu.
