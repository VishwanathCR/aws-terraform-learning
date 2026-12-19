Lead Java Developer – Level 1 Technical Interview Kit

Ready-to-use interviewer guide
 4 candidates · 30 minutes each

This interview kit is designed to help you conduct all four interviews confidently, even if you have not interviewed candidates recently.

The key principle is evaluate practical engineering ability, not memorized definitions.

For consistency:
- All four candidates receive the same time allocation and evaluation criteria.
- Each candidate gets different Java coding and SQL exercises.
- Questions are different but have comparable difficulty.
- Every technical section includes expected answers, listening points, follow-ups and red flags.
- Use the expected answers as your interviewer reference, not as answers to reveal to candidates.
PART 1 – One-page interviewer cheat sheet
1. Your 30-minute interview schedule
Time	Section	What you evaluate
00–02	Introduction/project	Real project ownership
02–08	Core Java	Java fundamentals and modern features
08–13	Spring/Spring Boot	Enterprise application development
13–16	SQL/database	Practical SQL and optimization
16–19	Kafka	Messaging and failure handling
19–21	AWS	Deployment and operations
21–24	System design	Architecture fundamentals
24–29	Live coding	Independent problem-solving
29–30	Closure	Communication
Important: SQL coding is included in the SQL section. Keep that exercise short enough to fit within three minutes. The five-minute live coding exercise is separate.
2. Interview opening script
You can say:

"Good morning. Thanks for joining. This will be a 30-minute technical discussion. I would like to understand your current project, Java and Spring experience, database knowledge, Kafka, AWS and problem-solving skills. We will also have a short coding exercise. Please explain your answers using practical examples from your experience."
3. Five things to validate
1. Does the candidate explain concepts in their own words?
2. Can they explain why a particular technical solution was selected?
3. Can they write working Java code without depending on memorized solutions?
4. Can they explain production issues they personally investigated?
5. Can they discuss trade-offs, failures and improvements?
4. Strong candidate versus theoretical candidate
Strong candidate	Theoretical candidate
Explains actual implementation	Gives textbook definitions
Describes debugging steps	Says they will check logs
Explains trade-offs	Says one technology is always best
Writes working code	Struggles to translate logic into code
Knows failure scenarios	Explains only the happy path
Clearly identifies personal contribution	"Repeatedly says ""we did it"""
5. Interviewer technique
Use this sequence whenever an answer sounds theoretical:
- What problem did you face?
- What exactly did you implement?
- How did you implement it?
- What happened when it failed?
- How did you verify the solution?
Do not spend too long on one question. Move forward when you have sufficient evidence.
Java version accuracy reference
Use this as your interviewer reference when candidates discuss Java 8, 17 and 21.
Feature	Correct version
Lambda expressions, Streams, Optional	Java 8
CompletableFuture	Java 8
Switch expressions	Java 14
Text blocks	Java 15
Records	Java 16
Pattern matching for instanceof	Java 16
Sealed classes	Java 17
Pattern matching for switch	Java 21 final
Record patterns	Java 21 final
Virtual threads	Java 21 final
Sequenced Collections	Java 21
Important distinctions:
- Records and pattern matching for instanceof became final in Java 16, not Java 17.
- Sealed classes became final in Java 17.
- Pattern matching for switch was preview in Java 17 and became final in Java 21.
- Virtual threads were preview in Java 19 and 20 and became final in Java 21.
- Record patterns became final in Java 21.
- Sequenced Collections were introduced in Java 21.
Official references: Java 17 language changes · Java 21 language changes · Java 21 release notes.
PART 2 – Candidate 1: Interview Set A
Set A
30 minutes · Intermediate–Advanced

A. Introduction and project experience – 2 minutes
QUESTION TO ASK:

"Please explain your current project architecture, the Java version you are using, and your personal contribution."

EXPECTED ANSWER:

A good candidate should explain:
- Application purpose and business domain.
- Monolithic or microservices architecture.
- Java and Spring Boot versions.
- Database and messaging technologies.
- Their individual responsibilities.
- One feature they personally developed.
FOLLOW-UP: "Can you explain one technically challenging feature you personally implemented?"

LISTEN FOR: Specific modules, APIs, classes, database interactions, deployment and measurable outcomes.

RED FLAGS: Cannot explain their own application architecture or repeatedly uses only "we developed".
B. Core Java – 6 minutes
Main question A1
QUESTION TO ASK:

"Suppose you insert an Employee object as a key in a HashMap. Later, you modify the employee's ID, which is used in its hashCode and equals methods. What could happen when you try to retrieve the employee?"

EXPECTED ANSWER:

HashMap uses hashCode() to identify the bucket and equals() to identify the matching key.

If the key's hash-related fields are modified after insertion:
1. The object's hash code may change.
2. HashMap searches using the new hash.
3. The object may remain in the original bucket.
4. Retrieval may fail, even though the same object is still present.
Keys should ideally be immutable.

Example:
class Employee {
    private int id;

    Employee(int id) {
        this.id = id;
    }

    // equals() and hashCode() use id
}


FOLLOW-UP: "What happens if two different keys return the same hash code?"

Expected: Hash collision. HashMap uses equality checking to distinguish keys. In modern Java implementations, heavily populated collision buckets can become tree bins under applicable conditions.

LISTEN FOR: Hashing, bucket, collision, equals, hashCode, immutability, treeification.

