---
title: "Các bài Blog"
date: 2026-07-09
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này tổng hợp các bài blog giới thiệu quá trình nghiên cứu, thiết kế và triển khai **Hệ thống Smart Parking trên nền tảng Amazon Web Services (AWS)**. Mỗi bài viết tập trung vào một nội dung cụ thể, từ kiến trúc tổng thể, mô hình Microservices cho đến kiến trúc hướng sự kiện (Event-Driven Architecture). Qua đó, giúp làm rõ cách các dịch vụ AWS được kết hợp để xây dựng một hệ thống điện toán đám mây có khả năng mở rộng, đảm bảo tính sẵn sàng, an toàn và dễ dàng quản lý.

---

### [Blog 1 - Thiết kế kiến trúc hệ thống Smart Parking trên AWS](3.1-Blog1/)

Bài viết giới thiệu tổng quan về kiến trúc của hệ thống Smart Parking được triển khai trên nền tảng AWS. Nội dung trình bày các tầng chính của hệ thống, bao gồm tầng giao diện người dùng, tầng xử lý nghiệp vụ, tầng tích hợp, tầng IoT, tầng dữ liệu và tầng bảo mật, giám sát. Đồng thời, bài viết cũng giải thích vai trò của các dịch vụ AWS trong việc xây dựng một hệ thống có khả năng mở rộng, tính sẵn sàng cao và vận hành ổn định.

---

### [Blog 2 - Triển khai kiến trúc Microservices với Amazon ECS](3.2-Blog2/)

Bài viết tập trung vào quá trình triển khai các dịch vụ nghiệp vụ theo kiến trúc Microservices trên Amazon ECS. Nội dung giới thiệu vai trò của từng dịch vụ như Authentication Service, User Service, Parking Service, Booking Service, Payment Service và Notification Service, đồng thời phân tích những lợi ích của việc triển khai độc lập từng dịch vụ nhằm nâng cao khả năng mở rộng, bảo trì và tối ưu quá trình vận hành hệ thống.

---

### [Blog 3 - Xây dựng kiến trúc hướng sự kiện trên AWS](3.3-Blog3/)

Bài viết trình bày cách hệ thống Smart Parking áp dụng kiến trúc hướng sự kiện (Event-Driven Architecture) để các Microservices giao tiếp với nhau thông qua các dịch vụ AWS. Nội dung giải thích vai trò của Amazon EventBridge, AWS Lambda, Amazon SQS, Amazon SNS và Amazon SES trong việc xử lý các sự kiện như đặt chỗ, thanh toán, tạo mã QR và gửi thông báo đến người dùng. Bên cạnh đó, bài viết cũng phân tích những lợi ích mà mô hình này mang lại như giảm sự phụ thuộc giữa các dịch vụ, tăng khả năng mở rộng và nâng cao tính ổn định của toàn hệ thống.