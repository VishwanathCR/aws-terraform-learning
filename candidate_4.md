# **Lead Java Developer – Candidate 4: 30-Minute Technical Interview Kit**

**Candidate:** Sarath Jeevan\
**Experience:** 7+ Years\
**Current Company:** Capgemini\
**Current Designation:** Senior Consultant\
**Current Project:** Fidelity Investments – Devmates (Agentic AI platform)\
**Previous Companies:** Avekshaa Technologies, TCS\
**Interview Level:** Level 1 – Technical Screening\
**Target Role:** Lead Java Developer

## **1. Candidate assessment before the interview**

My initial assessment is that this candidate has relevant enterprise application development experience, particularly with Java, Spring Boot, REST APIs, AWS EKS, Kubernetes and CI/CD.

However, there are some areas you should investigate carefully.

| Area                           | Initial assessment                   |
| ------------------------------ | ------------------------------------ |
| Core Java                      | Needs verification                   |
| Java 8 / Java 21               | Not demonstrated in resume           |
| Multithreading                 | No explicit experience               |
| Virtual threads                | Not mentioned                        |
| Spring Boot                    | Relevant project experience          |
| Microservices                  | Relevant project experience          |
| SQL / Oracle / MySQL           | Relevant experience                  |
| AWS / EKS / Kubernetes         | Good practical exposure claimed      |
| Kafka                          | Not mentioned                        |
| Angular / TypeScript / Node.js | Stronger evidence in current project |
| Agentic AI                     | Recent hands-on exposure claimed     |
| System design                  | Not demonstrated                     |
| Technical leadership           | Needs verification                   |



Important interview focus



The biggest concern is whether he is genuinely a strong Java backend developer or has gradually moved towards TypeScript, Node.js, Angular and DevOps activities.

For a Lead Java Developer position, don't evaluate him only on whether he knows definitions. Ask him to explain actual implementation decisions, production problems, debugging approaches and trade-offs.

# **2. Complete 30-minute interview schedule**

# **30-minute interview plan**

**Project deep dive**

00–04 min

Verify real ownership and current Java experience

**Core Java + Java 8 + Java 21**

04–09 min

Language fundamentals and modern Java

**Multithreading + Virtual Threads**

09–14 min

Concurrency and practical problem solving

**Spring + Spring Boot + Microservices**

14–19 min

Backend implementation and production knowledge

**SQL + Kafka**

19–22 min

Database and asynchronous communication

**AWS + Kubernetes**

22–25 min

Deployment and troubleshooting

**System Design + Leadership**

25–30 min

Architecture, scalability and ownership

# **3. Interview questions with expected answers**

## **Round 1: Project deep dive (4 minutes)**

This is particularly important for this candidate.

### **Q1. Explain your current Devmates project architecture. What exactly is your contribution?**

**Expected answer:**

A good candidate should explain:

- What problem Devmates solves.
- How the frontend, backend and CLI communicate.
- How plugins, skills and agents are registered and installed.
- How marketplace integration works.
- How Java Spring Boot services interact with Oracle and stored procedures.
- How the application is deployed into AWS EKS.
- His individual contribution versus the team's contribution.

**Follow-up questions:**

1. Is your current backend primarily Java Spring Boot or Node.js?
2. Which Java services have you personally developed?
3. Can you explain one REST API you designed from scratch?
4. How do you handle authentication and authorization?
5. What was the most difficult production issue you personally resolved?



Strong answer

&#x20;He should explain a real end-to-end flow, including API contracts, database interaction, exception handling, testing and deployment.





Red flag

&#x20;He talks only about Angular components, CLI commands, marketplace configuration and deployment without explaining backend implementation.



### **Q2. You mentioned MyBatis XML and Oracle stored procedures. Why did you use MyBatis instead of Spring Data JPA?**

**Expected answer:**

MyBatis gives developers more control over SQL queries and mapping.

Spring Data JPA provides ORM capabilities and reduces boilerplate for common database operations.

MyBatis is useful when:

- Complex SQL queries are required.
- Existing stored procedures need integration.
- Developers need fine-grained SQL control.
- Performance-sensitive queries require explicit SQL.

