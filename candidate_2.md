# **Lead Java Developer – Technical Interview Kit (Candidate 2)**

30-minute interview

Level 1 – Technical

**Interview objective:** Determine whether this candidate genuinely has the technical depth, architectural understanding, production troubleshooting experience and leadership capabilities expected from a Lead Java Developer.

## **1. My interview strategy for this candidate**

I recommend spending less time on textbook definitions and more time validating the specific claims in his profile.

There are five claims I would particularly investigate:

1. Java 21 virtual threads – Has he implemented them in a real application?
2. Microservice split (YMC Core) – Did he design and execute the decomposition or simply develop APIs?
3. Kafka event synchronization – Does he understand delivery guarantees, retries, duplicates and ordering?
4. Redis caching at 1,500 RPS – Did he measure and optimize performance, or is this just a project-level number?
5. AWS deployment – Has he independently deployed and troubleshot applications?

**Important:** With 5–6 years of experience, don't automatically reject him for having a Senior Software Engineer title. Evaluate whether his responsibilities demonstrate technical leadership.

# **2. 30-minute interview schedule**

**3 min**

00–03 min

**Project ownership and architecture**

Verify actual responsibilities and project understanding.

**5 min**

03–08 min

**Core Java, Java 8 and Java 21**

Collections, streams, modern Java features.

**5 min**

08–13 min

**Multithreading and virtual threads**

Concurrency fundamentals and practical implementation.

**5 min**

13–18 min

**Spring Boot and microservices**

Dependency injection, transactions, API design and service decomposition.

**4 min**

18–22 min

**Kafka and Redis**

Event reliability, caching and performance claims.

**3 min**

22–25 min

**SQL and AWS**

Query optimization and deployment knowledge.

**4 min**

25–29 min

**System design and leadership**

Architecture, scalability and technical ownership.

**1 min**

29–30 min

**Candidate questions**

Observe communication and confidence.

# **3. Interview questions and expected answers**

## **Section A – Project ownership and architecture (3 minutes)**

High priority

### **Q1. Walk me through your current project architecture. What exactly is your responsibility?**

**Expected answer:**

A good candidate should explain:

- Business problem and application purpose.
- Number of microservices and their responsibilities.
- Technology stack.
- Database and integration mechanisms.
- Deployment architecture.
- His individual contribution.
- Challenges faced in production.

**Follow-up questions:**

1. Which architectural decisions did you personally make?
2. Which modules did you develop independently?
3. Did you review other developers' code?
4. Have you handled production issues?
5. How many developers did you guide or mentor?

**What you should evaluate:**

| Response                                      | Assessment      |
| --------------------------------------------- | --------------- |
| Explains architecture with technical details  | Strong          |
| Explains only assigned development tasks      | Developer-level |
| Cannot explain data flow between services     | Red flag        |
| Claims ownership but cannot explain decisions | Major red flag  |

### **Q2. You mentioned splitting YMC Core into microservices. Why did you split it, and how did you decide the service boundaries?**

**Expected answer:**

A good answer should cover:

- Identifying business capabilities.
- Applying domain-driven design principles.
- Defining bounded contexts.
- Separating responsibilities.
- Managing database ownership.
- Identifying synchronous and asynchronous communication.
- Handling distributed transactions.

**Follow-up:**

"Suppose two newly separated services still need to update the same database tables. How would you handle that?"

Expected answer:

Avoid sharing database tables between independent services. Establish clear ownership, expose APIs or publish domain events, and migrate data ownership carefully.

**Red flag:** Saying that splitting a monolithic application simply means creating multiple Spring Boot projects.

## **Section B – Core Java, Java 8 and Java 21 (5 minutes)**

### **Q3. Explain HashMap internal working in Java. What happens when two keys have the same hashcode?**

**Expected answer:**

- HashMap stores key-value pairs in an array of buckets.
- The hashcode determines the bucket location.
- If multiple keys map to the same bucket, collisions occur.
- Java handles collisions using linked-list nodes.
- Under suitable conditions, a linked list can be converted into a balanced red-black tree.
- `equals()` identifies whether keys are logically equal.

**Follow-up:**

What happens if you use a mutable object as a HashMap key and modify its fields after inserting it?

**Expected answer:**

If fields affecting `hashCode()` or `equals()` change, retrieving the entry may fail because the key may now map to a different bucket.

