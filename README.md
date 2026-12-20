# VideoShare – Website chia sẻ và phát video

Website đồ án bằng HTML, CSS, JavaScript thuần và LocalStorage. Không có backend ứng dụng hoặc cơ sở dữ liệu máy chủ.

## Chạy website

Giải nén, mở thư mục bằng VS Code, dùng Live Server mở `dist/index.html`. Hoặc mở terminal trong `dist`, chạy `python -m http.server 5500`, rồi truy cập http://localhost:5500. Không nên mở bằng file:// vì dữ liệu giữa các trang có thể không dùng chung.

## Tài khoản mẫu

Bộ 50 video được tách thành 10 kênh riêng theo nhà sáng tạo, mỗi kênh 5 video cùng chủ đề. Mỗi kênh có một tài khoản **mô phỏng** trong dự án; đây không phải tài khoản YouTube thật. Dữ liệu cũ tự bổ sung kênh mới và chuyển video mẫu đúng kênh, giữ video cá nhân cùng các tương tác.

- Người dùng: `vudemo` / `Video123`
- Quản trị: `admin` / `Admin123`, mở `admin/dang-nhap.html`
- Tài khoản khóa để thử lỗi: `taikhoankhoa` / `Video123`    

Đây là xác thực mô phỏng; mật khẩu nằm trong dữ liệu trình duyệt. Chỉ dùng thông tin thử nghiệm.

## Cấu trúc

- `dist/`: 10 trang người dùng và thư mục `admin/` gồm 2 trang quản trị.
- `dist/assets/css/style.css`: giao diện responsive, sáng/tối.
- `dist/assets/js/du-lieu-mau.js`: dữ liệu ban đầu.
- Khi sửa danh sách `Video` trong `du-lieu-mau.js`, lưu file và tải lại trang để đồng bộ video mẫu. Tài khoản, video tự thêm và lượt xem được giữ; video mẫu bị bỏ khỏi code được ẩn, giữ các tương tác cũ. Nếu trình duyệt giữ JavaScript cũ, dùng Ctrl+F5 và kiểm tra đang mở đúng `dist/index.html` của dự án.
- `dist/assets/js/luu-tru.js`: đọc, kiểm tra và lưu dữ liệu.
- `dist/assets/js/nghiep-vu.js`: quy tắc tài khoản, video, tương tác, kênh, lịch sử, quản trị.
- `dist/assets/js/giao-dien.js`: thành phần dùng chung.
- `dist/assets/js/trang-*.js`: xử lý từng nhóm trang.
- `dist/assets/js/khoi-tao.js`: khởi tạo và kiểm tra quyền truy cập.
- `dist/assets/img/`: ảnh SVG đi kèm.
- `tests/`: kiểm thử nghiệp vụ và tài nguyên.

## Chức năng

Bộ mẫu gồm **50 video từ kênh Việt**, chia đều 10 danh mục: Âm nhạc (Bùi Công Nam), Game (MixiGaming), Giải trí (Schannel), Du lịch (Khoai Lang Thang), Ẩm thực (Vành Khuyên Lê), Công nghệ (Vật Vờ Studio), Học tập (F8 Official), Khoa học (Kiến Thức Thú Vị), Thể thao (BLV Anh Quân), Đời sống (Giang Ơi). Link, tiêu đề và tác giả được đối chiếu qua YouTube oEmbed; bộ video cuối cùng còn được thử phát thật bằng YouTube IFrame API trong Edge headless trên localhost (trạng thái PLAYING), kết quả lưu tại `scripts/ket-qua-phat-nhung.json`; danh sách nguồn nằm trong `scripts/video-viet-da-xac-minh.json`. Video phát từ YouTube, khả năng nhúng có thể thay đổi theo chủ kênh. Tiêu đề mẫu được lưu sẵn, ảnh bìa lấy theo mã video.

Để chọn lại bộ mẫu: chạy `node scripts/thu-thap-video-viet.cjs` (tiếp tục danh sách hiện có), chạy `node scripts/kiem-tra-phat-nhung.cjs` để thử phát nhúng thật, sau đó `node scripts/cap-nhat-video-mau.cjs` để cập nhật file dữ liệu. Có thể tiếp tục sửa trực tiếp các dòng `movie(...)` trong `du-lieu-mau.js`.

Trang chủ, tìm kiếm không dấu và lọc danh mục; xem kênh; phát video nhúng/MP4; đăng ký/đăng nhập; Like/Dislike, bình luận, xem sau; đăng ký/hủy kênh; lịch sử và video đã thích; tải MP4 mô phỏng; sửa/xóa video cá nhân; cập nhật hồ sơ và kênh; Admin duyệt hoặc từ chối video ở trang Duyệt video, xóa video ở trang Video, khóa/mở tài khoản, xóa bình luận, xem thống kê.

## Dữ liệu và giới hạn

LocalStorage dùng khóa `videoshare.doan.data.v1` với 7 bảng: NguoiDung, Kenh, Video, DangKyKenh, BinhLuan, TuongTac, LichSuXem. Mỗi tài khoản có đúng một kênh. Phiên đăng nhập dùng SessionStorage. Dữ liệu chỉ tồn tại trong trình duyệt và địa chỉ website hiện tại; không đồng bộ thiết bị. Các tab cùng địa chỉ dùng chung dữ liệu nhưng không đảm bảo xử lý đồng thời như hệ thống máy chủ.