**Follow-up:** How do you manage database transactions when multiple queries or stored procedures are involved?

Expected: Spring `@Transactional`, transaction boundaries, rollback behavior and appropriate exception propagation.

## **Round 2: Core Java, Java 8 and Java 21 (5 minutes)**

### **Q3. What is the difference between HashMap and ConcurrentHashMap?**

**Expected answer:**

| HashMap                                  | ConcurrentHashMap                    |
| ---------------------------------------- | ------------------------------------ |
| Not thread-safe                          | Thread-safe                          |
| Allows one null key                      | Does not allow null keys             |
| Concurrent modification can cause issues | Supports concurrent access           |
| Suitable for single-threaded usage       | Suitable for concurrent applications |

ConcurrentHashMap uses fine-grained synchronization and CAS-based operations in modern Java implementations.

**Practical follow-up:**

Suppose multiple threads update a shared counter stored in a HashMap. What problems can occur?

Expected:

- Race conditions.
- Lost updates.
- Inconsistent values.

A good candidate should suggest ConcurrentHashMap with atomic operations such as `compute()` or `merge()` where appropriate.

### **Q4. Explain Java 8 features you have actually used in your projects.**

**Expected answer:**

Important Java 8 features:

1. Lambda expressions.
2. Stream API.
3. Functional interfaces.
4. Optional.
5. Method references.
6. Default and static methods in interfaces.
7. CompletableFuture.

**Practical coding question:**

Given a list of employees, find employees whose salary is greater than ₹50,000 and sort them by salary.

```
List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() > 50000)
    .sorted(Comparator.comparing(Employee::getSalary))
    .toList();
```

Note: `Stream.toList()` was introduced in Java 16. For Java 8 compatibility, use:

```
.collect(Collectors.toList());
```

**Follow-up:** What is the difference between `map()` and `flatMap()`?

Expected:

- `map()` transforms each element into another element.
- `flatMap()` transforms each element into a stream and flattens the resulting streams.

### **Q5. What important features were introduced in Java 17 and Java 21?**

**Expected answer:**

| Java version | Important features                                                                                             |
| ------------ | -------------------------------------------------------------------------------------------------------------- |
| Java 17      | Sealed classes, pattern matching for instanceof, records (finalized), text blocks                              |
| Java 21      | Virtual threads, record patterns, pattern matching for switch, sequenced collections, string templates preview |

**Important clarification:** String templates were a preview feature in Java 21, not a finalized feature.

Ask him to explain records:

```
public record Employee(Long id, String name) {}
```

Records are useful for immutable data carriers such as DTOs.

**Follow-up:** What is the difference between a record and a normal Java class?

Expected: Records automatically provide accessors, constructors, `equals()`, `hashCode()` and `toString()`, with final component fields.

Evaluation: Don't expect him to memorize every Java 21 feature. Check whether he understands features and can explain where they are useful.

## **Round 3: Multithreading and Virtual Threads (5 minutes)**

This is an important area because the resume does not demonstrate concurrency experience.

### **Q6. What is the difference between Runnable and Callable?**

**Expected answer:**

| Runnable                          | Callable                          |
| --------------------------------- | --------------------------------- |
| Does not return a result          | Returns a result                  |
| Cannot declare checked exceptions | Can throw checked exceptions      |
| Uses `run()`                      | Uses `call()`                     |
| Can execute using ExecutorService | Can execute using ExecutorService |

Example:

```
ExecutorService executor =
    Executors.newFixedThreadPool(5);

Future<Integer> future =
    executor.submit(() -> 10 + 20);

System.out.println(future.get());

executor.shutdown();
```

Expected output: `30`.

### **Q7. What is the difference between synchronized and ReentrantLock?**

**Expected answer:**

- `synchronized` provides intrinsic locking.
- `ReentrantLock` provides explicit locking.
- ReentrantLock supports `tryLock()`.
- It supports interruptible lock acquisition.
- It provides optional fairness policies.
- Both support reentrant locking.

**Follow-up:** What happens if a thread acquires a lock but never releases it?

