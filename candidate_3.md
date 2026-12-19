# **Third Candidate – Lead Java Developer**

## **30-Minute Level 1 Technical Interview Kit**

Candidate 3

Lead Java Developer

Level 1 – Technical Screening

This is a separate interview kit for the third candidate, not Pulkit Singh. The questions below use a different coding problem, SQL exercise, project discussion, and system-design scenario while maintaining a comparable assessment standard.

My recommendation is to conduct this as a **hands-on, experience-based interview**, not a theoretical Java examination.

The candidate claims approximately 9.5 years of Java/backend experience, with additional recent independent learning in Spring AI. Your priority should be to establish whether the candidate can independently design, develop, troubleshoot, and support enterprise Java microservices.

# **1. Candidate profile – interviewer briefing**

## **Basic information**

| Category                 | Assessment                                  |
| ------------------------ | ------------------------------------------- |
| Primary role             | Java Backend Developer                      |
| Interview position       | Lead Java Developer                         |
| Claimed experience       | \~9.5 years                                 |
| Actual employment period | August 2015 – February 2025                 |
| Current status           | Career break / independent upskilling       |
| Career break             | February 2025 – December 2026 (\~22 months) |
| Most recent employer     | Tech Mahindra                               |
| Domain experience        | Telecom, retail, billing                    |
| Claimed team experience  | Teams of 6, 8 and 12                        |
| Education                | B.Tech – CSE, JNTUK                         |

## **Core technical strengths claimed**

- Core Java, Java 8, 17 and 21.
- Spring Boot, Spring Security, Hibernate/JPA.
- Microservices and REST API development.
- Apache Kafka and RabbitMQ.
- SQL optimization across Oracle, MySQL and PostgreSQL.
- AWS, Docker, Kubernetes and Jenkins.
- Redis, distributed caching and concurrency.
- Recent Spring AI, RAG, embeddings, vector databases and MCP.

## **Work history highlights**

| Employer                         | Period              | Duration          |
| -------------------------------- | ------------------- | ----------------- |
| GlobalLogic                      | Aug 2015 – May 2017 | \~1 yr 10 months  |
| BriQ...? (company name unclear)  | Aug 2017 – May 2022 | \~4 yrs 10 months |
| Tech Mahindra                    | Jun 2022 – Feb 2025 | \~2 yrs 9 months  |
| Independent study / career break | Feb 2025 – Present  | \~22 months       |

The second employer's name should be verified from the original resume.

## **Important verification points**

**1. Career break**

Verify

The candidate describes the break as medical-related and independent learning. Ask about the transition and technical continuity professionally. Do not ask for confidential medical details.

**2. Traditional Java vs Spring AI**

High priority

Determine whether Spring AI is hands-on implementation or primarily course-based learning. Do not let AI terminology distract from core Java engineering depth.

**3. Leadership experience**

Verify

Teams of 6–12 are mentioned. Determine whether the candidate actually owned technical design, code reviews, production incidents and delivery, or was primarily an individual contributor.

**4. Quantified achievements**

Verify

Claims include 75% faster Kafka processing, 35% better API response time and 80% less manual reconciliation. Ask how these numbers were measured.

**5. Technology breadth**

Verify

AWS, Kubernetes, Kafka, Redis, GraphQL, MCP, RAG and Spring AI are all listed. Establish which technologies were used in production and which were only explored independently.

# **2. Interview agenda – exactly 30 minutes**

Use the following sequence. Avoid spending too much time on definitions.

| Time        | Area                               | Duration |
| ----------- | ---------------------------------- | -------- |
| 00:00–03:00 | Project ownership and experience   | 3 min    |
| 03:00–08:00 | Core Java, Java 8 and Java 21      | 5 min    |
| 08:00–12:00 | Multithreading and virtual threads | 4 min    |
| 12:00–16:00 | Spring and Spring Boot             | 4 min    |
| 16:00–19:00 | SQL and database                   | 3 min    |
| 19:00–25:00 | Live Java coding                   | 6 min    |
| 25:00–27:00 | Kafka and AWS                      | 2 min    |
| 27:00–29:00 | System design                      | 2 min    |
| 29:00–30:00 | Candidate questions and closure    | 1 min    |

