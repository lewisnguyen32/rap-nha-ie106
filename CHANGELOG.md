# Lịch sử chỉnh sửa Rạp Nhà

Phước thực hiện các mốc dưới đây. Phần cập nhật theo góp ý của giảng viên ghi nhận đóng góp của Minh Quân.

## Từ wireframe đến giao diện tương tác

Bản đầu hiện thực hóa 15 màn hình phác thảo, từ trang chủ và tìm kiếm đến lọc, đọc chi tiết và chọn xem phim. Bố cục banner trên, danh sách phim dưới dựa trên phương án được 75,7% người trả lời khảo sát chọn ở mục 1.1.1. Đăng nhập, theo dõi, lịch sử xem và cài đặt được mô phỏng trên trình duyệt.

## Cập nhật hình ảnh và dữ liệu phim thật

Poster và ảnh nền của phim thật thay cho ảnh minh họa. Danh mục có thêm thông tin phát hành, tóm tắt, trailer, dữ liệu tập và liên kết xem. Bản đầu trên Git có 19 tựa (`081a1df`). Trang chi tiết **Tết ở Làng Địa Ngục** minh họa cách trình bày ảnh, tên và thời lượng từng tập.

## Trình diễn luồng xem và triển khai bản tĩnh

Ở bản trình diễn đầu, **Tears of Steel** phát bằng trình phát tích hợp có thanh tua, lựa chọn chất lượng, phụ đề tiếng Anh và lưu vị trí xem. Các phim có liên kết phát hành dẫn sang nền tảng tương ứng. Nhóm cấu hình GitHub Actions để xuất bản thư mục `dist/` lên GitHub Pages (`98f3cf7`).

## Mở rộng lựa chọn trên trang chủ

Trang chủ mở rộng từ ba lên sáu hàng để người dùng có thêm cách khám phá phim. Bản cập nhật thêm **Phim chiếu rạp**, **Phim Việt Nam**, **Phim Hàn Quốc** và chuyển hàng phát hành gần đây thành **Top 10 phim gần đây**. Danh mục tăng từ 19 lên 23 tựa khi bổ sung bốn phim Hàn (`1d5b4e0`).

Top 10 xếp theo thời điểm phát hành và dùng năm phát hành khi thiếu ngày cụ thể. **Xem tất cả** mở đủ 10 tựa theo cùng thứ hạng. Hai hàng theo quốc gia dẫn tới danh mục đã lọc sẵn. Có thể đối chiếu trang chủ trong Chương 3 với wireframe ba hàng.

## Điều chỉnh thao tác cuộn hàng phim

Các hàng phim cuộn vòng theo hai hướng, mỗi lần bấm mũi tên di chuyển hai thẻ. Chuyển động tăng tốc ở đầu lượt và chậm dần trước khi dừng. Người dùng có thể vuốt ngang trên màn hình cảm ứng. Website tôn trọng tùy chọn giảm chuyển động (`e08c32a`). Đã kiểm tra hai chiều qua điểm nối trên hàng **Top 10 phim gần đây** và **Phim Hàn Quốc**. So sánh nhịp cuộn một và hai thẻ trên màn hình hẹp là nội dung đánh giá ở Chương 4.

## Mô phỏng trình phát cho toàn bộ danh mục

Toàn bộ phim và tập mở trong trình phát ảnh tĩnh của Rạp Nhà. Trình phát mô phỏng thao tác phát, tạm dừng, tua, điều chỉnh âm lượng, mở toàn màn hình và chuyển tập. Vị trí xem được lưu theo từng phim hoặc tập. Trailer mở riêng qua YouTube.

Danh sách của **Khi Cuộc Đời Cho Bạn Quả Quýt** có bộ chọn bốn phần. Số tập và đường dẫn xem chạy liên tục từ tập 1 đến tập 16.

