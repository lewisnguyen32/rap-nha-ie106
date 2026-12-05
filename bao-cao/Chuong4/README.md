# Chương 4. Tương tác giao diện

Chương này trình bày hệ thống tương tác giao diện của bản mẫu **Rạp Nhà** trên Figma (`RapNha_IE106`), đối chiếu đồng bộ với các luồng vận hành thực tế của giao diện web. Toàn bộ bản mẫu được tổ chức thành **7 cụm chức năng (`Cụm 1` – `Cụm 7`)** với **123 khung màn hình và lớp phủ**, **5 luồng trình diễn (`Flow 1` – `Flow 5`)**, **15 bộ Interactive Component Sets (`IC1` – `IC15`, 128 biến thể)** cùng 2 thành phần điều hướng toàn cục (`.site-header` 18 biến thể, `.site-footer` 4 biến thể), tạo nên tổng cộng **3.011 nút tương tác** và **3.189 liên kết/phản hồi** không phát sinh liên kết hỏng hay lỗi cuộn.

## 4.1. Tổng quan Prototype và Hệ thống 5 Luồng người dùng

Kiến trúc tương tác của Rạp Nhà được tổ chức thành **5 điểm khởi đầu luồng (`Flow Starting Points`)** khép kín, cho phép giảng viên và người kiểm thử trải nghiệm trọn vẹn hành trình từ vai trò khách vãng lai đến thành viên đã đăng nhập mà không bị trùng lặp luồng (Hình 4.1 và Hình 4.2):

- **Flow 1 · Khách (Guest)** (bắt đầu tại `01a-Home-Guest-Slide1`): Mô phỏng trải nghiệm truy cập chưa đăng nhập với nút viền **Đăng nhập** trên thanh đầu trang, duyệt banner 3 phim, cuộn 6 hàng phim, mở ô xem nhanh, lọc danh mục và cơ chế nhắc đăng nhập khi bấm **Theo dõi**.
- **Flow 2 · Đăng nhập & OTP** (bắt đầu tại `05a-Login`): Tập trung toàn bộ quy trình xác thực tại Cụm 2 gồm đăng nhập, đăng ký, nhập mã OTP 6 ô tách biệt, khôi phục mật khẩu, kiểm tra lỗi biểu mẫu, hộp thoại phản hồi (`M3a`, `M3b`, `M4b`) và màn hình chờ xử lý `11-Loading`.
- **Flow 3 · Thành viên (Auth)** (bắt đầu tại `01d-Home-Auth`): Trải nghiệm trang chủ sau khi đăng nhập thành công; góc phải đầu trang chuyển sang huy hiệu đại diện **MQ** kèm trình đơn mở rộng truy cập nhanh khu vực cá nhân hóa và chuyển ngữ song ngữ `VI | EN`.
- **Flow 4 · Chi tiết & Xem phim** (bắt đầu tại `03b-Detail-Movie-Auth`): Kết nối toàn bộ trang giới thiệu phim lẻ/phim bộ (`03a`–`03j`), hộp thoại trailer (`M1`/`M1b`), nút **Theo dõi** (`IC11`), khu vực chấm sao – đánh giá (`IC4`, `IC8`) và trình phát mô phỏng (`04a`–`04n`, `IC10`, `IC12`, toàn màn hình).
- **Flow 5 · Quản lý Tài khoản** (bắt đầu tại `12a-Profile-View`): Bao phủ khu vực hậu đăng nhập gồm **Trang cá nhân**, **Lịch sử xem** (`IC13`), **Theo dõi** (`IC15`, `IC1`), **Cài đặt** (`IC3`, `IC8`, chuyển ngữ hai chiều `15 ↔ 21c → 15-SwitchedVI`) và hệ thống 11 thông báo nổi (`H4a`–`H4k`).

![Danh sách 5 Flow Starting Points trên thanh điều hướng Prototype và màn hình khởi đầu Flow 1 · Khách (01a-Home-Guest-Slide1)](anh/01-tong-quan-5-luong.png)

*Hình 4.1. Danh sách 5 Flow Starting Points trên thanh điều hướng Prototype và màn hình khởi đầu Flow 1 · Khách (01a-Home-Guest-Slide1).*

![Bốn điểm khởi đầu luồng còn lại trong hệ thống Prototype: Flow 2 (05a-Login), Flow 3 (01d-Home-Auth), Flow 4 (03b-Detail-Movie-Auth) và Flow 5 (12a-Profile-View)](anh/02-bon-luong-chinh-flow2-den-flow5.png)

*Hình 4.2. Bốn điểm khởi đầu luồng còn lại trong hệ thống Prototype: Flow 2 (05a-Login), Flow 3 (01d-Home-Auth), Flow 4 (03b-Detail-Movie-Auth) và Flow 5 (12a-Profile-View).*

Để đảm bảo nhịp phản hồi nhất quán và tự nhiên như ứng dụng web thực tế, toàn bộ prototype áp dụng bộ quy chuẩn chuyển cảnh chung được tổng hợp trong Bảng 4.1.

*Bảng 4.1. Quy chuẩn hiệu ứng chuyển cảnh dùng chung trên toàn bộ Prototype Rạp Nhà.*

| Loại hiệu ứng | Thời lượng chuẩn | Đường cong (Easing) | Ngữ cảnh áp dụng tiêu biểu |
| --- | --- | --- | --- |
| `Dissolve` | `120–220ms` | `Ease out` | Chuyển trang chính, đóng/mở trình đơn thả xuống, hộp thoại modal và lớp phủ xem nhanh. |
| `Smart animate` | `160–280ms` | `Ease out` | Chuyển slide banner (`250–280ms`), gạt công tắc (`160ms`), chuyển ngữ (`180ms`), mở FAQ (`180ms`), dồn thẻ khi xóa (`200–220ms`), phóng toàn màn hình (`250ms`). |
| `Scroll animate` | `360–400ms` | `Ease out` | Cuộn ngang từng hàng phim bằng nút mũi tên (`360ms`) và nút nổi **Lên đầu trang** (`400ms`). |
| `After delay` | `500–2.200ms` | `Ease out` | Mô phỏng gõ tìm kiếm (`500ms`), gõ ô nhập liệu (`550ms`), tua nhanh ±10s (`700ms`), màn hình `11-Loading` (`700ms`) và tự ẩn thông báo Toast (`2.200ms`). |

## 4.2. Tương tác Đầu trang (.site-header) và Chuyển ngữ (Cụm 1)

Khu vực điều hướng toàn cục được tổ chức trong `Cụm 1 · Đầu trang & Overlays` gồm 7 lớp phủ (`O1a/O1b`, `O2a/O2b`, `O3a/O3b`, `H1`) và Component Set **`.site-header`** với **18 biến thể** (tổng cộng 271 nút tương tác và 308 phản hồi). Thanh đầu trang có kích thước `1475 × 75px`, được neo cố định ở mép trên khung nhìn (`Scroll position: Fixed`) trên mọi màn hình cuộn dọc, giúp người dùng luôn tiếp cận nhanh thanh tìm kiếm, bộ lọc thể loại và trình đơn tài khoản.

Hệ thống 18 biến thể của `.site-header` được tổ hợp theo ba trục ngữ cảnh: trạng thái định danh (**Guest / Auth**), ngôn ngữ (**VI / EN**) và trạng thái trình đơn (**Closed / Genres / SearchTyping / SearchResults / Avatar**). Các tương tác trọng tâm trên thanh đầu trang bao gồm (Hình 4.3, Hình 4.4 và Hình 4.5):

- **Chuyển đổi trạng thái Khách ↔ Thành viên và chỉ báo trang hiện hành:** Ở các màn hình Khách (`01a`–`01c`, `02a`–`02g`, `03a`, `03c`–`03d`, `03h`, `05a`), góc phải hiển thị nút viền **Đăng nhập** dẫn trực tiếp sang Flow 2. Khi chuyển sang màn hình Thành viên (`01d`–`01f`, `02h`–`02k`, `03b`, `03e`–`03g`, `03i`–`03j`, `12a`–`15`), nút này đổi thành huy hiệu tròn **MQ** kèm mũi tên mở trình đơn cá nhân. Mục điều hướng đang hoạt động được đánh dấu bằng vạch gạch chân đỏ phía dưới, còn ở các trang xác thực hoặc tài khoản vạch này tự ẩn để tránh nhiễu ngữ cảnh.
- **Trình đơn thả xuống Thể loại (`Menu=Genres` và `O1a/O1b`):** Khi người dùng nhấp (`On click`) hoặc rê chuột giữ `200ms` (`Mouse enter`) vào nút **Thể loại**, mũi tên đảo hướng lên (`^`) với sắc hồng san hô (`#FF818A`) và xổ danh sách 12 thể loại phim. Chọn một thể loại dẫn ngay sang trang Danh mục đã lọc; khi di chuột ra ngoài (`Mouse leave 120ms` qua `Header-EmptyCloseZone` hoặc các mục lân cận) hay nhấp vào vùng trống (`Dropdown-ClickCatcher`), trình đơn tự động đóng mượt.
- **Ô tìm kiếm nhanh và hộp gợi ý (`SearchTyping → SearchResults`, `O2a/O2b`):** Nhấp vào ô **Tìm tên phim...** chuyển sang biến thể đang gõ (`Smart animate 160ms`), sau độ trễ `500ms` (`After delay`) tự động xổ hộp gợi ý kết quả tức thời có vạch nhấn đỏ ở mép trái dòng đang chọn. Người dùng có thể nhấp trực tiếp tựa phim gợi ý để mở Trang chi tiết (*Hai Phượng*) hoặc chọn **Xem tất cả kết quả** để sang trang Khám phá.
- **Trình đơn tài khoản (`Menu=Avatar` và `O3a/O3b`):** Nhấp vào huy hiệu **MQ** xoay mũi tên lên trên và mở danh sách lối tắt tới bốn trang tài khoản (**Trang cá nhân**, **Lịch sử xem**, **Theo dõi**, **Cài đặt**) cùng nút **Đăng xuất** nổi bật màu đỏ trầm đưa người dùng trở về trạng thái Khách kèm thông báo `H4e`.
- **Chuyển đổi ngôn ngữ hai chiều `VI ↔ EN` (`IC5-Header-LangSwitch` và `IC9-AutoToast`):** Nút viên thuốc `VI | EN` (`IC5`, 2 biến thể) trượt mượt bằng `Smart animate 180ms`. Khi chuyển `VI → EN`, hệ thống mở các màn hình tiếng Anh (`21a`, `21b`, `21c`) kèm `IC9-AutoToast` (*"Switched to English."*). Khi chuyển ngược `EN → VI`, luồng đi qua ba màn hình đích chuyên biệt (`01a-Home-Guest-SwitchedVI`, `01d-Home-Auth-SwitchedVI`, `15-Settings-SwitchedVI`) bật thông báo *"Đã chuyển sang Tiếng Việt."* ghim góc dưới phải và tự ẩn sau `After delay 2.200ms`, bảo đảm các trang mặc định không tự bật thông báo nhầm khi mới mở.

![Hai biến thể tương tác tiêu biểu của .site-header trạng thái Thành viên: mở danh sách 12 Thể loại với mũi tên hướng lên màu nhấn (trên) và hộp gợi ý tìm kiếm nhanh (dưới)](anh/03-dau-trang-the-loai-va-tim-kiem.png)

*Hình 4.3. Hai biến thể tương tác tiêu biểu của .site-header trạng thái Thành viên: mở danh sách 12 Thể loại với mũi tên hướng lên màu nhấn (trên) và hộp gợi ý tìm kiếm nhanh (dưới).*

![Ba lớp phủ điều hướng chính trong Cụm 1: trình đơn 12 thể loại O1a (trái), hộp gợi ý tìm kiếm O2a (giữa) và trình đơn tài khoản O3a (phải)](anh/04-ba-lop-phu-dau-trang-o1-o2-o3.png)