**Interviewer instruction:** Ask the primary question first. Use the follow-up only when the candidate's answer is vague or incomplete. The reference answers are for your evaluation, not to be read to the candidate.

# **3. Project experience and ownership (00:00–03:00)**

3 minutes

### **Question 1 – Project architecture and personal contribution**

**Ask the candidate:**

"You mentioned working on SAP SBN for O2 and Elisa telecom operators, supporting more than 500K activations. Can you explain the backend architecture? Walk me through what happens when a customer places a SIM activation order, from receiving the API request until the order is completed."

**Expected answer – what a strong candidate should explain:**

A practical flow could look like:

1. Customer sends an activation request through REST API.
2. API Gateway or Spring Boot service receives the request.
3. Authentication and authorization are validated using Spring Security/JWT.
4. Request validation and business validation happen.
5. Order information is persisted in the database.
6. An event is published to Kafka.
7. Downstream consumers process SIM activation and SAP integration.
8. Order status is updated.
9. Customer or upstream system receives the final status through an API, callback or notification.

**Follow-up questions:**

- What happens if Kafka is unavailable after saving the order in the database?
- How did you prevent duplicate SIM activation requests?
- Which module or service did you personally develop?
- What was the most difficult production issue you resolved?

Strong signal: Explains actual API endpoints, database tables, Kafka topics, consumers, failure scenarios, logging and personal contributions.

Red flag: Explains only high-level architecture without knowing how the code, database or integrations actually worked.

### **Question 2 – Leadership verification**

**Ask:**

"You mentioned working in a team of 12. Were you responsible for technical design, code reviews and mentoring other developers, or were you primarily an individual contributor?"

Expected answer should establish ownership of:

- Technical design and implementation.
- Pull request reviews and coding standards.
- Production debugging.
- Task estimation and technical discussions.
- Coordination with QA, DevOps and business teams.

**Evaluation:** A Lead Developer should demonstrate technical ownership, not just years of experience.

# **4. Core Java, Java 8 and Java 21 (03:00–08:00)**

5 minutes

### **Question 3 – HashMap internals**

**Ask:**

"Suppose I insert 1 million records into a HashMap. Explain how HashMap works internally. What happens when two different keys produce the same hash code?"

**Expected answer:**

- HashMap stores data in an array of buckets.
- Each bucket can contain a node or multiple nodes.
- Hashing determines the bucket index.
- When two keys map to the same bucket, a collision occurs.
- Java handles collisions using linked nodes and can convert a heavily populated bucket into a balanced tree under applicable conditions.
- The default load factor is 0.75.
- When the threshold is exceeded, the HashMap resizes.
- Average lookup complexity is O(1); collision-heavy cases can degrade.

**Follow-up:**

"What happens if I use a mutable object as a HashMap key and modify its field after insertion?"

**Expected answer:**

If fields used in `hashCode()` or `equals()` change, lookup may fail because the object can now calculate a different bucket or no longer match its original entry.

Look for: Understanding of `hashCode()`, `equals()`, collisions, resizing and immutable keys.

### **Question 4 – Java 8 Streams**

**Ask:**

"Suppose you have a list of employees. Each employee has an ID, name, department and salary. How would you find the highest-paid employee in each department using Java 8 Streams?"

**Expected answer:**

```
Map<String, Optional<Employee>> result =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.maxBy(
                Comparator.comparing(Employee::getSalary)
            )
        ));
```

Alternative using `toMap` or a custom collector is also acceptable.

**Follow-up:**

"What is the difference between `map()` and `flatMap()`?"

Expected answer:

- `map()` transforms one element into another.
- `flatMap()` transforms elements into streams and flattens them into a single stream.

