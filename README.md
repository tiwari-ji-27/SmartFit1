# 🏋️‍♂️ SmartFit - AI-Driven Fitness Platform

## 📌 1. Project Overview

**SmartFit** is a cutting-edge, AI-driven fitness ecosystem built on a **Microservices Architecture**. The platform is designed to provide personalized fitness coaching by leveraging AI for workout analysis and real-time data streaming. Currently in the active development phase, it focuses on high availability, secure identity management, and seamless inter-service communication.

* **AI-Driven Personalization**: Utilizes a dedicated `aiservice` to process fitness data and provide intelligent health recommendations.
* **Event-Driven Backbone**: Integrates **Apache Kafka** for asynchronous messaging, ensuring decoupling and data consistency across services.
* **Distributed Microservices**: Domains like User, Activity, and AI are isolated into independent services for modular scaling.
* **Centralized Configuration**: Implements a `configserver` to manage environment properties across the entire cluster.
* **Unified API Gateway**: Routes all client requests through a central `gateway` for security and rate limiting.
* **Service Discovery**: Leverages **Netflix Eureka** to enable dynamic service registration, eliminating hardcoded endpoints.
* **Secure Identity**: Uses **OAuth2.0** for robust, centralized authentication and authorization.

---

## 🚀 2. Technology Stack

The platform utilizes a modern distributed systems stack to handle complex fitness data processing:

| Technology | Detail | Purpose |
| --- | --- | --- |
| **Backend Framework** | Spring Boot 3.x | Core foundation for individual microservices. |
| **Microservices Core** | Spring Cloud | Provides Eureka discovery and Config Server capabilities. |
| **Messaging Queue** | Apache Kafka | Event streaming and asynchronous service-to-service communication. |
| **Inter-Service Comms** | OpenFeign | Declarative REST client for synchronous internal messaging. |
| **Security Protocol** | OAuth2.0 | Centralized authentication and secure resource access. |
| **Edge Server** | Cloud Gateway | API entry point for routing and cross-cutting concerns. |
| **Discovery Service** | Netflix Eureka | Dynamic service registry for the microservices ecosystem. |
| **Frontend** | React.js | Dynamic and responsive UI for fitness tracking and AI insights. |
| **Database** | MySQL | Relational data persistence for fitness records and user profiles. |

## 📐 3. Microservices Communication Architecture

The **SmartFit** platform operates on a highly decoupled **Microservices Architecture**, where individual services work together through a mix of synchronous and asynchronous communication patterns to provide a seamless fitness experience.

### 🔗 A. Communication Design Patterns

The system is designed to ensure that no single service becomes a bottleneck, using the following orchestration methods:

* **Service Discovery (Eureka)**: Acts as the "phonebook" of the system. Every service (Activity, AI, User) registers its network location here, allowing the `gateway` and other services to find them dynamically without hardcoded IP addresses.
* **Synchronous Communication (OpenFeign)**: Used for real-time data needs. For example, when the `activityservice` needs to verify a user's subscription status before logging a workout, it uses a **FeignClient** to make a direct, declarative REST call to the `userservice`.
* **Asynchronous Event Streaming (Apache Kafka)**: Used for non-blocking tasks. When a workout is completed, the `activityservice` publishes an event to a Kafka topic. The `aiservice` consumes this event in the background to generate new fitness insights without slowing down the user's mobile app experience.
* **Centralized Configuration (Config Server)**: Ensures that all services share a "single source of truth" for their settings, making it easy to toggle features or change database credentials across the entire platform simultaneously.

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/0a041dd1-b330-4011-b4cc-7233b3497945" />


### 🛠️ B. Service-to-Service Interaction Flow

1. **Request Entry**: The **React Frontend** sends a request to the **Spring Cloud Gateway**.
2. **Routing**: The Gateway checks with **Eureka** to find the healthy instance of the requested service.
3. **Authentication**: **OAuth2.0** tokens are validated at the gateway level to ensure the request is authorized.
4. **Processing**: The target service processes the request, potentially calling other services via **Feign** for immediate data or sending a **Kafka** message for background AI processing.


## 📈 4. Project Evolution & Current Phase

As a complex distributed system, **SmartFit** is being built using an iterative approach, prioritizing core infrastructure before moving into advanced AI processing.

### 📊 A. Development Progress Table

| Service / Module | Status | Core Implementation Details |
| --- | --- | --- |
| **Discovery Server (Eureka)** | ✅ Stable | Service registration and heartbeat monitoring fully functional. |
| **Config Server** | ✅ Stable | Centralized Git-based property management implemented. |
| **API Gateway** | ✅ Stable | Dynamic routing and initial filter configurations completed. |
| **User Service** | ✅ Stable | Core profile management and MySQL integration active. |
| **Activity Service** | ✅ Stable | Workout logging and basic activity tracking logic in progress. |
| **AI Service** | 🧪 Researching | Integrating AI logic for data analysis and recommendation engines. |
| **Auth (OAuth2.0)** | 🏗️ Developing | Implementing secure token issuance and resource protection. |
| **Kafka Integration** | 🏗️ Developing | Initial topic configuration and producer-consumer testing. |

---

### 🚀 B. Current Developing Phase Focus

The project is currently in the **Integration and Messaging Phase**. The primary focus areas are:

* **Internal Messaging**: Finalizing the **FeignClient** interfaces to allow `activityservice` to communicate directly with `userservice` for data validation.
* **Event-Driven Workflows**: Building the producer logic in `activityservice` to send workout events to **Kafka**, which will trigger background analysis in the `aiservice`.
* **Security Hardening**: Integrating **OAuth2.0** flows to ensure all inter-service traffic and gateway requests are authenticated.
* **Frontend Connectivity**: Connecting the **React.js** frontend to the `gateway` to test end-to-end user flows for profile creation.

---

## 👨‍🏫 5. Acknowledgments & Credits

This project is a culmination of advanced microservices training and hands-on architecture development under professional guidance:

* **Instructor**: **Faisal Memon**

---

<p align="center">





<b>Developed with ❤️ by Divanshu Tiwari</b>




<i>Architecting AI-Driven Fitness Solutions</i>





<a href="[https://github.com/tiwari-ji-27](https://www.google.com/search?q=https://github.com/tiwari-ji-27)">GitHub</a> |
<a href="[https://www.linkedin.com/in/divanshuttiwari/](https://www.google.com/search?q=https://www.linkedin.com/in/divanshuttiwari/)">LinkedIn</a>
</p>
