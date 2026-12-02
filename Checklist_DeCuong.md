# CHECKLIST PHASE 1 - RÀ SOÁT ĐỀ CƯƠNG ĐỒ ÁN TỐT NGHIỆP

## 1. Thông tin chung

- **Tên đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter
- **Giảng viên hướng dẫn:** TS. Đỗ Oanh Cương
- **Tài liệu được rà soát:** `TomTatDeCuongDATN.docx`
- **Phương pháp phân loại:** MoSCoW v1.0

## 2. Mục tiêu cốt lõi

Xây dựng một hệ thống thương mại điện tử B2C chuyên cung cấp các sản phẩm công nghệ. Hệ thống hỗ trợ khách hàng đăng ký, đăng nhập, tìm kiếm và xem thông tin sản phẩm, thêm sản phẩm vào giỏ hàng, đặt hàng, thanh toán, đánh giá sản phẩm và quản lý tài khoản. Hệ thống đồng thời hỗ trợ quản trị sản phẩm, danh mục, tồn kho, người dùng và đơn hàng.

---

## 3. Checklist ba trụ cột

### 3.1. Trụ cột 1: Công nghệ

| STT | Mức độ | Tiêu chí kiểm tra | Hiện trạng | Hành động cần thực hiện |
|---:|:---:|---|---|---|
| 1 | MUST | Xác định công nghệ frontend | Đã có Flutter và Dart | Giữ nguyên, làm rõ hệ thống triển khai dưới dạng Flutter Web hay đa nền tảng |
| 2 | MUST | Xác định công nghệ backend | Đã có PHP | Bổ sung framework hoặc kiến trúc PHP dự kiến sử dụng |
| 3 | MUST | Xác định đúng hệ quản trị cơ sở dữ liệu | Chưa chính xác | Sửa `phpMyAdmin` thành `MySQL` hoặc `MariaDB`; phpMyAdmin chỉ là công cụ quản trị CSDL |
| 4 | MUST | Xác định kiến trúc tổng thể | Chưa có | Bổ sung kiến trúc: Flutter Client → REST API PHP → MySQL/MariaDB |
| 5 | SHOULD | Quản lý mã nguồn | Chưa có | Sử dụng Git và GitHub; quy định nhánh và nội dung commit |
| 6 | SHOULD | Kế hoạch kiểm thử | Chưa có | Bổ sung unit test, widget test, API test và kiểm thử chấp nhận người dùng |
| 7 | COULD | Tự động hóa triển khai | Chưa có | Có thể sử dụng GitHub Actions để kiểm tra và triển khai ứng dụng |

### 3.2. Trụ cột 2: Hạ tầng API

| STT | Mức độ | Tiêu chí kiểm tra | Hiện trạng | Hành động cần thực hiện |
|---:|:---:|---|---|---|
| 1 | MUST | Cơ chế kết nối frontend và backend | Chưa mô tả | Thiết kế REST API, sử dụng JSON và các phương thức HTTP phù hợp |
| 2 | MUST | API xác thực người dùng | Mới nêu đăng ký, đăng nhập | Đặc tả API đăng ký, đăng nhập, đăng xuất, làm mới phiên và khôi phục mật khẩu |
| 3 | MUST | Phân quyền người dùng | Chưa có | Xác định tối thiểu hai vai trò: khách hàng và quản trị viên |
| 4 | MUST | API sản phẩm và danh mục | Mới nêu chức năng | Đặc tả API danh sách, chi tiết, tìm kiếm, lọc và quản lý sản phẩm |
| 5 | MUST | API giỏ hàng và đơn hàng | Mới nêu chức năng | Đặc tả thêm, sửa, xóa sản phẩm trong giỏ; tạo và theo dõi đơn hàng |
| 6 | MUST | Thiết kế cơ sở dữ liệu | Chưa có | Thiết kế ERD cho users, products, categories, carts, cart_items, orders, order_items và reviews |
| 7 | MUST | Quy trình thanh toán | Chưa rõ | Xác định thanh toán COD hoặc cổng thanh toán và xử lý trạng thái giao dịch |
| 8 | SHOULD | Bảo mật API | Chưa có | Bổ sung HTTPS, băm mật khẩu, kiểm tra dữ liệu, prepared statements và giới hạn yêu cầu |
| 9 | SHOULD | Chuẩn hóa phản hồi và lỗi | Chưa có | Quy định cấu trúc JSON, mã trạng thái HTTP và thông báo lỗi |
| 10 | COULD | Tài liệu hóa API | Chưa có | Có thể sử dụng OpenAPI/Swagger hoặc Postman Collection |

### 3.3. Trụ cột 3: UI/UX