RED FLAGS: Says HashMap always identifies keys using equals alone, or says duplicate hash codes overwrite every key.

Optional question: "What is the difference between HashMap and ConcurrentHashMap?"

Expected: HashMap is not thread-safe. ConcurrentHashMap supports concurrent access with internal concurrency controls and does not allow null keys or values.
C. Spring and Spring Boot – 5 minutes
Main question A2
QUESTION TO ASK:

"What happens when a Spring service method annotated with @Transactional calls another method in the same class that is also annotated with @Transactional(propagation = REQUIRES_NEW)?"

EXPECTED ANSWER:

Spring commonly uses proxies to apply transaction behaviour.

When a method calls another method through this or ordinary internal method invocation, the call does not pass through the Spring proxy.

Therefore, the inner REQUIRES_NEW annotation is generally not applied.

A separate Spring bean invocation through its proxy can apply the new transaction.

FOLLOW-UP: "What happens if an unchecked exception occurs inside a transactional method?"

Expected: By default, Spring rolls back on unchecked exceptions (RuntimeException and Error), but not on checked exceptions unless configured.

LISTEN FOR: Spring proxy, AOP, transaction boundary, self-invocation, propagation, rollback rules.

RED FLAGS: Says @Transactional works automatically on every method call regardless of proxy behaviour.
D. SQL and Database – 3 minutes
SQL exercise A
QUESTION TO ASK:

"You have an Employee table. Write a query to find the second-highest distinct salary."

Sample table:
employee_id	name	salary
1	Arun	50000
2	Ravi	80000
3	Kiran	80000
4	Manoj	60000
EXPECTED SQL:
SELECT MAX(salary) AS second_highest
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);


EXPECTED OUTPUT:
second_highest
60000
EXPLANATION: First find the highest salary, then find the maximum salary below that value.

FOLLOW-UP: "How would you return the top two distinct salaries?"

Expected: Use DENSE_RANK() or a distinct salary subquery with appropriate ordering and limiting.

LISTEN FOR: MAX, subquery, DISTINCT, ranking functions.

RED FLAGS: Uses LIMIT 1 OFFSET 1 without handling duplicate salaries when asked for distinct salary.
E. Apache Kafka – 3 minutes
Main question A3
QUESTION TO ASK:

"A Kafka consumer processes an order successfully, but crashes before committing the offset. What happens when it restarts?"

EXPECTED ANSWER:

Kafka may deliver the same message again because the offset was not committed.

This can lead to duplicate business processing.

Solutions include:
- Idempotent consumer logic.
- Unique order/event ID.
- Database uniqueness constraints.
- Atomic database transaction where appropriate.
- Carefully designed offset commit strategy.
FOLLOW-UP: "How would you prevent the same order from being processed twice?"

LISTEN FOR: At-least-once delivery, offset, duplicate processing, idempotency.

RED FLAGS: Claims Kafka guarantees exactly-once processing automatically across Kafka and an external database.
F. AWS – 2 minutes
QUESTION TO ASK:

"You have deployed a Spring Boot application on AWS ECS. Suddenly, users report that the API is unavailable. What would you investigate?"

EXPECTED ANSWER:
- ECS task health and task restarts.
- CloudWatch application and container logs.
- CPU and memory utilization.
- Load balancer health checks.
- Security groups and networking.
- Database connectivity.
- Recent deployment/configuration changes.
- Auto Scaling and desired task count.
FOLLOW-UP: "Where would you securely store database credentials?"

Expected: AWS Secrets Manager or Systems Manager Parameter Store with appropriate IAM access.

RED FLAGS: Only says restart the application.
G. System Design – 3 minutes
QUESTION TO ASK:

"How would you design a basic Order Management System using Spring Boot and Kafka?"

EXPECTED ARCHITECTURE:
Client / REST API

Order Service

Order Database

Kafka – Order Created Event

Payment Service

Notification Service



EXPECTED ANSWER:
- REST endpoint accepts an order.
- Order service validates and persists the order.
- Kafka publishes an order-created event.
- Payment and notification services consume events independently.
- Each service owns its database or data boundary.
- Retry and duplicate handling are required.
- Monitoring tracks failed events and consumer lag.
FOLLOW-UP: "What happens if payment succeeds but updating the order status fails?"

Expected: Discuss eventual consistency, retries, idempotency and Saga/compensation patterns.

RED FLAGS: Says all services must share one database and one synchronous transaction.
H. Live Java coding – 5 minutes
Coding exercise A
Candidate-facing question
QUESTION TO ASK:

"You receive a list of financial transactions. Each transaction contains a transaction ID and amount. Find the transaction IDs that occur more than once."

Sample input:
T101, 500
T102, 200
T101, 500
T103, 700
T102, 200
T104, 100


Expected output:
[T101, T102]


"Please write a Java 8 solution using Collections or Streams."
Interviewer answer – do not show before coding
List<String> duplicateIds =
    transactions.stream()
        .collect(Collectors.groupingBy(
            Transaction::getId,
            Collectors.counting()
        ))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() > 1)
        .map(Map.Entry::getKey)
        .collect(Collectors.toList());


Explanation:
1. Group transactions by ID.
2. Count occurrences.
3. Filter IDs with count greater than one.
4. Collect the duplicate IDs.
Time complexity: O(n) expected, assuming normal hash-map behaviour.

Space complexity: O(n).

Edge cases: Empty list, null input, null IDs, three or more occurrences, duplicate IDs with different amounts.

