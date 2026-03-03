---
# Microservices Architecture Lab — SE4010 / CTSE Lab 05

A distributed system comprising four interconnected Spring Boot microservices orchestrated through a Spring Cloud API Gateway, containerized using Docker, and deployed on distinct ports for isolation.
---

## 🖥 Service Architecture & Port Assignments

| Service         | Port | Purpose                                             |
| --------------- | ---- | --------------------------------------------------- |
| API Gateway     | 8080 | Central request router and load balancer            |
| Item Service    | 8081 | Item data management (Create, Read, Update, Delete) |
| Order Service   | 8082 | Order processing and retrieval                      |
| Payment Service | 8083 | Payment transaction handling                        |

---

## ⚡ Deployment & Execution Guide

### Complete Setup & Launch Process

```bash
# 1. Compile all microservices (Maven build, excluding test execution)
(cd item_service && ./mvnw package -DskipTests)
(cd order_service && ./mvnw package -DskipTests)
(cd payment_service && ./mvnw package -DskipTests)
(cd api_gateway && ./mvnw package -DskipTests)

# 2. Initialize and start containerized services using Docker Compose
docker-compose up --build

# Launch services in background (detached mode)
docker-compose up -d

# 3. Display active container instances
docker ps

# 4. Monitor logs from a particular service
docker-compose logs item-service

# 5. Shut down and clean up all running containers
docker-compose down
```

## 🔗 REST API Endpoints (Via Gateway: http://localhost:8080)

| HTTP Method | Endpoint          | Functionality                         |
| ----------- | ----------------- | ------------------------------------- |
| GET         | /items            | Retrieve complete item catalog        |
| POST        | /items            | Create item entry (text/plain format) |
| GET         | /items/{id}       | Fetch specific item by index          |
| GET         | /orders           | Retrieve all orders                   |
| POST        | /orders           | Submit new order request              |
| GET         | /orders/{id}      | Retrieve specific order details       |
| GET         | /payments         | View all payment records              |
| POST        | /payments/process | Execute payment transaction           |
| GET         | /payments/{id}    | Query payment transaction status      |

## 🧪 API Testing Protocol

1. Import the `microservices-lab.postman_collection.json` collection into Postman
2. Verify all Docker containers are active and running
3. Execute all API requests exclusively through the API Gateway (`localhost:8080`), **not** direct service ports

## 📂 Project Directory Layout

```
/microservices-lab
│
├─ item_service/                           [Item CRUD service]
├─ order_service/                          [Order processing service]
├─ payment_service/                        [Payment handling service]
├─ api_gateway/                            [Central routing gateway]
├─ docker-compose.yml                      [Container orchestration]
├─ microservices-lab.postman_collection.json [API test suite]
└─ README.md                               [Documentation]
```

---