Example:

```
List<List<String>> names = List.of(
    List.of("A", "B"),
    List.of("C", "D")
);

List<String> result = names.stream()
    .flatMap(List::stream)
    .toList();
```

### **Question 5 – Java 21 features**

**Ask:**

"You have mentioned Java 21. Which Java 21 features have you actually used? Explain one feature with a real application example."

**Expected answer:**

Look for practical knowledge of:

| Feature                     | What to expect                                                |
| --------------------------- | ------------------------------------------------------------- |
| Virtual threads             | Lightweight threads for high-concurrency blocking workloads   |
| Record patterns             | Deconstruct record values in patterns                         |
| Pattern matching for switch | Type-based branching and pattern matching                     |
| Sequenced collections       | Consistent first/last and reverse-order collection operations |
| Record classes              | Immutable data carriers                                       |

A good practical example:

```
public record Customer(
    Long id,
    String name
) {}
```

A Java 21 pattern-matching example:

```
static String describe(Object value) {
    return switch (value) {
        case String s -> "Text: " + s;
        case Integer i -> "Number: " + i;
        case null -> "Null value";
        default -> "Other";
    };
}
```

**Follow-up:**

"Which Java 21 feature would you consider most useful when building a high-concurrency REST API, and why?"

Expected answer: Virtual threads, where the workload involves many blocking operations such as HTTP calls or database access.

Red flag: Claims Java 21 experience but cannot explain any actual feature or demonstrate where it was used.

# **5. Multithreading, concurrency and virtual threads (08:00–12:00)**

4 minutes

This section is particularly important because the candidate claims concurrency, caching and multithreading improvements in telecom applications.

### **Question 6 – Race condition**

**Ask:**

"Suppose multiple threads are updating the same bank account balance. Sometimes the final balance is incorrect. Why does this happen, and how would you fix it?"

**Expected answer:**

This is a race condition.

For example:

```
balance = balance + amount;
```

This operation is not atomic. Two threads can read the same old value and overwrite each other's updates.

Possible solutions:

**Option 1: synchronized**

```
public synchronized void deposit(int amount) {
    balance += amount;
}
```

**Option 2: AtomicInteger**

```
private final AtomicInteger balance =
    new AtomicInteger(1000);

public void deposit(int amount) {
    balance.addAndGet(amount);
}
```

For financial applications involving decimal amounts and database persistence, transaction and database-level concurrency controls are also important. `AtomicInteger` alone is not a financial transaction solution.

**Follow-up:**

"What is the difference between synchronized and ReentrantLock?"

Expected:

- `synchronized` uses intrinsic monitor locking.
- `ReentrantLock` provides explicit lock/unlock operations.
- It supports features such as `tryLock()`, interruptible acquisition and optional fairness.
- Lock release must happen in `finally`.

### **Question 7 – Virtual threads vs platform threads**

**Ask:**

"Your application receives 10,000 concurrent API requests. Would you use traditional platform threads or Java 21 virtual threads? Explain the trade-offs."

**Expected answer:**

- Platform threads are relatively expensive operating-system-backed threads.
- Virtual threads are lightweight threads managed by the JVM.
- Virtual threads make thread-per-request programming practical for high-concurrency blocking workloads.
- They are useful when requests spend significant time waiting for I/O.
- They do not automatically make CPU-intensive tasks faster.
- Database connection pools, external API limits and downstream capacity still constrain throughput.

**Follow-up:**

"Can we create 10,000 virtual threads and safely execute 10,000 database queries simultaneously?"

Expected answer: No. The database connection pool and database capacity remain bottlenecks. Use appropriate connection pooling and concurrency limits.

Strong signal: Understands that virtual threads reduce thread-management overhead but do not eliminate resource constraints.

# **6. Spring Framework and Spring Boot (12:00–16:00)**

4 minutes

### **Question 8 – Dependency Injection and bean lifecycle**

**Ask:**