FOLLOW-UP 1: "How would you solve this without Streams?"

Expected: Use a HashMap or HashSet.

FOLLOW-UP 2: "How would you make this suitable for Java 17?"

Expected: Use records for immutable transaction data, where appropriate. Records became final in Java 16.
PART 3 – Candidate 2: Interview Set B
Set B
30 minutes · Intermediate–Advanced

A. Introduction – 2 minutes
QUESTION TO ASK:

"Describe a production issue you personally resolved in your current Java application. What was the root cause and how did you fix it?"

EXPECTED ANSWER:

A strong answer follows this structure:
1. Problem and business impact.
2. Candidate's personal responsibility.
3. Investigation and diagnostic tools.
4. Root cause.
5. Code/configuration change.
6. Testing and final result.
FOLLOW-UP: "How did you confirm the issue was permanently resolved?"

RED FLAGS: Cannot identify the root cause or explain how the fix was validated.
B. Core Java – 6 minutes
Main question B1
QUESTION TO ASK:

"What is the difference between map() and flatMap() in Java Streams? Explain using a practical example."

EXPECTED ANSWER:
- map() transforms each input into one output.
- flatMap() transforms each input into a stream and flattens multiple streams into one.
Example:
List<List<String>> teams = Arrays.asList(
    Arrays.asList("Arun", "Ravi"),
    Arrays.asList("Kiran", "Manoj")
);

List<String> employees = teams.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList());


Output:
[Arun, Ravi, Kiran, Manoj]


FOLLOW-UP: "Can you give an example where map produces a nested collection but flatMap removes the nesting?"

Expected: Converting List<List<Order>> into List<Order>.

LISTEN FOR: Transformation, one-to-one mapping, flattening, nested collections.

RED FLAGS: Says both methods perform exactly the same operation.

Optional advanced question: "How does CompletableFuture help in a Java application?"

Expected: Supports asynchronous composition and execution, allowing tasks to be chained and combined without blocking the calling thread unnecessarily.
C. Spring and Spring Boot – 5 minutes
Main question B2
QUESTION TO ASK:

"Your Spring Boot API is taking five seconds to respond in production, whereas it responds quickly in your local environment. How would you investigate?"

EXPECTED ANSWER:

A systematic approach:
1. Check application logs and request traces.
2. Measure API execution time.
3. Check database query duration.
4. Inspect SQL execution plans.
5. Look for N+1 queries.
6. Check connection pool saturation.
7. Review CPU, memory and garbage collection.
8. Check external service latency.
9. Compare production configuration with local configuration.
FOLLOW-UP: "How would you identify an N+1 query problem?"

Expected: Enable SQL logging or use APM/query monitoring and identify repeated queries triggered by loading associated entities.

LISTEN FOR: Profiling, metrics, SQL logs, APM, Hibernate, connection pools.

RED FLAGS: Immediately recommends increasing server memory without investigation.
D. SQL and Database – 3 minutes
SQL exercise B
QUESTION TO ASK:

"Find customers who have placed more than one order."

Tables:

Customers
customer_id	name
1	Arun
2	Ravi
3	Kiran
Orders
order_id	customer_id	amount
101	1	500
102	1	700
103	2	300
104	1	200
105	3	400
EXPECTED SQL:
SELECT c.customer_id,
       c.name,
       COUNT(o.order_id) AS order_count
FROM Customers c
JOIN Orders o
  ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING COUNT(o.order_id) > 1;


EXPECTED OUTPUT:
customer_id	name	order_count
1	Arun	3
FOLLOW-UP: "What is the difference between WHERE and HAVING?"

Expected: WHERE filters rows before grouping; HAVING filters groups after aggregation.

RED FLAGS: Cannot explain GROUP BY or uses WHERE to filter aggregate results directly.
E. Apache Kafka – 3 minutes
Main question B3
QUESTION TO ASK:

"Suppose a Kafka topic has three partitions, but your consumer group has five consumers. What happens?"

EXPECTED ANSWER:
- Within a consumer group, each partition is assigned to at most one consumer at a time.
- Only three consumers can actively consume those three partitions.
- The other two consumers remain idle.
- Adding consumers beyond the partition count does not increase parallelism for that group.
FOLLOW-UP: "How would you increase the processing parallelism?"

Expected: Increase the number of partitions, considering ordering and key distribution implications.

LISTEN FOR: Partitions, consumer groups, partition assignment, parallelism, ordering.

RED FLAGS: Says all five consumers will process the same partition simultaneously within the same group.
F. AWS – 2 minutes
QUESTION TO ASK:

"How would you monitor a Spring Boot application running on an AWS EC2 instance?"

EXPECTED ANSWER:
- CloudWatch metrics for CPU, network and other system metrics.
- CloudWatch Logs for application logs, using an appropriate agent or log pipeline.
- Spring Boot Actuator health endpoints.
- Load balancer health checks, if applicable.
- Alerts for resource thresholds and application failures.
FOLLOW-UP: "How would you securely allow the application to access S3?"

Expected: IAM role attached to the EC2 instance, with least-privilege permissions.

RED FLAGS: Hardcodes AWS access keys in application.properties.
G. System Design – 3 minutes
QUESTION TO ASK:

"Design a simple Payment Processing Service. How would you prevent the same payment from being processed twice?"

