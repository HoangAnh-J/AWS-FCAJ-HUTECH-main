---
title: "Blog 2"
date: 2026-07-09
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Triển khai kiến trúc Microservices cho hệ thống Smart Parking trên AWS

Sau khi hoàn thành việc thiết kế kiến trúc tổng thể, bước tiếp theo của dự án là triển khai hệ thống Smart Parking theo mô hình **Cloud Native Microservices** trên nền tảng Amazon Web Services (AWS). Thay vì xây dựng toàn bộ chức năng trong một ứng dụng duy nhất, hệ thống được chia thành nhiều dịch vụ độc lập, mỗi dịch vụ đảm nhiệm một nghiệp vụ riêng và có thể triển khai, cập nhật hoặc mở rộng một cách độc lập.

Mô hình này giúp hệ thống linh hoạt hơn, dễ bảo trì và đáp ứng tốt khi số lượng người dùng tăng lên.

---

## Thiết kế các Microservices

Hệ thống Smart Parking được chia thành nhiều dịch vụ nghiệp vụ khác nhau, bao gồm:

- Authentication Service
- User Service
- Parking Service
- Booking Service
- Payment Service
- Notification Service

Mỗi dịch vụ được đóng gói bằng Docker và triển khai trên **Amazon ECS**, giúp việc quản lý và vận hành trở nên đơn giản hơn.

---

## Vì sao lựa chọn kiến trúc Microservices?

So với mô hình Monolithic truyền thống, kiến trúc Microservices mang lại nhiều lợi ích:

- Mỗi dịch vụ có thể phát triển và triển khai độc lập.
- Dễ dàng mở rộng theo từng chức năng.
- Giảm ảnh hưởng khi xảy ra lỗi ở một thành phần.
- Thuận tiện cho việc bảo trì và nâng cấp.
- Tăng khả năng phát triển song song giữa các nhóm.

Nhờ đó, hệ thống luôn sẵn sàng đáp ứng khi lưu lượng truy cập tăng cao.

---

## Authentication Service

Authentication Service chịu trách nhiệm quản lý việc xác thực và phân quyền người dùng.

Các chức năng chính gồm:

- Đăng ký tài khoản
- Đăng nhập
- Xác thực bằng JWT
- Phân quyền truy cập

Mọi yêu cầu đến hệ thống đều phải được xác thực trước khi truy cập các tài nguyên được bảo vệ.

---

## User Service

User Service quản lý toàn bộ thông tin liên quan đến người dùng.

Bao gồm:

- Hồ sơ cá nhân
- Thông tin phương tiện
- Lịch sử đặt chỗ
- Lịch sử thanh toán

Việc tách riêng dịch vụ này giúp dễ dàng quản lý dữ liệu người dùng mà không ảnh hưởng đến các chức năng khác.

---

## Parking Service

Parking Service là thành phần quan trọng của hệ thống.

Dịch vụ này đảm nhiệm:

- Quản lý bãi đỗ xe
- Theo dõi trạng thái chỗ đỗ
- Cập nhật số lượng chỗ còn trống
- Đồng bộ dữ liệu với AWS IoT Core

Khi camera hoặc đầu đọc RFID phát hiện phương tiện ra vào bãi xe, Parking Service sẽ tự động cập nhật trạng thái chỗ đỗ theo thời gian thực.

---

## Booking Service

Booking Service chịu trách nhiệm xử lý các yêu cầu đặt chỗ.

Các chức năng gồm:

- Đặt chỗ đỗ xe
- Hủy đặt chỗ
- Kiểm tra tình trạng chỗ trống
- Tạo mã QR cho người dùng

Sau khi đặt chỗ thành công, hệ thống sẽ phát sinh một sự kiện để các dịch vụ khác tiếp tục xử lý.

---

## Payment Service

Payment Service xử lý các giao dịch thanh toán của người dùng.

Bao gồm:

- Thanh toán trực tuyến
- Quản lý lịch sử giao dịch
- Lưu thông tin hóa đơn

Kiến trúc được thiết kế mở để dễ dàng tích hợp với các cổng thanh toán như VNPay, Stripe, PayPal hoặc MoMo.

---

## Notification Service

Notification Service có nhiệm vụ gửi thông báo đến người dùng.

Các thông báo bao gồm:

- Xác nhận đặt chỗ
- Xác nhận thanh toán
- Gửi mã QR
- Thông báo trạng thái bãi xe

Thông báo được gửi thông qua Amazon SNS và Amazon SES.

---

## Giao tiếp giữa các dịch vụ

Các Microservices không gọi trực tiếp lẫn nhau mà sử dụng mô hình **Event-Driven Architecture**.

Luồng xử lý điển hình:

Booking Service

↓

Amazon EventBridge

↓

AWS Lambda

↓

Amazon SQS

↓

Notification Service

↓

Amazon SNS / Amazon SES

Việc giao tiếp thông qua sự kiện giúp giảm sự phụ thuộc giữa các dịch vụ và tăng khả năng mở rộng của toàn hệ thống.

---

## Xử lý sự kiện

Amazon EventBridge đóng vai trò là trung tâm tiếp nhận và phân phối các sự kiện.

Một số sự kiện thường gặp gồm:

- Booking Created
- Payment Completed
- Vehicle Checked In
- Vehicle Checked Out

AWS Lambda sẽ xử lý các tác vụ nền như tạo mã QR hoặc chuẩn bị nội dung thông báo.

Trong trường hợp lưu lượng truy cập tăng cao, Amazon SQS sẽ lưu trữ các yêu cầu tạm thời để đảm bảo không bị mất dữ liệu.

---

## Triển khai trên Amazon ECS

Toàn bộ các dịch vụ backend được đóng gói thành Docker Container và triển khai trên Amazon ECS.

Việc sử dụng Amazon ECS mang lại nhiều lợi ích như:

- Quản lý container dễ dàng.
- Tự động khởi động lại dịch vụ khi xảy ra lỗi.
- Hỗ trợ mở rộng linh hoạt.
- Đảm bảo tính sẵn sàng cao.
- Dễ dàng tích hợp với các dịch vụ AWS khác.

Nhờ đó, việc triển khai và vận hành hệ thống trở nên hiệu quả hơn.

---

## Những lợi ích đạt được

Sau khi áp dụng kiến trúc Microservices trên AWS, hệ thống đạt được nhiều ưu điểm:

- Các dịch vụ hoạt động độc lập.
- Dễ dàng mở rộng khi số lượng người dùng tăng.
- Nâng cao tính sẵn sàng của hệ thống.
- Giảm ảnh hưởng khi xảy ra lỗi.
- Thuận tiện trong quá trình bảo trì và nâng cấp.
- Tận dụng tốt các dịch vụ quản lý của AWS để giảm chi phí vận hành.

---

## Kết luận

Việc triển khai hệ thống Smart Parking theo kiến trúc Cloud Native Microservices trên Amazon ECS giúp hệ thống trở nên linh hoạt, dễ mở rộng và dễ bảo trì hơn so với mô hình truyền thống. Bằng cách kết hợp các dịch vụ như Amazon ECS, Amazon EventBridge, AWS Lambda, Amazon SQS, Amazon SNS và Amazon SES, hệ thống có thể xử lý các nghiệp vụ một cách hiệu quả, đồng thời đảm bảo khả năng hoạt động ổn định và đáp ứng tốt nhu cầu phát triển trong tương lai.