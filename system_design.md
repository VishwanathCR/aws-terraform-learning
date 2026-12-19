# **Lead Java Developer – System Design Interview Question & Answer Bank for All 4 Candidates**

For your four Lead Java Developer interviews, I recommend using a common system design question bank with interchangeable scenarios.

At 7+ years of experience, candidates should demonstrate more than the ability to draw boxes and arrows. They should be able to explain:

- How to translate business requirements into architecture.
- How to divide applications into microservices.
- How to design REST APIs.
- How to select databases and data models.
- How to handle concurrent requests and transactions.
- How to use Kafka for asynchronous communication.
- How to handle failures, retries and scalability.
- How to deploy and monitor applications using AWS and Kubernetes.
- How to make architectural decisions and explain trade-offs.

I've included expected answers, architecture diagrams, practical follow-up questions and red flags.

# **1. System design interview fundamentals**

Before asking architecture questions, evaluate whether candidates understand these concepts.

| Concept           | What a good candidate should explain              |
| ----------------- | ------------------------------------------------- |
| Scalability       | Ability to handle increasing traffic              |
| High availability | System remains operational during failures        |
| Reliability       | System performs consistently                      |
| Fault tolerance   | System handles component failures                 |
| Load balancing    | Distributes traffic across instances              |
| Caching           | Reduces repeated database access                  |
| Database indexing | Improves query performance                        |
| Replication       | Maintains copies of data                          |
| Partitioning      | Distributes data                                  |
| Messaging         | Enables asynchronous communication                |
| Idempotency       | Repeated requests don't create duplicate effects  |
| Observability     | Logs, metrics and distributed tracing             |
| Security          | Authentication, authorization and data protection |

**Important interviewer tip:** Ask candidates to explain why they selected a particular technology, not just what the technology does.

# **2. Frequently asked system design questions with answers**

## **Q1. Design a scalable Employee Management System**

Easy–Medium | All candidates

**Interview question:**

Design an Employee Management System where HR users can create, update, retrieve and delete employee information.

Requirements:

- Create employee.
- Update employee.
- Retrieve employee details.
- Search employees by department.
- Support thousands of concurrent users.
- Provide secure access.

### **Expected architecture**

Web Application / Angular

API Gateway / Load Balancer

Employee Service – Spring Boot

MySQL / Oracle

Supporting components

Redis Cache

Monitoring

### **Expected answer**

1. Angular frontend communicates with backend using REST APIs.
2. API Gateway routes requests.
3. Spring Boot handles business logic.
4. Spring Data JPA accesses MySQL or Oracle.
5. Redis caches frequently accessed employee records.
6. Spring Security handles authentication and authorization.
7. Kubernetes runs multiple application instances.
8. Monitoring tools collect logs and metrics.

### **Sample REST APIs**

```
POST   /api/employees
GET    /api/employees/{id}
GET    /api/employees
PUT    /api/employees/{id}
DELETE /api/employees/{id}
GET    /api/employees?department=IT
```

### **Follow-up questions**

- How do you implement pagination?
- How do you prevent duplicate employee records?
- How do you handle concurrent updates?
- How do you secure HR information?
- How would you scale the application if traffic increases tenfold?

**Lead-level expectation:** Understands layered architecture, API design, validation, database relationships, security and scaling.

## **Q2. Design an E-commerce application using Microservices**

Medium | Must ask

**Interview question:**

Design an e-commerce platform where customers can browse products, place orders, make payments and track deliveries.

### **Expected architecture**

Web / Mobile Application

API Gateway

User Service

Product Service

Order Service

Payment Service

Inventory Service

Delivery Service

Kafka – Event Communication

Service Databases

Redis Cache

### **Expected answer**

Divide the application into independent business services:

| Service           | Responsibility              |
| ----------------- | --------------------------- |
| User Service      | Customer management         |
| Product Service   | Product catalogue           |
| Order Service     | Order creation and tracking |
| Payment Service   | Payment processing          |
| Inventory Service | Stock management            |
| Delivery Service  | Shipment tracking           |

Each microservice should own its business data and expose APIs or events to other services.

### **Order placement flow**