EXPECTED ARCHITECTURE:
- Client sends payment request.
- Payment API validates request.
- Idempotency key identifies duplicate requests.
- Payment record is persisted.
- Payment processor communicates with payment gateway.
- Status is updated.
- Events can be published through Kafka.
- Retry and reconciliation processes handle failures.
FOLLOW-UP: "What happens if the payment gateway processes the payment but your application times out?"

Expected: Do not blindly retry a new payment. Query the gateway using the transaction/reference ID, reconcile status and use idempotency.

RED FLAGS: Assumes a network timeout means the payment definitely failed.
H. Live Java coding – 5 minutes
Coding exercise B
Candidate-facing question
QUESTION TO ASK:

"You have a list of employees with employee name, department and salary. Group the employees by department and find the highest-paid employee in each department."

Sample input:
Employee	Department	Salary
Arun	IT	60000
Ravi	HR	45000
Kiran	IT	80000
Manoj	HR	50000
Expected output:
IT -> Kiran, 80000
HR -> Manoj, 50000


Interviewer answer
Assume an Employee class with getters.
Map<String, Optional<Employee>> result =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.maxBy(
                Comparator.comparing(
                    Employee::getSalary
                )
            )
        ));


To display results:
result.forEach((department, employee) ->
    employee.ifPresent(e ->
        System.out.println(
            department + " -> " +
            e.getName() + ", " + e.getSalary()
        )
    )
);


Explanation: Group employees by department and find the employee with the maximum salary in each group.

Time complexity: O(n), expected.

Space complexity: O(k) for department results, excluding input storage, where k is the number of departments.

Edge cases: Empty list, null department, equal salaries, negative salaries, null salary values if the model permits them.

FOLLOW-UP 1: "How would you return the top two employees per department?"

Expected: Use grouping followed by sorting or a bounded top-two collection per group.

FOLLOW-UP 2: "How could a Java 17 record help here?"

Expected:
record Employee(
    String name,
    String department,
    double salary
) {}


Records reduce boilerplate for data carrier classes.
PART 4 – Candidate 3: Interview Set C
Set C
30 minutes · Intermediate–Advanced

A. Introduction – 2 minutes
QUESTION TO ASK:

"Have you personally implemented a Kafka producer or consumer? Explain the business requirement and how you implemented it."

EXPECTED ANSWER:
- Producer sends events to a topic.
- Consumer subscribes and processes messages.
- Explain topic and partition selection.
- Describe serialization/deserialization.
- Explain offset management.
- Describe retries and failures.
FOLLOW-UP: "How did you handle a message that repeatedly failed processing?"

RED FLAGS: Knows Kafka terminology but cannot describe the producer/consumer implementation.
B. Core Java – 6 minutes
Main question C1
QUESTION TO ASK:

"What are virtual threads in Java 21? How are they different from platform threads, and when would you use them?"

EXPECTED ANSWER:

Platform threads are traditional JVM threads mapped closely to operating-system threads.

Virtual threads are lightweight threads managed by the JVM. They allow applications to support many concurrent tasks, especially when those tasks spend time waiting for I/O.

Example:
try (var executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    executor.submit(() -> {
        callExternalService();
    });
}


Advantages:
- Lightweight compared with platform threads.
- Supports high concurrency.
- Useful for blocking I/O workloads.
- Allows simpler thread-per-task programming.
Limitations:
- Does not make CPU-intensive work faster.
- Does not remove database connection limits.
- External services can still become bottlenecks.
- Developers should avoid unnecessarily pinning virtual threads.
FOLLOW-UP: "Would replacing a fixed thread pool with virtual threads automatically improve every Spring Boot application?"

Expected: No. Benefits depend on workload. CPU-bound applications generally do not gain throughput simply by using more virtual threads.

LISTEN FOR: JVM-managed, lightweight, I/O-bound, concurrency, CPU-bound, resource limits.

RED FLAGS: Says virtual threads make Java code execute faster in every situation.

Optional question: "What are records and sealed classes?"

Expected: Records are concise data carriers; sealed classes restrict permitted subclasses.
C. Spring and Spring Boot – 5 minutes
Main question C2
QUESTION TO ASK:

"What is the N+1 query problem in Hibernate, and how would you solve it?"

EXPECTED ANSWER:

Suppose an application loads 100 orders and then accesses the customer associated with each order.

It might execute:
- One query to fetch all orders.
- One additional query for each customer's data.
That produces 101 queries.

Possible solutions:
- JOIN FETCH.
- Entity graphs.
- DTO projections.
- Batch fetching.
- Appropriate query design.
Example:
@Query("""
    SELECT o
    FROM Order o
    JOIN FETCH o.customer
    """)
List<Order> findOrdersWithCustomers();


FOLLOW-UP: "Would changing every relationship from LAZY to EAGER solve this problem?"

Expected: No. It may create unnecessary data loading and additional performance issues. Fetch strategy should be selected based on use case.

LISTEN FOR: Hibernate, lazy loading, fetch join, entity graph, query count.

RED FLAGS: Says EAGER loading is always the best solution.
D. SQL and Database – 3 minutes
SQL exercise C
QUESTION TO ASK:

"Find the total sales amount for each customer, but display only customers whose total sales exceed 1,000."

Tables:
order_id	customer_id	amount
101	1	500
102	1	700
103	2	300
104	2	400
105	3	1500
EXPECTED SQL:
SELECT customer_id,
       SUM(amount) AS total_sales
FROM Orders
GROUP BY customer_id
HAVING SUM(amount) > 1000;


