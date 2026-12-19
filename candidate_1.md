# **Lead Java Developer – Candidate 1: 30-Minute Technical Interview Kit**

Based on the candidate's two-page resume, I recommend conducting a **scenario-based technical interview rather than a theoretical Java interview**.

The candidate claims 8+ years of experience and currently works as a Senior Java Developer / Application Delivery Associate at DXC Technology (December 2021–Present).

The resume highlights:

- Java, Spring Boot, Spring MVC and Microservices.
- REST APIs, Spring Data JPA and Hibernate.
- Docker and Kubernetes.
- Elasticsearch and ELK stack.
- Jenkins, CI/CD and Git.
- SQL, MySQL, SQL Server and Oracle.
- JUnit, Mockito and code reviews.
- Batch processing and enterprise workflow applications.
- Partner Compensation Calculation Engine (PACE).
- AWS is listed under technical skills.

**My interview strategy:** Validate whether the candidate has genuinely designed, developed, debugged and deployed enterprise Java applications, or has primarily worked on maintenance and implementation tasks.

One important point: the resume mentions Java and Spring Boot extensively, but does not establish the depth of hands-on experience with Java 21, virtual threads, Kafka or AWS. These should be treated as validation areas, not assumed strengths.

## **1. Interview schedule – 30 minutes**

# **30-minute interview plan**

**0–3 min**

**Project ownership and experience**

Validate actual responsibilities and architecture.

**3–8 min**

**Core Java + Java 8**

Collections, streams, Optional and coding logic.

**8–13 min**

**Java 21 + concurrency**

Virtual threads, ExecutorService and thread safety.

**13–19 min**

**Spring + Spring Boot + Microservices**

Dependency injection, transactions and REST.

**19–22 min**

**SQL + Kafka**

Query optimization and messaging reliability.

**22–25 min**

**AWS + deployment**

Cloud architecture and production deployment.

**25–29 min**

**System design**

Design a scalable enterprise application.

**29–30 min**

**Candidate questions and evaluation**

Summarize your assessment.

**Interviewer tip:** Do not spend five minutes explaining concepts. Ask the question, listen to the answer, and use the follow-up probe to establish whether the candidate has actually implemented it.

## **2. Questions and expected answers**

### **Section A – Project ownership and real-world experience (0–3 minutes)**



High priority

**Question 1: Explain your current project and your individual contribution.**



**Ask the candidate:**

"You mentioned developing microservices and a Partner Compensation Calculation Engine. Explain the architecture of your current project. What exactly did you develop, which technologies did you use, and what challenges did you personally solve?"

**What a strong answer should contain:**

- Business problem and application architecture.
- Number and responsibilities of microservices.
- Java and Spring Boot implementation.
- Database design and interactions.
- REST API communication.
- Batch processing and business calculations.
- Deployment using Docker/Kubernetes.
- Logging, monitoring and production troubleshooting.

**Follow-up questions:**

1. Did you design the APIs or only implement existing designs?
2. How did you handle failures in a batch process?
3. What was the most difficult production issue you resolved?
4. What was your individual contribution versus your team's contribution?

**Strong signal:** Gives specific examples, explains technical decisions and can describe actual production problems.

**Red flag:** Only explains the project using generic terminology without being able to explain code-level implementation.

### **Section B – Core Java and Java 8 (3–8 minutes)**

**Question 2: How does HashMap work internally in Java?**

**Expected answer:**

HashMap stores data in key-value pairs using an array of buckets.

1. It calculates the hash code of the key.
2. It determines the bucket index.
3. It stores the entry in that bucket.
4. If multiple keys map to the same bucket, a collision occurs.
5. Java handles collisions using a linked list, which can become a balanced tree under suitable conditions.

Important points:

- Default initial capacity is 16.
- Default load factor is 0.75.
- HashMap is not thread-safe.
- It allows one null key and multiple null values.
- Good `equals()` and `hashCode()` implementations are essential.

**Follow-up:** What happens if two different objects have the same hash code?

Expected: They can still be stored as separate keys if their `equals()` method returns false.

**Question 3: Explain Java 8 Stream API. What is the difference between map() and flatMap()?**

**Expected answer:**