"Explain how Spring manages beans internally. Suppose two classes depend on each other. How does Spring handle circular dependencies?"

**Expected answer:**

- Spring IoC container creates and manages beans.
- Dependency Injection supplies required dependencies.
- Bean definitions are discovered through component scanning or configuration.
- Bean lifecycle includes instantiation, dependency injection, initialization callbacks and destruction callbacks.
- Constructor injection is generally preferred.
- Constructor-based circular dependencies are not automatically resolved and typically cause a startup failure.
- Some setter/field injection circular references may be resolvable in particular singleton scenarios, but Spring Boot generally discourages circular references.

**Follow-up:**

"Why do you prefer constructor injection over field injection?"

Expected:

- Dependencies are explicit.
- Supports immutability.
- Easier unit testing.
- Avoids reflection-based field injection.
- Required dependencies cannot be accidentally omitted.

### **Question 9 – Spring Boot transaction management**

**Ask:**

"Suppose a service method saves an order in one database table and payment information in another. If the payment operation fails, how would you ensure consistency?"

**Expected answer:**

Use declarative transaction management:

```
@Service
public class OrderService {

    @Transactional
    public void createOrder(Order order) {
        orderRepository.save(order);

        paymentRepository.save(
            new Payment(order.getId())
        );
    }
}
```

If a runtime exception occurs, Spring rolls back the transaction, provided both operations participate in the same transaction manager and transactional resource.

Important points:

- Default rollback is for unchecked exceptions and errors.
- Checked exceptions require configuration such as `rollbackFor`.
- Self-invocation can bypass proxy-based transaction interception.
- Transactions across independent microservices require a distributed consistency approach, such as Saga, rather than assuming `@Transactional` covers everything.

**Follow-up:**

"What happens if a method annotated with `@Transactional` calls another method in the same class which is also annotated with `@Transactional`?"

Expected answer: The internal call generally bypasses the Spring proxy, so the second method's transaction attributes are not independently applied.

### **Question 10 – REST API performance**

**Ask:**

"An existing Spring Boot REST API takes 5 seconds to respond. How would you troubleshoot and improve it?"

Expected answer:

1. Check application logs and request traces.
2. Measure database query execution time.
3. Check slow SQL queries and missing indexes.
4. Identify N+1 Hibernate queries.
5. Check external API dependencies.
6. Review connection pool exhaustion.
7. Check CPU, memory, garbage collection and thread utilization.
8. Introduce caching where appropriate.
9. Use pagination for large result sets.
10. Measure before and after improvements.

Strong signal: Uses metrics, tracing, query plans and profiling rather than randomly adding caching.

# **7. SQL and database (16:00–19:00)**

3 minutes

### **Question 11 – Find duplicate records**

**Ask:**

"Consider an orders table with columns `order_id`, `customer_id`, `order_status` and `created_date`. Write a query to identify customers who have placed more than five orders."

**Expected answer:**

```
SELECT customer_id,
       COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;
```

**Follow-up:**

"What is the difference between WHERE and HAVING?"

Expected:

- WHERE filters rows before grouping.
- HAVING filters grouped results after aggregation.

### **Question 12 – Indexing and query optimization**

**Ask:**

"A query that was previously executing in 200 milliseconds is now taking 8 seconds because the orders table has grown to 50 million records. How would you investigate?"

Expected answer:

- Use `EXPLAIN` or the database's execution-plan tools.
- Check full table scans.
- Verify index usage and selectivity.
- Review join conditions and predicates.
- Avoid unnecessary `SELECT *`.
- Check statistics and stale execution plans.
- Consider composite indexes based on actual filtering and sorting.
- Evaluate partitioning where appropriate.
- Review locking, I/O and concurrent workloads.

**Follow-up:**

"What is the difference between a composite index on `(customer_id, order_status)` and two separate indexes?"

Expected: Composite indexes can efficiently support queries using the leading column and combinations of columns, subject to the database's optimizer and query patterns. Separate indexes may be combined in some plans but aren't automatically equivalent.