*Hình 4.4. Ba lớp phủ điều hướng chính trong Cụm 1: trình đơn 12 thể loại O1a (trái), hộp gợi ý tìm kiếm O2a (giữa) và trình đơn tài khoản O3a (phải).*

![Component Set chuyển đổi ngôn ngữ IC5-Header-LangSwitch với dây nối tím hai chiều (trái) và hộp thông báo tự ẩn IC9-AutoToast (phải)](anh/05-chuyen-ngu-ic5-va-ic9.png)

*Hình 4.5. Component Set chuyển đổi ngôn ngữ IC5-Header-LangSwitch với dây nối tím hai chiều (trái) và hộp thông báo tự ẩn IC9-AutoToast (phải).*

## 4.3. Tương tác Cụm Xác thực – Flow 2 (Cụm 2)

Nghiệp vụ xác thực tài khoản được gom tập trung trong `Cụm 2 · Xác thực` gắn với **Flow 2 · Đăng nhập & OTP**, bao gồm **14 khung màn hình và hộp thoại** (186 nút tương tác, 197 phản hồi). Bố cục Cụm 2 tổ chức thành ba nhánh mạch lạc: hàng trên là luồng chuẩn (`05a-Login`, `06a-Register`, `07a-OTP-Register`, `11-Loading`), hàng giữa là các trạng thái kiểm tra lỗi biểu mẫu ngay tại chỗ (`05b-Login-Error`, `06b-Register-Error-Terms`, `06c-Register-Error-Password`, `07b-OTP-Register-Error`) và hàng dưới là luồng khôi phục tài khoản (`08a-Forgot-Password`, `09-OTP-Recovery`, `10a-Reset-Password`) kèm ba hộp thoại kết quả `M3a`, `M3b`, `M4b` (Hình 4.6).

![Tổng quan sơ đồ tương tác Cụm 2 · Xác thực (14 khung màn hình và 197 phản hồi) gồm luồng đăng nhập/đăng ký, các trạng thái báo lỗi, luồng khôi phục mật khẩu và nhóm hộp thoại M3a, M3b, M4b](anh/06-tong-quan-cum-2-xac-thuc.png)

*Hình 4.6. Tổng quan sơ đồ tương tác Cụm 2 · Xác thực (14 khung màn hình và 197 phản hồi) gồm luồng đăng nhập/đăng ký, các trạng thái báo lỗi, luồng khôi phục mật khẩu và nhóm hộp thoại M3a, M3b, M4b.*

### 4.3.1. Bộ ô nhập liệu tương tác (IC6-Input-Typing), Đăng nhập và Đăng ký

Toàn bộ các trường nhập dữ liệu trong Cụm 2 (cùng biểu mẫu Cài đặt và Liên hệ) sử dụng Component Set **`IC6-Input-Typing`** gồm **10 biến thể** phủ ba loại trường: **Email** (`Empty → Typing → Filled`), **Mật khẩu** (bổ sung biến thể `Filled ↔ Visible` cho biểu tượng con mắt ẩn/hiện mật khẩu) và **OTP 6 ô** (`Empty → Typing → Filled`). Khi nhấp vào ô trống (`On click`), viền sáng kích hoạt trạng thái gõ và tự động chuyển sang trạng thái đã điền dữ liệu sau `After delay 550ms`, giúp người thử prototype trải nghiệm cảm giác nhập liệu liền mạch (Hình 4.7).

![Component Set IC6-Input-Typing gồm 10 biến thể mô phỏng chu trình nhập liệu Email, Mật khẩu (kèm nút ẩn/hiện) và mã OTP 6 chữ số](anh/07-bo-o-nhap-lieu-ic6.png)

*Hình 4.7. Component Set IC6-Input-Typing gồm 10 biến thể mô phỏng chu trình nhập liệu Email, Mật khẩu (kèm nút ẩn/hiện) và mã OTP 6 chữ số.*

Tại màn hình **`05a-Login`** (Hình 4.8), thẻ biểu mẫu đặt giữa nền tối mờ có liên kết **← Về trang chủ** để quay lại Flow 1, hai trường nhập Email và Mật khẩu, tùy chọn **Ghi nhớ mật khẩu**, liên kết **Quên mật khẩu?** và nút chuyển sang **Đăng ký**. Khi nhấp **Đăng nhập →**, hệ thống chuyển qua `11-Loading` để vào Flow 3, hoặc hiển thị trạng thái lỗi nội tuyến `05b-Login-Error` khi sai thông tin. Tương tự, màn hình **`06a-Register`** thu thập Tên hiển thị, Email, Mật khẩu và xác nhận Điều khoản sử dụng; nếu người dùng chưa đánh dấu đồng ý điều khoản hoặc nhập mật khẩu xác nhận không khớp, hệ thống phản hồi lỗi đỏ ngay trong biểu mẫu qua `06b-Register-Error-Terms` và `06c-Register-Error-Password` để sửa kịp thời mà không mất dữ liệu đã điền (Hình 4.9).

![Màn hình Đăng nhập 05a-Login với thanh đầu trang trạng thái Khách, liên kết quay về trang chủ, trường nhập IC6 và các lối rẽ Quên mật khẩu / Đăng ký](anh/08-man-hinh-dang-nhap-05a.png)

*Hình 4.8. Màn hình Đăng nhập 05a-Login với thanh đầu trang trạng thái Khách, liên kết quay về trang chủ, trường nhập IC6 và các lối rẽ Quên mật khẩu / Đăng ký.*

![Màn hình Đăng ký tài khoản mới 06a-Register (trái) và trạng thái báo lỗi nội tuyến 06b-Register-Error-Terms khi chưa đồng ý Điều khoản sử dụng (phải)](anh/09-dang-ky-06a-va-loi-dieu-khoan-06b.png)

*Hình 4.9. Màn hình Đăng ký tài khoản mới 06a-Register (trái) và trạng thái báo lỗi nội tuyến 06b-Register-Error-Terms khi chưa đồng ý Điều khoản sử dụng (phải).*

### 4.3.2. Xác nhận OTP 6 ô, Khôi phục mật khẩu và Màn hình chờ 11-Loading

Sau khi biểu mẫu đăng ký hợp lệ, nút **Tiếp tục →** đưa người dùng tới **`07a-OTP-Register`** (Hình 4.10) gồm sáu ô nhập ký tự tách rời có viền sáng tiêu điểm, địa chỉ email nhận mã (`mquan@gmail.com`), đồng hồ đếm ngược (`00:27`) và liên kết **Quay lại đăng ký**. Khi bấm **Gửi lại mã**, hệ thống mở thông báo nổi `H4k-Floating-Toast-OtpResent` (*"Đã gửi lại mã xác nhận."*, tự đóng sau `2.200ms`); nếu nhập sai mã, luồng chuyển sang `07b-OTP-Register-Error` và bật hộp thoại **`M3b-Modal-OTPError`** với nút **Thử lại** (`Close overlay`, Hình 4.11).

![Màn hình Xác nhận mã OTP đăng ký (07a-OTP-Register) với 6 ô nhập tách biệt, email nhận mã và đồng hồ đếm ngược gửi lại mã](anh/10-xac-nhan-otp-dang-ky-07a.png)

*Hình 4.10. Màn hình Xác nhận mã OTP đăng ký (07a-OTP-Register) với 6 ô nhập tách biệt, email nhận mã và đồng hồ đếm ngược gửi lại mã.*

![Thông báo nổi H4k-Floating-Toast-OtpResent khi yêu cầu gửi lại mã (trái) và hộp thoại báo lỗi M3b-Modal-OTPError kèm thao tác Close overlay (phải)](anh/11-toast-otp-h4k-va-loi-m3b.png)

*Hình 4.11. Thông báo nổi H4k-Floating-Toast-OtpResent khi yêu cầu gửi lại mã (trái) và hộp thoại báo lỗi M3b-Modal-OTPError kèm thao tác Close overlay (phải).*

Đối với luồng **Quên mật khẩu**, người dùng đi qua chuỗi ba bước tuần tự: nhập email tại **`08a-Forgot-Password`** → xác thực mã 6 số tại **`09-OTP-Recovery`** (có lối tắt **Đổi email** quay lại `08a`) → đặt mật khẩu mới tại **`10a-Reset-Password`** (Hình 4.12). Trong quá trình này, hai hộp thoại kết quả đảm bảo phản hồi rõ ràng: **`M3a-Modal-AccountNotFound`** báo khi email chưa tồn tại (nút **Thử lại** đóng lớp phủ) và **`M4b-Modal-ResetSuccess`** xác nhận đặt lại mật khẩu thành công kèm nút **Về đăng nhập** đưa về `05a-Login` (Hình 4.13).

![Chuỗi ba bước khôi phục tài khoản: 08a-Forgot-Password (trái), 09-OTP-Recovery có dây nối quay về đổi email (giữa) và 10a-Reset-Password thiết lập mật khẩu mới (phải)](anh/12-luong-khoi-phuc-mat-khau-08a-09-10a.png)

*Hình 4.12. Chuỗi ba bước khôi phục tài khoản: 08a-Forgot-Password (trái), 09-OTP-Recovery có dây nối quay về đổi email (giữa) và 10a-Reset-Password thiết lập mật khẩu mới (phải).*

![Hộp thoại cảnh báo không tìm thấy tài khoản M3a-Modal-AccountNotFound (trái) và hộp thoại xác nhận hoàn tất M4b-Modal-ResetSuccess (phải)](anh/13-hop-thoai-m3a-va-m4b.png)

*Hình 4.13. Hộp thoại cảnh báo không tìm thấy tài khoản M3a-Modal-AccountNotFound (trái) và hộp thoại xác nhận hoàn tất M4b-Modal-ResetSuccess (phải).*

Ở bước hoàn tất đăng nhập hoặc xác nhận OTP đăng ký, hệ thống hiển thị màn hình trung gian **`11-Loading`** (Hình 4.14) với biểu tượng Rạp Nhà trong vòng xoay màu đỏ và tự động điều hướng (`After delay 700ms`) vào trang chủ Thành viên `01d-Home-Auth`, đồng thời vẫn giữ nút phụ **Quay lại đăng nhập** giúp người dùng chủ động thoát phiên chờ nếu cần. Bảng 4.2 tóm tắt các thông số tương tác chính của Cụm 1 và Cụm 2.

![Màn hình trạng thái trung gian 11-Loading xử lý phiên tài khoản (tự động chuyển vào 01d-Home-Auth sau After delay 700ms, kèm dây nối Quay lại đăng nhập)](anh/14-man-hinh-cho-11-loading.png)

*Hình 4.14. Màn hình trạng thái trung gian 11-Loading xử lý phiên tài khoản (tự động chuyển vào 01d-Home-Auth sau After delay 700ms, kèm dây nối Quay lại đăng nhập).*

*Bảng 4.2. Tóm tắt thông số tương tác chính của Cụm 1 (Đầu trang) và Cụm 2 (Xác thực).*