- `map()` transforms each element into another element.
- `flatMap()` transforms each element into a stream and flattens the resulting streams into one stream.
- Streams support operations such as filter, map, sorted, collect and reduce.
- Intermediate operations are generally lazy.
- Terminal operations trigger execution.

Practical example:

```
List<List<String>> names = List.of(
    List.of("John", "David"),
    List.of("Alex", "Peter")
);

List<String> result = names.stream()
    .flatMap(List::stream)
    .toList();
```

Expected output:

```
[John, David, Alex, Peter]
```

**Follow-up:** Can we reuse a Java Stream after calling a terminal operation?

Expected: No. A stream cannot be reused after a terminal operation.

**Question 4: What is the difference between Optional, orElse() and orElseGet()?**

**Expected answer:**

`Optional` helps represent a value that may be absent and reduces unnecessary null checks.

- `orElse()` evaluates its fallback argument eagerly.
- `orElseGet()` evaluates the supplied function lazily, only when the Optional is empty.

```
String name = optionalName.orElse("Unknown");

String name2 = optionalName.orElseGet(
    () -> getDefaultName()
);
```

**Practical follow-up:** Why should we avoid blindly using Optional as an entity field or method parameter?

Expected: Optional was primarily designed as a return type to represent potentially absent results. Using it everywhere can complicate serialization, persistence and APIs.

### **Section C – Java 21, multithreading and virtual threads (8–13 minutes)**

Important for Lead Developer

**Question 5: What are the important features introduced in Java 21?**

**Expected answer:**

| Feature                     | Explanation                                              |
| --------------------------- | -------------------------------------------------------- |
| Virtual threads             | Lightweight threads for scalable concurrent applications |
| Record patterns             | Destructuring record values                              |
| Pattern matching for switch | More expressive switch statements                        |
| Sequenced collections       | Consistent APIs for ordered collections                  |
| String templates            | Preview feature in Java 21, not final                    |
| Generational ZGC            | Improved garbage collection capabilities                 |

A good candidate should know that virtual threads became a permanent feature in Java 21.

**Follow-up:** Are virtual threads a replacement for traditional platform threads?

Expected: Not entirely. They are useful for high-concurrency workloads involving blocking operations, but CPU-intensive workloads still depend on available processor resources.

**Question 6: What is the difference between platform threads and virtual threads?**

**Expected answer:**

| Platform threads                             | Virtual threads                                                    |
| -------------------------------------------- | ------------------------------------------------------------------ |
| Typically mapped one-to-one to OS threads    | Many virtual threads can share a smaller number of carrier threads |
| Relatively expensive                         | Lightweight                                                        |
| Limited by OS resources                      | Supports very high concurrency                                     |
| Useful for CPU-intensive and other workloads | Particularly useful for blocking I/O workloads                     |

Example:

```
try (var executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {
        executor.submit(() -> {
            // Perform blocking I/O operation
        });
    }
}
```

**Follow-up questions:**

1. Will virtual threads make CPU-intensive calculations faster?

   Expected: No. They primarily improve scalability for workloads that spend time waiting.
2. Can we create millions of virtual threads?

   Expected: Technically, large numbers are possible, but application memory, downstream capacity and resource constraints still matter.
3. What is thread pinning?

   Expected: A virtual thread can be prevented from unmounting from its carrier thread during certain operations, notably some synchronized blocking operations in Java 21. This can reduce scalability.

**Question 7: How do you handle race conditions in Java?**

**Expected answer:**

A race condition occurs when multiple threads access shared mutable data concurrently and the result depends on execution order.

Solutions include:

- `synchronized`
- `ReentrantLock`
- Atomic classes such as `AtomicInteger`
- Concurrent collections such as `ConcurrentHashMap`
- Immutable objects
- Proper thread confinement

**Practical follow-up:**

"If 10 threads simultaneously increment a shared counter 1,000 times, how would you ensure the final result is 10,000?"

Expected:

```
AtomicInteger counter = new AtomicInteger();

Runnable task = () -> {
    for (int i = 0; i < 1000; i++) {
        counter.incrementAndGet();
    }
};
```

The candidate should explain why `counter++` is not atomic.

### **Section D – Spring Framework, Spring Boot and Microservices (13–19 minutes)**

**Question 8: Explain how dependency injection works in Spring. What is the difference between @Component, @Service and @Repository?**