# **8. Live Java coding exercise (19:00–25:00)**

Most important practical assessment

6 minutes · Ask the candidate to share their screen and write code or explain executable code.

For this candidate, use an order-processing problem rather than another basic string or array problem. It relates to his claimed telecom order-management experience.

### **Question 13 – Java coding: Find the highest-value order per customer**

**Give the candidate this problem:**

"You are given a list of orders. Each order contains an order ID, customer ID and order amount.

Write Java code to find the highest-value order for each customer using Java 8 Streams."

Input:

```
class Order {
    private Long orderId;
    private Long customerId;
    private double amount;

    // Constructor and getters
}
```

Sample input:

| Order ID | Customer ID | Amount |
| -------- | ----------- | ------ |
| 101      | 1           | 500    |
| 102      | 2           | 800    |
| 103      | 1           | 1200   |
| 104      | 2           | 400    |
| 105      | 3           | 1500   |
| 106      | 1           | 900    |

**Expected output:**

| Customer ID | Highest order amount | Order ID |
| ----------- | -------------------- | -------- |
| 1           | 1200                 | 103      |
| 2           | 800                  | 102      |
| 3           | 1500                 | 105      |

### **Expected solution**

```
Map<Long, Optional<Order>> result =
    orders.stream()
        .collect(Collectors.groupingBy(
            Order::getCustomerId,
            Collectors.maxBy(
                Comparator.comparingDouble(Order::getAmount)
            )
        ));
```

An alternative using `toMap()` is also acceptable.

For production financial applications, prefer `BigDecimal` over `double` for monetary values.

### **Follow-up questions**

**1. What is the time complexity?**

Expected: O(n) average for grouping and finding the maximum, assuming normal HashMap performance.

**2. What happens if the input list is empty?**

Expected: An empty map.

**3. How would you handle null customer IDs or null amounts?**

Expected: Validate or filter invalid records explicitly, or define a suitable null-handling strategy. Do not assume the collector handles null keys.

**4. Would you use parallelStream() for 10 million orders?**

Expected: Not blindly. Evaluate CPU utilization, memory, splitting costs, thread contention and benchmarking. Parallel processing is not automatically faster.

### **Interviewer evaluation**

| Candidate behaviour                             | Assessment                     |
| ----------------------------------------------- | ------------------------------ |
| Writes working Java 8 solution independently    | Strong                         |
| Understands groupingBy and maxBy                | Strong                         |
| Explains complexity correctly                   | Strong                         |
| Needs minor syntax help but understands logic   | Average                        |
| Cannot solve without substantial assistance     | Weak                           |
| Uses nested loops and cannot explain complexity | Weak for this experience level |

**Important:** Do not reject a candidate solely because of syntax errors. Evaluate problem decomposition, collections knowledge, reasoning and ability to correct mistakes.

# **9. Kafka and AWS (25:00–27:00)**

2 minutes

### **Question 14 – Kafka delivery guarantees**

**Ask:**

"You mentioned Kafka reduced order-processing turnaround by 75%. Suppose a Kafka consumer processes an order but crashes before committing the offset. What happens when it restarts?"

**Expected answer:**

- The message may be consumed again.
- This can cause duplicate processing.
- Kafka commonly provides at-least-once processing when using appropriate offset management.
- Consumers should be idempotent.
- Use a unique order/event ID to identify duplicate processing.
- Database updates and offset commits need careful coordination.
- For atomicity across Kafka and external databases, consider the outbox pattern and appropriate event-processing design.

**Follow-up:**

"What is the difference between a Kafka partition and a consumer group?"

Expected:

- A topic is divided into partitions.
- Partitions provide parallelism and ordering within each partition.
- Consumers within a group share the partitions.
- A partition is assigned to at most one consumer in a group at a time.
- Ordering is guaranteed within a partition, not across the entire topic.

### **Question 15 – AWS deployment**

**Ask:**