Expected: Other threads waiting for that lock may remain blocked. Use `finally` to release explicit locks.

### **Q8. What are virtual threads in Java 21? How are they different from platform threads?**

**Expected answer:**

Virtual threads are lightweight threads managed by the JVM rather than being directly mapped one-to-one to operating system threads.

They are useful for applications handling many concurrent, mostly blocking operations such as REST API calls and database or network I/O.

Example:

```
try (var executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {
        executor.submit(() -> {
            // Perform blocking I/O operation
            return "Completed";
        });
    }
}
```

| Platform threads               | Virtual threads                      |
| ------------------------------ | ------------------------------------ |
| Relatively expensive           | Lightweight                          |
| Limited by OS resources        | Can support very high concurrency    |
| Suitable for general workloads | Particularly useful for blocking I/O |
| Managed by OS/JVM              | Scheduled by JVM                     |

**Important follow-up questions:**

1. Do virtual threads make CPU-intensive operations faster?

   No. They improve scalability for high-concurrency workloads, particularly blocking I/O. They do not increase CPU processing capacity.
2. Can we use virtual threads with Spring Boot?

   Yes. Modern Spring Boot versions support virtual threads when running on Java 21+, with appropriate configuration and compatible libraries.
3. Should we replace every thread pool with virtual threads?

   No. Resource limits such as database connection pools still matter. Virtual threads do not eliminate the need for concurrency control and resource management.



Strong candidate indicator

&#x20;He should be able to explain a real scenario where virtual threads could improve throughput and why database connection pooling still matters.



## **Round 4: Spring, Spring Boot and Microservices (5 minutes)**

### **Q9. Explain the Spring Bean lifecycle.**

**Expected answer:**

1. Spring scans and identifies bean definitions.
2. Bean instantiation.
3. Dependency injection.
4. Bean initialization callbacks.
5. Bean becomes ready for use.
6. Destruction callbacks when the application context closes.

Important lifecycle methods:

- `@PostConstruct`
- `InitializingBean.afterPropertiesSet()`
- Custom `initMethod`
- `@PreDestroy`

**Follow-up:** What happens if two beans of the same type exist?

Expected: Use `@Qualifier` or `@Primary` to resolve ambiguity.

### **Q10. How does Spring Boot auto-configuration work?**

**Expected answer:**

Spring Boot automatically configures application components based on:

- Classpath dependencies.
- Existing beans.
- Application properties.
- Conditional configuration annotations.

For example, when Spring Boot detects the required web dependencies, it can configure the web application infrastructure automatically.

Important annotations:

- `@SpringBootApplication`
- `@EnableAutoConfiguration`
- `@ConditionalOnClass`
- `@ConditionalOnMissingBean`

### **Q11. How do you handle exceptions globally in Spring Boot REST APIs?**

**Expected answer:**

Use `@RestControllerAdvice` and `@ExceptionHandler`.