| Nhóm chức năng | Thành phần / Màn hình | Thao tác (Trigger) | Hành động & Hiệu ứng |
| --- | --- | --- | --- |
| Trình đơn Thể loại | `.site-header` (`Menu=Genres`), `O1a/O1b` | `On click` / `Mouse enter 200ms` / `leave 120ms` | Đổi biến thể (mũi tên `^` `#FF818A`), đóng qua `ClickCatcher` |
| Tìm kiếm & Gợi ý | `.site-header` (`SearchTyping` → `Results`), `O2a/O2b` | `On click` → `After delay 500ms` | `Smart animate 160ms` → mở gợi ý → mở Chi tiết / Danh mục |
| Trình đơn Avatar | `.site-header` (`Menu=Avatar`), `O3a/O3b` | `On click` | Mở 4 lối tắt tài khoản & nút **Đăng xuất** về Guest |
| Chuyển ngữ `VI ↔ EN` | `IC5-Header-LangSwitch` + `IC9-AutoToast` | `On click` + `After delay 2200ms` | `Smart animate 180ms` → `21a–21c` / `*SwitchedVI` → ẩn Toast |
| Nhập liệu tự động | `IC6-Input-Typing` (10v) | `On click` + `After delay 550ms` | `Empty → Typing → Filled` (mật khẩu có `Filled ↔ Visible`) |
| Hộp thoại & OTP | `M3a`, `M3b`, `M4b`, `H4k` | `On click` / `After delay 2200ms` | `Open/Close overlay`, nút **Về đăng nhập** → `05a-Login` |
| Màn hình chờ | `11-Loading` | `After delay 700ms` / `On click` | `Navigate to 01d-Home-Auth` / **Quay lại đăng nhập** → `05a` |

## 4.4. Tương tác giao diện Trang chủ (Cụm 3)

### 4.4.1. Tổng quan Trang chủ (Flow 1, Flow 3) và Banner phim nổi bật (01a–01f)

Khu vực Trang chủ và Khám phá nằm trong `Cụm 3 · Trang chủ & Khám phá` gồm **27 khung màn hình** (706 nút tương tác, 736 phản hồi), phục vụ song song **Flow 1 · Khách** (`01a`–`01c`, `21b`, `01a-Home-Guest-SwitchedVI`) và **Flow 3 · Thành viên** (`01d`–`01f`, `21a`, `01d-Home-Auth-SwitchedVI`). Các màn hình trang chủ có kích thước `1475 × 3364px` (bản Thành viên `3363px`), cấu hình `Scroll overflow: Vertical` để người dùng cuộn dọc qua banner và sáu hàng phim bên dưới.

Tại đầu trang, **Banner phim nổi bật** (`1475,2 × 544,03px`) xoay vòng khép kín ba tác phẩm tiêu điểm trên cả hai luồng Khách (`01a ↔ 01b ↔ 01c`) và Thành viên (`01d ↔ 01e ↔ 01f`): **Slide 1 – Tết ở Làng Địa Ngục** (nút **Chi tiết** mở `03j-Detail-TetOLangDiaNguc-Auth`, nút **Xem trailer** mở `M1b-Modal-Trailer-TetOLangDiaNguc`), **Slide 2 – Hai Phượng** (mở `03h`/`03i`) và **Slide 3 – Thám Tử Kiên: Kỳ Án Không Đầu** (mở `03a`/`03b`, Hình 4.15). Người dùng chuyển slide bằng hai nút mũi tên `< >` (`42 × 42px`, `On click → Smart animate, Ease out, 280ms`, Hình 4.16) hoặc ba chấm chỉ báo phía dưới (`Smart animate, Ease out, 250ms`), trong khi vị trí cụm nút **Chi tiết / Xem trailer** được giữ cố định xuyên suốt ba slide để không gây xô lệch bố cục.

![Ba slide xoay vòng trên Banner Trang chủ Thành viên (01d Tết ở Làng Địa Ngục, 01e Hai Phượng, 01f Thám Tử Kiên) với vị trí cụm nút hành động giữ cố định](anh/15-ba-slide-banner-trang-chu.png)

*Hình 4.15. Ba slide xoay vòng trên Banner Trang chủ Thành viên (01d Tết ở Làng Địa Ngục, 01e Hai Phượng, 01f Thám Tử Kiên) với vị trí cụm nút hành động giữ cố định.*

![Cụm dây nối điều hướng trên Banner Trang chủ 01a (trên) và bảng thông số nút mũi tên lùi: On click → Navigate to 01c-Home-Guest-Slide3, Smart animate 280ms (dưới)](anh/16-banner-day-noi-va-smart-animate-280ms.png)

*Hình 4.16. Cụm dây nối điều hướng trên Banner Trang chủ 01a (trên) và bảng thông số nút mũi tên lùi: On click → Navigate to 01c-Home-Guest-Slide3, Smart animate 280ms (dưới).*

### 4.4.2. Sáu hàng phim cuộn ngang (.film-strip) và liên kết Xem tất cả

Bên dưới banner là **6 hàng phim** phân nhóm rõ ràng gồm **Top 10 phim gần đây**, **Phim chiếu rạp**, **Phim Việt Nam**, **Phim Hàn Quốc**, **Rạp Nhà tuyển chọn** và **Điểm cao từ nhà phát hành**. Mỗi dải poster `.film-strip` (`1351,05 × 367,66px`) được gán thuộc tính `Scroll overflow: Horizontal` và `Scroll position: Scroll with parent` (Hình 4.17), kết hợp hai nút mũi tên tròn `44 × 44px` ở hai đầu hàng (`On click → Scroll to: Container, Animate, Ease out, 360ms`) giúp cuộn ngang mượt mà mà không làm vỡ lưới trang chủ. Tại góc phải tiêu đề hàng, liên kết **Xem tất cả →** kích hoạt `On click → Navigate to` mở danh mục tương ứng bằng hiệu ứng `Dissolve 220ms` (ví dụ hàng Top 10 dẫn tới `02d-Catalog-Top10-Guest`, Hình 4.18).

![Cấu hình Scroll overflow: Horizontal và Scroll position: Scroll with parent trên dải poster .film-strip của hàng phim Trang chủ](anh/17-cuon-ngang-hang-phim-film-strip.png)

*Hình 4.17. Cấu hình Scroll overflow: Horizontal và Scroll position: Scroll with parent trên dải poster .film-strip của hàng phim Trang chủ.*

![Thông số Interaction details của liên kết Xem tất cả: On click → Navigate to 02d-Catalog-Top10-Guest (Dissolve, Ease out, 220ms)](anh/18-lien-ket-xem-tat-ca-220ms.png)

*Hình 4.18. Thông số Interaction details của liên kết Xem tất cả: On click → Navigate to 02d-Catalog-Top10-Guest (Dissolve, Ease out, 220ms).*

### 4.4.3. Ô xem nhanh phim (IC14, H1) và Nút Lên đầu trang (H3)

Để người dùng đọc nhanh tóm tắt mà không phải rời trang chủ, thẻ phim được xây dựng bằng Component Set **`IC14-FilmCard-HoverPreview`** (4 biến thể theo `Role: Guest/Auth × State: Default/Preview`, Hình 4.19). Khi rê chuột vào thẻ (`Mouse enter`, trễ `250ms`), thẻ chuyển tại chỗ sang biến thể `Preview` (`Dissolve 150ms`) hiển thị tên phim, năm, thời lượng/số tập, điểm đánh giá, tóm tắt ngắn và thể loại mà không khóa thao tác cuộn trang; khi rời chuột (`Mouse leave 120ms`), thẻ tự thu về `Default`; nhấp trực tiếp mở Trang giới thiệu phim (`03a`/`03b`, `Dissolve 150ms`). Trường hợp mở dạng lớp phủ độc lập **`H1-Hover-FilmPreview`** (`312 × 182px`, Hình 4.20), hệ thống thiết lập `Mouse leave (Delay 220ms) → Close overlay` và `On click → Navigate to 03a (Dissolve 200ms)`.

![Component Set IC14-FilmCard-HoverPreview (4 biến thể Guest/Auth × Default/Preview) cùng hệ thống dây nối tím chuyển trạng thái tại chỗ và dây mở chi tiết phim](anh/19-o-xem-nhanh-ic14.png)

*Hình 4.19. Component Set IC14-FilmCard-HoverPreview (4 biến thể Guest/Auth × Default/Preview) cùng hệ thống dây nối tím chuyển trạng thái tại chỗ và dây mở chi tiết phim.*

![Khung lớp phủ H1-Hover-FilmPreview cùng bảng thông số tự đóng (Mouse leave 220ms → Close overlay) và điều hướng chi tiết phim (Dissolve 200ms)](anh/20-lop-phu-xem-nhanh-h1.png)

*Hình 4.20. Khung lớp phủ H1-Hover-FilmPreview cùng bảng thông số tự đóng (Mouse leave 220ms → Close overlay) và điều hướng chi tiết phim (Dissolve 200ms).*

Do các trang danh sách và trang chủ có chiều cao lớn (`~3.363px`), nút nổi **`H3-Floating-BackToTop`** (`44 × 44px`, bo tròn, nền `#1E1C24` độ mờ `91%`, hiệu ứng mờ nền) được neo cố định ở góc dưới bên phải (`Scroll position: Fixed`, nhóm `FIXED`) trên toàn bộ các màn hình dài (minh họa tại `21a-Home-EN-Auth` ở Hình 4.21). Nhấp nút (`On click`) thực hiện `Scroll to: Container` cuộn mượt về đầu trang với hiệu ứng `Animate, Ease out, 400ms`.

![Nút nổi H3-Floating-BackToTop neo cố định (Scroll position: Fixed) ở góc dưới phải màn hình 21a-Home-EN-Auth cùng thông số Scroll to: Container (400ms)](anh/21-nut-len-dau-trang-h3-400ms.png)

*Hình 4.21. Nút nổi H3-Floating-BackToTop neo cố định (Scroll position: Fixed) ở góc dưới phải màn hình 21a-Home-EN-Auth cùng thông số Scroll to: Container (400ms).*

## 4.5. Tương tác giao diện Trang Khám phá & Bộ lọc (Cụm 3)

### 4.5.1. Hệ thống 6 bộ lọc đa điều kiện (IC7-Catalog-FilterDropdown – 24 biến thể)

Nhóm màn hình Trang Khám phá nằm ở nửa dưới Cụm 3 gồm bảy trạng thái Khách (`02a`–`02g`) và bốn trạng thái Thành viên (`02h`–`02k`), tiếp nhận luồng từ thanh đầu trang (**Phim lẻ**, **Phim bộ**, **Thể loại**) và liên kết **Xem tất cả** trên trang chủ. Thanh bộ lọc ngang gồm sáu tiêu chí (**Loại phim**, **Thể loại**, **Năm phát hành**, **Quốc gia**, **Điểm đánh giá**, **Sắp xếp**) được chuẩn hóa bằng Component Set **`IC7-Catalog-FilterDropdown`** gồm **24 biến thể** (`6 tiêu chí × Open True/False × Auth True/False`, Hình 4.22), mô phỏng chuẩn kiểu `<select>` nền tối của trình duyệt (vòng tiêu điểm hồng san hô `#FF8B93`, khung thả xuống góc vuông `r = 0`, dòng đang chọn nền `#C8C8C8`).

Khi người dùng nhấp mặt ô chọn `SelectFace` (`210 × 39px`), ô lọc chuyển sang `Open=True` bằng `Dissolve 120ms` (Hình 4.23); nhấp ra vùng ngoài vào `Dropdown-ClickCatcher` tự động đóng về `Open=False` (`120ms`); còn khi chọn một giá trị cụ thể (như **Điểm cao nhất**), hệ thống điều hướng trực tiếp sang màn hình kết quả đã lọc (`02b`/`02k`, `Dissolve 200ms`) mà không cần bấm nút xác nhận phụ.

![Toàn bộ 24 biến thể của Component Set IC7-Catalog-FilterDropdown (6 tiêu chí × trạng thái Đóng/Mở × vai trò Khách/Thành viên) thiết kế theo chuẩn select nền tối](anh/22-bo-loc-da-dieu-kien-ic7-24-bien-the.png)

*Hình 4.22. Toàn bộ 24 biến thể của Component Set IC7-Catalog-FilterDropdown (6 tiêu chí × trạng thái Đóng/Mở × vai trò Khách/Thành viên) thiết kế theo chuẩn select nền tối.*

