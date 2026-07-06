# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

**Đáp án lựa chọn:** Phương án B

## Phân tích chi tiết tại sao Phương án B là tối ưu nhất

Phương án B áp dụng xuất sắc và đầy đủ cấu trúc 5 thành phần cốt lõi của một prompt chất lượng (Role - Goal - Context - Constraint - Format), giúp AI hiểu rõ toàn bộ bối cảnh và yêu cầu, từ đó sinh ra mã nguồn chuẩn xác ngay từ lần đầu tiên:

1. **Role (Vai trò):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp."*
   - Giúp AI định hình văn phong và mức độ chuyên sâu của câu trả lời, áp dụng các best practices của một lập trình viên Java thực thụ.
2. **Goal (Mục tiêu):** *"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."*
   - Xác định rõ ràng công việc cần làm, không lan man sang các phần khác của hệ thống.
3. **Context (Bối cảnh):** *"Dự án sử dụng Spring Boot 3.x và Java 17."*
   - Cung cấp môi trường công nghệ cụ thể. Điều này rất quan trọng vì các phiên bản khác nhau có thể sử dụng các tính năng, thư viện hoặc annotation khác nhau (ví dụ: record, text blocks trong Java 17).
4. **Constraint (Ràng buộc):** *"Ràng buộc nghiệp vụ: Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."*
   - Hướng dẫn AI xử lý chính xác logic nghiệp vụ theo yêu cầu của hệ thống, tuân thủ chặt chẽ việc gọi repository, xử lý ngoại lệ và bảo mật.
5. **Format (Định dạng đầu ra):** *"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."*
   - Quản lý chính xác định dạng đầu ra mong đợi, đảm bảo code sạch, chuẩn OOP, dễ đọc, dễ hiểu và tiện lợi cho người Việt Nam làm việc chung.

## Phân tích tại sao các phương án còn lại chưa đạt chuẩn

### Phương án A
- *"Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."*
- **Các thành phần bị thiếu:** Role, Context, Format và Constraint không cụ thể.
- **Hệ quả:** 
  - Do thiếu Context, AI có thể sinh code cho phiên bản Spring Boot hoặc Java cũ, dẫn đến lỗi tương thích hoặc không sử dụng được tính năng mới.
  - Do thiếu Constraint cụ thể, AI có thể tự tạo tên hàm check email hoặc tự nghĩ ra logic bắt lỗi, không ăn khớp với hệ thống hiện tại (`userRepository.existsByEmail` và `DuplicateEmailException`).
  - Thiếu Format và Role có thể khiến code lộn xộn, thiếu comment, khó khăn trong việc hiểu và bảo trì.

### Phương án C
- *"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."*
- **Các thành phần bị thiếu:** Role, Context (thiếu phiên bản công nghệ cụ thể), Format (còn quá chung chung), Constraint (thiếu bước mã hóa mật khẩu).
- **Hệ quả:**
  - AI không biết phiên bản công nghệ để sinh code tương thích tối ưu.
  - Không có Role định hướng mức độ chuyên nghiệp, mã nguồn có thể được viết cẩu thả, không tuân thủ các Design Pattern hoặc SOLID.
  - Thiếu hẳn Constraint về bảo mật (mã hóa mật khẩu bằng `PasswordEncoder`), đây là lỗi rất nghiêm trọng trong dự án thực tế.
  - Thiếu yêu cầu về Format chú thích tiếng Việt sẽ khiến việc tham khảo tốn thời gian hơn.