Example:

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            ResourceNotFoundException ex) {

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }
}
```

**Follow-up questions:**

- How do you validate request payloads?
- How do you handle transaction rollback?
- How do you prevent duplicate API requests?
- How do you secure REST APIs using Spring Security?

Look for practical understanding of `@Valid`, `@Transactional`, idempotency keys, JWT and security filters.

## **Round 5: SQL and Kafka (3 minutes)**

### **Q12. Write an SQL query to find the second-highest salary from an employee table.**

**Expected answer:**

```
SELECT MAX(salary)
FROM employee
WHERE salary < (
    SELECT MAX(salary)
    FROM employee
);
```

Alternative using DENSE_RANK:

```
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS rnk
    FROM employee
) e
WHERE rnk = 2;
```

**Follow-up questions:**

- Difference between INNER JOIN and LEFT JOIN?
- What is an index?
- When can an index negatively affect performance?
- How do you troubleshoot a slow SQL query?

Expected: Explain execution plans, indexing, table scans, joins, cardinality and query optimization.

### **Q13. What is Kafka, and how does it work in a microservices architecture?**

**Expected answer:**

Kafka is a distributed event streaming platform.

Important concepts:

- Producer: Publishes messages.
- Consumer: Reads messages.
- Topic: Logical message category.
- Partition: Allows parallelism and scalability.
- Offset: Tracks consumer position.
- Consumer group: Distributes partition consumption across consumers.

**Practical scenario:**

An order service publishes an OrderCreated event. The payment service consumes it and processes payment.

**Follow-up questions:**

1. What happens if a consumer fails while processing a message?
2. How do you prevent duplicate processing?
3. What is the difference between at-most-once and at-least-once delivery?
4. How do you handle failed messages?

Expected: Idempotent consumers, offset management, retry policies, dead-letter topics and appropriate delivery semantics.



Resume gap

&#x20;Kafka is not mentioned in his profile. Ask whether he has actual production experience or only theoretical knowledge.



## **Round 6: AWS, EKS and Kubernetes (3 minutes)**

### **Q14. Explain how you deploy a Spring Boot application into AWS EKS.**

**Expected answer:**

A typical deployment flow:

1. Developer commits code to Git.
2. Jenkins triggers the CI/CD pipeline.
3. Maven/Gradle builds the application.
4. Unit tests and other quality checks execute.
5. Docker image is created.
6. Image is pushed to Amazon ECR.
7. Kubernetes deployment is updated.
8. EKS schedules application pods.
9. Service and ingress expose the application.
10. Monitoring tools track application health.

**Expected deployment architecture**

Developer / Git Repository

Jenkins CI/CD Pipeline

Docker Image → Amazon ECR

**AWS EKS Cluster**

Pod 1

Pod 2

Kubernetes Service / Ingress

Monitoring – Datadog / Logs

**Follow-up questions:**

1. What is the difference between Deployment and StatefulSet?
2. What happens when a Kubernetes pod crashes?
3. What are liveness and readiness probes?
4. How do you troubleshoot CrashLoopBackOff?
5. How do you manage secrets and environment-specific configurations?

Expected: Kubernetes controllers, restart policies, pod logs, `kubectl describe`, health probes, ConfigMaps, Secrets and appropriate IAM/security practices.

# **4. System Design and Lead-level assessment (5 minutes)**

This is the most important section to determine whether he is suitable for a Lead Java Developer position.

### **Q15. Design a scalable customer transaction REST API for a banking application.**

**Scenario:**

You need to develop a REST API that allows customers to transfer money between accounts.

Ask the candidate to explain the architecture, database design, transaction management, error handling and scalability.

**WHAT A GOOD ANSWER SHOULD COVER**

Client / Mobile Application

API Gateway + Authentication

Spring Boot Transaction Service

Account Service

Transaction Service

Oracle / MySQL Database

Kafka – Transaction Events / Notifications

**Expected discussion points:**

1. REST API design and validation.
2. Authentication and authorization.
3. Database transaction management.
4. ACID properties.
5. Concurrent requests and account balance consistency.
6. Idempotency to prevent duplicate transfers.
7. Proper exception handling and audit logging.
8. Kafka for asynchronous notifications.
9. Monitoring and distributed tracing.
10. Horizontal scaling using Kubernetes.

**Critical follow-up questions:**

- Two requests arrive simultaneously to debit the same account. How do you prevent an incorrect balance?
- What happens if money is debited but the credit operation fails?
- How do you prevent a customer from submitting the same transfer twice?
- Would you use synchronous REST calls or Kafka? Why?
- How would you handle a database outage?

**Strong candidate answer should mention:**

- Database transactions and appropriate isolation.
- Optimistic or pessimistic locking where appropriate.
- Idempotency keys.
- Atomicity of the debit and credit operations.
- Saga or other distributed transaction strategies if services have separate databases.
- Retry mechanisms with care around duplicate processing.
- Reconciliation and audit mechanisms.

Do not insist on one specific architecture. Evaluate whether the candidate understands the trade-offs.

### **Q16. As a Lead Developer, how would you handle a production issue where an API response time suddenly increases from 200 ms to 5 seconds?**

**Expected answer:**

A good candidate should explain a structured troubleshooting process:

1. Check application metrics and logs.
2. Identify whether the issue affects all APIs or a specific endpoint.
3. Check database query execution time.
4. Analyze thread pool and connection pool utilization.
5. Check downstream service latency.
6. Review recent deployments or configuration changes.
7. Use Datadog/AppDynamics/Dynatrace distributed tracing.
8. Identify root cause and implement corrective action.
9. Monitor after deployment.

**Leadership follow-up:** How would you communicate this issue to stakeholders and coordinate with the team?

Expected: Impact assessment, clear updates, ownership, mitigation, root-cause analysis and preventive action.

# **5. Candidate-specific cross-verification questions**

These are particularly useful because his resume contains several claims that need validation.

| Resume claim         | Ask this question                                  | What you want to verify      |
| -------------------- | -------------------------------------------------- | ---------------------------- |
| Agentic AI platform  | Explain how your CLI installs and manages plugins. | Actual development ownership |
| Java Spring Boot     | Describe a backend API you developed recently.     | Hands-on Java                |
| MyBatis              | Explain one complex SQL mapping you implemented.   | Database integration         |
| AWS EKS              | Explain how you debug a failed pod deployment.     | Practical Kubernetes         |
| Jenkins              | Explain your CI/CD pipeline stages.                | Pipeline ownership           |
| Angular / TypeScript | What did you personally implement in Devmates?     | Current technical focus      |
| Spring Security      | Explain JWT authentication flow.                   | Security implementation      |
| 7+ years experience  | Which Java versions have you used in production?   | Actual experience            |

**One particularly important question:**

"Your current Capgemini project appears to involve considerable TypeScript, Node.js and Angular development. If we assign you a complex Java Spring Boot microservices development task tomorrow, how comfortable are you in independently designing, coding, debugging, testing and deploying it?"

Ask him to substantiate the answer with an actual example.

# **6. Interview evaluation scorecard**

Use this scorecard immediately after the interview.

**Candidate assessment**

100 marks

**Core Java, Java 8 and Java 21**

0 / 15

**Multithreading and Virtual Threads**

0 / 15

**Spring Boot and Microservices**

0 / 20

**SQL and Kafka**

0 / 10

**AWS, EKS and CI/CD**

0 / 10

**System Design and Architecture**

0 / 20

**Communication, Ownership and Leadership**

0 / 10

**Total score**

# **0/100**

Not recommended

Insufficient evidence for the expected Lead Java Developer level.

**Interview observations**

&#x20;Copy evaluation

### **Suggested decision criteria**

| Score    | Recommendation            |
| -------- | ------------------------- |
| 85–100   | Strongly recommend        |
| 75–84    | Recommend for next round  |
| 60–74    | Borderline; evaluate gaps |
| Below 60 | Not recommended           |

These are suggested screening thresholds, not universal hiring standards. For this Lead role, I would pay particular attention to Spring Boot, Java concurrency and system design rather than allowing AWS or AI experience to compensate for weak Java fundamentals.

# **7. My final recommendation for interviewing this candidate**

I would not spend too much time asking basic definitions. With approximately seven years of experience, he should be able to explain real enterprise implementation scenarios.

**My top five must-ask questions if time becomes limited:**

1. Explain one complex Java Spring Boot REST API you personally developed, from controller to database.
2. Explain HashMap vs ConcurrentHashMap and how you handle concurrent updates.
3. Explain Java 21 virtual threads and where you would use them in a Spring Boot application.
4. Explain how you troubleshoot a slow API in a production microservices application.
5. Design a banking transaction service handling concurrent requests without incorrect account balances.

**My assessment priorities:**

- Can he independently write and debug Java code?
- Does he understand concurrency beyond theoretical definitions?
- Can he design and implement production-grade Spring Boot microservices?
- Does he understand database consistency and transaction management?
- Can he take architectural decisions and guide other developers?

**Final point:** His resume demonstrates exposure to multiple technologies, but exposure is not the same as engineering ownership. For a Lead Java Developer position, I would make independent backend development, concurrency and system design the deciding factors.

You can use this interview kit directly during the 30-minute interview, with the expected answers serving as your evaluation reference.