**Expected answer:**

Dependency Injection means Spring manages object creation and injects required dependencies rather than classes creating their dependencies manually.

- `@Component`: General Spring-managed component.
- `@Service`: Business logic layer.
- `@Repository`: Data access layer; also supports persistence exception translation.

Constructor injection is generally preferred because it supports immutability and easier unit testing.

Example:

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

**Follow-up:** Why is constructor injection better than field injection?

Expected: Dependencies are explicit, can be final, and easier to mock in unit tests.

**Question 9: Explain @Transactional. What happens if an exception occurs inside a transactional method?**

**Expected answer:**

`@Transactional` manages database transactions.

By default:

- Runtime exceptions and errors trigger rollback.
- Checked exceptions do not trigger rollback unless configured.
- Spring typically implements transaction management using proxies.

Example:

```
@Transactional(rollbackFor = Exception.class)
public void transferMoney() {
    debitAccount();
    creditAccount();
}
```

If the configured exception occurs, the transaction rolls back.

**Follow-up questions:**

1. What is transaction propagation?
2. Difference between REQUIRED and REQUIRES_NEW?
3. Why might @Transactional not work when one method calls another method within the same class?

Expected:

- REQUIRED joins an existing transaction or creates a new one.
- REQUIRES_NEW suspends an existing transaction and starts a separate one.
- Self-invocation generally bypasses Spring's proxy, so the annotation may not be applied.

**Question 10: How would you handle failures in a microservices architecture?**

**Expected answer:**

- Proper exception handling and meaningful HTTP status codes.
- Connection and read timeouts.
- Retry with exponential backoff for transient failures.
- Circuit breaker.
- Idempotency.
- Distributed tracing and centralized logging.
- Message-based communication where appropriate.
- Avoiding cascading failures.

**Follow-up:** One service is taking 30 seconds to respond. How would you prevent it from affecting other services?

Expected: Configure timeouts, circuit breakers, controlled retries, bulkheads and fallbacks where appropriate.

**Bonus resume-specific question:**

"You mentioned Elasticsearch and ELK. How did you implement centralized logging? How would you troubleshoot a production issue using correlation IDs?"

Strong answer: Explain log shipping, indexing, searching, correlation IDs and tracing requests across services.

### **Section E – SQL and Kafka (19–22 minutes)**

**Question 11: Write an SQL query to find the second-highest salary from an Employee table.**

**Expected answer:**

```
SELECT MAX(salary)
FROM employee
WHERE salary < (
    SELECT MAX(salary)
    FROM employee
);
```

Alternative using a window function:

```
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS rnk
    FROM employee
) t
WHERE rnk = 2;
```

**Follow-up questions:**

1. Difference between INNER JOIN and LEFT JOIN?
2. What is an index, and how does it improve query performance?
3. Can adding too many indexes affect performance?

Expected: Indexes speed up suitable reads but consume storage and add overhead to INSERT, UPDATE and DELETE operations.

**Question 12: Explain Kafka architecture and how you ensure message processing reliability.**

**Expected answer:**

Important components:

- Producer: Publishes messages.
- Topic: Logical message category.
- Partition: Enables parallelism and ordering within a partition.
- Broker: Stores messages.
- Consumer: Reads messages.
- Consumer group: Distributes partition consumption.

For reliability:

- Configure appropriate producer acknowledgements.
- Use replication and suitable `min.insync.replicas`.
- Manage consumer offsets carefully.
- Implement idempotent consumers.
- Use retries and dead-letter topics for failed messages.
- Understand at-least-once versus at-most-once delivery.

**Practical follow-up:**

"Your consumer processes a payment message, but the application crashes before committing the offset. What happens when it restarts?"

Expected: The message may be delivered again. The consumer must be idempotent to avoid duplicate business processing.

**Strong signal:** Candidate understands duplicate delivery, offset management and real implementation challenges.

### **Section F – AWS and deployment (22–25 minutes)**

**Question 13: How would you deploy a Spring Boot microservice application on AWS?**

**Expected answer:**

A candidate should be able to explain a practical architecture using some of these services:

| AWS service     | Purpose                     |
| --------------- | --------------------------- |
| EC2             | Virtual machine hosting     |
| ECS / EKS       | Container orchestration     |
| ECR             | Docker image repository     |
| RDS             | Managed relational database |
| S3              | Object storage              |
| ALB             | Load balancing              |
| CloudWatch      | Logs and monitoring         |
| IAM             | Access and permissions      |
| Secrets Manager | Secure credential storage   |

A possible deployment flow:

1. Build Spring Boot application.
2. Create Docker image.
3. Push image to ECR.
4. Deploy using ECS or EKS.
5. Configure load balancer.
6. Connect to RDS.
7. Monitor logs and metrics through CloudWatch.

**Follow-up questions:**

- Difference between ECS and EKS?
- How do you manage application secrets?
- How would you roll back a failed deployment?
- How do you scale an application during high traffic?

**Important:** AWS appears in the candidate's skill list, but the resume does not mention a specific AWS project. Ask for an actual service they have used and a deployment they personally performed.

### **Section G – System design (25–29 minutes)**

Critical evaluation area

**Question 14: Design a scalable Employee Expense Management System.**

This is particularly relevant because the candidate lists an Expense Management Platform in the projects section.

**Ask the candidate:**

"Assume we need to develop an enterprise expense management system where employees submit expenses, upload receipts, managers approve or reject claims, and finance processes reimbursements. Design the application using Java, Spring Boot and microservices."