![Bảng thông số Interaction details trên SelectFace của bộ lọc Sắp xếp (Auth=True): On click → Change to Open=True (Dissolve, Ease out, 120ms)](anh/23-tuong-tac-mo-bo-loc-ic7-120ms.png)

*Hình 4.23. Bảng thông số Interaction details trên SelectFace của bộ lọc Sắp xếp (Auth=True): On click → Change to Open=True (Dissolve, Ease out, 120ms).*

### 4.5.2. Khóa quốc gia (02c), Thẻ điều kiện lọc (02b/02k) và Danh sách trống (02e)

Ba trạng thái phản hồi đặc thù trên Trang Khám phá giúp người dùng luôn nắm rõ ngữ cảnh lọc đang áp dụng:

- **Khóa phạm vi Quốc gia (`02c-Catalog-Vietnam-Guest`):** Khi đi từ hàng **Phim Việt Nam** (15 kết quả), ô lọc thứ tư ghi đè nhãn thành **Quốc gia · Cố định** với giá trị **Việt Nam** (Hình 4.24), không gắn dây nối chuyển hướng ra ngoài và ẩn thanh thẻ lọc để người dùng tập trung lọc bổ sung theo thể loại, loại phim hoặc năm phát hành.
- **Thẻ điều kiện đang lọc (Filter Chips) và nút Xóa tất cả bộ lọc (`02b`, `02k`):** Khi bật đồng thời nhiều bộ lọc, thanh thẻ chip xuất hiện ngay dưới thanh lọc (như *Loại phim: Phim lẻ ×*, *Thể loại: Hành động ×*) kèm nút **Xóa tất cả bộ lọc** (Hình 4.25). Nhấp dấu `×` trên từng thẻ hoặc nút xóa tất cả đều kích hoạt `On click → Navigate to 02a/02h` (`Dissolve 200ms`) khôi phục danh mục đầy đủ.
- **Trạng thái không có kết quả (`02e-Catalog-Empty-Guest`):** Khi tổ hợp lọc hoặc từ khóa không khớp phim nào, màn hình hiển thị rõ *Breadcrumb* **Trang chủ > Khám phá**, thông báo **Chưa tìm thấy phim** kèm gợi ý ngắn và nút **Khám phá tất cả phim →** (`On click → Navigate to 02a-Catalog-All-Guest, Dissolve 200ms`, Hình 4.26) để tránh cụt luồng. Bảng 4.3 tổng hợp đầy đủ các thông số tương tác của Cụm 3.

![Trạng thái khóa phạm vi Quốc gia · Cố định (Việt Nam) trên màn hình 02c-Catalog-Vietnam-Guest](anh/24-quoc-gia-co-dinh-02c-vietnam.png)

*Hình 4.24. Trạng thái khóa phạm vi Quốc gia · Cố định (Việt Nam) trên màn hình 02c-Catalog-Vietnam-Guest.*

![Thông số gỡ thẻ lọc Thể loại: Hành động × trên 02b-Catalog-Filtered-Guest (Dissolve 200ms, trên) và màn hình danh mục đã lọc của Thành viên 02k-Catalog-Filtered-Auth (dưới)](anh/25-the-loc-chips-02b-va-02k.png)

*Hình 4.25. Thông số gỡ thẻ lọc Thể loại: Hành động × trên 02b-Catalog-Filtered-Guest (Dissolve 200ms, trên) và màn hình danh mục đã lọc của Thành viên 02k-Catalog-Filtered-Auth (dưới).*

![Màn hình danh sách trống 02e-Catalog-Empty-Guest đầy đủ đầu trang và Breadcrumb (trái) cùng thông số nút Khám phá tất cả phim → 02a (Dissolve 200ms, phải)](anh/26-danh-sach-trong-02e-va-thong-so.png)

*Hình 4.26. Màn hình danh sách trống 02e-Catalog-Empty-Guest đầy đủ đầu trang và Breadcrumb (trái) cùng thông số nút Khám phá tất cả phim → 02a (Dissolve 200ms, phải).*

*Bảng 4.3. Tóm tắt thông số tương tác và hiệu ứng chuyển cảnh chính của Cụm 3 (Mục 4.4 – 4.5).*

| Nhóm chức năng | Thành phần / Màn hình | Thao tác (Trigger) | Hành động & Hiệu ứng |
| --- | --- | --- | --- |
| Banner Trang chủ | `01a–01f` (mũi tên `< >` & 3 chấm) | `On click` | `Navigate to` (`Smart animate 280ms` mũi tên / `250ms` chấm) |
| Cuộn dọc Trang chủ | `01a–01f`, `21a–21b`, `*SwitchedVI` | Cuộn dọc | `Scroll overflow: Vertical` (`Scroll with parent`) |
| 6 Hàng phim & Xem tất cả | `.film-strip`, mũi tên `44px`, **Xem tất cả** | Cuộn ngang / `On click` | `Overflow Horizontal`; `Scroll to 360ms`; `Navigate 220ms` |
| Ô xem nhanh & Lớp phủ | `IC14` (4v), `H1-Hover-FilmPreview` | `Mouse enter 250ms` / `leave 120–220ms` / `On click` | `Change to` (`Dissolve 150ms`), `Close overlay`, mở `03a/03b` |
| Nút Lên đầu trang | `H3-Floating-BackToTop` (nhóm `FIXED`) | `On click` | `Scroll position: Fixed`; `Scroll to: Container` (`400ms`) |
| Bộ lọc 6 tiêu chí | `IC7-Catalog-FilterDropdown` (24v) | `On click` (`SelectFace` / `ClickCatcher` / `Opt`) | `Change to Open/Close` (`120ms`); `Navigate to 02b/02k` (`200ms`) |
| Quốc gia cố định, Chips & Trống | `02c`, Chips `×` (`02b/02k`), `02e` | `On click` | Khóa **Việt Nam** (`02c`); `Navigate to 02a/02h` (`Dissolve 200ms`) |

## 4.6. Tương tác Trang Giới thiệu phim, Đánh giá và Hộp thoại (Cụm 4)

### 4.6.1. Tổng quan Flow 4, Phim lẻ và Phim bộ nhiều phần (03a–03j)

`Cụm 4 · Chi tiết phim, Trình phát Video & Modals` là cụm có mật độ tương tác lớn nhất dự án với **38 khung màn hình/hộp thoại**, **845 nút tương tác** và **881 phản hồi**, gắn với **Flow 4 · Chi tiết & Xem phim** (khởi đầu tại `03b-Detail-Movie-Auth`). Nhóm trang Giới thiệu phim (`03a`–`03j`) bao phủ cả hai vai trò Khách/Thành viên cho phim lẻ (*Án Mạng Karaoke* `03a/03b/03g`, *Hai Phượng* `03h/03i`) lẫn phim bộ (*Tết ở Làng Địa Ngục* `03j` 12 tập, *Khi Cuộc Đời Cho Bạn Quả Quýt* `03c`–`03f` gồm nhiều phần).

Tại vùng hành động chính, nút **Xem ngay** (hoặc **Xem tiếp · Tập 13 / Tập 1** với thành viên đã có tiến độ) kích hoạt `On click → Navigate to` sang trình phát tương ứng bằng `Dissolve 220ms` (ví dụ `03b → 04e`, Hình 4.27). Trên màn hình phim bộ **`03j-Detail-TetOLangDiaNguc-Auth`** (Hình 4.28), toàn bộ lưới 12 tập hiển thị trực quan cho phép bấm chọn trực tiếp tập phim (tập 1 mở `04h`, các tập giữa mở `04a`, tập 11–12 mở `04d` làm khung trình phát đại diện); đặc biệt vì *Tết ở Làng Địa Ngục* đang nằm trong danh sách theo dõi mặc định của tài khoản *Minh Quân*, nút **Theo dõi** trên `03j` khởi tạo ngay ở trạng thái đã lưu (**✓ Theo dõi**). Đối với phim bộ nhiều phần (*Khi Cuộc Đời Cho Bạn Quả Quýt*), thanh chọn phần cho phép chuyển trực tiếp qua lại giữa **Phần 1** (`03c`/`03f`, Tập 1–4) và **Phần 4** (`03d`/`03e`, Tập 13–16) ngay tại trang chi tiết (Hình 4.29).

![Nút Xem ngay trên màn hình 03b-Detail-Movie-Auth điều hướng sang trình phát 04e-Watch-Movie-Paused-Auth (Dissolve, Ease out, 220ms)](anh/27-chi-tiet-03b-xem-ngay-220ms.png)

*Hình 4.27. Nút Xem ngay trên màn hình 03b-Detail-Movie-Auth điều hướng sang trình phát 04e-Watch-Movie-Paused-Auth (Dissolve, Ease out, 220ms).*

![Trang giới thiệu phim bộ 03j-Detail-TetOLangDiaNguc-Auth hiển thị nút ✓ Theo dõi ở trạng thái đã lưu mặc định và lưới chọn 12 tập phim](anh/28-chi-tiet-phim-bo-03j-tet-o-lang-dia-nguc.png)

*Hình 4.28. Trang giới thiệu phim bộ 03j-Detail-TetOLangDiaNguc-Auth hiển thị nút ✓ Theo dõi ở trạng thái đã lưu mặc định và lưới chọn 12 tập phim.*

![Tương tác chuyển đổi giữa Phần 1 (03f-Detail-Series-Part1-Auth, Tập 1–4, trái) và Phần 4 (03e-Detail-Series-Auth, Tập 13–16, phải) của phim bộ nhiều phần](anh/29-chuyen-phan-phim-bo-03f-va-03e.png)

*Hình 4.29. Tương tác chuyển đổi giữa Phần 1 (03f-Detail-Series-Part1-Auth, Tập 1–4, trái) và Phần 4 (03e-Detail-Series-Auth, Tập 13–16, phải) của phim bộ nhiều phần.*

### 4.6.2. Hộp thoại Trailer (M1/M1b), Phân nhánh Theo dõi (M2 và IC11)

Các hành động phụ trợ trên trang giới thiệu phim xử lý chặt chẽ phản hồi theo vai trò người dùng:

- **Mở hộp thoại Trailer (`M1-Modal-Trailer` và `M1b-Modal-Trailer-TetOLangDiaNguc`):** Khi nhấp nút **Trailer** hoặc khung **Trailer chính thức** trên trang chi tiết (`03a`/`03b` dùng `M1`, `03j` dùng `M1b`), hệ thống mở lớp phủ `Open overlay` (`Dissolve 150ms` trên `M1` và `180ms` trên `M1b`) với nền tối phủ mờ. Trong phạm vi bản mẫu prototype, hộp thoại trailer sử dụng mẫu phát *Trailer · Tết ở Làng Địa Ngục* làm đại diện; nút `×` và vùng ngoài thực hiện `Close overlay` đưa người dùng quay lại đúng vị trí đang đọc (Hình 4.30).
- **Nút Theo dõi phân nhánh vai trò Khách (`M2`) và Thành viên (`IC11`):** Khi **Khách** bấm **Theo dõi** trên `03a`/`03c`/`03h`, lớp phủ **`M2-Modal-FollowSignIn`** mở ra (`Dissolve 150ms`, Hình 4.31) nhắc đăng nhập kèm nút **Đăng nhập ngay** dẫn tới `05a-Login` (`Dissolve 220ms`) và nút **Để sau** (`Close overlay`). Ngược lại, khi **Thành viên** bấm **Theo dõi**, Component Set **`IC11-Action-ToastBtn`** (4 biến thể Follow, Hình 4.32) đổi trạng thái ngay tại chỗ không tải lại trang: từ trạng thái mặc định (icon đánh dấu + **Theo dõi**) → **`AddedToast`** (chuyển sang **✓ Theo dõi** sắc hồng `#FF818A` trên nền `#302631`, viền `#84525D` khớp 100% thiết kế web, kèm Toast *"Đã thêm vào danh sách theo dõi."*) → sau `After delay 2.200ms` ổn định ở **`Following`** (`✓ Theo dõi`). Bấm thêm lần nữa chuyển sang **`RemovedToast`** (*"Đã bỏ theo dõi phim."*) rồi trở về **`Default`** sau `2.200ms`.

