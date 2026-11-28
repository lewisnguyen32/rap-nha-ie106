# Danh sách lỗi Rạp Nhà

Đã sửa và kiểm tra trên bản chạy cục bộ.

- [x] **Đầu trang bị xê dịch khi khách đổi VI ↔ EN.** Các mục điều hướng và nút đăng nhập giữ độ rộng theo nhãn dài hơn. Trên Trang chủ, bấm VI | EN qua lại và đối chiếu vị trí ô tìm kiếm, nút ngôn ngữ và nút đăng nhập.
- [x] **Gạch đỏ dưới Home bị rộng và lệch chữ.** Gạch đỏ căn giữa và khớp độ rộng của nhãn đang hiển thị. Đổi sang EN rồi quan sát gạch dưới **Home**.
- [x] **Trang nhảy khi đổi VI ↔ EN đang ở giữa trang.** Vị trí cuộn được giữ khi đổi ngôn ngữ. Cuộn đến một hàng phim giữa Trang chủ rồi đổi EN → VI và VI → EN vài lần.
- [x] **Menu tài khoản lệch với phim đầu tiên ở Lịch sử xem.** Số mục và bộ lọc nằm cạnh tiêu đề trang. Hàng phim bắt đầu ngang với mép trên của menu bên trái.
- [x] **Menu tài khoản lệch với phim đầu tiên ở Theo dõi.** Số phim và ô sắp xếp nằm cạnh tiêu đề trang. Lưới phim hoặc khung danh sách trống bắt đầu ngang mép trên của menu.
- [x] **Menu bên trái thay đổi vị trí khi qua các trang tài khoản.** Trên desktop, bấm lần lượt **Trang cá nhân**, **Lịch sử xem**, **Theo dõi** và **Cài đặt**. Menu giữ cùng vị trí.
- [x] **Số đếm khó thấy ở Lịch sử xem và Theo dõi.** Chữ số được in đậm, tăng lên 20 px và sáng hơn phần mô tả. Xóa một mục để kiểm tra số giảm ngay.
- [x] **Nút xóa nằm sát Xem tiếp và khó nhận ra khi rê chuột.** Thùng rác ở **Lịch sử xem** nằm ngoài mép phải thẻ. Trên desktop, rê chuột qua hàng hoặc dùng Tab để hiện nút. Thùng rác và nút × ở **Theo dõi** chuyển sang nền đỏ đặc với biểu tượng trắng khi rê chuột hoặc Tab tới nút.
- [x] **Dấu hiệu đang chọn trong gợi ý và bộ lọc Lịch sử xem (F2).** Nhập `Furie` rồi nhấn ↑/↓ để kiểm tra vạch đỏ ở dòng đang chọn. Đổi giữa **Tất cả**, **Đang xem** và **Đã xem xong** để kiểm tra dấu tích và viền ở bộ lọc đang chọn. Tương phản tối thiểu theo màu CSS là **6,02:1** cho vạch trên nền dòng và **5,85:1** cho viền trên nền trong của bộ lọc. [Audit desktop, mục 3 và phát hiện F2](docs/audit-desktop/README.md)
- [x] **Khách bấm Theo dõi chưa rõ lý do cần đăng nhập.** Mở phim khi chưa đăng nhập và bấm **Theo dõi** để thấy hộp thoại ngay trên trang phim. Bấm **Để sau** để đóng, hoặc bấm **Đăng nhập ngay** để chuyển sang đăng nhập. Hoàn tất thì quay lại đúng phim, thêm vào danh sách và hiện xác nhận. [Audit desktop, phát hiện F7](docs/audit-desktop/README.md)
- [x] **Luồng Đánh giá & Bình luận chưa rõ điều kiện gửi và mặc định 5 sao.** Khách xem được bình luận và thấy lời nhắc đăng nhập ngay tại chỗ. Bấm đăng nhập từ phần này rồi xác thực để quay về đúng phim hoặc tập tại phần bình luận. Biểu mẫu dùng tên hồ sơ, để trống số sao ban đầu và báo ngay bên dưới khi chưa chọn sao hoặc bình luận dưới 5 ký tự. Sau khi gửi, bài đánh giá xuất hiện theo bộ lọc và thứ tự hiện tại.

  Cả khách và người đã đăng nhập có thể lọc **Tất cả** hoặc **1–5 sao** và sắp xếp **Mới nhất/Cũ nhất** trên trang giới thiệu và trang xem phim. Mặc định hiển thị tất cả, mới nhất trước. Khi bộ lọc không có kết quả, bấm **Xem tất cả bình luận** để bỏ lọc.

- [x] **Phim cùng thể loại thiếu nút chuyển sang trái và phải.** Mục này ở trang giới thiệu và trang xem phim đã dùng hàng cuộn như Trang chủ. Mỗi lần bấm di chuyển hai thẻ và có thể cuộn vòng. Khi toàn bộ thẻ vừa trong một hàng, mũi tên ẩn. Có thể thử với **Hai Phượng** và **Tears of Steel** để xem hai trường hợp.
