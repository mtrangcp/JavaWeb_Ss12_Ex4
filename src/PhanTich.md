1. Spring Boot quản lý cấu hình mặc định như thế nào?
Spring Boot sử dụng cơ chế:

Auto Configuration + Default Properties
Mỗi Starter đi kèm các cấu hình mặc định
Các giá trị này được định nghĩa sẵn trong hệ thống của Spring Boot


2. Thứ tự ưu tiên cấu hình (quan trọng)
Spring Boot đọc config theo thứ tự:

application.properties / application.yml
Biến môi trường (Environment variables)
Command line arguments
Default của Spring Boot

→ Cấu hình sẽ ghi đè mặc định

3. Tìm danh sách cấu hình ở đâu?
Tài liệu chính thức Spring Boot: Common Application Properties
Hoặc trong IDE:
gợi ý autocomplete khi gõ server.

Kết luận
Spring Boot có sẵn cấu hình mặc định
Chỉ cần override bằng application.properties