### **Q4. What are the important Java 8 features you have used in your project?**

**Expected answer:**

| Feature               | Practical usage                        |
| --------------------- | -------------------------------------- |
| Lambda expressions    | Simplifying functional implementations |
| Stream API            | Filtering and transforming collections |
| Functional interfaces | Predicate, Function, Consumer          |
| Optional              | Handling potentially missing values    |
| Method references     | Cleaner lambda expressions             |
| CompletableFuture     | Asynchronous processing                |
| Default methods       | Adding methods to interfaces           |

**Practical follow-up:**

What is the difference between `map()` and `flatMap()` in Java Streams?

**Expected answer:**

- `map()` transforms one element into another element.
- `flatMap()` transforms each element into a stream and flattens the resulting streams into one stream.

Example:

```
List<List<String>> names = List.of(
    List.of("John", "David"),
    List.of("Peter", "Sam")
);

List<String> result = names.stream()
    .flatMap(List::stream)
    .toList();
```

Output:

```
[John, David, Peter, Sam]
```

### **Q5. What Java 21 features have you actually implemented?**

**Expected answer:**

Look for practical knowledge of:

- Virtual threads.
- Record patterns.
- Pattern matching for switch.
- Sequenced collections.
- Record classes.
- Text blocks (introduced earlier, not a Java 21 feature).

**Follow-up:**

What is the difference between a record and a normal Java class?

**Expected answer:**

A record is designed to represent data carriers. It automatically provides a canonical constructor, accessors, `equals()`, `hashCode()` and `toString()`.

Example:

```
public record Employee(
    Long id,
    String name,
    String department
) {}
```

**Important verification:** Ask which Java version the production application actually runs on. Knowing Java 21 features does not establish production experience with Java 21.

## **Section C – Multithreading and Virtual Threads (5 minutes)**

Very high priority

### **Q6. Explain the difference between Runnable, Callable and CompletableFuture.**

**Expected answer:**

| Concept           | Explanation                                                        |
| ----------------- | ------------------------------------------------------------------ |
| Runnable          | Executes a task without returning a result                         |
| Callable          | Executes a task and returns a result; can throw checked exceptions |
| CompletableFuture | Supports asynchronous execution and composition of tasks           |

**Follow-up:**

What is the difference between `thenApply()` and `thenCompose()`?

Expected answer:

- `thenApply()` transforms a result.
- `thenCompose()` chains another asynchronous operation and avoids nested CompletableFuture objects.

### **Q7. What are Java 21 virtual threads? How are they different from platform threads?**

**Expected answer:**

Virtual threads are lightweight threads managed by the JVM rather than being permanently mapped one-to-one to operating-system threads.

| Platform threads                               | Virtual threads                                |
| ---------------------------------------------- | ---------------------------------------------- |
| Relatively expensive                           | Lightweight                                    |
| Typically limited in number                    | Can support very large numbers                 |
| OS-managed scheduling                          | JVM-managed scheduling                         |
| Useful for CPU-intensive and general workloads | Particularly useful for blocking I/O workloads |

Example:

```
try (var executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {
        executor.submit(() -> {
            callExternalService();
            return null;
        });
    }
}
```

**Follow-up questions:**

1. Do virtual threads make CPU-intensive tasks faster?

   **Answer:** No. They primarily improve scalability for workloads involving blocking operations.
2. Can we create millions of virtual threads?

   **Answer:** Technically, large numbers are possible, but practical limits depend on memory, downstream systems and resource constraints.
3. Should we use virtual threads for database connections?

   **Answer:** Virtual threads don't increase the database connection pool capacity. Connection pools must still be sized appropriately.
4. What is thread pinning?

   **Answer:** In Java 21, a virtual thread can become pinned to its carrier thread during certain operations, notably when blocking while executing inside a `synchronized` block or method. This can reduce scalability.

### **Q8. Suppose your application has 5,000 concurrent API requests. How would you improve its concurrency?**

**Expected answer:**

A strong candidate should discuss:

- Virtual threads for blocking I/O workloads.
- Connection pool limits.
- HTTP client connection management.
- Database query optimization.
- Timeouts.
- Rate limiting.
- Backpressure.
- Monitoring thread and resource utilization.

**Red flag:** "Virtual threads will solve all concurrency problems."

## **Section D – Spring and Spring Boot (5 minutes)**

