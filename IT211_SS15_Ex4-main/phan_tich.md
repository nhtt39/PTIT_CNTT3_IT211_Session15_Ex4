# Bài tập 4: Quản lý người dùng thư viện - Xây dựng CustomUserDetailsService và PasswordEncoder

## 1. Phân tích logic

### 1.1. Vai trò của UserDetailsService trong Spring Security

Trong Spring Security, `UserDetailsService` là thành phần chịu trách nhiệm tải thông tin người dùng khi có yêu cầu đăng nhập. Khi người dùng nhập `username` và `password`, Spring Security sẽ gọi phương thức:

```java
loadUserByUsername(String username)
```

Phương thức này có nhiệm vụ tìm kiếm người dùng tương ứng trong nguồn dữ liệu, ví dụ như database. Nếu tìm thấy người dùng, hệ thống sẽ trả về một đối tượng `UserDetails`, trong đó chứa các thông tin quan trọng như:

* Username.
* Password đã được mã hóa.
* Danh sách quyền hoặc vai trò của người dùng.
* Trạng thái tài khoản như còn hoạt động, có bị khóa hay không.

Trong bài toán của hệ thống thư viện số, `CustomUserDetailsService` sẽ thay thế cơ chế tài khoản cứng trong bộ nhớ. Thay vì khai báo sẵn username và password trong code, hệ thống sẽ truy vấn bảng `users` trong database để lấy thông tin xác thực thực tế.

Điều này giúp hệ thống linh hoạt hơn vì có thể thêm, sửa, xóa người dùng trong database mà không cần sửa code hoặc khởi động lại ứng dụng.

---

### 1.2. Vai trò của PasswordEncoder trong Spring Security

`PasswordEncoder` là thành phần chịu trách nhiệm mã hóa và kiểm tra mật khẩu trong Spring Security.

Khi người dùng đăng ký tài khoản hoặc khi quản trị viên tạo tài khoản mới, mật khẩu không nên được lưu trực tiếp vào database. Thay vào đó, mật khẩu cần được mã hóa bằng `PasswordEncoder`, ví dụ:

```java
passwordEncoder.encode(rawPassword)
```

Khi người dùng đăng nhập, Spring Security không giải mã mật khẩu trong database. Thay vào đó, hệ thống sẽ dùng phương thức:

```java
passwordEncoder.matches(rawPassword, encodedPassword)
```

Trong đó:

* `rawPassword` là mật khẩu người dùng vừa nhập ở form đăng nhập.
* `encodedPassword` là mật khẩu đã mã hóa được lấy từ database.

Nếu hai giá trị khớp nhau, người dùng được xác thực thành công. Nếu không khớp, quá trình đăng nhập thất bại.

---

### 1.3. Vì sao lưu mật khẩu plain text là nguy hiểm?

Lưu mật khẩu ở dạng plain text nghĩa là lưu mật khẩu nguyên bản, ví dụ:

```text
username: admin
password: password123
```

Đây là cách làm cực kỳ nguy hiểm. Nếu database bị rò rỉ, hacker có thể đọc trực tiếp toàn bộ mật khẩu của người dùng. Khi đó, không chỉ hệ thống thư viện bị ảnh hưởng mà người dùng còn có thể bị tấn công ở các hệ thống khác nếu họ dùng lại cùng một mật khẩu.

Ngay cả khi database được bảo vệ bằng firewall, phân quyền truy cập hoặc các biện pháp an ninh mạng khác, vẫn không thể đảm bảo an toàn tuyệt đối. Database vẫn có thể bị lộ do:

* Lỗi cấu hình server.
* Lỗ hổng SQL Injection.
* Tài khoản quản trị bị đánh cắp.
* Nhân sự nội bộ truy cập trái phép.
* File backup database bị rò rỉ.

Vì vậy, hệ thống không bao giờ nên lưu mật khẩu dưới dạng văn bản thuần túy.

---

### 1.4. Vì sao NoOpPasswordEncoder nguy hiểm?

`NoOpPasswordEncoder` là cơ chế không mã hóa mật khẩu. Nó chỉ so sánh mật khẩu nhập vào với mật khẩu được lưu trong database dưới dạng nguyên bản.

Ví dụ:

```java
NoOpPasswordEncoder.getInstance()
```

Cách này chỉ phù hợp cho mục đích học tập hoặc demo rất đơn giản, tuyệt đối không nên dùng trong ứng dụng thật.

