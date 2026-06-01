Phân tích: Tại sao khi truy cập '/products' lại thấy danh sách sản phẩm mà không cần đăng nhập?

1) Hiện tượng quan sát
- Khi gửi request tới endpoint `/products`, controller trả về danh sách sản phẩm mà trình duyệt (hoặc client) không cần thực hiện bước đăng nhập.

2) Nguyên nhân gốc rễ (trong bối cảnh một ứng dụng Spring Boot chưa tích hợp bảo mật)
- Thiếu lớp bảo mật trung gian (security filter): Spring Security hoạt động như một chuỗi các filter (filter chain) được đăng ký vào ngăn xếp xử lý request của ứng dụng. Nếu `spring-boot-starter-security` không được đưa vào dependencies hoặc không có cấu hình bảo mật, các filter này không tồn tại => request được chuyển thẳng tới controller mà không kiểm tra xác thực/ủy quyền.
- Không có cơ chế xác thực/ủy quyền: Nếu không có cấu hình UserDetailsService, AuthenticationManager hay SecurityFilterChain, Spring Boot không chặn các đường dẫn HTTP. Controller `@RestController` sẽ nhận và xử lý mọi request công khai.
- Mặc định, Spring MVC không thực hiện kiểm tra người dùng: Spring Boot và Spring MVC chỉ chịu trách nhiệm routing và binding; kiểm soát truy cập phải do Spring Security (hoặc cơ chế khác) cung cấp. Vì vậy, khi không tích hợp security, mọi endpoint mặc định là công khai.

3) Hậu quả
- Dữ liệu nhạy cảm (danh sách sản phẩm, số lượng, thông tin nhà cung cấp...) dễ bị truy xuất trái phép.
- Không có theo dõi, audit hay hạn chế truy cập theo vai trò.

4) Cách khắc phục (tóm tắt kỹ thuật)
- Thêm dependency `spring-boot-starter-security` để kích hoạt auto-configuration cho Spring Security.
- Cấu hình một SecurityFilterChain/ WebSecurityConfigurer để chỉ cho phép truy cập công khai tới một số endpoint (ví dụ `/`), còn tất cả endpoint khác yêu cầu đăng nhập.
- Định nghĩa một user (ví dụ in-memory user `admin`) để dễ dàng kiểm thử; trong môi trường production cần lưu user trong DB/LDAP và dùng PasswordEncoder an toàn.

Kết luận: Vì không có Spring Security (filter chain) hoặc bất kỳ cấu hình xác thực/ủy quyền nào, request được chuyển thẳng tới controller và trả về dữ liệu. Việc thêm Spring Security và cấu hình phù hợp sẽ chặn truy cập trái phép cho tất cả endpoint trừ những endpoint được explicit cho phép (ở đề bài yêu cầu là ngoại trừ `/`).