MP4 được xem trước bằng URL.createObjectURL và lưu cả tệp vào IndexedDB khi đăng. Trang xem tự đọc tệp đã lưu, phát ngay và hoạt động sau khi tải lại trang trên cùng trình duyệt, cùng địa chỉ website. Video cũ chỉ có metadata cần chọn tệp một lần để khôi phục; chủ video chọn lại tệp sẽ được lưu để xem những lần sau. Nếu trình duyệt chặn tự phát có tiếng, trình phát thử bắt đầu ở chế độ tắt tiếng. Tệp không được tải lên máy chủ và chưa chia sẻ sang thiết bị khác. Ảnh PNG/JPG/WebP tối đa 1 MB được lưu dạng data URL. Khi hết dung lượng, thay đổi bị từ chối và dữ liệu cũ được giữ.

Để thêm video bằng link YouTube: đăng nhập, mở **Tải video lên**, chọn nguồn **Link YouTube**, dán link và điền tiêu đề, danh mục rồi bấm **Lưu thông tin video**. Hỗ trợ link watch, youtu.be, Shorts, live và embed; link được chuẩn hóa thành nguồn nhúng để xem trước và phát lại trên trang xem video. Link được lưu trong trình duyệt, không tải bản sao video từ YouTube. Video phải cho phép nhúng để phát được.

Video YouTube tự dùng ảnh bìa từ YouTube nếu không chọn ảnh riêng. Khi khai báo `movie(...)` trong code, để `cover` là `'default'` (hoặc bỏ qua tham số này) để lấy ảnh YouTube. Ảnh riêng được ưu tiên; khi ảnh YouTube tải lỗi, website hiển thị ảnh mặc định.

Tiêu đề YouTube tự điền khi dán link rồi rời ô nhập, nếu bạn chưa nhập tiêu đề riêng. Trong code, dùng `movie('VD_MOI', '', 'MA_YOUTUBE', 'default', 0, 'Âm nhạc')` để tự lấy cả tiêu đề và ảnh bìa. Tiêu đề được lấy qua YouTube oEmbed và lưu trong trình duyệt; nếu không lấy được trong 5 giây, trang vẫn mở và bạn có thể nhập tiêu đề thủ công. Website giới hạn tiêu đề ở 120 ký tự.

Lượt xem là lượt mở trang mô phỏng. Chế độ xem trước của chủ video không tăng lượt mở/lịch sử. Tiến độ chỉ ghi cho video HTML5, không suy đoán tiến độ iframe. Video ẩn không cho tương tác mới; người dùng vẫn có thể bỏ thích/bỏ xem sau khỏi thư viện cá nhân. Xóa video xóa luôn bình luận, tương tác và lịch sử liên quan. Không thay đổi sơ đồ UML cũ trong báo cáo.

Video YouTube được nhúng và phát ngay trên trang xem; URL nguồn hiển thị dưới trình phát dưới dạng văn bản, không điều hướng người xem khỏi VideoShare. Video trực tuyến cần Internet và có thể bị nền tảng hạn chế phát. Nguồn mẫu: phim Blender qua YouTube; MP4 hoa từ https://mdn.github.io/shared-assets/videos/flower.mp4, tài liệu https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/video. Poster SVG do dự án tạo, không phải khung hình phim.

## Kiểm thử

Nếu có Node.js từ phiên bản 18: chạy `npm test` và `npm run check` trong thư mục dự án. Không cần npm install để chạy website hoặc bộ kiểm thử này.

26 kiểm thử nghiệp vụ đã đạt; ở đợt kiểm tra này, kiểm tra đủ 12 HTML, liên kết tài nguyên và cú pháp JavaScript đã đạt. Đã kiểm tra trình duyệt cho trang chủ, tìm kiếm, danh mục rỗng, kênh, trang xem, trình phát nhúng và phát MP4 trực tuyến tới hết video. Chưa hoàn tất kiểm thử thao tác trên giao diện sau đăng nhập và chọn MP4 cục bộ; các nghiệp vụ liên quan đã được kiểm thử tự động ở tầng xử lý. Cần thử thêm responsive trên điện thoại thực tế trước khi chụp ảnh kết quả báo cáo.


### Duyệt video trước khi công khai

- Tài khoản người dùng gửi link YouTube hoặc MP4: video ở trạng thái **Chờ duyệt**, chỉ chủ kênh và Admin xem trước được. Không tính lượt xem hay ghi lịch sử khi xem trước.
- Vào **Admin → Duyệt video** (`admin/duyet-video.html`). Trang này chỉ liệt kê video chờ duyệt, ưu tiên video gửi trước. Bấm **Xem để duyệt** rồi chọn **Duyệt** hoặc **Từ chối**, hoặc xử lý trực tiếp tại hàng chờ. Trang **Video** vẫn liệt kê mọi trạng thái, có tìm kiếm và bộ lọc; thao tác duy nhất với từng video là **Xóa**. Bản này có 13 trang HTML. Chỉ video đã duyệt và không bị ẩn mới xuất hiện trên trang công khai. Video mẫu và trạng thái cũ được giữ nguyên.
- Nếu bị từ chối, chủ kênh có thể chỉnh thông tin và **Gửi duyệt lại** trong **Video của tôi**. Đây là mô phỏng bằng LocalStorage/IndexedDB trên cùng trình duyệt và cùng địa chỉ website, không đồng bộ giữa các máy và không thay thế phân quyền máy chủ.
