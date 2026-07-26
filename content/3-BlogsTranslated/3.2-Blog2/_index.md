---
title: "Blog 2"
date: 2026-07-09
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Implementing Microservices for the Smart Parking System on AWS

After completing the overall architecture design, the next step was implementing the Smart Parking System using a microservices architecture. Instead of placing all business logic into a single application, each core function was separated into an independent service running on Amazon Elastic Container Service (Amazon ECS).

This approach improves maintainability, allows services to scale independently, and makes future feature development much easier.

---

## Microservices Design

The Smart Parking System is divided into several business services, each responsible for a specific function.

The main services include:

- Authentication Service
- User Service
- Parking Service
- Booking Service
- Payment Service
- Notification Service

Every service is packaged as a Docker container and deployed independently on Amazon ECS.

---

## Why Use Microservices?

A microservices architecture offers several advantages compared with a traditional monolithic application.

Some key benefits are:

- Independent deployment of services.
- Flexible horizontal scaling.
- Easier maintenance and troubleshooting.
- Better fault isolation.
- Faster feature development.

Because every service focuses on only one responsibility, updates can be deployed without affecting the rest of the system.

---

## Authentication Service

The Authentication Service is responsible for user identity and access control.

Its responsibilities include:

- User registration
- User login
- JWT token generation
- Authentication and authorization

Only authenticated users are allowed to access protected APIs.

---

## User Service

The User Service manages customer information throughout the application.

Typical functions include:

- Managing user profiles
- Managing vehicle information
- Viewing booking history
- Viewing payment history

This service centralizes all customer-related information.

---

## Parking Service

Parking Service manages parking operations in real time.

Its main responsibilities are:

- Managing parking lots
- Tracking parking slot availability
- Updating parking status
- Receiving data from AWS IoT Core

Whenever a vehicle enters or exits the parking lot, the parking status is automatically updated.

---

## Booking Service

The Booking Service processes parking reservations.

Its responsibilities include:

- Creating bookings
- Canceling reservations
- Checking parking availability
- Generating QR Codes

After a reservation is completed, the service publishes an event for further processing.

---

## Payment Service

The Payment Service processes financial transactions.

Functions include:

- Recording payments
- Managing transaction history
- Storing billing information

The architecture also supports integration with third-party payment gateways such as VNPay, Stripe, PayPal, or MoMo.

---

## Notification Service

The Notification Service informs users about important events occurring in the system.

Typical notifications include:

- Booking confirmation
- Payment confirmation
- QR Code delivery
- Parking status updates

Notifications are delivered through Amazon SNS and Amazon SES.

---

## Communication Between Services

Instead of allowing services to communicate directly, the Smart Parking System uses an event-driven communication model.

The communication flow is:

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

This design reduces dependencies between services and improves the overall reliability of the application.

---

## Event Processing

Amazon EventBridge acts as the central event router.

Typical business events include:

- Booking Created
- Payment Completed
- Vehicle Checked In
- Vehicle Checked Out

AWS Lambda processes these events and performs background tasks without blocking user requests.

Amazon SQS temporarily stores messages when traffic increases, ensuring that no events are lost.

---

## Deployment on Amazon ECS

All backend services are deployed as Docker containers on Amazon ECS.

Using Amazon ECS provides several advantages:

- Simplified container management.
- Automatic service recovery.
- Flexible scaling.
- High availability.
- Seamless integration with other AWS services.

This deployment model makes the application easier to operate while reducing infrastructure management effort.

---

## Advantages of the Solution

The implemented architecture provides several practical benefits:

- Independent deployment for every business service.
- Better scalability under increasing workloads.
- High system availability.
- Improved fault tolerance.
- Simplified maintenance and upgrades.
- Efficient integration with AWS managed services.

---

## Conclusion

Implementing the Smart Parking System with Amazon ECS and an event-driven microservices architecture creates a flexible and scalable cloud solution. By combining Amazon ECS, Amazon EventBridge, AWS Lambda, Amazon SQS, Amazon SNS, and Amazon SES, the system can efficiently process business operations while maintaining high availability and reliable communication between services.

This architecture also provides a solid foundation for future enhancements, including intelligent parking analytics, AI-powered vehicle recognition, and multi-region deployment.