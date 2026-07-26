---
title: "Blog 3"
date: 2026-07-09
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Xây dựng kiến trúc hướng sự kiện cho hệ thống Smart Parking trên AWS

Trong các hệ thống hiện đại, việc xử lý đồng thời nhiều yêu cầu từ người dùng là điều không thể tránh khỏi. Đối với hệ thống Smart Parking, các thao tác như đặt chỗ, thanh toán, cập nhật trạng thái bãi xe và gửi thông báo đều có thể diễn ra cùng một thời điểm. Nếu các dịch vụ giao tiếp trực tiếp với nhau, hệ thống sẽ dễ gặp tình trạng quá tải khi số lượng người dùng tăng cao.

Để giải quyết vấn đề này, hệ thống Smart Parking được thiết kế theo **kiến trúc hướng sự kiện (Event-Driven Architecture)**. Mỗi dịch vụ chỉ xử lý nghiệp vụ của mình và trao đổi thông tin thông qua các sự kiện, giúp hệ thống hoạt động linh hoạt, dễ mở rộng và có khả năng chịu lỗi tốt hơn.

---

## Vì sao lựa chọn kiến trúc hướng sự kiện?

Ở mô hình truyền thống, sau khi một thao tác được thực hiện, dịch vụ hiện tại sẽ phải gọi trực tiếp các dịch vụ khác để hoàn thành toàn bộ quy trình.

Ví dụ, sau khi người dùng đặt chỗ thành công, Booking Service sẽ phải lần lượt gọi Payment Service, Notification Service và Parking Service.

Cách triển khai này tồn tại nhiều hạn chế như:

- Các dịch vụ phụ thuộc chặt chẽ vào nhau.
- Khó mở rộng khi lưu lượng truy cập tăng.
- Thời gian phản hồi kéo dài.
- Khó bảo trì và nâng cấp hệ thống.

Với kiến trúc hướng sự kiện, mỗi dịch vụ chỉ cần phát sinh sự kiện. Những dịch vụ liên quan sẽ tự động tiếp nhận và xử lý khi cần thiết.

---

## Quy trình xử lý sự kiện trong hệ thống

Khi người dùng đặt chỗ đỗ xe, hệ thống sẽ thực hiện theo các bước sau:

1. Người dùng gửi yêu cầu đặt chỗ.
2. Booking Service lưu thông tin vào Amazon RDS.
3. Booking Service phát sinh sự kiện **BookingCreated**.
4. Amazon EventBridge tiếp nhận và phân phối sự kiện.
5. AWS Lambda thực hiện các tác vụ xử lý nền.
6. Amazon SQS lưu trữ các yêu cầu nếu lưu lượng tăng cao.
7. Notification Service gửi thông báo thông qua Amazon SNS hoặc Amazon SES.
8. Parking Service cập nhật trạng thái chỗ đỗ theo thời gian thực.

Nhờ cơ chế này, các dịch vụ không cần giao tiếp trực tiếp với nhau nhưng vẫn phối hợp hiệu quả để hoàn thành quy trình xử lý.

---

## Amazon EventBridge

Amazon EventBridge đóng vai trò là trung tâm tiếp nhận và điều phối các sự kiện trong hệ thống.

Các chức năng chính bao gồm:

- Tiếp nhận sự kiện từ các Microservices.
- Phân loại sự kiện theo các quy tắc đã cấu hình.
- Chuyển tiếp sự kiện đến đúng dịch vụ cần xử lý.
- Giảm sự phụ thuộc giữa các thành phần của hệ thống.

Một số sự kiện tiêu biểu gồm:

- BookingCreated
- BookingCancelled
- PaymentCompleted
- VehicleCheckedIn
- VehicleCheckedOut

Việc sử dụng EventBridge giúp bổ sung thêm các dịch vụ mới mà không cần thay đổi mã nguồn của các dịch vụ hiện có.

---

## AWS Lambda

AWS Lambda đảm nhiệm các công việc xử lý nền sau khi nhận được sự kiện.

Một số tác vụ tiêu biểu:

- Tạo mã QR cho đặt chỗ.
- Xử lý dữ liệu đặt chỗ.
- Cập nhật trạng thái bãi xe.
- Chuẩn bị nội dung thông báo.
- Gọi API của các hệ thống bên ngoài khi cần.

Do Lambda chỉ hoạt động khi có sự kiện phát sinh nên giúp tiết kiệm tài nguyên và tối ưu chi phí vận hành.

---

## Amazon SQS

Amazon SQS được sử dụng để lưu trữ tạm thời các yêu cầu trước khi xử lý.

Những lợi ích đạt được gồm:

- Hạn chế tình trạng quá tải khi có nhiều yêu cầu cùng lúc.
- Đảm bảo các thông điệp không bị mất.
- Hỗ trợ tự động xử lý lại khi xảy ra lỗi.
- Giảm áp lực cho các dịch vụ phía sau.

Ví dụ, trong giờ cao điểm khi có nhiều người đặt chỗ cùng lúc, các yêu cầu sẽ được lưu vào hàng đợi trước khi xử lý tuần tự.

---

## Amazon SNS và Amazon SES

Sau khi quá trình xử lý hoàn tất, hệ thống sẽ gửi thông báo đến người dùng.

Các loại thông báo bao gồm:

- Xác nhận đặt chỗ.
- Xác nhận thanh toán.
- Gửi mã QR.
- Nhắc nhở thời gian đặt chỗ.
- Gửi mã OTP xác thực.

Amazon SNS hỗ trợ phân phối thông báo đến nhiều dịch vụ khác nhau, trong khi Amazon SES chịu trách nhiệm gửi email đến người dùng.

---

## Lợi ích của kiến trúc hướng sự kiện

Việc áp dụng Event-Driven Architecture mang lại nhiều lợi ích cho hệ thống Smart Parking:

- Giảm sự phụ thuộc giữa các Microservices.
- Tăng khả năng mở rộng hệ thống.
- Nâng cao khả năng chịu lỗi.
- Dễ dàng bảo trì và nâng cấp.
- Xử lý bất đồng bộ hiệu quả.
- Đảm bảo hiệu năng khi số lượng người dùng tăng cao.

Nhờ đó, hệ thống luôn sẵn sàng đáp ứng các yêu cầu phát sinh trong quá trình vận hành.

---

## Kết luận

Việc kết hợp Amazon EventBridge, AWS Lambda, Amazon SQS, Amazon SNS và Amazon SES giúp hệ thống Smart Parking xử lý các sự kiện một cách linh hoạt và hiệu quả. Kiến trúc hướng sự kiện không chỉ giảm sự phụ thuộc giữa các dịch vụ mà còn nâng cao khả năng mở rộng, tăng tính ổn định và tối ưu hiệu năng của toàn bộ hệ thống.

Đây là nền tảng quan trọng để hệ thống có thể tiếp tục phát triển các tính năng mới như phân tích dữ liệu bãi đỗ xe, nhận diện biển số bằng AI hoặc triển khai trên nhiều khu vực (Multi-Region) trong tương lai.