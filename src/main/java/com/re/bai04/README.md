# Phần 1 - Phân tích logic

## 1. Bối cảnh hệ thống

Blockchain Explorer là hệ thống có lượng truy cập rất lớn, phục vụ người dùng toàn cầu trên nhiều nền tảng như web, mobile và API. Phần lớn chức năng như xem giao dịch, tra cứu ví, xem block có thể là công khai. Tuy nhiên, các chức năng nâng cao như theo dõi ví, tạo cảnh báo, lưu danh sách quan tâm cần xác thực người dùng.

Vì vậy, hệ thống xác thực cần đáp ứng tốt các yêu cầu:

* Khả năng mở rộng cao.
* Hoạt động tốt với API.
* Phù hợp với web và mobile.
* Dễ tích hợp trong kiến trúc microservices.
* Không làm giảm hiệu suất khi số lượng người dùng tăng mạnh.

---

## 2. Session-based Authentication

### 2.1. Cách hoạt động

Với Session-based Authentication, sau khi người dùng đăng nhập thành công, server sẽ tạo một session và lưu thông tin đăng nhập ở phía server. Client chỉ giữ một session ID, thường được lưu trong cookie.

Mỗi request sau đó sẽ gửi session ID lên server. Server dùng session ID để tra lại thông tin người dùng trong bộ nhớ hoặc trong session store như Redis.

---

### 2.2. Ưu điểm của Session-based Authentication

#### Ưu điểm 1: Quen thuộc và dễ triển khai với ứng dụng web truyền thống

Session-based là cách làm phổ biến trong nhiều hệ thống web. Lập trình viên dễ hiểu, dễ debug và được Spring Security hỗ trợ rất tốt.

Ví dụ, sau khi đăng nhập, server tự quản lý trạng thái đăng nhập của người dùng.

#### Ưu điểm 2: Dễ thu hồi phiên đăng nhập

Vì session được lưu ở server, khi muốn đăng xuất hoặc khóa tài khoản, server có thể xóa session ngay lập tức. Điều này giúp kiểm soát trạng thái đăng nhập chặt chẽ hơn.

Ví dụ, nếu phát hiện tài khoản bị xâm nhập, hệ thống có thể xóa session để buộc người dùng đăng nhập lại.

---

### 2.3. Nhược điểm của Session-based Authentication

#### Nhược điểm 1: Khó mở rộng khi có hàng triệu người dùng

Session yêu cầu server lưu trạng thái đăng nhập. Khi số lượng người dùng tăng lớn, hệ thống cần lưu rất nhiều session. Điều này gây áp lực lên bộ nhớ, database hoặc Redis.

Nếu hệ thống có nhiều server, cần cấu hình thêm sticky session hoặc session store dùng chung. Điều này làm kiến trúc phức tạp hơn.

#### Nhược điểm 2: Không tối ưu cho mobile, API và microservices

Session thường phụ thuộc nhiều vào cookie. Với mobile app hoặc hệ thống API phân tán, việc quản lý cookie và session không thuận tiện bằng token.

Trong microservices, nếu nhiều service cần xác thực người dùng, các service phải cùng truy cập session store hoặc phải gọi về authentication server. Điều này có thể làm tăng độ trễ và giảm hiệu suất.

---

## 3. JSON Web Token Authentication

### 3.1. Cách hoạt động

Với JWT, sau khi người dùng đăng nhập thành công, server tạo một token đã được ký bằng secret key hoặc private key. Token này chứa thông tin định danh như username, userId, roles và thời gian hết hạn.

Client lưu JWT và gửi token trong mỗi request:

```http
Authorization: Bearer <jwt_token>
```

Server chỉ cần kiểm tra chữ ký và thời hạn token để xác thực người dùng.

---

### 3.2. Ưu điểm của JWT

#### Ưu điểm 1: Khả năng mở rộng cao

JWT có tính stateless, nghĩa là server không cần lưu session của từng người dùng. Mỗi request mang theo token, server xác minh token và xử lý request.

