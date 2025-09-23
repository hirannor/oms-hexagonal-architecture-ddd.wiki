# Project Overview

The **Order Management System (OMS)** is a demonstration of building a modern backend using **Spring Boot**, **Hexagonal Architecture (Ports & Adapters)**, and **Domain-Driven Design (DDD)**.  

It showcases how to structure a clean, maintainable, and extensible system by separating concerns between **Domain**, **Application**, and **Infrastructure/Adapters** layers.

---

## 🎯 Goals

- Implement a **modular architecture** that can scale with new features and adapters.  
- Provide **realistic domain modeling** for common e-commerce concepts like Orders, Customers, Baskets, Products, and Payments.  
- Demonstrate **event-driven communication** with the **Outbox Pattern** and **RabbitMQ**.  
- Ensure **testability and resilience** with **ArchUnit**, **JUnit**, and **Testcontainers**.  
- Act as a **reference project** for engineers exploring DDD with Spring Boot.  

---

## 📦 Core Domain Concepts

- **Customer** – represents a system user with profile and address management.  
- **Basket** – shopping basket where products can be added/removed before checkout.  
- **Order** – central aggregate managing the full lifecycle:
  - `WAITING_FOR_PAYMENT → PAID_SUCCESSFULLY → PROCESSING → SHIPPED → DELIVERED`
  - supports cancellations, returns, and refunds.  
- **Payment** – transaction lifecycle bound to an `OrderId`, integrated with **Stripe Checkout** for realistic payment handling.  
- **Product** – catalog item with immutable product details (id, name, description, price).  

---

## 🛠 Tech Highlights

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat&logo=microsoft-sql-server&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat&logo=docker&logoColor=white)
![ArchUnit](https://img.shields.io/badge/ArchUnit-6DB33F?style=flat&logo=spring&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat&logo=openapiinitiative&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)


---

## 🚀 Why this Project?

This project is ideal if you want to:  
- Learn how to apply **DDD** in practice.  
- Understand **Hexagonal Architecture** with real-world scenarios.  
- Explore how to integrate external systems (auth, payments, notifications) while keeping the **domain model isolated**.  