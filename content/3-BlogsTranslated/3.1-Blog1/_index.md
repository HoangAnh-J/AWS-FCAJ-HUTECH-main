---
title: "Blog 1"
date: 2024-07-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Designing a Scalable Smart Parking Architecture on AWS

As part of my internship project, I designed a Smart Parking System on Amazon Web Services (AWS) using a cloud-native architecture. The primary objective was to build a platform capable of managing parking spaces, bookings, payments, and notifications while remaining scalable, secure, and easy to maintain.

Instead of building a monolithic application, I adopted a microservices architecture where each business function operates independently and communicates through AWS managed services.

---

## Project Goals

The system was designed to address several common challenges in traditional parking management systems:

- Provide real-time parking availability.
- Support online booking before arriving at the parking lot.
- Improve system scalability during peak hours.
- Simplify maintenance through independent services.
- Ensure secure communication between cloud resources.

To achieve these objectives, AWS managed services were selected for networking, computing, storage, security, and monitoring.

---

## High-Level System Architecture

The solution is organized into multiple logical layers, each responsible for a different aspect of the application.

- Client Layer
- Compute Layer
- Integration Layer
- IoT Layer
- Data Layer
- Security and Operations Layer

This layered architecture improves maintainability while allowing each component to evolve independently.

---

## Client Layer

Users interact with the Smart Parking System through web and mobile applications.

Every incoming request follows this processing path:

Route 53

↓

CloudFront

↓

AWS WAF

↓

Application Load Balancer

↓

Amazon ECS Services

Amazon Route 53 resolves the application domain, CloudFront accelerates static content delivery, AWS WAF filters malicious traffic, and the Application Load Balancer distributes requests to backend services running on Amazon ECS.

---

## Compute Layer

Business logic is separated into independent Docker containers deployed on Amazon ECS.

The system contains several services, including:

- Authentication Service
- User Management Service
- Parking Management Service
- Booking Service
- Payment Service
- Notification Service

Each service owns its own business logic, allowing independent deployment, updates, and scaling.

---

## Event Processing Layer

Rather than tightly coupling services through synchronous API calls, the architecture relies on asynchronous communication.

AWS services involved include:

- Amazon EventBridge
- AWS Lambda
- Amazon SQS
- Amazon SNS
- Amazon SES

For example, after a booking is confirmed, an event is published through EventBridge. AWS Lambda processes the event and sends notifications using Amazon SNS and Amazon SES.

This design improves reliability and reduces dependencies between services.

---

## IoT Integration

Parking lot devices continuously send operational data to the cloud.

The deployed devices include:

- RFID Reader
- Camera
- ESP32 Controller
- Automatic Barrier Gate

AWS IoT Core collects telemetry data and forwards it to backend services, allowing parking slot status to be updated almost instantly.

---

## Data Storage

Different AWS storage services are selected according to the type of data.

Amazon RDS stores structured business information such as:

- Customer accounts
- Vehicle information
- Reservations
- Parking slots
- Payment records

Amazon S3 stores large files including:

- Vehicle images
- QR codes
- Parking snapshots
- Receipts
- Application logs

This separation improves both performance and storage efficiency.

---

## Security and Monitoring

Security is implemented using several AWS managed services.

These include:

- AWS IAM
- AWS Secrets Manager
- AWS Certificate Manager
- Amazon CloudWatch

IAM controls access permissions, Secrets Manager protects sensitive credentials, ACM manages SSL/TLS certificates, and CloudWatch collects logs and performance metrics for system monitoring.

---

## Key Advantages

The proposed architecture offers several benefits:

- Independent microservices deployment
- Flexible horizontal scaling
- High system availability
- Event-driven communication
- Centralized monitoring
- Secure cloud infrastructure
- Efficient resource utilization

---

## Final Thoughts

Designing this Smart Parking System provided practical experience in applying AWS services to a real-world cloud application.

By combining Amazon ECS, EventBridge, Lambda, IoT Core, Amazon RDS, Amazon S3, and CloudWatch, the system becomes scalable, resilient, and easier to maintain. The architecture also provides a strong foundation for future enhancements as business requirements continue to evolve.