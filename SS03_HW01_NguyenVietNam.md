# BÀI LÀM: PHÂN TÍCH & LỰA CHỌN PROMPT TỐI ƯU

## 1. Đáp án lựa chọn
**Phương án B** là prompt áp dụng tốt nhất cấu trúc 5 thành phần cốt lõi và tối ưu nhất để AI sinh mã nguồn chuẩn xác ngay từ lần đầu tiên.

---

## 2. Phân tích chi tiết phương án tối ưu (Phương án B)

Phương án B xuất sắc vì nó cung cấp đầy đủ, rõ ràng cả 5 thành phần cấu thành một prompt chuyên nghiệp, giúp định hình tư duy của AI một cách chính xác:

* **Role (Vai trò):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp."*
    * *Vai trò:* Giúp AI kích hoạt vùng tri thức chuyên sâu về lập trình Java, áp dụng các best practices, quy chuẩn đặt tên (Naming Conventions) và tư duy thiết kế hệ thống sạch (Clean Code).
* **Goal (Mục tiêu):** *"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."*
    * *Vai trò:* Xác định rõ ràng sản phẩm đầu ra cần đạt được là gì (một lớp dịch vụ cụ thể) và tên hàm nghiệp vụ cần xử lý.
* **Context (Bối cảnh):** *"Dự án sử dụng Spring Boot 3.x và Java 17."*
    * *Vai trò:* Giúp AI sử dụng đúng cú pháp và thư viện tương thích. Ví dụ: Java 17 có các tính năng mới, Spring Boot 3.x sử dụng thư viện `jakarta.persistence` thay vì `javax.persistence`. Điều này tránh việc AI sinh ra code lỗi thời.
* **Constraint (Ràng buộc):** *"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."*
    * *Vai trò:* Đây là phần quan trọng nhất để giải quyết nghiệp vụ. Nó ép buộc AI phải tuân thủ đúng logic của hệ thống hiện tại, sử dụng đúng tên hàm, đúng tên Exception mà dự án quy định thay vì tự chế ra code mới.
* **Format (Định dạng đầu ra):** *"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."*
    * *Vai trò:* Đảm bảo đầu ra dễ đọc, sẵn sàng để copy-paste và người lập trình dễ dàng thấu hiểu tư duy xử lý thông qua ngôn ngữ tiếng Việt.

---

## 3. Phân tích tại sao các phương án còn lại chưa đạt chuẩn

### Phương án A
* **Các thành phần bị thiếu:** Thiếu **Role** (Vai trò), thiếu **Context** (Môi trường/Phiên bản Java & Spring), thiếu **Format** (Định dạng đầu ra cụ thể) và **Constraint** bị mập mờ (không chỉ rõ tên hàm `existsByEmail` hay tên Exception cần ném ra).
* **Hệ quả:** * AI có thể viết một đoạn code chung chung, không đặt trong lớp `UserService`.
    * Có thể sử dụng các phiên bản cũ (Java 8) hoặc tự đặt tên hàm kiểm tra email theo ý nó (ví dụ: `findByEmail != null`).
    * Code trả về có thể thiếu giải thích hoặc giải thích bằng tiếng Anh, khiến người dùng mất công chỉnh sửa thủ công lại rất nhiều để khớp với dự án.

### Phương án C
* **Các thành phần bị thiếu:** Thiếu **Role** (Vai trò), thiếu **Context** chi tiết (Không có phiên bản Java 17 và Spring Boot 3.x), **Constraint** và **Format** còn quá sơ sài.
* **Hệ quả:**
    * Do thiếu bối cảnh phiên bản (Context), AI rất dễ sinh code sử dụng các gói thư viện cũ của Spring Boot 2.x, gây lỗi biên dịch khi đưa vào dự án Spring Boot 3.x.
    * Ràng buộc kiểm tra email không chỉ định rõ hàm `userRepository.existsByEmail()`, AI có thể sẽ viết logic lấy cả đối tượng User lên rồi mới check, gây lãng phí hiệu năng tài nguyên (Performance).
    * Định dạng chỉ yêu cầu "code Java" nên AI có thể sẽ không viết chú thích (comments), gây khó khăn cho việc đọc hiểu và bàn giao code.

---

## Kết luận
Chỉ có **Phương án B** là cung cấp một "khuôn mẫu bản vẽ" hoàn hảo. Việc áp dụng đủ 5 thành phần giúp thu hẹp không gian sáng tạo tự do của AI, ép nó tập trung hoàn toàn vào đúng nghiệp vụ, đúng công nghệ và đúng định dạng mà lập trình viên mong muốn.

---

# BÀI 2: TỐI ƯU PROMPT (TÓM TẮT & HỆ THỐNG HÓA TÀI LIỆU)

## 1. Prompt sau khi tối ưu
> **Role:** Hãy đóng vai là một Giảng viên Java giàu kinh nghiệm, có phong cách giảng dạy trực quan và sơ đồ hóa kiến thức.
>
> **Context:** Tôi là một lập trình viên thực tập đang tìm hiểu về Java Garbage Collection (GC). Dưới đây là đoạn văn bản về cơ chế hoạt động của nó:
> *"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."*
>
> **Task:** Hãy giúp tôi hệ thống hóa kiến thức từ đoạn văn trên theo các yêu cầu sau:
> 1. Lập một bảng so sánh phân biệt Young Generation và Old Generation theo 4 tiêu chí: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, Tốc độ thực thi của GC.
> 2. Vẽ một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi khởi tạo (`new`) cho đến khi thăng cấp lên Old Generation.
>
> **Format:** Trình bày rõ ràng, dễ hiểu bằng tiếng Việt.