EXPECTED OUTPUT:
customer_id	total_sales
1	1200
3	1500
FOLLOW-UP: "How would you find the highest-value order for each customer?"

Expected: ROW_NUMBER() over a partition by customer ID, ordered by amount descending, or another suitable ranking approach.

RED FLAGS: Cannot explain aggregation or HAVING.
E. Apache Kafka – 3 minutes
Main question C3
QUESTION TO ASK:

"Your Kafka consumer is processing messages slower than producers are publishing them. Consumer lag keeps increasing. How would you investigate and fix it?"

EXPECTED ANSWER:

Investigate:
1. Consumer lag by partition.
2. Processing time per message.
3. Database/API dependency latency.
4. Consumer CPU and memory.
5. Partition distribution and hot keys.
6. Error and retry rates.
Possible improvements:
- Optimize message processing.
- Batch database operations.
- Increase consumer instances up to available partition parallelism.
- Increase partitions where appropriate.
- Improve downstream service performance.
FOLLOW-UP: "What if one partition has much higher lag than the others?"

Expected: Investigate uneven key distribution or a hot partition.

LISTEN FOR: Lag, partitions, throughput, consumer instances, backpressure.

RED FLAGS: Only recommends adding more consumers without considering partition count.
F. AWS – 2 minutes
QUESTION TO ASK:

"How would you deploy a Spring Boot application using ECS, and what is the role of a load balancer?"

EXPECTED ANSWER:
- Package the application into a Docker image.
- Push the image to Amazon ECR.
- Configure ECS service and task definition.
- Run tasks on ECS infrastructure.
- Configure IAM permissions, networking and secrets.
- Use an Application Load Balancer to distribute traffic.
- Configure health checks and scaling.
FOLLOW-UP: "What is the difference between ECS and EKS?"

Expected: ECS is AWS's container orchestration service; EKS is managed Kubernetes.

RED FLAGS: Cannot explain the deployment sequence or container basics.
G. System Design – 3 minutes
QUESTION TO ASK:

"How would you design a Notification Service that sends email and SMS notifications to customers?"

EXPECTED ANSWER:
- Notification REST API or event consumer.
- Kafka or SQS as an asynchronous queue.
- Notification workers.
- Email/SMS provider integration.
- Retry mechanism and dead-letter handling.
- Notification status database.
- Idempotency to prevent duplicate notifications.
- Monitoring and delivery tracking.
FOLLOW-UP: "What happens if the email provider is unavailable for 30 minutes?"

Expected: Retry with backoff, retain messages, dead-letter failed messages after a configured limit, and monitor recovery.

RED FLAGS: Makes the order API wait synchronously for every email/SMS delivery.
H. Live Java coding – 5 minutes
Coding exercise C
Candidate-facing question
QUESTION TO ASK:

"Given a string, find the first non-repeating character."

Input:
swiss


Expected output:
w


Interviewer answer
public static Character firstNonRepeating(
        String input) {

    Map<Character, Long> counts =
        input.chars()
            .mapToObj(c -> (char) c)
            .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()
            ));

    return counts.entrySet()
        .stream()
        .filter(e -> e.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst()
        .orElse(null);
}


Explanation:
1. Convert characters into a stream.
2. Group characters in insertion order.
3. Count their occurrences.
4. Find the first character with count one.
LinkedHashMap preserves insertion order.

Time complexity: O(n), expected.

Space complexity: O(k), where k is the number of distinct characters.

Edge cases: Empty string, all repeating characters, case sensitivity, spaces, Unicode characters. The chars() approach processes UTF-16 code units, not full Unicode code points.

FOLLOW-UP 1: "How would you solve this without Streams?"

Expected: Use a LinkedHashMap and two passes.

FOLLOW-UP 2: "How would you handle case-insensitive input?"

Expected: Normalize the input using a defined case-conversion strategy before processing.
PART 5 – Candidate 4: Interview Set D
Set D
30 minutes · Intermediate–Advanced

A. Introduction – 2 minutes
QUESTION TO ASK:

"What technical improvement have you introduced in your current or previous project? What was the original problem and what changed after your implementation?"

EXPECTED ANSWER:

Examples:
- Reduced database query count.
- Improved API response time.
- Implemented asynchronous processing.
- Improved logging and monitoring.
- Automated deployment.
- Reduced production failures.
FOLLOW-UP: "How did you measure the improvement?"

RED FLAGS: Claims improvement without evidence or personal contribution.
B. Core Java – 6 minutes
Main question D1
QUESTION TO ASK:

"What is the difference between HashMap and ConcurrentHashMap? Suppose multiple threads update a shared map. Which would you use and why?"

EXPECTED ANSWER:

HashMap:
- Not thread-safe.
- Concurrent modification by multiple threads can cause race conditions.
- Suitable for ordinary single-threaded or externally synchronized use.
ConcurrentHashMap:
- Designed for concurrent access.
- Supports concurrent reads and updates.
- Uses fine-grained internal concurrency mechanisms.
- Does not allow null keys or null values.
- Individual atomic operations do not automatically make a multi-step business operation atomic.
Example:
ConcurrentHashMap<String, Integer> counts =
    new ConcurrentHashMap<>();

counts.merge("ORDER", 1, Integer::sum);


FOLLOW-UP: "Is this operation thread-safe?"
if (!map.containsKey("A")) {
    map.put("A", 1);
}


