---
title: "Translated Blogs"
date: 2026-07-09
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section presents a collection of translated blogs documenting the design and implementation of the **Smart Parking System on Amazon Web Services (AWS)**. Each blog explores a specific aspect of the solution, from overall architecture and microservices deployment to event-driven communication. Together, these articles illustrate how AWS services are combined to build a cloud-native application that is scalable, secure, reliable, and easy to maintain.

---

### [Blog 1 - Designing the Smart Parking System Architecture](3.1-Blog1/)

This blog provides an overview of the Smart Parking System architecture deployed on AWS. It describes the layered architecture of the system, including the Client Layer, Application Layer, Integration Layer, IoT Layer, Data Layer, and Security & Monitoring Layer. The article also explains the purpose of the main AWS services and how they contribute to building a highly available and scalable cloud solution.

---

### [Blog 2 - Implementing Microservices with Amazon ECS](3.2-Blog2/)

This blog focuses on the implementation of the application's backend using a cloud-native microservices architecture. It explains how Amazon ECS is used to deploy and manage containerized services, while introducing the responsibilities of core components such as Authentication Service, User Service, Parking Service, Booking Service, Payment Service, and Notification Service. The article also discusses the advantages of deploying independent services for better scalability, maintenance, and system flexibility.

---

### [Blog 3 - Implementing Event-Driven Architecture on AWS](3.3-Blog3/)

This blog explains how the Smart Parking System adopts an Event-Driven Architecture to enable asynchronous communication between microservices. It describes the roles of Amazon EventBridge, AWS Lambda, Amazon SQS, Amazon SNS, and Amazon SES in processing business events such as parking reservations, payment transactions, QR code generation, and user notifications. The article also highlights how this architecture improves scalability, reliability, and fault tolerance across the entire system.