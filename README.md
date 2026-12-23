# VideoShare – Website chia sẻ và phát video

Đồ án website tĩnh sử dụng HTML, CSS và JavaScript thuần. Hệ thống mô phỏng nghiệp vụ chia sẻ video trên trình duyệt, không có backend hay cơ sở dữ liệu máy chủ.

## Chạy website

- Mở thư mục dự án bằng VS Code, dùng Live Server mở `dist/index.html`.
- Hoặc chạy `python -m http.server 5500 --directory dist` từ thư mục dự án rồi mở http://localhost:5500.
- Nên dùng HTTP thay vì `file://` để các trang dùng chung dữ liệu.

### Tài khoản mẫu

| Vai trò | Tên đăng nhập | Mật khẩu |
| --- | --- | --- |
| Người dùng | `vudemo` | `Video123` |
| Admin | `admin` | `Admin123` |
| Tài khoản bị khóa | `taikhoankhoa` | `Video123` |

Admin đăng nhập tại `dist/admin/dang-nhap.html` (hoặc `admin/dang-nhap.html` nếu chạy server từ `dist`). Các tài khoản trên chỉ phục vụ mô phỏng; không dùng mật khẩu thật.

## Chức năng

- Khách: tìm kiếm không dấu, lọc danh mục, xem kênh và phát video công khai.
- Người dùng: đăng ký, đăng nhập, thích/bỏ thích, bình luận, xem sau, đăng ký kênh, lịch sử, cập nhật hồ sơ và quản lý video cá nhân.
- Admin: duyệt/từ chối video, xóa video, khóa/mở tài khoản, xóa bình luận và xem thống kê.

### Quy trình duyệt video

Video mới (link YouTube hoặc MP4) ở trạng thái **Chờ duyệt**, chỉ chủ video và Admin xem trước được. Admin mở **Duyệt video** để xem, duyệt hoặc từ chối. Video đã duyệt và không bị ẩn mới được công khai. Nếu bị từ chối, chủ video có thể sửa thông tin và gửi duyệt lại. Trang **Video** của Admin dùng để tìm, lọc và xóa video, không lặp lại chức năng duyệt.

## Cấu trúc dự án

| Tệp/thư mục | Nội dung |
| --- | --- |
| `dist/` | 10 trang người dùng, 3 trang Admin |
| `dist/assets/` | CSS, JavaScript, ảnh SVG |
| `tests/` | Kiểm thử nghiệp vụ, cấu trúc và liên kết |
| `scripts/` | Công cụ cập nhật dữ liệu mẫu và kết quả kiểm tra video nhúng |
| `NguyenPhamDinhVu_10124357.docx` | Báo cáo đồ án |
| `VideoShare - Bao ve do an.pptx` | Slide bảo vệ |

Các trang HTML ở thư mục gốc chuyển tiếp tới trang tương ứng trong `dist/` để giữ các đường dẫn cũ.

## Dữ liệu và giới hạn

- LocalStorage lưu dữ liệu, SessionStorage lưu phiên đăng nhập theo tab và IndexedDB lưu MP4. Video tự tải không được gửi lên máy chủ; dữ liệu chỉ dùng chung trong cùng trình duyệt và địa chỉ website.
- Bộ mẫu gồm 50 video YouTube thuộc 10 danh mục. Danh sách và kết quả kiểm tra phát nhúng trước đây được lưu trong `scripts/video-viet-da-xac-minh.json` và `scripts/ket-qua-phat-nhung.json`. Video YouTube cần Internet và có thể thay đổi quyền nhúng.
- Khi muốn cập nhật bộ video mẫu, có thể chỉnh `dist/assets/js/du-lieu-mau.js` hoặc dùng lần lượt các công cụ `thu-thap-video-viet.cjs`, `kiem-tra-phat-nhung.cjs`, `cap-nhat-video-mau.cjs` trong `scripts/`. Công cụ kiểm tra phát nhúng dùng Microsoft Edge trên Windows.
- Video MP4 cũ chỉ có thông tin mô tả cần chọn lại tệp để khôi phục phát. Xem trước không tăng lượt xem hay lịch sử; hệ thống chỉ ghi tiến độ phát cho video HTML5.
- Phân quyền và lưu trữ đều mô phỏng ở phía trình duyệt, không thay thế bảo mật máy chủ.

## Kiểm thử

Với Node.js 18 trở lên, chạy từ thư mục dự án:

```sh
npm test
npm run check
```

Không cần cài thư viện npm. Kết quả kiểm thử bản ngày 22/12/2026: **42/42 ca nghiệp vụ tự động đạt**, **13 trang HTML** đã kiểm tra cấu trúc cơ bản, liên kết nội bộ và cú pháp JavaScript. Báo cáo ghi riêng **9 ca kiểm thử giao diện Edge** đạt. Chưa xác nhận toàn bộ thiết bị, trình duyệt hoặc mọi video YouTube ở thời điểm hiện tại.