### **Q9. Explain how Spring Boot dependency injection works internally.**

**Expected answer:**

Spring creates and manages beans through its IoC container.

Important concepts:

- ApplicationContext.
- Bean creation and lifecycle.
- Component scanning.
- Dependency injection.
- Bean scopes.
- Auto-configuration.

**Follow-up:**

What is the difference between `@Component`, `@Service` and `@Repository`?

**Expected answer:**

All are Spring stereotype annotations.

- `@Component`: Generic Spring-managed bean.
- `@Service`: Service/business logic layer.
- `@Repository`: Persistence layer; also participates in persistence exception translation.

### **Q10. How does&#x20;**`@Transactional`**&#x20;work internally? What are its limitations?**

**Expected answer:**

Spring generally uses AOP proxies to intercept method calls and manage transaction boundaries.

Important details:

- Transaction starts before the method executes.
- Commit occurs on successful completion.
- Runtime exceptions trigger rollback by default.
- Checked exceptions do not trigger rollback by default unless configured.
- Self-invocation can bypass proxy-based transaction interception.
- Transaction propagation and isolation levels affect behavior.

**Practical follow-up:**

What happens if you call a `@Transactional` method from another method in the same class?

**Expected answer:**

With the usual proxy-based transaction management, self-invocation bypasses the proxy, so the transactional annotation on the internally invoked method is not independently applied.

### **Q11. How would you handle communication failure between two microservices?**

**Expected answer:**

A good answer should mention:

- Connection and read timeouts.
- Retry with exponential backoff.
- Circuit breaker.
- Fallback.
- Idempotency.
- Distributed tracing.
- Asynchronous communication where appropriate.

**Follow-up:** Would you retry every failed API call?

Expected answer: No. Retry only suitable transient failures. Avoid retrying non-idempotent operations without appropriate protection.

## **Section E – Kafka and Redis (4 minutes)**

Verify profile claims

### **Q12. Explain Kafka architecture and how you ensure messages are not lost.**

**Expected answer:**

Kafka consists of:

- Producers.
- Topics.
- Partitions.
- Brokers.
- Consumers.
- Consumer groups.
- Offsets.

To improve reliability:

- Configure appropriate producer acknowledgements.
- Enable producer idempotence where appropriate.
- Use suitable replication and minimum in-sync replica settings.
- Commit consumer offsets after successful processing.
- Implement retry and dead-letter topic strategies.
- Make consumer processing idempotent.

**Follow-up questions:**

1. What happens when a consumer crashes before committing its offset?

   Expected: The message may be delivered again after reassignment or restart.
2. How do you avoid duplicate processing?

   Expected: Idempotent consumers, unique event IDs, database constraints or deduplication records.
3. How do you maintain message ordering?

   Expected: Messages with the same key are routed to the same partition, where ordering is maintained.

### **Q13. You mentioned Redis caching at 1,500 RPS. Explain how you achieved it.**

**Expected answer:**

A good candidate should explain:

- What data was cached.
- Cache key design.
- TTL strategy.
- Cache hit/miss ratio.
- Cache invalidation.
- Redis deployment topology.
- Application-level caching.
- Performance measurement methodology.

**Follow-up questions:**

1. What happens when Redis becomes unavailable?
2. How do you prevent cache stampede?
3. How do you handle stale data?
4. What is the difference between cache-aside and write-through caching?
5. How did you measure 1,500 RPS?

**Expected answers:**

- Cache stampede: Use request coalescing, locking, TTL jitter or pre-warming.
- Stale data: Invalidation, TTL and event-based updates.
- Cache-aside: Application checks cache first and loads from the database on a miss.
- Performance: Use load testing, latency percentiles, throughput and error rates.

**Critical verification question:**

"Was 1,500 RPS your application's total throughput or Redis throughput? What were the p95 and p99 response times?"

A genuine hands-on candidate should be able to explain the testing environment and actual measurements.

## **Section F – SQL and AWS (3 minutes)**

### **Q14. How would you optimize a slow SQL query in production?**

**Expected answer:**

1. Examine the execution plan using `EXPLAIN`.
2. Identify full table scans.
3. Check indexes.
4. Avoid unnecessary columns using `SELECT *`.
5. Optimize joins.
6. Review filtering and sorting.
7. Check database locks and contention.
8. Measure before and after optimization.

