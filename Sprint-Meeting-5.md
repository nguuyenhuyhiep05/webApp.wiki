# User Story 11
## CRUD
Người dùng có thể tạo, xem, chỉnh sửa và xóa dữ liệu (như người dùng, chủ đề, câu hỏi, v.v.) trong hệ thống học tập.
Laravel hỗ trợ toàn bộ các thao tác này thông qua Controller, Model, và Blade Template.
### Create
* Sử dụng CSRF Token (@csrf) để phòng chống tấn công Cross-Site Request Forgery.
* Áp dụng Validation để kiểm tra dữ liệu trước khi thêm vào cơ sở dữ liệu.