| Phim bộ | Phần và số tập | Nguồn đối chiếu |
| --- | --- | --- |
| Tết ở Làng Địa Ngục | Một phần, 12 tập | [K+](https://www.youtube.com/watch?v=Vmr1KahUXRk) |
| Tiệm Ăn Của Quỷ | Một phần, 6 tập | [Netflix](https://www.netflix.com/vn/title/81751769) |
| Khi Cuộc Đời Cho Bạn Quả Quýt | 16 tập, bốn đợt phát hành, bốn tập mỗi đợt | [Netflix Tudum](https://www.netflix.com/tudum/articles/when-life-gives-you-tangerines-release-date-news) |
| Gambit Hậu | Một phần, 7 tập | [Netflix](https://www.netflix.com/title/80234304?source=35) |

## Nâng ảnh trong trình phát lên Full HD

Trình phát dùng 60 ảnh WebP 1920 × 1080, gồm 19 ảnh phim lẻ và 41 ảnh tập phim bộ. Ảnh nguồn có khung điện ảnh được giữ tỷ lệ khi đặt vào khung Full HD. Các thẻ tập dùng ảnh thu nhỏ riêng để tải nhanh (`40e0696`).

## Ổn định bố cục banner trang chủ

Các slide dùng chung chiều cao cho từng hàng nội dung, giúp nút **Chi tiết**, nút **Xem trailer** và mục **Top 10 phim gần đây** giữ vị trí khi đổi phim. Nếu tiêu đề vượt hai dòng, cỡ chữ giảm tối đa 20%. Tiêu đề có thể xuống thêm dòng để hiện đầy đủ tên phim. Mô tả hiển thị tối đa ba dòng.

Banner **Thám Tử Kiên** dùng ảnh nền phiên bản không chữ với vùng cắt riêng cho máy tính và điện thoại. Đã kiểm tra vị trí nút, mục Top 10 và cách hiển thị khuôn mặt khi chuyển qua cả ba slide (`40e0696`).

## Hoàn thiện luồng quên mật khẩu

Từ trang Đăng nhập, người dùng có thể mở **Quên mật khẩu?**, nhập email đã đăng ký trên trình duyệt hoặc điền email mẫu. Luồng dùng lại màn hình xác nhận OTP trước khi mở biểu mẫu mật khẩu mới. Sau khi lưu, người dùng có thể đăng nhập bằng mật khẩu mới vừa tạo.

Màn hình **Đang tải** phản hồi trong lúc kiểm tra email hoặc lưu mật khẩu. Đường dẫn `#/dang-tai` mở riêng màn hình để minh họa trong báo cáo. Hộp thoại thất bại giải thích vấn đề và đưa tiêu điểm về trường cần sửa. Hộp thoại thành công xác nhận việc đổi mật khẩu và đưa người dùng về trang đăng nhập.

## Tinh gọn banner và tiêu đề hàng phim

Nhãn **Phim nổi bật** chuyển từ ô có viền thành chữ nhỏ trên ảnh nền. Tiêu đề mỗi hàng phim bỏ biểu tượng trang trí và nút **Chi tiết** trên banner bỏ bóng đỏ để ảnh và tên phim dễ nổi bật hơn.

## Làm rõ thứ hạng và thông tin trên thẻ phim

Số hạng Top 10 chuyển từ trên poster xuống cạnh tên phim để tránh che hình. Chữ ghi năm phát hành và loại phim tăng từ 11 px lên 13 px trên máy tính. Các thẻ dẫn đến trang giới thiệu phim dùng hiệu ứng làm sáng nhẹ poster thay cho biểu tượng **Phát** khi rê chuột.

## Đưa danh sách tập lên ngay sau thông tin phim bộ

Trang giới thiệu phim bộ đặt danh sách tập ngay dưới khối thông tin để người dùng chọn tập nhanh hơn. Trailer được mở từ nút **Trailer** cạnh nút xem.

## Cập nhật bộ logo Rạp Nhà

Logo mới kết hợp đường nét mái nhà với nút phát. Đầu trang và chân trang dùng bản có tên **Rạp Nhà**. Tab trình duyệt và màn hình chờ dùng bản rút gọn chỉ có biểu tượng.

## Thêm ô xem nhanh khi duyệt phim

Trên desktop, ô xem nhanh xuất hiện bên cạnh poster sau khoảng 0,3 giây khi rê chuột lên thẻ phim. Ô hiển thị tên, năm phát hành, thời lượng hoặc số tập, điểm đánh giá nếu có, tóm tắt và thể loại. Khi poster ở gần mép màn hình, ô tự mở về phía có đủ chỗ.

Người dùng bàn phím có thể dùng **Tab** để xem nhanh, **Escape** để đóng và **Enter** để mở trang giới thiệu. Đã thử trên Chrome ở trang chủ và trang danh mục.

## Bổ sung điều khiển và cài đặt trình phát

Thanh điều khiển đặt phát/tạm dừng, âm thanh và thời gian bên trái. Nhóm bên phải bắt đầu bằng tua lùi, tua tới và tập sau. Mỗi lần bấm nút tua hoặc phím mũi tên trái/phải sẽ tua tối đa 10 giây và hiện số giây đã tua trên khung hình.

Menu cài đặt cho phép tắt phụ đề hoặc bật câu mẫu bằng tiếng Việt hay tiếng Anh. Chất lượng có các mức **Tự động**, **1080p**, **720p** và **480p**. Thuyết minh có hai lựa chọn **Tắt** và **Tiếng Việt**. Hai mục này hiển thị trạng thái mô phỏng trên khung hình.

## Làm rõ bộ chọn ngôn ngữ và thêm đổi mật khẩu

Bộ chọn ngôn ngữ nằm trong một biểu tượng quả địa cầu nhỏ, không viền, cạnh nút tài khoản trước và sau khi đăng nhập. Khi mở, bộ chọn hiển thị nhãn **Ngôn ngữ / Language** cùng hai lựa chọn **Tiếng Việt** và **English**. Biểu tượng bánh răng dùng chung được chỉnh lại cho menu tài khoản, trang Cài đặt và trình phát.

Người dùng đã đăng nhập có thể đổi mật khẩu từ trang Cài đặt bằng cách nhập mật khẩu hiện tại rồi xác nhận mật khẩu mới. Tài khoản mẫu **Minh Quân** dùng email `minhquan@example.com` và có thể đặt mật khẩu lần đầu tại đây.

## Bổ sung theo góp ý của giảng viên

Minh Quân bổ sung nút **VI | EN**, nút **Lên đầu trang** và các nhãn cho biết bộ lọc đang áp dụng. Trang giới thiệu phim làm rõ số tập và có thêm phần **Đánh giá & Bình luận** cùng hàng **Phim cùng thể loại**. Minh Quân cũng cập nhật các màn hình đăng nhập, đăng ký, OTP và Cài đặt, thêm trang **Hướng dẫn sử dụng** và biểu mẫu phản hồi ở trang **Liên hệ**.

## Tinh chỉnh điều hướng và các hàng phim trên trang chủ

Nút **VI | EN** được thu gọn và bo góc. Bấm ở bất kỳ vị trí nào trên nút để chuyển ngôn ngữ. Menu **Thể loại** mở sau khi giữ chuột khoảng 0,3 giây hoặc mở ngay khi bấm. Menu avatar mở khi bấm, co theo nội dung và có mũi tên xoay theo trạng thái. Nút **Đăng xuất** có nền đỏ trầm khi rê chuột hoặc dùng bàn phím.

Hai mũi tên tròn được đặt ở hai mép của mỗi hàng phim, ngang giữa poster. Mỗi lượt bấm cuộn hai thẻ theo một trong hai hướng. **Xem tất cả** sáng nhẹ khi rê chuột và bỏ gạch chân.

## Ổn định vị trí khi đổi ngôn ngữ

Khi đổi **VI | EN**, các mục đầu trang giữ vị trí và trang giữ nguyên mức cuộn. Gạch đỏ dưới mục đang chọn vừa với nhãn của ngôn ngữ hiện tại. Cụm biểu tượng và chữ **Đăng nhập / Sign in** căn giữa trong nút ở cả hai ngôn ngữ.

## Căn lại các trang tài khoản và làm rõ trạng thái đang chọn

Menu bên trái giữ cùng vị trí trên **Trang cá nhân**, **Lịch sử xem**, **Theo dõi** và **Cài đặt** trên desktop. Ở Lịch sử xem và Theo dõi, số đếm được in đậm. Các điều khiển lọc hoặc sắp xếp nằm cạnh tiêu đề, để hàng phim đầu tiên ngang mép trên của menu.

Dòng gợi ý tìm kiếm đang được chọn bằng phím mũi tên có vạch đỏ. Bộ lọc đang chọn trong Lịch sử xem có viền sáng và dấu tích để dễ nhận ra.

## Làm rõ các thao tác trên Lịch sử xem

Nút **Xem tiếp** dùng nền đỏ trầm và viền sáng hơn. Sau khi mở rộng thẻ, nút dịch sang phải khoảng 16 px ở màn hình 1366 px. Khi rê chuột, nền và viền chuyển màu nhẹ, biểu tượng nhích sang phải. Nút **Xóa khỏi lịch sử** nằm ngoài mép phải của thẻ để giảm bấm nhầm khi chọn Xem tiếp. Trên desktop, nút xóa hiện dần khi rê chuột qua hàng hoặc dùng bàn phím. Nút xóa có nền đỏ đặc khi được trỏ hoặc nhận tiêu điểm bàn phím.

## Nhắc đăng nhập ngay tại trang phim

Khi khách bấm **Theo dõi**, hộp thoại hiện ngay trên trang phim. Tên phim được in đậm và lớp phủ đủ nhẹ để người dùng vẫn thấy giao diện phía sau. **Để sau** đóng hộp thoại. **Đăng nhập ngay** mở trang đăng nhập. Khi đăng nhập thành công, website quay về đúng phim, lưu vào danh sách và hiện xác nhận. Nút Đăng nhập ở đầu trang và trong phần bình luận cũng chuyển sang nền đỏ đặc khi rê chuột hoặc dùng Tab.

## Hoàn thiện bình luận và gợi ý phim liên quan

Khách có thể đọc, lọc bình luận theo mức 1–5 sao và sắp xếp **Mới nhất** hoặc **Cũ nhất**. Sau khi đăng nhập từ phần bình luận, website đưa người dùng về đúng phim hoặc tập đang xem. Biểu mẫu lấy tên từ hồ sơ và để trống số sao để người dùng tự chọn.

Hàng **Phim cùng thể loại** ở trang giới thiệu và trang xem phim có mũi tên trái, phải khi còn phim ngoài vùng nhìn thấy. Mỗi lượt bấm cuộn hai thẻ theo cách đang dùng ở Trang chủ.

## Hoàn thiện FAQ, hướng dẫn và điều khoản

Các câu hỏi trong FAQ mở và đóng độc lập, nên người dùng có thể đọc nhiều câu trả lời cùng lúc. Trang **Hướng dẫn sử dụng** dùng ảnh bìa, sáu mục theo tác vụ và liên kết mở trực tiếp màn hình cần thử. Lớp nền được cắt sát bên trong khung để viền bo góc lên màu đều. **Điều khoản sử dụng** mô tả phạm vi bản demo, dữ liệu lưu trên trình duyệt, hình ảnh và trailer, cách gửi bình luận và phản hồi. Cả ba trang hỗ trợ tiếng Việt và tiếng Anh.

## Mở rộng hàng phim trong trang tài khoản

Mép phải thẻ phim ở **Lịch sử xem** thẳng hàng với nút **Đã xem xong** trên desktop. Thanh tiến độ dài hơn. Nút **Xóa khỏi lịch sử** nằm ngoài thẻ và hiện khi rê chuột qua hàng hoặc điều hướng bằng bàn phím.

## Tinh gọn thông tin tập và nút xem

Ở mốc 28, trang giới thiệu phim bộ bỏ khung vàng ghi **Tập x / y** và gom số tập, số phần vào dòng thông tin chính. Chẳng hạn, **Khi Cuộc Đời Cho Bạn Quả Quýt** hiển thị **16 tập** · 4 phần. Hai danh sách tập trên trang giới thiệu và trang xem đều in đậm tổng số tập ở đầu danh sách. Thẻ chỉ ghi số tập, từ **Tập 1** đến **Tập 16**, và bộ chọn phần vẫn dẫn đến đúng nhóm tập. Trên trang xem, danh sách ghi rõ **Đang chọn: Tập 13** khi mở tập 13.

Nút **Xem ngay** mở phim hoặc tập đầu nếu chưa có tiến độ xem dở. Khi đã lưu tiến độ xem dở, nút đổi thành **Xem tiếp** và mở lại đúng vị trí. Với phim bộ, nút ghi thêm số tập và danh sách mở sẵn phần chứa tập đó. Tiến độ bằng 0 và tập đã xem xong đều dùng cách mở mặc định.

Trên trang xem, góc khung phát chỉ ghi trạng thái mô phỏng và thanh điều khiển dành chỗ cho thời gian cùng các nút phát. Số tập đang mở nằm ngay dưới trình phát, ví dụ **Tập 13**. Tổng số tập nằm ở đầu danh sách bên dưới.

Xem các luồng trình diễn trong [README](README.md), các lỗi đã xử lý trong [danh sách lỗi](BUGS.md) và các điểm còn mở trong [giới hạn bản demo](DEMO_LIMITATIONS.md).
