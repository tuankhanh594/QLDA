# Checklist Đề cương ĐATN

**Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
**Nguồn rà soát:** `TomTatDeCuongDATN.docx`

## Kết luận nhanh
Đề cương đã có bài toán, nhóm chức năng cơ bản và bộ công nghệ ban đầu, nhưng chưa đủ đặc tả để triển khai đồ án. Cần ưu tiên sửa tên cơ sở dữ liệu, bổ sung kiến trúc, REST API, ERD, phân quyền, bảo mật, giao diện quản trị và kiểm thử.

## 1. Công nghệ
- [x] **MUST** - Flutter và Dart cho frontend.
- [ ] **MUST** - Ghi đúng MySQL/MariaDB là hệ quản trị CSDL; phpMyAdmin chỉ là công cụ quản trị.
- [ ] **MUST** - Mô tả kiến trúc client-server và các tầng ứng dụng.
- [ ] **SHOULD** - Git/GitHub, quy trình nhánh và quy ước commit.
- [ ] **SHOULD** - Unit test, widget test, API test và UAT.
- [ ] **COULD** - GitHub Actions, Docker hoặc VPS.

## 2. Hạ tầng API
- [ ] **MUST** - REST API PHP trao đổi JSON với Flutter.
- [ ] **MUST** - Đăng ký, đăng nhập, JWT/session và phân quyền khách hàng/quản trị viên.
- [ ] **MUST** - API sản phẩm, danh mục, tìm kiếm, giỏ hàng, đơn hàng, đánh giá.
- [ ] **MUST** - ERD gồm `users`, `products`, `categories`, `carts`, `orders`, `order_items`, `reviews`.
- [ ] **SHOULD** - HTTPS, băm mật khẩu, validation, prepared statements và rate limiting.
- [ ] **SHOULD** - Quy trình thanh toán và vòng đời đơn hàng.
- [ ] **COULD** - OpenAPI/Swagger hoặc Postman Collection.

## 3. UI/UX
- [~] **MUST** - Luồng khách hàng: tìm kiếm → chi tiết → giỏ hàng → thanh toán → theo dõi đơn.
- [ ] **MUST** - Giao diện quản trị sản phẩm, danh mục, tồn kho, đơn hàng và người dùng.
- [~] **MUST** - Responsive; cần thêm breakpoint và tiêu chí kiểm thử.
- [ ] **SHOULD** - Wireframe/prototype Figma.
- [ ] **SHOULD** - Trạng thái loading, empty, error, success và validation.
- [ ] **SHOULD** - Khả năng truy cập: tương phản, nhãn form, điều hướng bàn phím.
- [~] **COULD** - Chat/email/điện thoại hỗ trợ khách hàng.

## Phân loại MoSCoW v1.0
- **MUST:** Chức năng mua hàng cốt lõi, quản trị, REST API, CSDL, xác thực, phân quyền và bảo mật tối thiểu.
- **SHOULD:** Kiểm thử, tài liệu API, prototype, accessibility và quy trình phát triển.
- **COULD:** CI/CD, chat trực tuyến, tích hợp thanh toán trực tuyến.
- **WON'T (v1.0):** Đa nhà bán, đấu giá, AI gợi ý nâng cao, ứng dụng native riêng.

## Thứ tự xử lý đề xuất
1. Sửa mô tả công nghệ và chốt kiến trúc.
2. Hoàn thiện yêu cầu chức năng/phi chức năng và vai trò.
3. Vẽ use case, ERD, luồng nghiệp vụ và danh sách endpoint.
4. Thiết kế wireframe.
5. Lập kế hoạch triển khai và kiểm thử.