"Suppose you have a Spring Boot microservice deployed on AWS. How would you expose it to users, manage secrets and monitor failures?"

**Expected answer:**

A practical architecture could involve:

- ECS or EKS to run containers.
- Application Load Balancer to route traffic.
- IAM roles for service permissions.
- AWS Secrets Manager or Systems Manager Parameter Store for secrets.
- CloudWatch for logs and metrics.
- RDS for relational database storage.
- ECR for Docker image storage.
- Health checks and autoscaling.

**Follow-up:**

"How would you investigate a service that works locally but fails after deployment to ECS?"

Expected:

- Container logs in CloudWatch.
- Task and service events.
- IAM permissions.
- Environment variables and secrets.
- Security groups and network connectivity.
- Health-check configuration.
- CPU/memory limits and application startup failures.

Strong signal: Can explain an actual deployment, not simply list AWS services.

# **10. System design – practical scenario (27:00–29:00)**

2 minutes

### **Question 16 – Design an order-processing microservice**

**Ask the candidate:**

"Assume you are designing an order-management system for a telecom operator. It receives 10,000 order requests per minute. Some orders require external SAP integration, which can occasionally be slow or unavailable.

How would you design this system using Spring Boot, Kafka, SQL and AWS?"

### **Expected architecture**

**Customer / External Application**

**API Gateway / Load Balancer**

**Spring Boot Order Service**

Validation · Authentication · Idempotency

**SQL Database**

Orders and Outbox

**Kafka**

Order events

**Kafka Consumer / SAP Integration Service**

Retry · Idempotency · Dead-letter handling

**SAP / External Telecom Systems**

### **What you should expect the candidate to explain**

1. Accept requests and validate them.
2. Generate unique order IDs and enforce idempotency.
3. Persist order information.
4. Publish order-created events using a reliable mechanism such as the transactional outbox.
5. Process asynchronously using Kafka.
6. Integrate with SAP using timeouts and controlled retries.
7. Use dead-letter handling for permanently failing messages.
8. Track order status and expose a status API.
9. Monitor the system using CloudWatch and application metrics.

### **Critical follow-up**

"What happens if the order is saved in SQL but Kafka publishing fails?"

Expected answer: The transactional outbox pattern is a strong solution. Persist the order and outbox event in the same database transaction, then publish the event asynchronously with a relay or CDC mechanism.

Strong signal: Talks about failure handling, consistency, idempotency, retries, observability and scalability.

Red flag: Only draws API → Kafka → database without addressing data consistency or failure scenarios.

# **11. Candidate closure (29:00–30:00)**

Ask:

"During your career break, you mentioned learning Spring AI, RAG and MCP. Have you built any working application? Can you briefly explain the architecture and your personal contribution?"

Look for:

- What problem the application solves.
- Which LLM was integrated.
- How Spring AI was used.
- How embeddings and vector storage work.
- How retrieval is connected to the LLM.
- How tool calling works.
- What security and error-handling considerations were implemented.

Do not require deep AI expertise for this Java backend position. The primary hiring decision should depend on Java, Spring Boot, databases, distributed systems and engineering ownership.

# **12. Interview evaluation scorecard**

Use this scorecard immediately after the interview.

## **Candidate 3 – Interview scorecard**

Rate each competency from 1 to 5. The weighted total is calculated automatically.

**Core Java, Java 8 and Java 21**

20%

## **0/5**

**Multithreading and virtual threads**

15%

## **0/5**

**Spring and Spring Boot**

15%

## **0/5**

**SQL and database**

10%

## **0/5**

**Live coding and problem-solving**

20%

## **0/5**

**System design and architecture**

10%

## **0/5**

**Hands-on experience and communication**

10%

## **0/5**

**Weighted score**

# **0.0 / 100**

**Suggested decision**\


Incomplete assessment

Rate all competencies before making a recommendation.



**Interview observations**

&#x20; Copy evaluation

### **Rating guidelines**