Điều này phù hợp với hệ thống Blockchain Explorer có hàng triệu người dùng vì các server có thể mở rộng ngang dễ dàng.

#### Ưu điểm 2: Phù hợp với API, mobile và microservices

JWT hoạt động tốt với nhiều nền tảng khác nhau như web, mobile app và API client. Token được gửi qua HTTP header nên không phụ thuộc chặt vào cookie.

Trong kiến trúc microservices, các service có thể tự xác minh JWT mà không cần truy vấn session store tập trung. Điều này giúp giảm tải và tăng hiệu năng.

---

### 3.3. Nhược điểm của JWT

#### Nhược điểm 1: Khó thu hồi token trước thời hạn

JWT thường không lưu trạng thái ở server. Vì vậy, nếu token chưa hết hạn nhưng người dùng bị khóa tài khoản, việc vô hiệu hóa token ngay lập tức sẽ khó hơn session.

Để xử lý, hệ thống cần thêm blacklist hoặc token revocation list, thường lưu trong Redis.

#### Nhược điểm 2: Cần thiết kế bảo mật cẩn thận

Nếu JWT bị lộ, kẻ tấn công có thể dùng token để truy cập hệ thống cho đến khi token hết hạn. Vì vậy, cần dùng HTTPS, thời gian hết hạn ngắn, refresh token an toàn và không lưu thông tin nhạy cảm trong payload.

Ngoài ra, nếu JWT chứa quá nhiều claims, kích thước request sẽ tăng lên vì token được gửi trong mỗi request.

---

## 4. So sánh theo quy tắc nghiệp vụ

| Tiêu chí            | Session-based Authentication                       | JWT                                                      |
| ------------------- | -------------------------------------------------- | -------------------------------------------------------- |
| Scalability         | Khó mở rộng hơn vì server phải lưu session         | Dễ mở rộng hơn vì stateless                              |
| Web truyền thống    | Phù hợp                                            | Phù hợp                                                  |
| Mobile app          | Kém linh hoạt hơn                                  | Rất phù hợp                                              |
| API                 | Dùng được nhưng không tối ưu bằng JWT              | Rất phù hợp                                              |
| Microservices       | Cần session store dùng chung hoặc gọi auth service | Các service có thể tự xác minh token                     |
| Thu hồi đăng nhập   | Dễ thu hồi session                                 | Khó hơn, cần blacklist hoặc token ngắn hạn               |
| Hiệu suất           | Có thể bị ảnh hưởng bởi session store              | Tốt hơn nếu xác minh token hiệu quả                      |
| Độ phức tạp bảo mật | Dễ quản lý trạng thái hơn                          | Cần thiết kế token, refresh token, key rotation cẩn thận |

---

## 5. Đề xuất giải pháp

Với hệ thống Blockchain Explorer phục vụ hàng triệu người dùng toàn cầu, nên ưu tiên sử dụng JWT thay vì Session-based Authentication.

Lý do:

* JWT phù hợp hơn với hệ thống phân tán.
* JWT hỗ trợ tốt web, mobile và API.
* JWT giúp giảm phụ thuộc vào session store tập trung.
* JWT dễ mở rộng ngang khi tăng số lượng server.
* JWT phù hợp với kiến trúc microservices.

Tuy nhiên, để an toàn hơn, không nên dùng JWT một cách đơn giản. Nên áp dụng mô hình:

* Access Token có thời gian sống ngắn, ví dụ 15 phút đến 1 giờ.
* Refresh Token dùng để cấp lại access token.
* Lưu refresh token an toàn.
* Dùng HTTPS cho toàn bộ hệ thống.
* Không lưu dữ liệu nhạy cảm trong JWT payload.
* Có cơ chế blacklist hoặc revoke token khi cần đăng xuất hoặc khóa tài khoản.
* Các API công khai của Blockchain Explorer không cần JWT, chỉ các API cá nhân hóa mới yêu cầu xác thực.

Kết luận: JWT là lựa chọn phù hợp hơn cho Blockchain Explorer vì đáp ứng tốt yêu cầu scalability, cross-device và microservices.