**Practical SQL question:**

Find the second-highest salary from an Employee table.

Expected answer:

```
SELECT MAX(salary)
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);
```

Follow-up: How would you find the third-highest distinct salary?

```
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS rnk
    FROM Employee
) e
WHERE rnk = 3;
```

### **Q15. Explain how you deployed your Spring Boot application to AWS.**

**Expected answer:**

Look for real experience with:

| AWS service | Purpose                     |
| ----------- | --------------------------- |
| EC2         | Virtual machine hosting     |
| ECS / EKS   | Container orchestration     |
| ECR         | Container image registry    |
| RDS         | Managed relational database |
| S3          | Object storage              |
| CloudWatch  | Logs and monitoring         |
| IAM         | Access and permissions      |
| ALB         | Load balancing              |

**Follow-up questions:**

1. How do you manage environment-specific configuration?
2. How do you store secrets securely?
3. How do you roll back a failed deployment?
4. How do you monitor production applications?

**Expected answer:** Secrets Manager or Systems Manager Parameter Store, IAM roles, CloudWatch, health checks, deployment strategies and automated rollback mechanisms.

# **4. System Design – Practical architecture question (4 minutes)**

Most important architectural evaluation

### **Q16. Design a high-throughput order processing system using Spring Boot, Kafka, Redis and AWS.**

**Ask the candidate:**

"Imagine an e-commerce application receives 1,500 order requests per second. Design a scalable architecture that can handle order creation, payment processing, inventory updates and notifications. Explain how you would use Kafka, Redis and AWS."