Nếu sử dụng `NoOpPasswordEncoder`, mật khẩu trong database sẽ không được bảo vệ. Khi database bị truy cập trái phép, toàn bộ thông tin đăng nhập của người dùng có thể bị đánh cắp ngay lập tức.

Điều này tạo ra lỗ hổng bảo mật nghiêm trọng, đặc biệt với hệ thống thư viện số có nhiều vai trò như `USER`, `LIBRARIAN`, `ADMIN`. Nếu tài khoản quản trị viên bị lộ mật khẩu, hacker có thể chiếm quyền điều khiển toàn bộ hệ thống.

---

### 1.5. Vì sao nên sử dụng BCryptPasswordEncoder?

`BCryptPasswordEncoder` là một cơ chế mã hóa mật khẩu an toàn và được sử dụng rộng rãi trong các ứng dụng web hiện đại.

BCrypt có một số ưu điểm quan trọng:

Thứ nhất, BCrypt không lưu mật khẩu gốc. Nó tạo ra một chuỗi hash từ mật khẩu, giúp bảo vệ mật khẩu ngay cả khi database bị rò rỉ.

Thứ hai, BCrypt tự động sử dụng salt. Salt là một giá trị ngẫu nhiên được thêm vào quá trình hash mật khẩu. Nhờ đó, hai người dùng có cùng mật khẩu vẫn sẽ có hai chuỗi hash khác nhau trong database.

Thứ ba, BCrypt là thuật toán có chi phí tính toán cao. Điều này giúp làm chậm các cuộc tấn công dò mật khẩu hàng loạt như brute-force hoặc rainbow table attack.

Thứ tư, BCrypt cho phép cấu hình độ mạnh thông qua tham số strength. Khi phần cứng ngày càng mạnh hơn, hệ thống có thể tăng độ mạnh để làm cho việc dò mật khẩu khó hơn.

Vì các lý do trên, `BCryptPasswordEncoder` là lựa chọn phù hợp để mã hóa mật khẩu trong hệ thống quản lý người dùng thư viện.

---

## 2. Thực thi: Kiến trúc giải pháp

### 2.1. Mục tiêu kiến trúc

Hệ thống cần thay thế cơ chế tài khoản cứng trong bộ nhớ bằng cơ chế xác thực từ database. Khi người dùng đăng nhập, Spring Security sẽ sử dụng `CustomUserDetailsService` để truy vấn thông tin người dùng từ database, sau đó dùng `BCryptPasswordEncoder` để so sánh mật khẩu người dùng nhập với mật khẩu đã hash trong database.

Hệ thống cũng cần hỗ trợ nhiều vai trò cho mỗi người dùng, ví dụ:

* `USER`: Người dùng thông thường.
* `LIBRARIAN`: Nhân viên thư viện.
* `ADMIN`: Quản trị viên hệ thống.

---

### 2.2. Sơ đồ luồng xác thực

```mermaid
graph TD
    A[Người dùng gửi yêu cầu đăng nhập] --> B[Spring Security Filter Chain]

    B --> C[AuthenticationManager]

    C --> D[DaoAuthenticationProvider]

    D --> E[CustomUserDetailsService]

    E --> F[UserRepository]

    F --> G[(Database users, roles)]

    G --> F
    F --> E

    E --> H[Trả về UserDetails gồm username, password hash, roles]

    H --> D

    D --> I[BCryptPasswordEncoder]

    I --> J{So sánh mật khẩu nhập vào với password hash}

    J -->|Khớp| K[Xác thực thành công]

    J -->|Không khớp| L[Xác thực thất bại]

    K --> M[Tạo Authentication object]

    M --> N[Lưu thông tin xác thực vào SecurityContext]

    N --> O[Cho phép truy cập tài nguyên phù hợp với role]

    L --> P[Trả về lỗi đăng nhập]
```

---

### 2.3. Giải thích luồng hoạt động

Khi người dùng gửi yêu cầu đăng nhập, request đầu tiên sẽ đi qua `Spring Security Filter Chain`. Đây là chuỗi bộ lọc bảo mật chịu trách nhiệm kiểm tra các request trước khi request được xử lý bởi controller.

Sau đó, thông tin đăng nhập được chuyển đến `AuthenticationManager`. Thành phần này chịu trách nhiệm điều phối quá trình xác thực. Trong trường hợp xác thực bằng username và password, `AuthenticationManager` sẽ sử dụng `DaoAuthenticationProvider`.