Expected: The two operations together are not atomic. Use putIfAbsent() or computeIfAbsent() as appropriate.

LISTEN FOR: Thread safety, atomic operations, race conditions, synchronization.

RED FLAGS: Says ConcurrentHashMap locks the entire map for every operation or makes all multi-step operations automatically safe.

Optional question: "What are the main differences between Java 17 and Java 21?"

Expected: Java 21 introduces finalized virtual threads, record patterns, pattern matching for switch and sequenced collections, among other improvements.
C. Spring and Spring Boot – 5 minutes
Main question D2
QUESTION TO ASK:

"How does Spring Boot auto-configuration work? How does Spring decide which beans to create?"

EXPECTED ANSWER:
- Spring Boot uses auto-configuration classes.
- Configuration is activated based on conditions.
- Conditions may check classpath, existing beans and configuration properties.
- @ConditionalOnClass, @ConditionalOnMissingBean and related annotations are commonly used.
- Developers can override default configurations by defining their own beans.
FOLLOW-UP: "What happens if you define your own DataSource bean?"

Expected: Auto-configuration that backs off when an appropriate existing bean is present may no longer create its default DataSource.

LISTEN FOR: Auto-configuration, classpath, conditional beans, starters, configuration properties.

RED FLAGS: Says Spring Boot automatically creates every possible bean without conditions.
D. SQL and Database – 3 minutes
SQL exercise D
QUESTION TO ASK:

"Find the highest salary employee in each department."

Table:
employee_id	name	department	salary
1	Arun	IT	60000
2	Ravi	HR	45000
3	Kiran	IT	80000
4	Manoj	HR	55000
5	Suresh	IT	75000
EXPECTED SQL:
SELECT employee_id,
       name,
       department,
       salary
FROM (
    SELECT e.*,
           ROW_NUMBER() OVER (
               PARTITION BY department
               ORDER BY salary DESC, employee_id
           ) AS rn
    FROM Employee e
) ranked
WHERE rn = 1;


EXPECTED OUTPUT:
employee_id	name	department	salary
3	Kiran	IT	80000
4	Manoj	HR	55000
EXPLANATION: Partition employees by department and rank salaries within each department.

FOLLOW-UP: "What is the difference between ROW_NUMBER, RANK and DENSE_RANK?"

Expected:
- ROW_NUMBER assigns unique sequential numbers.
- RANK gives tied rows the same rank and leaves gaps.
- DENSE_RANK gives tied rows the same rank without gaps.
RED FLAGS: Cannot explain window functions.
E. Apache Kafka – 3 minutes
Main question D3
QUESTION TO ASK:

"How would you handle messages that repeatedly fail in a Kafka consumer?"

EXPECTED ANSWER:
- Configure retry policies.
- Use bounded retries and backoff.
- Distinguish transient failures from permanent failures.
- Route exhausted failures to a Dead Letter Topic (DLT).
- Record error details and original message metadata.
- Monitor failed message volume.
- Provide a controlled replay mechanism.
FOLLOW-UP: "Should you retry every exception?"

Expected: No. Validation failures may be permanent; temporary network or service failures may be retryable.

LISTEN FOR: Retry, exponential backoff, DLT, error classification, observability.

RED FLAGS: Infinite retries or silently discarding failed messages.
F. AWS – 2 minutes
QUESTION TO ASK:

"How do you manage database passwords and AWS access permissions in a production application?"

EXPECTED ANSWER:
- Secrets Manager or Parameter Store for sensitive configuration.
- IAM roles rather than hardcoded access keys.
- Least-privilege permissions.
- Encryption at rest and in transit.
- Secret rotation where supported and appropriate.
- Avoid secrets in Git repositories, logs and Docker images.
FOLLOW-UP: "What happens if the application has no permission to read a secret?"

Expected: AWS returns an authorization failure; investigate IAM policy, role attachment, resource policy and encryption key permissions.

RED FLAGS: Stores production passwords in source code.
G. System Design – 3 minutes
QUESTION TO ASK:

"Design a simple URL Shortener. What components and database structure would you use?"

EXPECTED ANSWER:
- REST API accepts long URL.
- Generate a unique short code.
- Store short code and original URL in a database.
- Redirect endpoint looks up the short code.
- Cache popular mappings using Redis.
- Add expiration and abuse protection if required.
- Monitor request rate and availability.
Possible table:
short_code	original_url	created_at
FOLLOW-UP: "How would you avoid generating duplicate short codes?"

Expected: Unique database constraint, collision detection and regeneration; or a suitably designed ID-generation strategy.

RED FLAGS: Uses random codes without considering uniqueness or collision handling.
H. Live Java coding – 5 minutes
Coding exercise D
Candidate-facing question
QUESTION TO ASK:

"You receive a list of customer IDs representing completed orders. Find the customer ID with the highest number of orders. If two customers have the same count, return either one and explain your tie-breaking approach."

Input:
C101, C102, C101, C103, C101, C102


Expected output:
C101


Interviewer answer
public static String findTopCustomer(
        List<String> customerIds) {

    return customerIds.stream()
        .collect(Collectors.groupingBy(
            Function.identity(),
            Collectors.counting()
        ))
        .entrySet()
        .stream()
        .max(Map.Entry.comparingByValue())
        .map(Map.Entry::getKey)
        .orElse(null);
}


Explanation:
1. Group orders by customer ID.
2. Count the orders for each customer.
3. Find the entry with the highest count.
4. Return its customer ID.
Time complexity: O(n), expected.