![Nút Trailer trên 03b mở lớp phủ M1-Modal-Trailer bằng Open overlay (Dissolve 150ms, trái) và giao diện hộp thoại trailer M1 (phải)](anh/30-mo-trailer-03b-va-modal-m1.png)

*Hình 4.30. Nút Trailer trên 03b mở lớp phủ M1-Modal-Trailer bằng Open overlay (Dissolve 150ms, trái) và giao diện hộp thoại trailer M1 (phải).*

![Nút Theo dõi trên bản Khách 03a mở hộp thoại yêu cầu đăng nhập M2-Modal-FollowSignIn (Dissolve 150ms, trái) và chi tiết hộp thoại M2 (phải)](anh/31-theo-doi-khach-03a-va-modal-m2.png)

*Hình 4.31. Nút Theo dõi trên bản Khách 03a mở hộp thoại yêu cầu đăng nhập M2-Modal-FollowSignIn (Dissolve 150ms, trái) và chi tiết hộp thoại M2 (phải).*

![Component Set IC11-Action-ToastBtn sau khi chuẩn hóa trạng thái đã theo dõi thành biểu tượng dấu tích ✓ Theo dõi (trên) cùng mạng dây tím chuyển trạng thái kèm After delay 2.200ms (dưới)](anh/32-nut-theo-doi-ic11-cap-nhat.png)

*Hình 4.32. Component Set IC11-Action-ToastBtn sau khi chuẩn hóa trạng thái đã theo dõi thành biểu tượng dấu tích ✓ Theo dõi (trên) cùng mạng dây tím chuyển trạng thái kèm After delay 2.200ms (dưới).*

### 4.6.3. Khu vực Đánh giá, Chấm sao (IC4, IC8) và Phim cùng thể loại

Ở phần **Đánh giá & Bình luận**, khách vãng lai vẫn đọc và lọc được nhận xét, đồng thời thấy nút **Đăng nhập** dẫn sang `05a-Login`. Với thành viên, bộ chọn điểm **`IC4-Review-StarRating`** gồm **6 biến thể** (*Chưa chọn* và *1–5 sao*, kết nối bằng 25 dây tím) cho phép nhấp chọn bất kỳ mức sao nào với phản hồi đổi màu vàng tức thời (Hình 4.33, trái). Hai ô lọc số sao và sắp xếp bình luận dùng chung Component Set **`IC8-Inline-SelectDropdown`** (`ReviewStars`, `ReviewSort`, kết hợp lớp phủ `O6b`/`O6c`). Sau khi chọn sao, nhập nội dung và nhấp **Gửi đánh giá**, luồng chuyển sang màn hình đã cập nhật điểm trung bình và hiển thị nhận xét mới của *Minh Quân* (`03b → 03g`, `Dissolve 220ms`, điểm tăng từ `4,5` lên `4,7`, Hình 4.33, phải) kèm thông báo nổi `H4d`. Cuối trang, hàng **Phim cùng thể loại** giữ cùng cơ chế cuộn ngang (`Scroll to`) và liên kết **Xem tất cả**.

![Bộ chọn 6 trạng thái sao IC4-Review-StarRating với 25 dây nối tím (trái) và luồng gửi đánh giá từ 03b sang 03g cập nhật điểm 4,7 kèm nhận xét mới của Minh Quân (phải)](anh/33-chon-sao-ic4-va-gui-danh-gia-03b-03g.png)

*Hình 4.33. Bộ chọn 6 trạng thái sao IC4-Review-StarRating với 25 dây nối tím (trái) và luồng gửi đánh giá từ 03b sang 03g cập nhật điểm 4,7 kèm nhận xét mới của Minh Quân (phải).*

## 4.7. Tương tác Trang Xem phim và Trình phát mô phỏng (Cụm 4)

### 4.7.1. Điều khiển phát/tạm dừng, Tua ±10 giây (IC10) và Âm lượng (IC12)

Nhóm màn hình Xem phim (`04a`–`04n`) mô phỏng đầy đủ các tình huống vận hành của trình phát video cho cả phim bộ (*Khi Cuộc Đời Cho Bạn Quả Quýt* `04a/04b/04d/04h`), phim lẻ (*Án Mạng Karaoke* `04c/04e/04f/04i/04g`) và nhánh *Hai Phượng* (`04j`–`04n`). Khi người dùng nhấp nút phát lớn ở giữa khung hình hoặc nút phát/tạm dừng ở góc dưới trái thanh điều khiển (`On click`), màn hình chuyển đổi hai chiều giữa trạng thái tạm dừng và đang phát bằng `Dissolve 150ms` (ví dụ `04a ↔ 04b`, Hình 4.34). Phía dưới khung phát bố trí nút **Trailer** (mở `M1`), nút **Tập trước / Tập tiếp theo** và lưới chuyển tập (`04a → 04h` Tập 1, `04a → 04d` Tập 14), cùng đường dẫn *Breadcrumb* quay về trang giới thiệu phim.

![Tương tác nút phát trên trang xem phim 04a-Watch-Paused-Auth chuyển sang trạng thái đang phát 04b-Watch-Playing-Auth (Dissolve, Ease out, 150ms)](anh/34-phat-tam-dung-04a-04b-150ms.png)

*Hình 4.34. Tương tác nút phát trên trang xem phim 04a-Watch-Paused-Auth chuyển sang trạng thái đang phát 04b-Watch-Playing-Auth (Dissolve, Ease out, 150ms).*

Các tương tác vi mô trên thanh điều khiển trình phát được tách thành hai Component Set độc lập để hoạt động mượt mà ngay trong khung phát:

- **Thanh công cụ trình phát (`IC10-Player-Controls`, 14 biến thể, Hình 4.35):** Hỗ trợ tua lùi/tới 10 giây bằng **cả thao tác nhấp chuột (`On click`) lẫn phím tắt bàn phím (`Key ←` / `Key →`)**, hiển thị chỉ báo `-10s` / `+10s` (`Dissolve 120ms`) và tự động trở về trạng thái chờ sau `After delay 700ms` (`Dissolve 150ms`). Nút bánh răng mở bảng **Cài đặt trình phát** (`SettingsOpen`) phân nhánh ba danh mục con gồm **Phụ đề** (`SettingsSubtitles`), **Chất lượng** (`SettingsQuality`) và **Thuyết minh** (`SettingsDub`), tự động đóng khi nhấp vào vùng nền `HUD-ClickCatcher`.
- **Thanh âm lượng và tắt tiếng (`IC12-Player-Volume`, 4 biến thể, Hình 4.36):** Mô phỏng bốn mức âm lượng `100%`, `65%`, `30%` và `0% (Muted)`. Người dùng có thể nhấp trực tiếp trên bốn vùng thanh trượt để chỉnh âm lượng hoặc bấm biểu tượng Loa / nhấn phím tắt **`M`** để bật–tắt tiếng tức thì (nút loa đổi nền đỏ dịu kèm biểu tượng `×`) bằng hiệu ứng `Smart animate 160ms`.

![Toàn bộ 14 biến thể của Component Set IC10-Player-Controls gồm trạng thái chờ, phản hồi tua ±10 giây và các nhánh menu Cài đặt (Phụ đề, Chất lượng, Thuyết minh)](anh/35-thanh-dieu-khien-trinh-phat-ic10.png)

*Hình 4.35. Toàn bộ 14 biến thể của Component Set IC10-Player-Controls gồm trạng thái chờ, phản hồi tua ±10 giây và các nhánh menu Cài đặt (Phụ đề, Chất lượng, Thuyết minh).*

![Component Set IC12-Player-Volume gồm 4 mức âm lượng (100%, 65%, 30%, Muted) với dây tím chuyển mức thanh trượt và phím tắt M (Smart animate 160ms)](anh/36-thanh-am-luong-ic12-phim-m.png)

*Hình 4.36. Component Set IC12-Player-Volume gồm 4 mức âm lượng (100%, 65%, 30%, Muted) với dây tím chuyển mức thanh trượt và phím tắt M (Smart animate 160ms).*

### 4.7.2. Phóng toàn màn hình và Thoát an toàn theo ngữ cảnh (Hit-Fullscreen và Esc)

Để xử lý trọn vẹn việc phóng to và thoát toàn màn hình mà không bị mất ngữ cảnh phim đang mở (kể cả khi người dùng vừa mở menu Cài đặt hay vừa tua ±10s trong `IC10`), nút Toàn màn hình được tách khỏi `IC10` thành vùng bấm **`Hit-Fullscreen`** (`34 × 33px`) đặt phủ trên cả 14 màn hình xem phim (`04a`–`04n`). Khi nhấp `Hit-Fullscreen`, trình phát phóng to bằng `Smart animate 250ms` sang màn hình toàn màn hình tương ứng: nhánh phim chung chuyển tới `04g-Watch-Fullscreen` (Hình 4.37), còn nhánh *Hai Phượng* (`04j`–`04m`) chuyển riêng tới `04n-Watch-HaiPhuong-Fullscreen` (Hình 4.39). Khi ở chế độ toàn màn hình, cả thao tác nhấn phím **`Esc`** lẫn nhấp nút thu nhỏ góc dưới phải đều gọi hành động **`Back`** (Hình 4.38), đảm bảo quay trở lại chính xác khung xem phim nguồn trước đó. Bảng 4.4 tổng hợp đầy đủ thông số tương tác của Cụm 4.

![Vùng bấm Hit-Fullscreen trên 04a-Watch-Paused-Auth phóng sang chế độ toàn màn hình 04g-Watch-Fullscreen (Smart animate, Ease out, 250ms)](anh/37-toan-man-hinh-hit-fullscreen-04a-04g.png)

*Hình 4.37. Vùng bấm Hit-Fullscreen trên 04a-Watch-Paused-Auth phóng sang chế độ toàn màn hình 04g-Watch-Fullscreen (Smart animate, Ease out, 250ms).*

![Hai cách thoát chế độ toàn màn hình an toàn về đúng khung nguồn trên 04g-Watch-Fullscreen: nhấn phím tắt Esc → Back (trên) hoặc nhấp nút thu nhỏ → Back (dưới)](anh/38-thoat-toan-man-hinh-esc-va-nut-thu-nho.png)

*Hình 4.38. Hai cách thoát chế độ toàn màn hình an toàn về đúng khung nguồn trên 04g-Watch-Fullscreen: nhấn phím tắt Esc → Back (trên) hoặc nhấp nút thu nhỏ → Back (dưới).*

![Nhánh xem phim và toàn màn hình riêng biệt của Hai Phượng: 04l-Watch-HaiPhuong-Paused-Auth (trái) phóng sang 04n-Watch-HaiPhuong-Fullscreen (phải)](anh/39-nhanh-xem-va-toan-man-hinh-hai-phuong-04l-04n.png)

*Hình 4.39. Nhánh xem phim và toàn màn hình riêng biệt của Hai Phượng: 04l-Watch-HaiPhuong-Paused-Auth (trái) phóng sang 04n-Watch-HaiPhuong-Fullscreen (phải).*

*Bảng 4.4. Tóm tắt thông số tương tác chính của Cụm 4 (Trang Giới thiệu phim và Trình phát).*