[Agents365-ai/drawio-skill — Hermes Agent Skills & Skill Registries | Hermes Atlas](https://images.openai.com/static-rsc-4/kfLJgLzwtSpTmZplS_zRu_eXHtxHr8hfSXdddwyjlCSymSkqSmSy_0uDkY8A1DDnPPUJ7jEb0-tdRJ6b4tEHVkKixYURD-Bse_BT5O4jxWehBK6s7SizXnzmMTjK0XGOPD-5VOnIhThUwxvv8k19tqK27Bdxkf8iXvQynfBPbYs?purpose=inline)

[hermesatlas.com](https://hermesatlas.com/projects/Agents365-ai/drawio-skill?utm_source=chatgpt.com)

**Expected architecture:**

```
             Client
                |
          API Gateway
                |
          Order Service
                |
          PostgreSQL
                |
          Kafka Producer
                |
          Kafka Topic
           /    |     \
          /     |      \
   Payment   Inventory  Notification
   Service    Service     Service
       |          |
     RDS        RDS

       Redis Cache
           |
    Frequently accessed
       product data

      AWS Deployment
   ECS / EKS + ALB
   CloudWatch Monitoring
```

**Expected discussion points:**

| Area               | What you expect                    |
| ------------------ | ---------------------------------- |
| Scalability        | Horizontal scaling                 |
| Communication      | REST and Kafka                     |
| Reliability        | Retries and dead-letter topics     |
| Data consistency   | Saga pattern                       |
| Duplicate requests | Idempotency keys                   |
| Caching            | Redis cache-aside                  |
| Database           | Indexing and connection pooling    |
| Monitoring         | CloudWatch and distributed tracing |

**Critical follow-up questions:**

1. Payment succeeds but inventory update fails. What happens?

   Expected: Use a Saga or compensating transaction to manage the distributed workflow.
2. Kafka delivers the same event twice. How do you handle it?

   Expected: Idempotent event processing.
3. The database is receiving too many requests. How do you control it?

   Expected: Connection pooling, caching, batching, query optimization and backpressure.
4. Redis goes down. Will your application stop working?

   Expected: Implement controlled fallback to the database, with protection against overwhelming it.

**Evaluation:** Don't expect the candidate to explain every component perfectly in four minutes. Evaluate how he reasons about failure scenarios and trade-offs.

# **5. Leadership and ownership assessment**

This is particularly important because the candidate has approximately 5–6 years of experience and is applying for a Lead Developer role.

If time permits, ask these questions during the project discussion.

### **Q17. Have you ever led a team or technically mentored developers?**

**Expected answer:**

Look for examples of:

- Task allocation.
- Code reviews.
- Technical design discussions.
- Mentoring junior developers.
- Resolving blockers.
- Coordinating with QA and DevOps.
- Communicating with business stakeholders.
- Owning delivery.

**Follow-up:** Suppose a developer repeatedly delivers poor-quality code. How would you handle it?

Expected: Understand the root cause, provide feedback, pair-program, define quality expectations and monitor improvement.

### **Q18. Tell me about one production issue you personally resolved.**

Ask the candidate to explain:

1. What was the issue?
2. How was it detected?
3. How did you identify the root cause?
4. What logs or monitoring tools did you use?
5. What was the permanent fix?
6. How did you prevent recurrence?

**Strong candidate:** Explains the actual technical problem, debugging steps, root cause and measurable outcome.

**Weak candidate:** Only says, "We checked the logs and fixed the issue."

# **6. Hands-on verification: Questions you should not skip**

These are the questions I would prioritize if the candidate gives impressive answers but you want to verify whether the experience is genuine.

| Profile claim | Ask this question                                                  | What proves experience?                            |
| ------------- | ------------------------------------------------------------------ | -------------------------------------------------- |
| Java 21       | Explain your virtual thread implementation and its limitations.    | Real implementation and performance trade-offs     |
| YMC Core      | Explain the before-and-after architecture.                         | Service boundaries and migration decisions         |
| Kafka         | Explain how you handled duplicate events.                          | Idempotency and offset management                  |
| Redis         | Explain how you measured 1,500 RPS.                                | Load testing and latency measurements              |
| AWS           | Explain your last deployment and rollback.                         | Actual services, configuration and troubleshooting |
| Leadership    | How many developers did you mentor and what decisions did you own? | Concrete examples of technical ownership           |

**My recommendation:** For every technology claim, ask the same three questions:

- What exactly did you implement?
- What problem did it solve?
- What issue did you encounter in production?

This approach is more effective than asking ten theoretical questions.

# **7. Candidate evaluation scorecard**

Use this scorecard immediately after the interview.

## **Interview assessment**

Enter the marks awarded for each category. Maximum marks are shown alongside each category.

**Core Java, Java 8 and Java 21**

/ 15

## **0**

**Multithreading and Virtual Threads**

/ 15

## **0**

**Spring and Spring Boot**

/ 15

## **0**

**Microservices and System Design**

/ 20

## **0**

**Kafka and Redis**

/ 15

## **0**

**SQL and AWS**

/ 10

## **0**

**Leadership and Ownership**

/ 10

## **0**

**Total score**

# **0/100**

**Recommendation**\


Not recommended

Insufficient evidence of the expected Lead Developer capability.



Interview observations

&#x20;Copy assessment

*Scoring guidance:* A candidate scoring 80+ should still demonstrate meaningful ownership. A high technical score alone does not establish leadership capability.

# **8. My final recommendation: How to identify a genuine Lead Java Developer**

For this particular candidate, I would concentrate on these five areas:

| Priority | What you must establish                                                                 |
| -------- | --------------------------------------------------------------------------------------- |
| 1        | Did he personally design and execute the YMC Core microservice split?                   |
| 2        | Has he actually implemented Java 21 virtual threads in a working application?           |
| 3        | Can he explain Kafka reliability and Redis performance using real production examples?  |
| 4        | Can he independently design, deploy and troubleshoot a Spring Boot microservice on AWS? |
| 5        | Has he demonstrated technical leadership beyond individual coding assignments?          |

### **Three warning signs**

- **Technology name-dropping:** Mentions Kafka, Redis, AWS and Java 21 but cannot explain implementation details.
- **Architecture without ownership:** Explains the architecture but cannot identify which decisions or components he personally owned.
- **Senior developer presented as lead:** Strong coding knowledge but no evidence of mentoring, code reviews, technical decisions or delivery ownership.

### **My hiring decision framework**

- **Strong Lead:** Technically sound, independently owns architecture and demonstrates mentoring and delivery responsibility.
- **Senior Developer:** Strong hands-on coding and implementation, but limited architecture and leadership ownership.
- **Not suitable:** Mostly theoretical answers, inability to explain claimed project experience, or weak fundamentals.

**One important interviewing tip:** Don't try to ask all 18 questions. Follow the 30-minute schedule and prioritize Q1, Q2, Q7, Q10, Q12, Q13 and Q16. Use follow-up questions to challenge vague answers. You will learn much more about the candidate's real experience that way.
