# Phần 2 - Báo cáo ngắn gọn

Trong hệ thống Blockchain Explorer, việc lựa chọn phương pháp xác thực có ảnh hưởng trực tiếp đến khả năng mở rộng, hiệu suất và trải nghiệm người dùng. Hệ thống này phục vụ lượng người dùng rất lớn trên toàn cầu, bao gồm cả web, mobile và nhiều dịch vụ backend phân tán. Vì vậy, giữa Session-based Authentication và JWT, cần đánh giá kỹ theo bối cảnh thực tế.

Session-based Authentication có ưu điểm là quen thuộc, dễ triển khai và phù hợp với ứng dụng web truyền thống. Khi người dùng đăng nhập, server tạo session và lưu trạng thái đăng nhập ở phía server. Cách này giúp việc quản lý phiên đăng nhập khá đơn giản. Ưu điểm thứ hai là dễ thu hồi quyền truy cập. Khi người dùng đăng xuất hoặc tài khoản bị khóa, server chỉ cần xóa session là có thể vô hiệu hóa phiên đăng nhập ngay lập tức.

Tuy nhiên, Session-based Authentication có nhiều hạn chế trong hệ thống Blockchain Explorer quy mô lớn. Nhược điểm đầu tiên là khó mở rộng vì server phải lưu trạng thái đăng nhập của từng người dùng. Khi có hàng triệu người dùng truy cập, hệ thống cần session store tập trung như Redis hoặc phải dùng sticky session, làm tăng độ phức tạp vận hành. Nhược điểm thứ hai là không tối ưu cho mobile app, API và microservices. Các service khác nhau cần chia sẻ session hoặc gọi về server xác thực, có thể làm tăng độ trễ.

JWT có ưu điểm lớn là stateless. Server không cần lưu session của từng người dùng, mà chỉ cần kiểm tra chữ ký và thời hạn của token. Điều này giúp hệ thống mở rộng ngang dễ dàng hơn. Ưu điểm thứ hai là JWT rất phù hợp với API, mobile và microservices. Client chỉ cần gửi token qua header `Authorization`, còn các service có thể tự xác minh token mà không phụ thuộc nhiều vào session store tập trung.

Dù vậy, JWT cũng có nhược điểm. Thứ nhất, việc thu hồi token trước thời hạn khó hơn session. Nếu token bị lộ nhưng chưa hết hạn, kẻ xấu có thể tiếp tục sử dụng token. Thứ hai, JWT cần được thiết kế bảo mật cẩn thận, ví dụ không lưu dữ liệu nhạy cảm trong payload, dùng HTTPS, đặt thời gian hết hạn ngắn và quản lý refresh token an toàn.

Từ các phân tích trên, tôi đề xuất sử dụng JWT cho hệ thống Blockchain Explorer. Đây là lựa chọn phù hợp hơn vì đáp ứng tốt yêu cầu scalability, cross-device và microservices. Tuy nhiên, nên kết hợp access token ngắn hạn, refresh token, HTTPS và cơ chế revoke token để tăng tính bảo mật.