[GitHub - ashuTew01/expensio-2.0-main: Expensio - A robust event-driven finance management platform featuring Kafka-powered microservices, real-time transaction handling, idempotency, and AI-driven smart chat for seamless financial insights and automation. · GitHub](https://images.openai.com/static-rsc-4/2IjU5rzRlW62-F8QQrHRXhepNF0k7-DjJVuI0EAdIi4PaQ2It_pc8dXIvxopukCR18Tfu4iugB8j0TgoXsQ8XFDL-nZj_ppjVFjVGoYa5UxvmeRJXuANE_FiC6caeYMH3gDkvcfWxf0lbSnX3BuyugwxceVUlH7ylGyDwIZfHsU?purpose=inline)

[github.com](https://github.com/ashuTew01/expensio-2.0-main?utm_source=chatgpt.com)

**Expected architecture:**

```
          Web / Mobile
                |
           API Gateway
                |
       Authentication Service
                |
     --------------------------
     |          |             |
 Expense    Approval       Employee
 Service    Service        Service
     |          |             |
     -----------|-------------
                |
             Kafka
                |
       Notification Service
                |
          Email / SMS

     --------------------------
     |            |           |
  MySQL DB     Kafka       AWS S3
                         (Receipts)
```

**Expected discussion points:**

1. REST APIs for expense submission and approvals.
2. Spring Security for authentication and authorization.
3. Role-based access control for employees, managers and finance.
4. MySQL for transactional data.
5. S3 for receipt documents.
6. Kafka for asynchronous notifications and downstream processing.
7. Database transactions and consistency.
8. Docker and Kubernetes/ECS for deployment.
9. Logging, monitoring and tracing.
10. Retry mechanisms and idempotency.

**Follow-up questions to test actual design knowledge:**

- What happens if a manager approves an expense but the notification service is down?
- How do you prevent an employee from submitting the same expense twice?
- How would you handle 10,000 employees submitting expenses simultaneously?
- How would you secure receipt documents?
- Would you use synchronous REST or asynchronous Kafka for notifications? Why?

**What you should evaluate:**

A lead developer should explain trade-offs, not simply draw microservices boxes. Look for database consistency, failure handling, security, scalability and maintainability.

## **3. Additional hands-on questions if the candidate finishes early**

These are useful backup questions, especially if you want to distinguish a senior developer from a lead developer.

| Topic          | Question                                              | What to look for                                             |
| -------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| Java           | Difference between HashMap and ConcurrentHashMap?     | Thread safety, concurrency, null handling                    |
| Java 8         | Difference between parallelStream() and stream()?     | Parallel execution, common ForkJoinPool, overhead            |
| Java 21        | What is Structured Concurrency?                       | Understands the preview status in Java 21 and task lifecycle |
| Multithreading | Difference between `wait()` and `sleep()`?            | Monitor locks and thread states                              |
| Spring Boot    | How does Spring Boot auto-configuration work?         | Conditional configuration and classpath                      |
| Hibernate      | Difference between lazy and eager loading?            | Entity lifecycle and performance                             |
| Microservices  | What is the Saga pattern?                             | Distributed transaction management                           |
| SQL            | How do you identify a slow SQL query?                 | Execution plan, indexing, query optimization                 |
| Kafka          | How do you maintain message ordering?                 | Partition keys and partition-level ordering                  |
| AWS            | How would you securely connect an application to RDS? | IAM, security groups, secrets, network access                |

## **4. Candidate evaluation scorecard**

Use this scorecard immediately after the interview.

**Interview evaluation**

100 points

Core Java and Java 8

0 / 15

Java 21 and virtual threads

0 / 10

Multithreading and concurrency

0 / 10

Spring and Spring Boot

0 / 15

Microservices and REST APIs

0 / 10

SQL and database

0 / 10

Kafka

0 / 5

AWS and deployment

0 / 5

System design and architecture

0 / 15

Communication and ownership

0 / 5

**Total score**

# **0/100**

**Assessment**\


Below expectation

Insufficient evidence of lead-level technical competency.



**Interview observations**

&#x20; Copy evaluation

### **Score interpretation**

| Score    | Recommendation                  |
| -------- | ------------------------------- |
| 85–100   | Strongly recommend              |
| 75–84    | Recommend                       |
| 60–74    | Borderline – further evaluation |
| Below 60 | Not recommended                 |

These are suggested interview thresholds, not an objective hiring standard.

## **5. Five red flags to watch for**

For someone claiming 8+ years of Java experience and applying for a Lead Developer position, pay particular attention to these:

1. **Cannot explain HashMap internals:** Indicates weak Core Java fundamentals.
2. **Cannot explain thread safety:** Particularly concerning if the candidate claims multithreading experience.
3. **Knows annotations but not their internal behaviour:** For example, cannot explain Spring proxies, transaction propagation or self-invocation.
4. **Cannot explain production troubleshooting:** A senior developer should be able to explain an actual incident and how they resolved it.
5. **Cannot explain architectural trade-offs:** A lead developer should justify technology choices rather than simply naming technologies.

## **6. My recommended final three questions**

If you have only a few minutes remaining, ask these three questions. They can reveal a lot about the candidate's actual experience.

**1. Production troubleshooting**

"Tell me about one critical production issue you personally resolved. How did you identify the root cause, what logs or tools did you use, and what permanent solution did you implement?"

**2. Technical ownership**

"Suppose I give you a requirement to develop a new Spring Boot microservice from scratch. Explain the steps you would follow, from requirement analysis and database design to coding, testing, deployment and monitoring."

**3. Lead-level decision making**

"Your application is experiencing high response times and frequent database connection timeouts during peak traffic. How would you investigate and resolve this?"

Look for:

- Thread dumps and heap analysis where relevant.
- Application and database metrics.
- Connection pool configuration.
- Slow SQL and execution plans.
- External service latency.
- Thread pool sizing.
- Caching and scalability.
- Evidence-based performance improvements.

## **7. My recommendation for interviewing this particular candidate**

I would give the following topics the highest priority:

| Priority | Topic                         | Reason                                |
| -------- | ----------------------------- | ------------------------------------- |
| 1        | Spring Boot and Microservices | Central to the candidate's experience |
| 2        | Core Java and Java 8          | Validate fundamental expertise        |
| 3        | Multithreading and Java 21    | Assess modern Java knowledge          |
| 4        | System design                 | Validate lead-level capability        |
| 5        | SQL and Hibernate             | Validate database experience          |
| 6        | Kafka and AWS                 | Validate listed skills                |

**One important interviewing technique:** Whenever the candidate gives a theoretical answer, ask:

- "Have you implemented this in your current project?"
- "Can you explain how you implemented it?"
- "What issue did you encounter?"
- "What alternative did you consider, and why did you choose this approach?"

This technique will help you distinguish someone who has memorized interview answers from someone who has genuinely worked on enterprise applications.

**My hiring benchmark:** For a Lead Java Developer with 8+ years of experience, I would expect strong Core Java, Spring Boot, concurrency, database fundamentals and system design. I would not reject an otherwise excellent candidate solely for limited Java 21 or AWS exposure, but I would expect them to understand the concepts and demonstrate the ability to learn and apply them.

Good luck with your first candidate interview!