Space complexity: O(k), where k is the number of distinct customers.

Edge cases: Empty list, null list, null customer IDs, tied counts, very large datasets.

FOLLOW-UP 1: "How would you return all customers tied for the highest order count?"

Expected: Find the maximum count, then filter all entries having that count.

FOLLOW-UP 2: "How would you handle millions of records?"

Expected: Discuss database aggregation, streaming/batching, distributed aggregation and memory limits instead of loading everything into one in-memory collection.
PART 6 – Common Interview Evaluation Scorecard
Use exactly the same scorecard for all four candidates.
1. Evaluation weightage
Technical skill	Weight
Core Java – 8, 17 and 21	20%
Spring and Spring Boot	15%
SQL and Database	10%
Apache Kafka	10%
AWS	8%
System Design	12%
Coding and Problem Solving	20%
Practical Experience and Communication	5%
Total	100%
2. Rating scale
Rating	Description
1	Poor – Cannot explain basic concepts
2	Below expectations – Mostly theoretical
3	Meets expectations – Good working knowledge
4	Strong – Good practical experience
5	Excellent – Deep understanding and strong engineering judgment
3. Interactive candidate scorecard
You can use the following scorecard independently for each candidate. Enter ratings from 1 to 5.
Candidate evaluation
Candidate 1 – Set ACore Java

20% weight

12345


12.0


Spring / Spring Boot

15% weight

12345


9.0


SQL / Database

10% weight

12345


6.0


Apache Kafka

10% weight

12345


6.0


AWS

8% weight

12345


4.8


System Design

12% weight

12345


7.2


Coding / Problem Solving

20% weight

12345


12.0


Practical Experience / Communication

5% weight

12345


3.0


Weighted score
60.0 / 100

AUTOMATIC RECOMMENDATION

Borderline

Interviewer observations

 Copy evaluationThe score is calculated as Σ (rating ÷ 5 × weightage). The recommendation is a provisional threshold-based result; apply the practical-experience and coding gates below before shortlisting.
4. How to interpret the overall score
Weighted score	Recommendation
80–100	Strongly Recommended
70–79.9	Recommended
60–69.9	Borderline
Below 60	Not Recommended
Important shortlisting safeguards:
- A coding score below 3/5 should normally prevent a Level 2 recommendation.
- A practical experience score below 3/5 should trigger additional validation.
- A candidate scoring highly in theory but struggling with basic implementation should not receive a strong recommendation.
- Do not compensate for poor coding ability simply because the candidate knows many AWS or Kafka terms.
5. Consolidated four-candidate comparison
Fill this table after completing all interviews.
Evaluation	Candidate 1	Candidate 2	Candidate 3	Candidate 4
Core Java / 5				
Spring / 5				
SQL / 5				
Kafka / 5				
AWS / 5				
System Design / 5				
Coding / 5				
Experience / 5				
Total / 100				
Recommendation				
PART 7 – Level 2 Shortlisting Guidelines
1. What should a Lead Java Developer know?
For this position, I recommend evaluating candidates across these seven engineering capabilities.
Core Java expertise

Must understand Collections, Streams, concurrency, JVM and Java 8/17/21 features.

Critical

Spring Boot development

Must be able to build and troubleshoot enterprise REST applications.

Critical

Independent coding

Must translate requirements into working, readable and maintainable code.

Critical

Database knowledge

Must understand joins, indexes, query optimization and transactions.


Kafka and distributed systems

Should understand event processing, ordering, retries and idempotency.


AWS and deployment

Should have practical exposure to deployment, monitoring, IAM and troubleshooting.


System design

Should understand microservices, scalability, reliability and service communication.



2. Additional technical reference for you
These are useful points to keep in mind when candidates give answers or ask follow-up questions.
Core Java – quick interviewer reference
Concept	Expected understanding
Functional interface	Interface with one abstract method; can use @FunctionalInterface
Optional	Represents a value that may be absent; avoid blindly using get()
reduce()	Combines stream elements into one result
CompletableFuture	Supports asynchronous computation and composition
Parallel streams	Can improve suitable CPU-intensive workloads but may introduce overhead and ordering concerns
ArrayList vs LinkedList	ArrayList provides efficient indexed access; LinkedList has costly indexed traversal
JVM heap	Stores objects and arrays
JVM stack	Holds method frames and local variables per thread
Garbage collection	Reclaims unreachable objects
Memory leak	Objects remain reachable even when no longer useful
ExecutorService	Manages task execution using thread pools
synchronized	Provides mutual exclusion and memory visibility guarantees
ConcurrentHashMap	Supports concurrent map operations
Important advanced question: Why should equals() and hashCode() be implemented consistently?