| Nhóm chức năng | Thành phần / Màn hình | Thao tác (Trigger) | Hành động & Hiệu ứng |
| --- | --- | --- | --- |
| Mở trình phát & Chuyển phần | `03a–03j` (**Xem ngay**, **Phần 1/4**) | `On click` | `Navigate to 04a/04c/04e/04l`, `03f ↔ 03e` (`Dissolve 220ms`) |
| Hộp thoại Trailer | `M1-Modal-Trailer` / `M1b` | `On click` | `Open overlay` (`Dissolve 150ms` / `180ms`), `Close overlay` |
| Theo dõi (Khách / Thành viên) | `M2` (Khách) / `IC11` (Thành viên) | `On click`, `After delay 2200ms` | `Open overlay M2` (`150ms`) → `05a`; `IC11` `✓ Theo dõi` (`150/250ms`) |
| Đánh giá & Chấm sao | `IC4` (6v), `IC8` (Review), `03b → 03g` | `On click` | `Change to` tức thời (25 dây); `Navigate to 03g` (`Dissolve 220ms`) |
| Phát / Tạm dừng | `04a ↔ 04b`, `04c ↔ 04f`, `04l ↔ 04m` | `On click` | `Navigate to` (`Dissolve, Ease out, 150ms`) |
| Tua ±10s & Cài đặt trình phát | `IC10-Player-Controls` (14v) | `On click`, `Key ←/→`, `After delay 700ms` | `Dissolve 120ms` khi tua → `150ms` về chờ; menu 3 mục cài đặt |
| Âm lượng & Tắt tiếng | `IC12-Player-Volume` (4v) | `On click`, `Key M` | `Change to` (`Smart animate 160ms`, 4 mức `100/65/30/0%`) |
| Toàn màn hình & Lên đầu trang | `Hit-Fullscreen`, `04g/04n`, `H3` | `On click`, `Key Esc` | `Smart animate 250ms` → `04g/04n`; `Esc`/nút thu nhỏ → `Back`; `Scroll to 400ms` |

## 4.8. Tương tác giao diện Khu vực Quản lý Tài khoản (Cụm 5)

### 4.8.1. Tương tác tổng thể Cụm Tài khoản (Flow 5)

Khu vực Quản lý Tài khoản được tổ chức trong `Cụm 5 · Quản lý tài khoản & Thông báo Toast` trên Figma với tổng cộng 26 khung màn hình và thành phần phản hồi (276 nút tương tác và 291 liên kết/phản hồi), gắn với điểm bắt đầu **Flow 5 · Quản lý Tài khoản** tại màn hình `12a-Profile-View`. Cụm này mô phỏng trọn vẹn trải nghiệm hậu đăng nhập của thành viên, bao gồm bốn chức năng cốt lõi: **Trang cá nhân** (`12a`, `12b`), **Lịch sử xem** (`13a`–`13d`), **Theo dõi** (`14a`, `14b`), **Cài đặt** (`15`, `15-SwitchedVI`, `21c`) cùng hệ thống 11 thông báo nổi dạng *Toast* (`H4a`–`H4k`) dùng chung cho toàn bộ website (Hình 4.40 và Hình 4.41).

![Tổng quan Cụm 5 – Quản lý tài khoản và Thông báo Toast (phần 1: các màn hình chính 12a, 12b, 13a, 14a, 14b, 15 và dãy thông báo H4a–H4k)](anh/40-tong-quan-cum-5-phan-1.png)

*Hình 4.40. Tổng quan Cụm 5 – Quản lý tài khoản và Thông báo Toast (phần 1: các màn hình chính 12a, 12b, 13a, 14a, 14b, 15 và dãy thông báo H4a–H4k).*

![Tổng quan Cụm 5 (phần 2: các màn hình bộ lọc, trạng thái trống của Lịch sử xem, mẫu hover H2 và các biến thể chuyển ngữ của trang Cài đặt)](anh/41-tong-quan-cum-5-phan-2.png)

*Hình 4.41. Tổng quan Cụm 5 (phần 2: các màn hình bộ lọc, trạng thái trống của Lịch sử xem, mẫu hover H2 và các biến thể chuyển ngữ của trang Cài đặt).*

Về mặt điều hướng tổng thể, cả bốn trang trong khu vực tài khoản đều chia sẻ chung một thanh điều hướng cột trái cố định gồm các mục **Trang cá nhân**, **Lịch sử xem**, **Theo dõi** và **Cài đặt** (Hình 4.42). Khi người dùng nhấp chọn (`On click`) bất kỳ mục nào, giao diện chuyển đổi tức thời sang trang đích tương ứng bằng hiệu ứng `Dissolve` mượt mà, đồng thời làm nổi bật mục đang hoạt động để người dùng luôn nhận biết vị trí hiện tại. Bên trên tiêu đề mỗi trang đều có đường dẫn phân cấp (*Breadcrumb*) **Trang chủ > Tài khoản**, cho phép quay trực tiếp về `01d-Home-Auth` mà không làm gián đoạn mạch thao tác.

![Luồng điều hướng tổng thể Flow 5 – Quản lý Tài khoản từ thanh menu cột trái của màn hình Trang cá nhân (12a-Profile-View)](anh/42-luong-dieu-huong-flow-5.png)

*Hình 4.42. Luồng điều hướng tổng thể Flow 5 – Quản lý Tài khoản từ thanh menu cột trái của màn hình Trang cá nhân (12a-Profile-View).*

### 4.8.2. Trang Cá nhân (12a-Profile-View ↔ 12b-Profile-Edit)

Tại màn hình **Trang cá nhân**, trạng thái mặc định `12a-Profile-View` hiển thị thông tin tài khoản (tên hiển thị, email, ngày tham gia) ở chế độ chỉ đọc nhằm tránh thao tác sửa nhầm khi người dùng chỉ muốn kiểm tra hồ sơ. Khi nhấp vào nút **Chỉnh sửa** (`On click`), giao diện chuyển sang trạng thái `12b-Profile-Edit`, mở ô nhập liệu ngay tại chỗ cho trường **Tên hiển thị** mà không cần bật hộp thoại tách rời hay tải lại toàn trang (Hình 4.43). Trong chế độ chỉnh sửa, người dùng nhấp **Hủy** để quay về `12a-Profile-View` giữ nguyên thông tin cũ, hoặc nhấp **Lưu thay đổi** để xác nhận cập nhật, quay lại chế độ xem đồng thời kích hoạt thông báo nổi `H4c-Floating-Toast-ProfileUpdated` (*"Đã cập nhật thông tin."*).

![Tương tác chuyển đổi hai chiều giữa chế độ xem (12a-Profile-View) và chế độ chỉnh sửa tại chỗ (12b-Profile-Edit) trên trang Cá nhân](anh/43-trang-ca-nhan-12a-12b.png)

*Hình 4.43. Tương tác chuyển đổi hai chiều giữa chế độ xem (12a-Profile-View) và chế độ chỉnh sửa tại chỗ (12b-Profile-Edit) trên trang Cá nhân.*

### 4.8.3. Trang Lịch sử xem (13a, 13c, 13d, 13b và IC13-History-Board)

Trang **Lịch sử xem** giúp thành viên theo dõi tiến độ các bộ phim đã mở trong trình phát và quản lý danh sách theo từng mục. Ở thanh công cụ phía trên, người dùng nhấp chuyển đổi qua lại giữa ba bộ lọc trạng thái là **Tất cả** (`13a-History`), **Đang xem** (`13c-History-Filter-Watching`) và **Đã xem xong** (`13d-History-Filter-Completed`, Hình 4.44). Nút lọc đang được chọn luôn hiển thị kèm biểu tượng dấu tích (**✓**) bên cạnh màu nền nhấn, giúp tăng khả năng phân biệt trạng thái thay vì chỉ dựa vào độ tương phản màu sắc.

![Luồng tương tác chuyển đổi 3 trạng thái bộ lọc (Tất cả, Đang xem, Đã xem xong) và màn hình trạng thái trống (13b-History-Empty) trên trang Lịch sử xem](anh/44-bo-loc-lich-su-xem-13a-13d.png)

*Hình 4.44. Luồng tương tác chuyển đổi 3 trạng thái bộ lọc (Tất cả, Đang xem, Đã xem xong) và màn hình trạng thái trống (13b-History-Empty) trên trang Lịch sử xem.*

Danh sách phim trên `13a-History` được xây dựng bằng Component Set **`IC13-History-Board`** gồm **19 biến thể** (7 tập con khác rỗng của 3 tựa phim kết hợp với trạng thái rê chuột từng hàng, Hình 4.45). Khi rê chuột (`Mouse enter`) vào bất kỳ hàng phim nào, kích thước thẻ được giữ cố định (`937×102px`), viền thẻ sáng nhẹ (`#51414F`) và xuất hiện nút biểu tượng **Thùng rác** nền tối viền mảnh (`#18171D` / `#3C3744`, biểu tượng trắng) đặt tách biệt hoàn toàn bên ngoài mép phải của thẻ; khi rời chuột (`Mouse leave`, độ trễ `40ms`), nút xóa tự động thu gọn bằng `Dissolve 120ms` (Hình 4.46). Cách tách nút xóa ra ngoài mép phải giúp hạn chế tối đa tình trạng bấm nhầm vào nút **Xem tiếp** hoặc **Mở lại** nằm sát cạnh phải trong thẻ.

Khi nhấp vào nút Thùng rác (`On click`), chỉ riêng hàng phim tương ứng bị loại bỏ, các hàng dưới trượt lên mượt bằng `Smart animate 200ms` (`Ease out`) đồng thời bộ đếm tự động cập nhật giảm (`3 → 2 → 1`). Khi xóa đến mục cuối cùng, luồng tự động điều hướng sang màn hình trạng thái trống `13b-History-Empty` có nút **Khám phá phim** dẫn về `02a`. Nút **Xem tiếp** hoặc **Mở lại** trên từng hàng mở thẳng đúng trình phát của phim tương ứng (`04e`, `04a`, `04l`).

![Mạng dây tương tác chuyển trạng thái rê chuột và xóa từng mục bên trong Component Set IC13-History-Board (19 biến thể)](anh/45-bang-lich-su-ic13-day-tuong-tac.png)

*Hình 4.45. Mạng dây tương tác chuyển trạng thái rê chuột và xóa từng mục bên trong Component Set IC13-History-Board (19 biến thể).*

![Thông số Interaction details của IC13-History-Board: xóa mục (On click → Smart animate 200ms, trái) và rời chuột (Mouse leave 40ms → Dissolve 120ms, phải)](anh/46-thong-so-tuong-tac-ic13.png)

*Hình 4.46. Thông số Interaction details của IC13-History-Board: xóa mục (On click → Smart animate 200ms, trái) và rời chuột (Mouse leave 40ms → Dissolve 120ms, phải).*

### 4.8.4. Trang Theo dõi (14a, 14b, IC15-Watchlist-Board, IC1 và IC8)

Trang **Theo dõi** (`14a-Watchlist`) lưu giữ bốn tựa phim mà thành viên đánh dấu để xem sau (*Thám Tử Kiên*, *Mai*, *Tết ở Làng Địa Ngục*, *Tears of Steel*). Ở góc trên phải, bộ chọn sắp xếp (`IC8` – biến thể `WatchlistSort`) mô phỏng chuẩn thẻ `<select>` nền tối của trình duyệt (vòng tiêu điểm hồng san hô `#FF8B93`, khung thả xuống góc vuông `r = 0`, mục đang chọn `#C8C8C8`). Nhấp trực tiếp vào poster hoặc tiêu đề thẻ dẫn thẳng tới đúng Trang giới thiệu phim tương ứng (`03b`, `03e`, `03i`, `03j`, Hình 4.47).

![Luồng tương tác từ các thẻ phim trên trang Theo dõi (14a-Watchlist) sang trang Chi tiết phim và nút Khám phá phim trên trạng thái trống (14b-Watchlist-Empty)](anh/47-trang-theo-doi-14a-14b.png)

