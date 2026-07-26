---
title: "Blog 1"
date: 2024-07-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Thiết kế kiến trúc Hệ thống Smart Parking trên nền tảng AWS

Trong quá trình thực hiện dự án cuối khóa, tôi đã nghiên cứu và xây dựng kiến trúc cho hệ thống **Smart Parking** trên nền tảng Amazon Web Services (AWS). Mục tiêu của hệ thống là quản lý bãi đỗ xe một cách thông minh, hỗ trợ đặt chỗ trực tuyến, cập nhật trạng thái chỗ đỗ theo thời gian thực và đảm bảo khả năng mở rộng khi số lượng người dùng tăng lên.

Để đáp ứng các yêu cầu đó, hệ thống được thiết kế theo kiến trúc **Cloud Native Microservices**, kết hợp với nhiều dịch vụ do AWS cung cấp nhằm tăng tính linh hoạt, khả năng mở rộng và độ ổn định.

---

## Mục tiêu của hệ thống

Hệ thống được xây dựng nhằm giải quyết một số hạn chế của các bãi đỗ xe truyền thống như:

- Khó theo dõi số lượng chỗ đỗ còn trống.
- Người dùng mất nhiều thời gian tìm vị trí đỗ xe.
- Việc đặt chỗ và thanh toán còn thực hiện thủ công.
- Thiếu khả năng giám sát và cập nhật dữ liệu theo thời gian thực.

Thông qua việc sử dụng các dịch vụ trên AWS, hệ thống có thể tự động hóa quy trình quản lý, nâng cao hiệu quả vận hành và cải thiện trải nghiệm của người sử dụng.

---

## Tổng quan kiến trúc

Kiến trúc của hệ thống được chia thành nhiều tầng chức năng, mỗi tầng đảm nhiệm một vai trò riêng biệt.

- Tầng giao diện người dùng
- Tầng xử lý nghiệp vụ
- Tầng tích hợp dịch vụ
- Tầng IoT
- Tầng dữ liệu
- Tầng bảo mật và giám sát

Việc phân tách thành nhiều tầng giúp hệ thống dễ bảo trì, mở rộng và nâng cấp trong tương lai.

---

## Tầng giao diện người dùng

Người dùng truy cập hệ thống thông qua website hoặc ứng dụng di động.

Luồng xử lý của một yêu cầu được thực hiện như sau:

Người dùng

↓

Amazon Route 53

↓

Amazon CloudFront

↓

AWS WAF

↓

Application Load Balancer

↓

Amazon ECS

Trong đó:

- Amazon Route 53 quản lý tên miền.
- Amazon CloudFront tăng tốc độ phân phối nội dung.
- AWS WAF bảo vệ hệ thống khỏi các cuộc tấn công phổ biến.
- Application Load Balancer phân phối lưu lượng truy cập đến các dịch vụ phía sau.

---

## Tầng xử lý nghiệp vụ

Toàn bộ các chức năng nghiệp vụ được triển khai dưới dạng các **Microservices** chạy trên **Amazon ECS**.

Các dịch vụ chính gồm:

- Auth Service
- User Service
- Parking Service
- Booking Service
- Payment Service
- Notification Service

Mỗi dịch vụ đảm nhiệm một chức năng riêng, có thể triển khai và mở rộng độc lập mà không ảnh hưởng đến các dịch vụ còn lại.

---

## Tầng tích hợp

Các Microservices không giao tiếp trực tiếp với nhau mà sử dụng mô hình **Event-Driven Architecture**.

Các dịch vụ AWS được sử dụng gồm:

- Amazon EventBridge
- AWS Lambda
- Amazon SQS
- Amazon SNS
- Amazon SES

Ví dụ, sau khi người dùng đặt chỗ thành công, hệ thống phát sinh một sự kiện thông qua EventBridge. AWS Lambda tiếp nhận sự kiện và gửi thông báo đến người dùng bằng Amazon SNS hoặc Amazon SES.

Cách tiếp cận này giúp giảm sự phụ thuộc giữa các dịch vụ và nâng cao khả năng mở rộng của hệ thống.

---

## Tầng IoT

Hệ thống tích hợp nhiều thiết bị phần cứng trong bãi đỗ xe như:

- Camera
- Đầu đọc RFID
- ESP32
- Barrier Gate

Các thiết bị gửi dữ liệu về AWS IoT Core để xử lý.

Sau đó, Parking Service sẽ cập nhật trạng thái chỗ đỗ theo thời gian thực và đồng bộ thông tin lên hệ thống.

---

## Tầng dữ liệu

Hệ thống sử dụng nhiều dịch vụ lưu trữ khác nhau tùy theo loại dữ liệu.

**Amazon RDS** lưu trữ:

- Thông tin người dùng
- Xe
- Chỗ đỗ
- Đặt chỗ
- Thanh toán

**Amazon S3** lưu trữ:

- Mã QR
- Hình ảnh phương tiện
- Ảnh từ camera
- Biên lai thanh toán
- Nhật ký hệ thống

Việc tách dữ liệu quan hệ và dữ liệu tệp giúp tối ưu hiệu năng và dễ dàng quản lý.

---

## Bảo mật và giám sát

Để đảm bảo hệ thống hoạt động an toàn và ổn định, nhiều dịch vụ AWS được sử dụng như:

- AWS IAM
- AWS Secrets Manager
- AWS Certificate Manager
- Amazon CloudWatch

Các dịch vụ này giúp quản lý quyền truy cập, bảo vệ thông tin nhạy cảm, mã hóa kết nối và theo dõi tình trạng hoạt động của toàn bộ hệ thống.

---

## Lợi ích của kiến trúc

Kiến trúc được thiết kế mang lại nhiều ưu điểm:

- Dễ dàng mở rộng theo nhu cầu sử dụng.
- Các dịch vụ hoạt động độc lập, thuận tiện bảo trì.
- Khả năng chịu tải và tính sẵn sàng cao.
- Hỗ trợ xử lý sự kiện theo thời gian thực.
- Giám sát tập trung toàn bộ hệ thống.
- Đảm bảo an toàn dữ liệu và bảo mật ứng dụng.
- Tối ưu chi phí vận hành trên nền tảng AWS.

---

## Kết luận

Quá trình thiết kế và triển khai hệ thống Smart Parking giúp tôi có cơ hội áp dụng kiến thức về điện toán đám mây vào một bài toán thực tế. Thông qua việc kết hợp các dịch vụ như Amazon ECS, AWS Lambda, Amazon EventBridge, Amazon RDS, Amazon S3, AWS IoT Core và Amazon CloudWatch, hệ thống có khả năng mở rộng tốt, vận hành ổn định và đáp ứng các yêu cầu của một ứng dụng hiện đại trên nền tảng AWS.

Trong bài viết tiếp theo, tôi sẽ trình bày chi tiết quá trình triển khai các Microservices trên Amazon ECS và cách cấu hình Application Load Balancer để phân phối lưu lượng truy cập đến các dịch vụ trong hệ thống.