| STT | Mức độ | Tiêu chí kiểm tra | Hiện trạng | Hành động cần thực hiện |
|---:|:---:|---|---|---|
| 1 | MUST | Luồng duyệt và tìm kiếm sản phẩm | Đã có định hướng | Mô tả luồng từ trang chủ đến danh sách, tìm kiếm và chi tiết sản phẩm |
| 2 | MUST | Luồng mua hàng | Đã có một phần | Hoàn thiện luồng: chi tiết sản phẩm → giỏ hàng → đặt hàng → thanh toán → theo dõi đơn |
| 3 | MUST | Giao diện tài khoản khách hàng | Mới nêu chức năng | Bổ sung hồ sơ, địa chỉ nhận hàng, lịch sử mua hàng và trạng thái đơn |
| 4 | MUST | Giao diện quản trị | Chưa có | Bổ sung dashboard và các màn hình quản lý sản phẩm, danh mục, tồn kho, đơn hàng, người dùng |
| 5 | MUST | Thiết kế responsive | Có đề cập nhưng chưa cụ thể | Quy định giao diện cho điện thoại, máy tính bảng và máy tính |
| 6 | SHOULD | Wireframe và prototype | Chưa có | Thiết kế các màn hình chính bằng Figma trước khi lập trình |
| 7 | SHOULD | Trạng thái giao diện | Chưa có | Bổ sung loading, empty, error, success và validation cho biểu mẫu |
| 8 | SHOULD | Khả năng sử dụng và truy cập | Chưa có | Bảo đảm tương phản, nhãn biểu mẫu, kích thước vùng bấm và điều hướng bàn phím |
| 9 | COULD | Kênh hỗ trợ khách hàng | Đã có định hướng | Chọn phạm vi phù hợp: chat trực tuyến, email hoặc số điện thoại hỗ trợ |

---

## 4. Phân loại MoSCoW v1.0

### MUST - Bắt buộc phải có

- Flutter và Dart cho frontend.
- PHP cho backend.
- MySQL hoặc MariaDB cho cơ sở dữ liệu.
- Kiến trúc client-server và REST API.
- Đăng ký, đăng nhập, xác thực và phân quyền.
- Quản lý sản phẩm, danh mục, giỏ hàng và đơn hàng.
- Thanh toán và quản lý trạng thái đơn hàng.
- Thiết kế cơ sở dữ liệu và ERD.
- Giao diện khách hàng và giao diện quản trị.
- Bảo mật tối thiểu cho tài khoản, dữ liệu và API.

### SHOULD - Nên có

- Git và GitHub để quản lý mã nguồn.
- Wireframe hoặc prototype bằng Figma.
- Kế hoạch kiểm thử frontend, backend và API.
- Tài liệu API.
- Responsive và khả năng truy cập.
- Quy tắc xử lý lỗi và phản hồi thống nhất.

### COULD - Có thể có

- Thanh toán trực tuyến qua cổng thanh toán.
- Chat hỗ trợ khách hàng.
- CI/CD bằng GitHub Actions.
- Thông báo trạng thái đơn hàng qua email.
- Thống kê doanh thu ở trang quản trị.

### WON'T - Chưa thực hiện trong phiên bản 1.0

- Mô hình đa nhà bán hàng.
- Chức năng đấu giá sản phẩm.
- AI gợi ý sản phẩm nâng cao.
- Chatbot AI tự động.
- Ứng dụng native riêng biệt cho từng hệ điều hành.
- Hệ thống kho vận và giao hàng độc lập.

---

## 5. Các vấn đề cần sửa ngay trong đề cương

- [ ] Thay cách viết **“cơ sở dữ liệu phpMyAdmin”** bằng **“cơ sở dữ liệu MySQL/MariaDB, quản trị bằng phpMyAdmin”**.
- [ ] Thống nhất sản phẩm là **website Flutter Web**, **ứng dụng Flutter đa nền tảng** hay cả hai.
- [ ] Bổ sung kiến trúc tổng thể của hệ thống.
- [ ] Bổ sung hai nhóm người dùng: khách hàng và quản trị viên.
- [ ] Bổ sung yêu cầu chức năng và yêu cầu phi chức năng.
- [ ] Bổ sung sơ đồ use case, ERD và luồng xử lý đơn hàng.
- [ ] Bổ sung danh sách API chính và cơ chế xác thực.
- [ ] Bổ sung phạm vi thanh toán và giới hạn của phiên bản đầu.
- [ ] Bổ sung kế hoạch kiểm thử và tiêu chí nghiệm thu.
- [ ] Chuẩn hóa chính tả, dấu câu và cách trình bày tài liệu tham khảo.

## 6. Thứ tự thực hiện đề xuất

1. Sửa mô tả công nghệ và thống nhất nền tảng triển khai.
2. Chốt phạm vi chức năng của khách hàng và quản trị viên.
3. Vẽ use case và quy trình đặt hàng.
4. Thiết kế ERD và cấu trúc cơ sở dữ liệu.
5. Xây dựng danh sách REST API.
6. Thiết kế wireframe bằng Figma.
7. Lập kế hoạch phát triển, kiểm thử và nghiệm thu.

## 7. Kết luận

Đề cương hiện đã xác định được chủ đề, nhóm người dùng chung, công nghệ ban đầu và các chức năng mua sắm cơ bản. Tuy nhiên, đề cương cần bổ sung kiến trúc hệ thống, thiết kế API, cơ sở dữ liệu, phân quyền, bảo mật, giao diện quản trị và kế hoạch kiểm thử để đủ cơ sở triển khai thành đồ án tốt nghiệp.