*Hình 4.47. Luồng tương tác từ các thẻ phim trên trang Theo dõi (14a-Watchlist) sang trang Chi tiết phim và nút Khám phá phim trên trạng thái trống (14b-Watchlist-Empty).*

Lưới bốn thẻ phim sử dụng Component Set **`IC15-Watchlist-Board`** gồm **15 biến thể** (toàn bộ 2⁴ − 1 = 15 tập con khác rỗng của 4 phim) kết hợp nút bỏ theo dõi **`IC1-Watchlist-RemoveBtn`** (Hình 4.48). Khi rê chuột (`While hovering`) vào nút `×` ở góc trên phải poster, nền nút chuyển sang đỏ đặc (`#D92F41`, `Dissolve 140ms`) cảnh báo thao tác xóa. Khi nhấp (`On click`), chỉ riêng tựa phim đó bị gỡ khỏi lưới theo bất kỳ thứ tự nào; các thẻ còn lại tự dồn mượt sang trái bằng `Smart animate 220ms` kèm cập nhật bộ đếm (`4 → 3 → 2 → 1`), và khi xóa hết phim cuối hệ thống tự chuyển sang `14b-Watchlist-Empty`.

![Component Set IC15-Watchlist-Board (15 biến thể xóa theo mọi thứ tự, trái) kết hợp nút bỏ theo dõi IC1-Watchlist-RemoveBtn đổi nền đỏ khi rê chuột (phải)](anh/48-luoi-theo-doi-ic15-va-nut-xoa-ic1.png)

*Hình 4.48. Component Set IC15-Watchlist-Board (15 biến thể xóa theo mọi thứ tự, trái) kết hợp nút bỏ theo dõi IC1-Watchlist-RemoveBtn đổi nền đỏ khi rê chuột (phải).*

### 4.8.5. Trang Cài đặt (15, 15-SwitchedVI, 21c) và Hệ thống Thông báo Toast (H4a–H4k)

Trang **Cài đặt** tập trung các tùy chỉnh về ngôn ngữ, trình phát, thông báo và bảo mật tài khoản. Khi chuyển đổi ngôn ngữ hai chiều (`VI ↔ EN`) bằng nút `VI | EN` trên đầu trang hoặc bộ chọn **Ngôn ngữ hiển thị** trong trang Cài đặt (Hình 4.49), chiều `15-Settings → 21c-Settings-EN-Auth` tự bật `IC9-AutoToast` (*"Switched to English."*), còn chiều ngược lại `21c-Settings-EN-Auth → 15-Settings-SwitchedVI` điều hướng sang màn hình đích riêng để hiển thị *"Đã chuyển sang Tiếng Việt."* ghim góc dưới phải (tự ẩn sau `2.200ms`) mà không làm `15-Settings` mặc định tự bật thông báo nhầm.

![Luồng chuyển đổi ngôn ngữ hai chiều giữa 15-Settings, 21c-Settings-EN-Auth và 15-Settings-SwitchedVI kèm phản hồi Toast cố định góc dưới phải](anh/49-cai-dat-chuyen-ngu-15-21c-switchedvi.png)

*Hình 4.49. Luồng chuyển đổi ngôn ngữ hai chiều giữa 15-Settings, 21c-Settings-EN-Auth và 15-Settings-SwitchedVI kèm phản hồi Toast cố định góc dưới phải.*

Các điều khiển trong trang Cài đặt gồm: ba công tắc gạt **`IC3-Settings-Toggle`** (`Off ↔ On`, `Smart animate 160ms`), ba bộ chọn thả xuống **`IC8-Inline-SelectDropdown`** (14 biến thể chuẩn `<select>` nền tối, Hình 4.50) và nút **Đổi mật khẩu** dùng nhánh `SavePassword` của **`IC11-Action-ToastBtn`** (hiện xác nhận *"Đã lưu mật khẩu mới."* rồi tự hồi về trạng thái chờ sau `After delay 2200ms → Dissolve 250ms`, Hình 4.51). Toàn bộ hệ thống dùng chung **11 thanh thông báo nổi (`H4a`–`H4k`)** thống nhất cơ chế tự đóng `After delay 2200ms → Close overlay` cho mọi tác vụ quan trọng (Hình 4.52).

![Thành phần công tắc gạt IC3-Settings-Toggle (trái) và nhóm bộ chọn thả xuống IC8-Inline-SelectDropdown trên trang Cài đặt (phải)](anh/50-cong-tac-ic3-va-dropdown-ic8.png)

*Hình 4.50. Thành phần công tắc gạt IC3-Settings-Toggle (trái) và nhóm bộ chọn thả xuống IC8-Inline-SelectDropdown trên trang Cài đặt (phải).*

![Nút đổi mật khẩu IC11-Action-ToastBtn kèm trạng thái xác nhận (trái) và bảng thông số tự hồi trạng thái After delay 2200ms → Dissolve 250ms (phải)](anh/51-doi-mat-khau-ic11-va-after-delay.png)

*Hình 4.51. Nút đổi mật khẩu IC11-Action-ToastBtn kèm trạng thái xác nhận (trái) và bảng thông số tự hồi trạng thái After delay 2200ms → Dissolve 250ms (phải).*

![Hệ thống 11 thông báo nổi H4a–H4k (trái) và bảng thông số tự đóng After delay 2200ms → Close overlay (phải)](anh/52-he-thong-11-toast-h4a-h4k.png)

*Hình 4.52. Hệ thống 11 thông báo nổi H4a–H4k (trái) và bảng thông số tự đóng After delay 2200ms → Close overlay (phải).*

## 4.9. Tương tác Chân trang và Các trang Thông tin – Hỗ trợ (Cụm 6)

### 4.9.1. Chân trang (.site-footer) và Trang Không tìm thấy 404 (20a/20b)

`Cụm 6 · Chân trang & Trang thông tin tĩnh` gồm 11 khung màn hình/hộp thoại và thành phần toàn cục **`.site-footer`** (222 nút tương tác, 232 phản hồi, Hình 4.53). Thành phần `.site-footer` có **4 biến thể** (`Guest/Auth × VI/EN`) bảo toàn đúng vai trò đăng nhập và ngôn ngữ khi đi tới năm liên kết hỗ trợ nhanh (**Giới thiệu**, **Liên hệ**, **Hướng dẫn sử dụng**, **Câu hỏi thường gặp**, **Điều khoản**). Khi gặp đường dẫn không hợp lệ, trang lỗi **404** (`20a-NotFound-404-Auth` / `20b-NotFound-404-Guest`) cung cấp nút **Về trang chủ** đưa đúng về `01d-Home-Auth` hoặc `01a-Home-Guest`.

![Tương tác tổng thể Cụm 6 gồm 4 biến thể chân trang .site-footer, 5 trang thông tin hỗ trợ (16a–19b), hộp thoại M4a và trang lỗi 404 (20a/20b)](anh/53-tong-quan-cum-6-footer-404.png)

*Hình 4.53. Tương tác tổng thể Cụm 6 gồm 4 biến thể chân trang .site-footer, 5 trang thông tin hỗ trợ (16a–19b), hộp thoại M4a và trang lỗi 404 (20a/20b).*

### 4.9.2. Giới thiệu & Liên hệ (16a/16b) và Điều khoản sử dụng (19a/19b)

Trang **Giới thiệu & Liên hệ** (`16a/16b`) tích hợp biểu mẫu gửi phản hồi mở hộp thoại **`M4a-Modal-FeedbackSuccess`** (*"Đã gửi phản hồi thành công"*, `Open overlay` kèm nền tối phủ mờ, đóng qua nút **Đóng** hoặc bấm ngoài), cùng hai lối tắt cột phải sang **Hướng dẫn sử dụng** (`17a/17b`) và **Câu hỏi thường gặp** (`18a/18b`). Trang **Điều khoản sử dụng** (`19a/19b`) đặt *Breadcrumb* **Trang chủ** ở đầu trang và liên kết **Liên hệ nhóm** ở cuối trang quay về `16a/16b`, tạo mạng điều hướng chéo khép kín (Hình 4.54).

![Luồng gửi phản hồi mở hộp thoại M4a-Modal-FeedbackSuccess trên trang Giới thiệu & Liên hệ (16a) cùng các liên kết điều hướng chéo sang 17a, 18a và 19a](anh/54-gioi-thieu-lien-he-16a-m4a-dieu-khoan.png)

*Hình 4.54. Luồng gửi phản hồi mở hộp thoại M4a-Modal-FeedbackSuccess trên trang Giới thiệu & Liên hệ (16a) cùng các liên kết điều hướng chéo sang 17a, 18a và 19a.*

### 4.9.3. Hướng dẫn sử dụng (17a/17b) và Cơ chế bảo vệ tuyến (Route Guard)

Trang **Hướng dẫn sử dụng** bố trí nút **Khám phá Trang chủ** (`01d`/`01a`), liên kết hai chiều với `16a` và `18a` (Hình 4.55) cùng **6 thẻ tác vụ nhanh** (*Tìm phim theo tên*, *Lọc danh mục*, *Dùng trình phát*, *Lưu phim để xem sau*, *Tiếp tục xem dở*, *Đổi ngôn ngữ*). Đặc biệt, **cơ chế bảo vệ tuyến** (*Route Guard*) được thể hiện trực quan giữa hai vai trò ở Hình 4.56: ở bản **Thành viên (`17a`)**, cả sáu thẻ dẫn thẳng tới màn hình đích (`14a`, `13a`, `15`...); còn ở bản **Khách (`17b`)**, ba thẻ tác vụ công khai hoạt động bình thường nhưng ba thẻ cá nhân (*Theo dõi*, *Lịch sử xem*, *Cài đặt*) tự động chuyển hướng sang **`05a-Login`**.

![Liên kết điều hướng hai chiều giữa trang Hướng dẫn sử dụng (17a-User-Guide-Auth) với trang Giới thiệu & Liên hệ (16a) và Câu hỏi thường gặp (18a)](anh/55-huong-dan-su-dung-17a-dieu-huong.png)

*Hình 4.55. Liên kết điều hướng hai chiều giữa trang Hướng dẫn sử dụng (17a-User-Guide-Auth) với trang Giới thiệu & Liên hệ (16a) và Câu hỏi thường gặp (18a).*

![So sánh cơ chế bảo vệ tuyến (Route Guard) của 3 thẻ tác vụ cá nhân: bản Thành viên 17a đi thẳng tới 13a, 14a, 15 (trái) và bản Khách 17b tự động chuyển hướng sang 05a-Login (phải)](anh/56-bao-ve-tuyen-route-guard-17a-17b.png)

*Hình 4.56. So sánh cơ chế bảo vệ tuyến (Route Guard) của 3 thẻ tác vụ cá nhân: bản Thành viên 17a đi thẳng tới 13a, 14a, 15 (trái) và bản Khách 17b tự động chuyển hướng sang 05a-Login (phải).*

### 4.9.4. Câu hỏi thường gặp (18a/18b và IC2-FAQ-Accordion)

Trang **Câu hỏi thường gặp** (`18a`/`18b`) dùng năm bản sao (*instance*) độc lập của **`IC2-FAQ-Accordion`** (`Collapsed ↔ Expanded`). Khi nhấp (`On click`), mũi tên xoay `180°`, viền nổi bật và phần giải đáp mở mượt bằng `Smart animate 180ms` (`Ease out`, Hình 4.57), cho phép mở đồng thời nhiều câu hỏi để đối chiếu mà không tải lại trang. Bảng 4.5 tổng hợp thông số tương tác của Cụm 5 và Cụm 6.

![Component Set IC2-FAQ-Accordion với 2 trạng thái đóng/mở (trái) và bảng thông số On click → Smart animate 180ms (phải)](anh/57-cau-hoi-thuong-gap-ic2-accordion.png)

*Hình 4.57. Component Set IC2-FAQ-Accordion với 2 trạng thái đóng/mở (trái) và bảng thông số On click → Smart animate 180ms (phải).*