Expected: If two objects are equal according to equals(), they must return the same hash code. Otherwise, hash-based collections can behave incorrectly.
Spring – quick interviewer reference
Concept	Expected understanding
IoC	Spring manages object creation and dependencies
DI	Dependencies are provided to a class
Constructor injection	Preferred for mandatory dependencies and easier testing
'@Component	Generic Spring-managed component
'@Service	Service-layer stereotype
'@Repository	Persistence-layer stereotype, with exception translation support
Singleton scope	One bean instance per Spring container
Prototype scope	New instance requested from the container
Spring AOP	Cross-cutting behaviour such as transactions
REQUIRED	Joins existing transaction or creates one
REQUIRES_NEW	Suspends existing transaction and creates a new one
READ COMMITTED	Prevents dirty reads; non-repeatable reads may occur
SERIALIZABLE	Strongest standard isolation level, with lower concurrency potential
Circular dependency	Two or more beans depend on each other, creating a dependency cycle
Important: @Transactional is usually proxy-based. Also, transaction rollback behaviour depends on exception type and configured rollback rules.
Spring Boot – quick interviewer reference
Ask about these if the candidate gives a vague answer:
- How do you configure multiple profiles?
- What is the purpose of Spring Boot Actuator?
- How do you validate request payloads?
- How do you handle global exceptions?
- How do you write integration tests?
- How do you prevent N+1 queries?
- How do you configure database connection pools?
A good candidate should be familiar with:
- application-dev.yml
- application-prod.yml
- @Profile
- @RestControllerAdvice
- @ExceptionHandler
- @Valid
- @SpringBootTest
- MockMvc
- Actuator health and metrics endpoints.
SQL – quick interviewer reference
Concept	What to expect
INNER JOIN	Matching rows from both tables
LEFT JOIN	All left-table rows and matching right-table rows
Index	Helps locate rows faster, with storage and write overhead
Composite index	Index involving multiple columns; column order matters
EXPLAIN	Shows the database execution plan
ACID	Atomicity, Consistency, Isolation, Durability
Deadlock	Transactions wait on each other's locked resources
Optimistic locking	Uses version checking to detect conflicting updates
Pessimistic locking	Uses database locks to control concurrent access
Pagination	LIMIT/OFFSET or keyset pagination
Advanced follow-up: "Why can an index sometimes make an application slower?"

Expected: Indexes consume storage and add maintenance work during inserts, updates and deletes. Poorly selected indexes may not improve a query.
Kafka – quick interviewer reference
Concept	What to expect
Topic	Logical message category
Partition	Unit of parallelism and ordering
Consumer group	Group of consumers sharing partition assignments
Offset	Position of a message within a partition
Replication	Maintains copies for fault tolerance
At-most-once	Messages may be lost, but are not redelivered after committed processing
At-least-once	Messages may be delivered again
Exactly-once	Kafka transactions can provide exactly-once processing within supported Kafka workflows; external systems need additional coordination
Idempotency	Repeated processing produces the same intended business result
Consumer lag	Difference between the latest available offset and the consumer's progress
AWS – quick interviewer reference
A good senior developer should understand the purpose of these services:
AWS service	Primary use
EC2	Virtual servers
ECS	Container orchestration
EKS	Managed Kubernetes
Lambda	Serverless execution
S3	Object storage
RDS	Managed relational databases
IAM	Access and permissions
CloudWatch	Logs, metrics and alarms
ALB	HTTP/HTTPS load balancing
Auto Scaling	Adjust capacity based on demand
Secrets Manager	Secure secret storage and rotation
SQS	Message queue
SNS	Pub/sub messaging and notifications
3. Level 2 shortlisting decision
Use these practical rules alongside the weighted score.
Strongly Recommended
80–100 marks
- Coding score at least 4/5.
- Core Java at least 4/5.
- Strong practical project experience.
- Can explain production troubleshooting.
- Good understanding of Spring, databases and distributed systems.

Recommended
70–79.9 marks
- Coding score at least 3/5.
- Core Java at least 3/5.
- Demonstrates genuine hands-on experience.
- Has reasonable knowledge of Kafka, AWS and system design.

Borderline
60–69.9 marks
- Some good technical knowledge.
- Gaps in coding or practical implementation.
- Needs deeper technical validation in Level 2.

Not Recommended
Below 60 marks
- Weak fundamentals.
- Cannot independently solve coding problems.
- Mostly theoretical knowledge.
- Cannot explain personal project contributions.


4. Final five-minute evaluation checklist
Before recommending a candidate, consider these questions:
Final interviewer checklist
0/10 completed

[ ] Candidate explained their current project architecture clearly.
[ ] Candidate demonstrated strong Core Java fundamentals.
[ ] Candidate understood Java 8 Streams and modern Java features.
[ ] Candidate understood Spring dependency injection and transactions.
[ ] Candidate demonstrated practical SQL knowledge.
[ ] Candidate understood Kafka delivery, offsets and duplicate handling.
[ ] Candidate demonstrated actual AWS exposure.
[ ] Candidate explained a reasonable system design.
[ ] Candidate independently wrote logically correct Java code.
[ ] Candidate explained personal technical contributions and production issues.

5. My recommendation for conducting your four interviews
Since you have four interviews scheduled on the same day, I recommend this approach:
1. Keep the interview timer visible.
2. Use only the primary question initially.
3. Ask the optional follow-up only if the candidate answers quickly.
4. Do not reveal coding solutions during the exercise.
5. Record observations immediately after each interview.
6. Evaluate each candidate independently before comparing them.
One particularly important point: For a Lead Java Developer, I would give more importance to Core Java, Spring Boot, independent coding and production troubleshooting than to memorizing every AWS service or Java 21 feature.

A candidate who can independently develop, debug, optimize and explain an enterprise application is more valuable than someone who can recite definitions of 50 technologies.

You now have four different interview scripts, four Java coding exercises, four SQL exercises, a common weighted scorecard and shortlisting criteria.

My suggestion: Use the scripts in order (A, B, C and D), and avoid changing the difficulty based on how confident or communicative a candidate appears.

Good luck with your four interviews!