| Score | Meaning                                                               |
| ----- | --------------------------------------------------------------------- |
| 1     | Very poor – unable to explain                                         |
| 2     | Below expectations – theoretical knowledge                            |
| 3     | Average – understands and can implement with some guidance            |
| 4     | Good – independent practical experience                               |
| 5     | Excellent – deep expertise, design decisions and production ownership |

My suggested minimum conditions for a Lead Java Developer shortlist:

- Overall score: 70/100 or above.
- Core Java: at least 3/5.
- Multithreading: at least 3/5.
- Spring Boot: at least 3/5.
- Coding: at least 3/5.
- No major gaps in production engineering fundamentals.

A high overall score should not compensate for an inability to write basic Java code or explain Spring Boot internals.

# **13. Special verification questions for this candidate**

These are additional probes. Use them if the candidate gives vague answers or finishes early.

| Resume claim                    | Verification question                                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------- |
| 75% Kafka improvement           | What was the original processing time, final processing time and measurement method?   |
| 35% API improvement             | Which endpoint? What was the P95 latency before and after?                             |
| 80% reduction in reconciliation | How was reconciliation automated?                                                      |
| Multithreading                  | Which ExecutorService implementation did you use? How did you control the thread pool? |
| Redis                           | How did you handle cache invalidation and stale data?                                  |
| Hibernate/JPA                   | Explain N+1 queries and how you resolved one in production.                            |
| Spring Security                 | Explain JWT validation and token expiration/refresh handling.                          |
| AWS Kubernetes                  | Did you personally deploy and troubleshoot workloads or only develop application code? |
| Spring AI                       | Have you implemented an actual RAG workflow with retrieval and citations?              |
| Leadership                      | Describe a technical disagreement you resolved and a production incident you owned.    |

## **Two additional advanced questions worth keeping ready**

**A. Java 21 virtual-thread pinning**

"What is thread pinning in Java 21 virtual threads?"

Expected answer: A virtual thread can remain mounted on its carrier platform thread during certain blocking operations. In Java 21, blocking inside certain `synchronized` regions could cause pinning, potentially reducing scalability. Identify such cases through diagnostics and avoid long blocking operations while holding monitors where possible.

**B. Hibernate N+1 problem**

"Suppose you fetch 100 orders, and Hibernate executes another query for each order's customer. How would you fix it?"

Expected answer:

- Identify the N+1 query using SQL logging or monitoring.
- Use fetch joins or `@EntityGraph` where appropriate.
- Use DTO projections if full entity graphs aren't required.
- Avoid changing every relationship to eager loading.
- Verify query count and performance after the change.

# **14. My final recommendation for interviewing this candidate**

Based on the resume, I would concentrate on these five areas:

Priority 1

**Core Java and coding**

Nearly 9.5 years of experience should translate into confident Java programming, collections, Streams, exception handling and problem-solving.

Priority 2

**Multithreading and concurrency**

He specifically claims performance improvements using multithreading. Verify actual implementation knowledge.

Priority 3

**Spring Boot and microservices**

Check whether he understands transactions, security, API performance, distributed failures and database integration.

Priority 4

**Production ownership**

Validate the claimed performance improvements and his involvement in production deployments, incidents and technical decisions.

Priority 5

**Technical leadership**

Establish whether he can take architectural ownership and guide developers, rather than simply implement assigned stories.

**My hiring perspective:** This resume has good breadth and reasonable employment stability. The biggest unknown is not the career break or the Spring AI transition. It is whether the candidate genuinely has the depth expected of someone with 9.5 years of backend development experience.

If I were conducting this interview, I would make the live coding exercise, Java concurrency questions and SAP/Kafka project discussion the deciding factors.

**One important interviewing tip:** Do not try to ask all 16 questions in depth. Follow the 30-minute schedule, ask the primary question, and use one follow-up to distinguish genuine hands-on knowledge from memorized answers.

You can use the scorecard above to compare all four candidates on the same competency scale.&#x20;