*Bảng 4.5. Tóm tắt thông số tương tác và hiệu ứng chuyển cảnh chính của Cụm 5 và Cụm 6.*

| Nhóm chức năng | Thành phần / Màn hình | Thao tác (Trigger) | Hành động & Hiệu ứng |
| --- | --- | --- | --- |
| Điều hướng Tài khoản | Menu cột trái (`12a`–`15`) | `On click` | `Navigate to` (`Dissolve`) |
| Chỉnh sửa hồ sơ | `12a-Profile-View ↔ 12b` | `On click` | `Navigate to` + Toast `H4c` |
| Lịch sử xem (hover/xóa) | `IC13-History-Board` (19v) | `Mouse enter/leave`, `On click` | `Dissolve 120ms`, `Smart animate 200ms` → `13b` |
| Theo dõi (hover/xóa) | `IC15` (15v) + `IC1` (2v) | `While hovering`, `On click` | `Dissolve 140ms`, `Smart animate 220ms` → `14b` |
| Cài đặt & Chuyển ngữ | `IC3`, `IC8`, `IC11`, `15 ↔ 21c` | `On click`, `After delay 2200ms` | `Smart animate 160ms`, `Dissolve 250ms` |
| Thông báo nổi toàn cục | 11 Toast `H4a–H4k`, `IC9` | `After delay 2200ms` | `Close overlay` / ẩn về `Hidden` |
| Phản hồi & Bảo vệ tuyến | `16a → M4a`, `17b → 05a` | `On click` | `Open overlay` / `Navigate to 05a-Login` |
| Câu hỏi thường gặp | `IC2-FAQ-Accordion` (2v) | `On click` | `Change to` (`Smart animate 180ms`) |

## 4.10. Tổng hợp Hệ thống Interactive Components (Cụm 7) và Đánh giá Cải tiến Tương tác

### 4.10.1. Tổng hợp kiến trúc 15 bộ Interactive Components (IC1–IC15)

Thay vì nhân bản hàng loạt khung màn hình rời rạc cho từng trạng thái nhỏ, toàn bộ vi tương tác (*micro-interaction*) của Rạp Nhà được chuẩn hóa thành **15 bộ Interactive Component Sets (`IC1`–`IC15`, tổng 128 biến thể)** tập trung tại `Cụm 7 · UI Kit & Interactive Components` (505 nút tương tác, 544 phản hồi), kết hợp `.site-header` (18 biến thể), `.site-footer` (4 biến thể) và nút nổi `H3-Floating-BackToTop` (Hình 4.58, Hình 4.59 và Hình 4.60). Kiến trúc này giảm mạnh dây nối lặp giữa 123 khung màn hình, đồng bộ thông số chuyển động (`120–400ms`) và cho phép bảo trì tập trung tại một vị trí duy nhất (Bảng 4.6).

![Tổng quan Cụm 7 – Hệ thống UI Kit và các bộ Interactive Components (IC1–IC12, IC14 và nút nổi H3-Floating-BackToTop)](anh/58-tong-quan-cum-7-ui-kit-ic1-ic14.png)

*Hình 4.58. Tổng quan Cụm 7 – Hệ thống UI Kit và các bộ Interactive Components (IC1–IC12, IC14 và nút nổi H3-Floating-BackToTop).*

![Cấu trúc đầy đủ 19 biến thể của Component Set IC13-History-Board trong Cụm 7](anh/59-bien-the-ic13-history-board.png)

*Hình 4.59. Cấu trúc đầy đủ 19 biến thể của Component Set IC13-History-Board trong Cụm 7.*

![Cấu trúc đầy đủ 15 biến thể xóa đa tổ hợp của Component Set IC15-Watchlist-Board trong Cụm 7](anh/60-bien-the-ic15-watchlist-board.png)

*Hình 4.60. Cấu trúc đầy đủ 15 biến thể xóa đa tổ hợp của Component Set IC15-Watchlist-Board trong Cụm 7.*

*Bảng 4.6. Tổng hợp 15 bộ Interactive Component Sets (IC1–IC15, tổng 128 biến thể) trên Figma.*

| Mã | Tên Component trên Figma | Số biến thể | Trigger và Hiệu ứng chính | Phạm vi áp dụng |
| --- | --- | --- | --- | --- |
| **IC1** | `IC1-Watchlist-RemoveBtn` | 2 | `While hovering` → `Dissolve 140ms` | Nút `×` bỏ theo dõi trên `14a` và `IC15` |
| **IC2** | `IC2-FAQ-Accordion` | 2 | `On click` → `Smart animate 180ms` | 5 câu hỏi FAQ trên `18a/18b` |
| **IC3** | `IC3-Settings-Toggle` | 2 | `On click` → `Smart animate 160ms` | 3 công tắc bật/tắt trên `15/21c` |
| **IC4** | `IC4-Review-StarRating` | 6 | `On click` (0–5 sao, 25 dây nối) | Khung viết đánh giá `03b–03j`, `04e–04m` |
| **IC5** | `IC5-Header-LangSwitch` | 2 | `On click` → `Smart animate 180ms` | Công tắc `VI\|EN` trong `.site-header` |
| **IC6** | `IC6-Input-Typing` | 10 | `On click` + `After delay 550ms` | Ô nhập Email/Mật khẩu/OTP trên `05a–10a`, `15`, `16` |
| **IC7** | `IC7-Catalog-FilterDropdown` | 24 | `On click` (6 bộ lọc × 2 × 2, kiểu `<select>`) | Trang Khám phá và Danh mục `02a–02k` |
| **IC8** | `IC8-Inline-SelectDropdown` | 14 | `On click` (`Lang / Quality / Captions / Sort / Stars`, kèm `SettingsLangEN`) | Cài đặt `15/21c`, Theo dõi `14a`, Đánh giá `03/04` |
| **IC9** | `IC9-AutoToast` | 4 | `After delay 2200ms` → `Hidden` | Toast `SwitchedEN` (`21a–21c`) và `SwitchedVI` (`*SwitchedVI`) |
| **IC10** | `IC10-Player-Controls` | 14 | `On click` + `Key ←/→` + `After delay 700ms` | Tua ±10s, Cài đặt 3 mục trên trình phát `04a–04n` |
| **IC11** | `IC11-Action-ToastBtn` | 6 | `On click` + `After delay 2200ms` | Nút **✓ Theo dõi** (`03b–03j`) và **Đổi mật khẩu** (`15/21c`) |
| **IC12** | `IC12-Player-Volume` | 4 | `On click` + `Key M` → `Smart animate 160ms` | Nút Loa và thanh âm lượng 4 mức trên `04a–04n` |
| **IC13** | `IC13-History-Board` | 19 | `Mouse enter/leave` + `On click` → `Smart animate 200ms` | Bảng Lịch sử `13a` (hover thùng rác ngoài, giảm số đếm, về `13b`) |
| **IC14** | `IC14-FilmCard-HoverPreview` | 4 | `Mouse enter 250ms` / `leave 120ms` + `On click` | Thẻ xem nhanh tại chỗ trên `01a–01f`, `02d` |
| **IC15** | `IC15-Watchlist-Board` | 15 | `On click` → `Smart animate 220ms` | Lưới Theo dõi `14a` (xóa từng phim, giảm số đếm, về `14b`) |

### 4.10.2. Phạm vi mô phỏng của bản mẫu Prototype và Website Demo

Trong khuôn khổ đồ án Thiết kế giao diện người dùng (IE106), Rạp Nhà tập trung vào chất lượng giao diện, kiến trúc thông tin và tương tác phía trình duyệt với 23 tựa phim thuộc 6 hàng trang chủ. Các giới hạn thuộc phạm vi bản mẫu được ghi nhận rõ ràng:

- **Trình phát và màn hình đại diện:** Các phim chưa có tệp video bản quyền được trình diễn bằng ảnh tĩnh kèm thanh tiến độ mô phỏng nhưng vẫn đủ tương tác điều khiển (`Play/Pause`, tua ±10s, âm lượng/`M`, cài đặt, toàn màn hình/`Esc`). Trên Figma, một số trạng thái thứ cấp (hộp thoại trailer `M1`, hộp thoại nhắc đăng nhập `M2`, trạng thái đã gửi đánh giá `03g`/`04i` hay một số tập phim bộ) sử dụng màn hình đại diện thay vì nhân bản cho toàn bộ 23 phim.
- **Trailer chính thức:** Phát qua khung nhúng YouTube trong hộp thoại modal; các tựa phim chưa có trailer nhúng phù hợp được chú thích minh bạch.
- **Xác thực và dữ liệu cá nhân:** Luồng Đăng ký/Khôi phục dùng mã OTP mẫu cố định (`123456`); dữ liệu tài khoản demo, Theo dõi, Lịch sử xem, Đánh giá và Cài đặt lưu cục bộ qua `localStorage`.

### 4.10.3. Đánh giá trải nghiệm tương tác và Đề xuất hướng cải tiến

Qua đối chiếu giữa bản mẫu Figma với quá trình kiểm thử thực tế trên trình duyệt, nhóm đánh giá ba khía cạnh tương tác cần tiếp tục thử nghiệm và hoàn thiện:

- **Nhịp cuộn ngang hàng phim (hiện tại 2 thẻ/lượt và cuộn vòng):** Phù hợp màn hình máy tính 6 cột để duyệt nhanh 23 tựa phim; tuy nhiên trên màn hình hẹp bước nhảy 2 thẻ dễ làm khó nhận ra thẻ mới xuất hiện. Đề xuất thử nghiệm so sánh bước cuộn **1 thẻ/lượt** với **2 thẻ/lượt** và tự động hạ về 1 thẻ/lượt ở màn hình nhỏ.
- **Hiệu ứng chuyển phim trên Banner trang chủ:** Đã cố định vị trí cụm nút **Chi tiết / Xem trailer** và hỗ trợ đủ nút `< >` cùng 3 chấm cho cả Khách và Thành viên. Đề xuất bổ sung hiệu ứng hòa ảnh nền (*cross-fade*) và tùy chọn tự chuyển slide (tạm dừng khi rê chuột hoặc đọc tóm tắt).
- **Hiệu ứng mở/thu Accordion trên trang FAQ (`18a/18b`):** Trên Figma Prototype đã có `Smart animate 180ms`, nhưng bản web HTML dùng thẻ `<details>` nguyên bản khiến câu trả lời hiện/ẩn tức thì. Đề xuất bổ sung chuyển tiếp CSS (`grid-template-rows: 0fr → 1fr`) kèm giữ đầy đủ điều hướng bàn phím.

Ngoài ba định hướng trên, quá trình kiểm tra desktop đã giúp nhóm bổ sung nhiều tinh chỉnh vi tương tác (*micro-UX*): thêm dấu tích **✓** cho bộ lọc Lịch sử xem, giữ phim chưa có điểm ở cuối khi sắp xếp, giữ tiêu điểm bàn phím (*focus*) sau đổi bộ lọc, nhấn `Esc` đóng gợi ý tìm kiếm mà không mất từ khóa, ghi nhớ phim khi khách bấm **Theo dõi** sang Đăng nhập, chuẩn hóa nút đã theo dõi thành **✓ Theo dõi** và tính lại vị trí ô xem nhanh khi cuộn nhẹ — bảo đảm trải nghiệm Rạp Nhà nhất quán giữa bản thiết kế Figma và ứng dụng web.

---

Các hình minh họa và thông số tương tác được trích xuất từ bản thiết kế Figma hoàn chỉnh của đồ án **Rạp Nhà** (`RapNha_IE106`), đối chiếu trực tiếp với phiên bản giao diện web chạy trên máy tính. Các màn hình tài khoản sử dụng dữ liệu mẫu lưu cục bộ trên trình duyệt.