1. Customer selects products.
2. Order Service creates an order with pending status.
3. Inventory Service reserves stock.
4. Payment Service processes payment.
5. Order Service updates order status.
6. Delivery Service receives the confirmed order event.

Kafka can distribute events between services.

### **Follow-up questions**

1. What happens if payment succeeds but the order update fails?
2. How do you handle insufficient stock?
3. Why shouldn't all microservices share the same database?
4. What is the Saga pattern?
5. How do you handle duplicate Kafka events?

**Expected advanced answer:**

Use a Saga pattern for distributed business transactions, with compensating actions where appropriate.

For example, if payment fails after stock reservation, the inventory reservation should be released.

**Red flags:**

- Candidate puts all business logic into one service but calls it microservices.
- Cannot explain data ownership.
- Assumes Kafka automatically makes transactions consistent.

## **Q3. Design a Banking Fund Transfer System**

High priority | Banking domain

**Interview question:**

Design a banking system that allows customers to transfer money between accounts.

Requirements:

- Transfer money between accounts.
- Handle concurrent transactions.
- Prevent duplicate transfers.
- Maintain transaction history.
- Ensure financial consistency.
- Support high availability.

### **Expected architecture**

Mobile / Internet Banking

API Gateway + Authentication

Transfer Service – Spring Boot

Account Service

Transaction Service

Transactional Database

Transaction Events – Kafka

### **Expected answer**

**1. API design**

```
POST /api/transfers
GET  /api/transfers/{transactionId}
GET  /api/accounts/{accountId}/transactions
```

**2. Request example**

```
{
  "fromAccount": "10001",
  "toAccount": "10002",
  "amount": 5000,
  "currency": "INR"
}
```

**3. Database design**

Account table:

| account_id | balance |
| ---------- | ------- |
| 10001      | 50000   |
| 10002      | 25000   |

Transaction table:

| transaction_id | from_account | to_account | status  |
| -------------- | ------------ | ---------- | ------- |
| T101           | 10001        | 10002      | SUCCESS |

**4. Transaction management**

Use database transactions to ensure debit and credit operations succeed or roll back together when they are performed in the same transactional database.

**5. Concurrency control**

Use:

- Optimistic locking with version columns.
- Pessimistic locking where appropriate.
- Atomic conditional updates.
- Suitable transaction isolation.

**6. Duplicate prevention**

Use idempotency keys and unique database constraints.

**7. Audit**

Maintain immutable transaction records and reconciliation capabilities.

### **Critical follow-up questions**

- Two requests simultaneously debit the same account. What happens?
- How do you avoid negative balances?
- What if the application crashes after debit but before credit?
- Would you use Kafka for the actual debit and credit transaction?
- How do you reconcile transactions after a failure?

**Strong answer:** Candidate understands ACID, concurrency, locking, idempotency and the distinction between database transactions and distributed transactions.

# **3. More important system design questions**

## **Q4. Design a URL Shortener like Bitly**

Medium–Advanced | General backend

**Interview question:**

Design a service that converts long URLs into short URLs.

Example:

```
Original:
https://example.com/products/electronics/mobile/12345

Short:
https://short.ly/aB123x
```

Requirements:

- Generate unique short URLs.
- Redirect users to original URLs.
- Handle millions of requests.
- Prevent duplicate short codes.
- Support expiration of URLs.

### **Expected architecture**

Client

Load Balancer / API Gateway

URL Shortener Service – Spring Boot

Redis Cache

Database

### **Expected answer**

1. Client sends a long URL to the backend.
2. Backend validates the URL.
3. Generate a unique identifier.
4. Encode the identifier using Base62.
5. Store short code and original URL in the database.
6. Cache popular mappings in Redis.
7. When users access the short URL, retrieve the original URL and redirect.

Example API:

```
POST /api/shorten
GET  /{shortCode}
```

Example database:

| id  | short_code | original_url                                                                |
| --- | ---------- | --------------------------------------------------------------------------- |
| 101 | aB123x     | [https://example.com/page](https://example.com/page?utm_source=chatgpt.com) |

**Follow-up questions:**

- How do you generate unique short codes?
- What happens if two requests generate the same code?
- Why Redis?
- How do you handle expired URLs?
- How do you scale redirect requests?

**Lead-level expectation:** Understands ID generation, collision handling, caching, indexing, read-heavy workloads and horizontal scaling.

## **Q5. Design a Notification Service**

Medium | Kafka and microservices

**Interview question:**

Design a notification platform that sends notifications through:

- Email.
- SMS.
- Push notifications.

The system should handle millions of notifications.

### **Expected architecture**

Order / Payment / User Services

Kafka – Notification Events

Notification Service – Spring Boot

Email Worker

SMS Worker

Push Worker

External Providers

### **Expected answer**

1. Business services publish notification events.
2. Kafka receives the events.
3. Notification Service consumes events.
4. Based on notification type, it routes them to email, SMS or push workers.
5. Retry failed notifications.
6. Move permanently failed messages to a dead-letter topic.
7. Track delivery status.
8. Use templates and user preferences.

### **Follow-up questions**

- Why use Kafka instead of synchronous REST calls?
- How do you avoid duplicate notifications?
- What happens when the SMS provider is unavailable?
- How do you handle millions of messages?
- How would you prioritize OTP messages over marketing notifications?

**Lead-level expectation:** Understands asynchronous processing, consumer groups, retries, idempotency, backpressure and prioritization.

## **Q6. Design an Online Banking Customer Account Aggregation API**

Medium–Advanced | Particularly relevant to enterprise banking

**Interview question:**

A customer logs into internet banking and wants to see information from multiple backend systems:

- Customer profile.
- Savings accounts.
- Loan accounts.
- Transaction history.
- Credit card information.

Design a single API that aggregates this information.

### **Expected architecture**

Internet Banking / Mobile App

API Gateway

Customer Aggregation Service – Spring Boot

Customer Service

Account Service

Loan Service

Transaction Service

Aggregated Customer Response

### **Expected answer**

Use the Backend for Frontend (BFF) or Aggregation pattern.

The aggregation service calls downstream services, combines their responses and returns a unified response.

Example:

```
{
  "customerId": 101,
  "customerName": "Arun",
  "accounts": [
    {
      "accountNumber": "XXXX1001",
      "balance": 50000
    }
  ],
  "loans": [
    {
      "loanType": "Personal",
      "outstanding": 200000
    }
  ]
}
```

Use `CompletableFuture` or another suitable concurrency mechanism to invoke independent services in parallel.

### **Follow-up questions**

1. What happens if the loan service is unavailable?
2. Should the entire API fail if one downstream service fails?
3. How do you manage downstream timeouts?
4. How do you avoid thread pool exhaustion?
5. Would you use virtual threads?
6. How would you protect sensitive customer information?

**Strong answer:**

- Parallel calls for independent downstream systems.
- Individual timeouts.
- Circuit breakers.
- Controlled fallback or partial response.
- Distributed tracing.
- Authentication and authorization.
- Appropriate data masking.

**Red flag:** Calls all services sequentially without considering latency, timeout or failure handling.

## **Q7. Design an Inventory Management System**

Medium–Advanced | Concurrency and database

**Interview question:**

Design an inventory system where multiple customers can purchase the same product simultaneously.

Requirements:

- Maintain product stock.
- Reserve stock when an order is placed.
- Prevent overselling.
- Release stock when payment fails.
- Support concurrent orders.

### **Expected architecture**

Customer / E-commerce Application

Order Service

Inventory Service

Database – Stock / Reservations

Kafka – Stock Events

### **Expected answer**

One simple approach is to use an atomic conditional database update:

```
UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = 101
  AND available_quantity >= 1;
```

Check the affected row count.

- One row updated: stock successfully reserved.
- Zero rows updated: insufficient stock.

For real order processing, use a reservation record with an expiration time and a clearly defined state transition.

Example:

```
AVAILABLE
    |
    v
RESERVED
    |
    +---- Payment SUCCESS ---> CONFIRMED
    |
    +---- Payment FAILURE ---> RELEASED
```

### **Follow-up questions**

- Why is a simple Java synchronized block insufficient across multiple pods?
- How does optimistic locking help?
- How do you handle simultaneous purchases?
- How do you release expired reservations?
- Would you use Kafka for inventory updates?

**Lead-level expectation:** Understands atomic SQL updates, transactions, locking, distributed concurrency and reservation workflows.

## **Q8. Design a File Upload and Download Service**

Medium | AWS and cloud architecture

**Interview question:**

Design a service where users can upload and download large files.

Requirements:

- Upload files up to several GB.
- Support concurrent users.
- Store files securely.
- Provide download access.
- Support metadata search.

### **Expected architecture**

Client Application

Spring Boot File Service

S3 Object Storage

Metadata Database

CloudFront / Secure Download

### **Expected answer**

Use Amazon S3 for object storage instead of storing large files directly in a relational database.

Typical flow:

1. Client requests upload authorization.
2. Backend validates permissions.
3. Backend generates a pre-signed S3 URL.
4. Client uploads directly to S3.
5. Backend stores file metadata in MySQL or Oracle.
6. Downloads are served using authorized access or pre-signed URLs.

### **Follow-up questions**

- Why not store files as BLOBs in MySQL?
- What are pre-signed URLs?
- How do you upload large files?
- How do you prevent unauthorized downloads?
- How do you scan files for malware?
- How would you handle failed uploads?

**Lead-level expectation:** Understands S3, multipart uploads, secure access, metadata separation, file lifecycle and scalability.

## **Q9. Design a Logging and Monitoring Platform**

Medium–Advanced | Production support

**Interview question:**

Your organization has 50 microservices deployed in AWS EKS. Design centralized logging and monitoring.

### **Expected architecture**

50 Spring Boot Microservices – EKS

Fluent Bit – Log Collection

Elasticsearch / OpenSearch

Kibana / Dashboards

Metrics – Datadog

Traces – APM

### **Expected answer**

- Applications should produce structured logs.
- Fluent Bit collects logs from Kubernetes pods.
- Logs are sent to a centralized log platform.
- Dashboards support searching and troubleshooting.
- Datadog or Prometheus can collect metrics.
- Distributed tracing helps follow requests across microservices.
- Alerts notify teams when thresholds are exceeded.

### **Follow-up questions**

1. How do you correlate logs across multiple services?
2. What is a correlation ID?
3. Difference between logs, metrics and traces?
4. How do you prevent sensitive information from appearing in logs?
5. How would you investigate a sudden API latency increase?

**Lead-level expectation:** Understands observability, structured logging, correlation IDs, distributed tracing and production troubleshooting.

## **Q10. Design an API Rate Limiting System**

Advanced | Lead-level

**Interview question:**

Your public REST API is being accessed by millions of users. Limit each customer to 100 requests per minute.

How would you design this system?

### **Expected architecture**

Client Applications

API Gateway

Rate Limiting Component

Redis – Shared Counters / Tokens

Spring Boot Microservices

### **Expected answer**

Implement rate limiting using:

- Token bucket.
- Sliding window.
- Fixed window.
- Redis for distributed rate-limit state.

For each request:

1. Identify the customer.
2. Retrieve the rate-limit state.
3. Check available tokens or request count.
4. Allow or reject the request.
5. Update state atomically.
6. Return HTTP 429 when the limit is exceeded.

### **Follow-up questions**

- Why not use an in-memory HashMap?
- How do you enforce limits across multiple Kubernetes pods?
- What happens if Redis becomes unavailable?
- How do you apply different limits for different customer types?
- How do you avoid race conditions in Redis counters?

**Lead-level expectation:** Understands distributed state, atomic operations, Redis, API Gateway and failure policies.

# **4. Advanced system design questions for experienced Lead Developers**

These are useful when a candidate performs well in the first few questions.

## **Q11. Design a Payment Processing System**

Advanced | Financial services

**Interview question:**

Design a payment service that integrates with multiple payment gateways.

Requirements:

- Initiate payments.
- Support multiple payment providers.
- Handle successful and failed payments.
- Prevent duplicate payments.
- Support retries.
- Maintain payment history.
- Handle gateway timeouts.

### **Expected architecture**

Client Application

API Gateway

Payment Service – Spring Boot

Gateway A

Gateway B

Payment Database

Kafka – Payment Events

### **Expected answer**

1. Client initiates payment.
2. Payment Service creates a unique payment ID.
3. Check idempotency key.
4. Select the appropriate payment gateway.
5. Call the gateway with a timeout.
6. Update payment status.
7. Publish payment events.
8. Notify downstream services.

Possible payment statuses:

```
INITIATED
    |
    v
PROCESSING
    |
    +----> SUCCESS
    |
    +----> FAILED
    |
    +----> UNKNOWN / PENDING
```

The UNKNOWN state is important: a timeout does not necessarily mean the payment failed. The gateway may have processed the payment but its response was lost.

### **Follow-up questions**

- What if the payment gateway succeeds but your application times out?
- How do you avoid charging the customer twice?
- How do you reconcile payment status?
- How do you design retries?
- How do you handle a gateway outage?

**Lead-level expectation:** Understands idempotency, payment state machines, reconciliation, timeouts, retries and distributed consistency.

## **Q12. Design a High-Availability REST API Platform**

Advanced | AWS / Kubernetes

**Interview question:**

Your Spring Boot application currently runs on one EC2 instance. The business wants 99.99% availability and the application must handle sudden traffic spikes.

How would you redesign it?

### **Expected answer**

Move towards a highly available architecture:

- Multiple application instances.
- Application Load Balancer.
- Multiple Availability Zones.
- AWS EKS or another suitable container orchestration platform.
- Horizontal Pod Autoscaling.
- Readiness and liveness probes.
- Database backups and appropriate replication.
- Centralized monitoring.
- Graceful shutdown.
- Disaster recovery strategy.

### **Follow-up questions**

1. What happens if one EKS worker node fails?
2. How does Kubernetes restart failed pods?
3. What is the difference between readiness and liveness probes?
4. How does Horizontal Pod Autoscaler work?
5. How do you prevent a database from becoming the bottleneck?
6. What does 99.99% availability mean in terms of downtime?

Expected: Approximately 52.6 minutes of downtime per year, assuming the standard 365-day year.

# **5. Most important follow-up questions to expose weak system design knowledge**

Use these questions after a candidate draws an architecture.

| Question                                              | What you are testing   |
| ----------------------------------------------------- | ---------------------- |
| Why did you select microservices instead of monolith? | Architecture decisions |
| Why did you select MySQL instead of MongoDB?          | Database selection     |
| Why use Kafka instead of REST?                        | Communication patterns |
| What happens when one service goes down?              | Fault tolerance        |
| How do you prevent duplicate processing?              | Idempotency            |
| How do you handle concurrent requests?                | Concurrency            |
| How do you secure APIs?                               | Security               |
| How do you troubleshoot slow APIs?                    | Production experience  |
| How do you deploy without downtime?                   | Deployment strategy    |
| How do you handle database failures?                  | Reliability            |
| How do you manage distributed transactions?           | Saga / consistency     |
| How do you scale when traffic increases 10 times?     | Scalability            |

# **6. How to identify genuine hands-on system design experience**

This is particularly important when interviewing candidates with 7+ years of experience.

| Weak answer                                   | Strong Lead Developer answer                                      |
| --------------------------------------------- | ----------------------------------------------------------------- |
| We used microservices because it is scalable. | Explains service boundaries, ownership and trade-offs.            |
| We used Kafka for communication.              | Explains partitions, consumer groups, offsets and retry handling. |
| We used Redis for performance.                | Explains cache-aside, TTL and invalidation.                       |
| We used Kubernetes.                           | Explains deployments, probes, autoscaling and pod failures.       |
| We used @Transactional.                       | Explains transaction boundaries, rollback and isolation.          |
| We used CompletableFuture.                    | Explains parallel execution, timeouts and exception handling.     |
| We have high availability.                    | Explains failure scenarios and recovery mechanisms.               |

**One important technique:** After every architecture answer, ask:

"Can you explain one real production issue you faced with this architecture and how you resolved it?"

This question often reveals whether the candidate actually implemented the system or simply knows the architecture terminology.

# **7. Interchangeable system design question sets for all four candidates**

Use these combinations to maintain a consistent interview difficulty.

**Candidate 1 – General Java Backend Architecture**

Intermediate

1. Q1 – Employee Management System.
2. Q2 – E-commerce Microservices.
3. Q4 – URL Shortener.
4. Q9 – Logging and Monitoring.

Evaluate layered architecture, microservices, databases and caching.

**Candidate 2 – Concurrency and Transaction Management**

Intermediate–Advanced

1. Q3 – Banking Fund Transfer.
2. Q7 – Inventory Management.
3. Q10 – Distributed Rate Limiter.
4. Q11 – Payment Processing.

Evaluate transactions, concurrency, idempotency and distributed systems.

**Candidate 3 – Spring Boot and Microservices**

Intermediate–Advanced

1. Q2 – E-commerce Microservices.
2. Q5 – Notification Service.
3. Q6 – Customer Aggregation API.
4. Q9 – Logging and Monitoring.

Evaluate Spring Boot architecture, REST, Kafka and production support.

**Candidate 4 – Cloud and Lead-Level Architecture**

Advanced

1. Q6 – Customer Aggregation API.
2. Q8 – File Upload Service.
3. Q10 – Distributed Rate Limiter.
4. Q12 – High-Availability REST Platform.

Evaluate AWS, Kubernetes, scalability, failure handling and architecture ownership.

These are interchangeable sets, not assumptions about individual candidates' abilities. You can choose any scenario based on their resume.

# **8. My recommended 30-minute system design interview**

You don't need to ask all 12 questions. Select one primary design scenario and use follow-up questions to test depth.

| Duration      | Activity                                        |
| ------------- | ----------------------------------------------- |
| 0–3 minutes   | Understand requirements and clarify assumptions |
| 3–8 minutes   | Draw high-level architecture                    |
| 8–13 minutes  | Explain APIs, database and data model           |
| 13–18 minutes | Explain Kafka, communication and transactions   |
| 18–23 minutes | Discuss scalability and failure handling        |
| 23–27 minutes | Security, AWS deployment and monitoring         |
| 27–30 minutes | Trade-offs and production experience            |

## **9. System design evaluation scorecard**

Use this common scorecard for all four candidates.

**Lead Java Developer – System Design Evaluation**

Maximum 100 marks

**Requirement analysis and clarification**

0 / 10

**High-level architecture and service boundaries**

0 / 20

**REST API and database design**

0 / 15

**Microservices and Kafka**

0 / 15

**Scalability and performance**

0 / 15

**Fault tolerance and security**

0 / 10

**AWS / Kubernetes / deployment**

0 / 5

**Trade-offs, ownership and communication**

0 / 10

**Total**

# **0/100**



Insufficient for Lead level

\
**Interviewer feedback**



&#x20;Copy evaluationReset for next candidate

# **10. My top 5 must-ask system design questions**

If I were conducting your four Lead Java Developer interviews, these would be my preferred questions:

| Priority | System design question           | Skills evaluated                      |
| -------- | -------------------------------- | ------------------------------------- |
| 1        | Banking Fund Transfer System     | Java, SQL, transactions, concurrency  |
| 2        | E-commerce Microservices         | Spring Boot, Kafka, microservices     |
| 3        | Customer Account Aggregation API | REST, CompletableFuture, resilience   |
| 4        | Notification Service             | Kafka, asynchronous processing        |
| 5        | Inventory Management System      | SQL, locking, distributed consistency |

**My strongest recommendation:** Ask every candidate to design the same banking fund transfer system for 10–12 minutes, and then give each candidate one different secondary scenario.

Why? It gives you a common baseline for comparing architectural maturity, while the second scenario tests broader knowledge.

For a Lead Java Developer with 7+ years of experience, the deciding factor should be whether they can explain the entire lifecycle: requirements → architecture → API → database → Java implementation → concurrency → failure handling → deployment → monitoring.

A candidate who can draw a microservices diagram but cannot explain what happens when two simultaneous transactions update the same account is not demonstrating sufficient lead-level engineering depth.