`DaoAuthenticationProvider` sẽ gọi `CustomUserDetailsService` để tìm người dùng theo username. `CustomUserDetailsService` tiếp tục gọi `UserRepository` để truy vấn dữ liệu từ database.

Database sẽ trả về thông tin người dùng, bao gồm username, password đã được mã hóa bằng BCrypt và danh sách roles. Từ dữ liệu đó, `CustomUserDetailsService` xây dựng đối tượng `UserDetails` và trả lại cho Spring Security.

Sau khi có `UserDetails`, `DaoAuthenticationProvider` sử dụng `BCryptPasswordEncoder` để kiểm tra mật khẩu. Mật khẩu người dùng nhập vào sẽ được so sánh với password hash trong database bằng phương thức `matches()`.

Nếu mật khẩu hợp lệ, Spring Security tạo đối tượng `Authentication` và lưu thông tin xác thực vào `SecurityContext`. Từ thời điểm này, hệ thống biết người dùng là ai và có những vai trò nào.

Nếu mật khẩu không hợp lệ hoặc username không tồn tại, hệ thống trả về lỗi đăng nhập.

---

## 3. Phác thảo các thành phần chính

### 3.1. Entity User

```java
@Entity
@Table(name = "users")
public class UserEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    private String password;

    private boolean enabled = true;

    @ElementCollection(fetch = FetchType.EAGER)
    private Set<String> roles;
}
```

Trong đó, trường `password` không lưu mật khẩu gốc mà lưu mật khẩu đã được hash bằng BCrypt.

Ví dụ dữ liệu trong database:

```text
username: admin
password: $2a$10$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
roles: ADMIN, LIBRARIAN
```

---

### 3.2. UserRepository

```java
public interface UserRepository extends JpaRepository<UserEntity, Long> {
    Optional<UserEntity> findByUsername(String username);
}
```

Repository này dùng để tìm người dùng theo username trong database.

---

### 3.3. CustomUserDetailsService

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    public CustomUserDetailsService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {

        UserEntity user = userRepository.findByUsername(username)
                .orElseThrow(() ->
                        new UsernameNotFoundException("User not found: " + username)
                );

        return User.builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .roles(user.getRoles().toArray(new String[0]))
                .disabled(!user.isEnabled())
                .build();
    }
}
```

`CustomUserDetailsService` giúp Spring Security lấy dữ liệu người dùng thật từ database thay vì dùng tài khoản cứng trong bộ nhớ.

---

### 3.4. PasswordEncoder

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Bean này khai báo rằng toàn bộ quá trình mã hóa và kiểm tra mật khẩu sẽ sử dụng BCrypt.

---

### 3.5. SecurityConfig

```java
@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/", "/login").permitAll()
                        .requestMatchers("/admin/**").hasRole("ADMIN")
                        .requestMatchers("/librarian/**").hasAnyRole("LIBRARIAN", "ADMIN")
                        .anyRequest().authenticated()
                )
                .formLogin(form -> form.permitAll())
                .logout(logout -> logout.permitAll());

        return http.build();
    }
}
```

Cấu hình trên cho phép:

* `/` và `/login` được truy cập công khai.
* `/admin/**` chỉ cho phép người dùng có role `ADMIN`.
* `/librarian/**` cho phép `LIBRARIAN` hoặc `ADMIN`.
* Các request còn lại yêu cầu đăng nhập.

---

## 4. Kết luận

Việc sử dụng `CustomUserDetailsService` và `BCryptPasswordEncoder` giúp hệ thống quản lý người dùng thư viện an toàn và linh hoạt hơn.

`CustomUserDetailsService` cho phép Spring Security lấy thông tin người dùng trực tiếp từ database, giúp việc quản lý tài khoản trở nên động và dễ mở rộng.

`BCryptPasswordEncoder` giúp bảo vệ mật khẩu bằng cách lưu trữ mật khẩu dưới dạng hash an toàn, tránh rủi ro lộ mật khẩu gốc khi database bị tấn công.

Kiến trúc này phù hợp với hệ thống thư viện số vì nó hỗ trợ xác thực từ database, bảo vệ mật khẩu bằng thuật toán hiện đại và cho phép phân quyền chi tiết theo nhiều vai trò như `USER`, `LIBRARIAN` và `ADMIN`.
