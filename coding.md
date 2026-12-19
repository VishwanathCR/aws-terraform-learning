# **Lead Java Developer – Common Coding Question & Answer Bank for All 4 Candidates**

This is a reusable technical interview question bank for all four candidates, each having approximately 7+ years of experience.

The objective is to evaluate whether candidates can independently develop, debug and maintain enterprise-grade Java applications, rather than simply explain Java concepts.

I've structured this as an interviewer reference guide with:

- Coding questions.
- Complete expected Java solutions.
- Expected outputs.
- Follow-up questions.
- What to look for in an experienced Lead Java Developer.
- Difficulty levels to help you select questions interchangeably.

**Technology coverage:** Core Java, Java 8, Java 17, Java 21, Collections, Streams, Multithreading, Virtual Threads, Spring Boot, SQL, Kafka and real-world backend problems.

# **1. Core Java coding questions**

## **Q1. Find duplicate elements in an integer list**

Easy – Must ask

**Question:** Given a list of integers, find all duplicate numbers.

Input:

```
List<Integer> numbers = Arrays.asList(
    1, 2, 3, 4, 2, 5, 3, 6
);
```

Expected output:

```
[2, 3]
```

**Expected answer – Java 8:**

```
public static Set<Integer> findDuplicates(
        List<Integer> numbers) {

    Set<Integer> seen = new HashSet<>();
    Set<Integer> duplicates = new HashSet<>();

    for (Integer number : numbers) {
        if (!seen.add(number)) {
            duplicates.add(number);
        }
    }

    return duplicates;
}
```

**Alternative using Streams:**

```
Set<Integer> seen = new HashSet<>();

Set<Integer> duplicates = numbers.stream()
    .filter(n -> !seen.add(n))
    .collect(Collectors.toSet());
```

**Expected complexity:** O(n) average time and O(n) space.

**Follow-up questions:**

1. Why use HashSet?
2. Can you preserve the order of duplicates?
3. What happens if the list contains null?
4. Can you solve this using Java 8 Streams?

**Lead-level expectation:** Understands HashSet internals, hashing, equality and time complexity.

## **Q2. Find the first non-repeated character in a string**

Easy–Medium

Input:

```
String input = "swiss";
```

Expected output:

```
w
```

**Expected answer:**

```
public static Character firstNonRepeated(
        String input) {

    Map<Character, Integer> frequency =
        new LinkedHashMap<>();

    for (char c : input.toCharArray()) {
        frequency.merge(c, 1, Integer::sum);
    }

    return frequency.entrySet()
        .stream()
        .filter(e -> e.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst()
        .orElse(null);
}
```

**Follow-up questions:**

- Why LinkedHashMap instead of HashMap?
- What is the time complexity?
- How would you handle Unicode characters?

**Lead-level expectation:** Understands insertion order, frequency maps and character encoding limitations.

## **Q3. Find the second-highest distinct number in an array**

Easy – Must ask

Input:

```
int[] numbers = {10, 20, 40, 30, 40, 50};
```

Expected output:

```
40
```

**Expected answer – Java 8:**

```
int result = Arrays.stream(numbers)
    .distinct()
    .boxed()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElseThrow(() ->
        new IllegalArgumentException(
            "Second highest value not found"
        )
    );

System.out.println(result);
```

**Optimized solution without sorting:**

```
public static int secondHighest(int[] arr) {

    Integer highest = null;
    Integer second = null;

    for (int n : arr) {

        if (highest == null || n > highest) {
            second = highest;
            highest = n;
        } else if (n < highest &&
                   (second == null || n > second)) {
            second = n;
        }
    }

    if (second == null) {
        throw new IllegalArgumentException(
            "No second distinct highest number"
        );
    }

    return second;
}
```

**Follow-up:**

- What if all numbers are identical?
- What if the array contains negative values?
- Which solution is more efficient?

**Lead-level expectation:** Can identify that sorting costs O(n log n), whereas the optimized solution is O(n).

## **Q4. Reverse a string without using reverse()**

Input:

```
JavaDeveloper
```

Expected output:

```
repoleveDavaJ
```

**Expected answer:**

```
public static String reverse(String input) {

    char[] chars = input.toCharArray();

    int left = 0;
    int right = chars.length - 1;

    while (left < right) {
        char temp = chars[left];
        chars[left] = chars[right];
        chars[right] = temp;

        left++;
        right--;
    }

    return new String(chars);
}
```

**Follow-up:**

- Why is String immutable?
- Difference between StringBuilder and StringBuffer?
- What is the time complexity?

## **Q5. Check whether two strings are anagrams**

Input:

```
listen
silent
```

Expected output:

```
true
```

**Expected answer:**

```
public static boolean isAnagram(
        String a, String b) {

    if (a.length() != b.length()) {
        return false;
    }

    char[] first = a.toCharArray();
    char[] second = b.toCharArray();

    Arrays.sort(first);
    Arrays.sort(second);

    return Arrays.equals(first, second);
}
```

**Follow-up:** Can you solve it using a frequency map instead of sorting?

Expected: O(n) average time using a frequency map, assuming appropriate character handling.

# **2. Java 8 Streams and Collections**

High priority for 7+ years experience

## **Q6. Find employees earning more than ₹50,000 and sort by salary**

**Question:** Given an Employee list, filter employees with salary greater than 50,000 and sort them in ascending order.

```
class Employee {
    private int id;
    private String name;
    private String department;
    private double salary;

    // Constructor and getters
}
```

**Expected answer:**

```
List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() > 50000)
    .sorted(
        Comparator.comparing(Employee::getSalary)
    )
    .collect(Collectors.toList());
```

**Follow-up questions:**

1. How to sort descending?
2. What is lazy evaluation?
3. Difference between intermediate and terminal operations?
4. What is the difference between findFirst() and findAny()?

## **Q7. Group employees by department**

Must ask all candidates

Input:

| Name  | Department |
| ----- | ---------- |
| Arun  | IT         |
| Ravi  | HR         |
| Kumar | IT         |
| Priya | HR         |
| John  | Finance    |

Expected output:

```
IT       : Arun, Kumar
HR       : Ravi, Priya
Finance  : John
```

**Expected answer:**

```
Map<String, List<Employee>> result =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment
        ));
```

**Follow-up 1: Count employees by department**

```
Map<String, Long> count =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.counting()
        ));
```

**Follow-up 2: Return only employee names by department**

```
Map<String, List<String>> names =
    employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.mapping(
                Employee::getName,
                Collectors.toList()
            )
        ));
```

**Lead-level expectation:** Should be comfortable with groupingBy, mapping, counting and downstream collectors.

## **Q8. Find the highest-paid employee in each department**

Medium – Strongly recommended

**Expected answer:**

```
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
```

**Alternative using toMap:**

```
Map<String, Employee> result =
    employees.stream()
        .collect(Collectors.toMap(
            Employee::getDepartment,
            Function.identity(),
            BinaryOperator.maxBy(
                Comparator.comparing(
                    Employee::getSalary
                )
            )
        ));
```

**Follow-up:**

- Why do we need a merge function in toMap?
- What happens when two employees have equal salaries?
- Difference between groupingBy and toMap?

## **Q9. Find the frequency of each character in a string**

Input:

```
programming
```

Expected output:

```
p=1
r=2
o=1
g=2
a=1
m=2
i=1
n=1
```

**Expected answer:**

```
Map<Character, Long> result =
    "programming".chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
            Function.identity(),
            LinkedHashMap::new,
            Collectors.counting()
        ));
```

**Follow-up:** How would you count words in a paragraph while ignoring case and punctuation?

## **Q10. Explain and implement map() versus flatMap()**

Input:

```
List<List<Integer>> numbers =
    Arrays.asList(
        Arrays.asList(1, 2),
        Arrays.asList(3, 4),
        Arrays.asList(5, 6)
    );
```

Expected output:

```
[1, 2, 3, 4, 5, 6]
```

**Expected answer:**

```
List<Integer> result = numbers.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList());
```

**Expected explanation:**

- `map()` converts one element into another element.
- `flatMap()` converts one element into a stream and flattens nested streams into one stream.

**Lead-level expectation:** Can give real project examples such as transforming nested API responses or flattening order line items.

# **3. Multithreading and concurrency**

Critical evaluation area

## **Q11. Implement a thread-safe counter**

**Question:** Ten threads should increment a shared counter 10,000 times each.

Expected final result:

```
100000
```

**Solution 1 – synchronized:**

```
class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

**Solution 2 – AtomicInteger:**

```
class Counter {

    private final AtomicInteger count =
        new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

**Follow-up:**

- Why is count++ not thread-safe?
- What is CAS?
- Difference between AtomicInteger and volatile int?
- When would you use LongAdder instead?

**Lead-level expectation:** Understands race conditions, visibility, atomicity and lock contention.

## **Q12. Print odd and even numbers using two threads**

**Question:** Thread 1 prints odd numbers and Thread 2 prints even numbers from 1 to 20 in sequence.

**Expected solution:**

```
class NumberPrinter {

    private int number = 1;
    private final int MAX = 20;

    public synchronized void printOdd()
            throws InterruptedException {

        while (number <= MAX) {

            while (number <= MAX &&
                   number % 2 == 0) {
                wait();
            }

            if (number <= MAX) {
                System.out.println(
                    "Odd: " + number++
                );
                notifyAll();
            }
        }

        notifyAll();
    }

    public synchronized void printEven()
            throws InterruptedException {

        while (number <= MAX) {

            while (number <= MAX &&
                   number % 2 != 0) {
                wait();
            }

            if (number <= MAX) {
                System.out.println(
                    "Even: " + number++
                );
                notifyAll();
            }
        }

        notifyAll();
    }
}
```

Start two threads using the same `NumberPrinter` instance.

**Follow-up:**

- Why should wait() be inside a while loop?
- Difference between wait() and sleep()?
- Why do we need notifyAll()?
- What happens if the threads use different NumberPrinter instances?

## **Q13. Implement producer-consumer using BlockingQueue**

**Question:** A producer generates orders and a consumer processes orders.

**Expected answer:**

```
BlockingQueue<String> queue =
    new ArrayBlockingQueue<>(5);

Runnable producer = () -> {
    try {
        for (int i = 1; i <= 10; i++) {
            queue.put("Order-" + i);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
};

Runnable consumer = () -> {
    try {
        while (true) {
            String order = queue.take();
            System.out.println(
                "Processing " + order
            );
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
};
```

**Follow-up:**

- Why is BlockingQueue thread-safe?
- Difference between ArrayBlockingQueue and LinkedBlockingQueue?
- What is backpressure?
- How would you shut down the consumer gracefully?

## **Q14. Execute asynchronous operations using CompletableFuture**

**Scenario:** Fetch customer details, account details and transaction history independently.

**Expected answer:**

```
CompletableFuture<String> customer =
    CompletableFuture.supplyAsync(
        () -> "Customer Details"
    );

CompletableFuture<String> account =
    CompletableFuture.supplyAsync(
        () -> "Account Details"
    );

CompletableFuture<String> transactions =
    CompletableFuture.supplyAsync(
        () -> "Transaction History"
    );

CompletableFuture.allOf(
    customer, account, transactions
).join();

System.out.println(customer.join());
System.out.println(account.join());
System.out.println(transactions.join());
```

**Follow-up:**

- thenApply() vs thenCompose()?
- allOf() vs anyOf()?
- How do you handle exceptions?
- Why should production code use a properly configured executor?

## **Q15. Demonstrate deadlock and explain how to prevent it**

**Question:** Two threads acquire two locks in different orders. Explain how deadlock happens and implement a solution.

**Expected answer:**

A deadlock occurs when threads wait indefinitely for resources held by each other.

Prevention strategies:

1. Acquire locks in a consistent order.
2. Use tryLock() with timeout.
3. Avoid unnecessary nested locking.
4. Keep critical sections small.

**Lead-level expectation:** Should understand deadlock, starvation, livelock and lock ordering.

# **4. Java 17 and Java 21 coding questions**

These questions help verify whether candidates have actually worked with modern Java versions.

## **Q16. Create and execute virtual threads in Java 21**

Must ask for modern Java experience

**Question:** Create 100 virtual threads to execute independent tasks.

**Expected answer:**

```
public class VirtualThreadExample {

    public static void main(String[] args) {

        try (var executor =
            Executors.newVirtualThreadPerTaskExecutor()) {

            for (int i = 1; i <= 100; i++) {

                int taskId = i;

                executor.submit(() -> {
                    System.out.println(
                        "Task: " + taskId +
                        " Thread: " +
                        Thread.currentThread()
                    );
                });
            }
        }
    }
}
```

**Follow-up questions:**

1. What is the difference between virtual threads and platform threads?
2. Are virtual threads suitable for CPU-intensive operations?
3. Should virtual threads be pooled?
4. Can virtual threads cause database connection pool exhaustion?
5. What is thread pinning?

**Expected answer:** Virtual threads are lightweight and particularly useful for blocking I/O workloads. They do not increase CPU capacity. They should generally be created per task, not pooled. Database connections and other constrained resources still require proper limits.

## **Q17. Implement a Java record**

**Question:** Create an immutable Employee data carrier using Java 17.

**Expected answer:**

```
public record Employee(
    int id,
    String name,
    double salary
) {}
```

Usage:

```
Employee employee =
    new Employee(101, "Arun", 75000);

System.out.println(employee.name());
```

**Follow-up:**

- What are the advantages of records?
- Can records extend another class?
- Can records implement interfaces?
- Are records deeply immutable?

Expected: Records are final classes with final component fields, but referenced objects are not automatically deeply immutable.

## **Q18. Implement pattern matching using switch in Java 21**

**Question:** Given an object, identify its type and return an appropriate description.

**Expected answer:**

```
static String describe(Object obj) {

    return switch (obj) {

        case Integer i ->
            "Integer: " + i;

        case String s ->
            "String: " + s;

        case Double d ->
            "Double: " + d;

        case null ->
            "Null value";

        default ->
            "Unknown type";
    };
}
```

**Follow-up:**

- What is the difference between traditional switch and switch expressions?
- What is pattern matching?
- Which Java version finalized pattern matching for switch?

Expected: Pattern matching for switch was finalized in Java 21.

## **Q19. Explain and implement sealed classes**

**Question:** Create a sealed class that allows only specific subclasses.

**Expected answer:**

```
sealed class Payment
    permits CardPayment, UpiPayment {
}

final class CardPayment extends Payment {
}

final class UpiPayment extends Payment {
}
```

**Follow-up:**

- Why would you use sealed classes?
- What are final, sealed and non-sealed?
- How do sealed classes help domain modeling?

# **5. Spring Boot practical coding questions**

Highest priority for Lead Java Backend

## **Q20. Develop a complete Employee CRUD REST API**

**Question:** Develop REST APIs to create, retrieve, update and delete employees using Spring Boot and Spring Data JPA.

Expected endpoints:

| Method | Endpoint          | Functionality     |
| ------ | ----------------- | ----------------- |
| POST   | `/employees`      | Create employee   |
| GET    | `/employees/{id}` | Get employee      |
| GET    | `/employees`      | Get all employees |
| PUT    | `/employees/{id}` | Update employee   |
| DELETE | `/employees/{id}` | Delete employee   |

**Expected architecture:**

```
EmployeeController
       |
       v
EmployeeService
       |
       v
EmployeeRepository
       |
       v
MySQL / Oracle
```

**Expected repository:**

```
@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

**Expected service:**

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(
        EmployeeRepository repository) {
        this.repository = repository;
    }

    public Employee getEmployee(Long id) {
        return repository.findById(id)
            .orElseThrow(() ->
                new RuntimeException(
                    "Employee not found"
                )
            );
    }

    public Employee save(Employee employee) {
        return repository.save(employee);
    }
}
```

**Follow-up:**

1. Why should we use constructor injection?
2. Why separate Controller and Service?
3. Why should we use DTOs?
4. How do you validate incoming requests?
5. How do you implement pagination?

**Lead-level expectation:** Should be able to complete a clean layered implementation, not put all business logic inside the controller.

## **Q21. Implement global exception handling**

**Question:** Implement a global exception handler for a ResourceNotFoundException.

**Expected answer:**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class
    )
    public ResponseEntity<String> handleNotFound(
        ResourceNotFoundException ex) {

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneric(
        Exception ex) {

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body("Internal server error");
    }
}
```

**Follow-up:**

- Difference between @ControllerAdvice and @RestControllerAdvice?
- How do you handle validation exceptions?
- How would you return a standard error response containing error code, message and timestamp?
- Should you expose internal exception messages to clients?

## **Q22. Implement pagination and sorting using Spring Data JPA**

**Question:** Retrieve employees with pagination and descending salary order.

**Expected answer:**

```
@GetMapping("/employees")
public Page<Employee> getEmployees(
        @RequestParam(defaultValue = "0")
        int page,
        @RequestParam(defaultValue = "10")
        int size) {

    Pageable pageable = PageRequest.of(
        page,
        size,
        Sort.by("salary").descending()
    );

    return employeeRepository.findAll(pageable);
}
```

**Follow-up:**

- Difference between Page and Slice?
- What happens when page size is too large?
- How does database pagination work?
- What is the difference between offset and keyset pagination?

## **Q23. Implement a transactional money transfer**

Must ask for banking/financial domain candidates

**Question:** Transfer ₹5,000 from Account A to Account B. Ensure both debit and credit operations succeed or fail together.

**Expected answer:**

```
@Service
public class TransferService {

    private final AccountRepository repository;

    public TransferService(
        AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void transfer(
        Long fromId,
        Long toId,
        BigDecimal amount) {

        Account from = repository.findById(fromId)
            .orElseThrow();

        Account to = repository.findById(toId)
            .orElseThrow();

        if (amount.signum() <= 0) {
            throw new IllegalArgumentException(
                "Amount must be positive"
            );
        }

        if (from.getBalance().compareTo(amount) < 0) {
            throw new IllegalStateException(
                "Insufficient balance"
            );
        }

        from.setBalance(
            from.getBalance().subtract(amount)
        );

        to.setBalance(
            to.getBalance().add(amount)
        );

        repository.save(from);
        repository.save(to);
    }
}
```

**Follow-up questions:**

1. What happens if the credit operation fails?
2. What is the default rollback behavior of @Transactional?
3. What is transaction propagation?
4. What is transaction isolation?
5. How do you prevent two simultaneous transfers from overdrawing an account?
6. What is optimistic versus pessimistic locking?

**Lead-level expectation:** Must understand ACID, transaction boundaries, rollback rules, concurrency control and database consistency.

## **Q24. Implement JWT authentication in Spring Security**

**Question:** Explain and implement the basic authentication flow for a REST API using JWT.

**Expected flow:**

```
User Login
    |
    v
Authentication Controller
    |
    v
Authentication Manager
    |
    v
Validate Credentials
    |
    v
Generate JWT Token
    |
    v
Client Receives Token
    |
    v
Subsequent API Request
    |
    v
JWT Filter Validates Token
    |
    v
Spring Security Context
    |
    v
Authorized REST API
```

**Ask the candidate to implement or explain:**

- JWT generation.
- Token validation.
- Security filter chain.
- Role-based authorization.
- Token expiration.
- Refresh token strategy.

**Follow-up:** Where should signing keys be stored in AWS?

Expected: A secure secrets-management solution such as AWS Secrets Manager or an appropriate KMS-backed design, not hardcoded application properties.

## **Q25. Implement caching using Spring Boot**

**Question:** A customer API frequently retrieves the same customer record. Implement caching.

**Expected answer:**

```
@Service
public class CustomerService {

    @Cacheable(value = "customers",
               key = "#id")
    public Customer getCustomer(Long id) {
        return repository.findById(id)
            .orElseThrow();
    }

    @CacheEvict(value = "customers",
                key = "#customer.id")
    public Customer updateCustomer(
        Customer customer) {

        return repository.save(customer);
    }
}
```

**Follow-up:**

- What is the difference between @Cacheable and @CacheEvict?
- What is cache invalidation?
- What happens if two instances have separate local caches?
- How would you implement distributed caching?

Expected: Redis or another shared cache, eviction strategies, TTL, consistency and cache stampede considerations.

# **6. SQL coding questions**

## **Q26. Find the second-highest salary**

```
SELECT MAX(salary)
FROM employee
WHERE salary < (
    SELECT MAX(salary)
    FROM employee
);
```

**Follow-up:** What happens when multiple employees have the same salary?

Expected: Understand distinct salary values and use DENSE_RANK where required.

## **Q27. Find duplicate email addresses**

```
SELECT email, COUNT(*)
FROM employee
GROUP BY email
HAVING COUNT(*) > 1;
```

**Follow-up:** How would you delete duplicate records but retain one record?

Expected:

```
WITH duplicates AS (
    SELECT id,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY id
           ) AS rn
    FROM employee
)
DELETE FROM employee
WHERE id IN (
    SELECT id
    FROM duplicates
    WHERE rn > 1
);
```

Note: Exact DELETE syntax and CTE support vary by database. Ask candidates how they would adapt this for Oracle or MySQL.

## **Q28. Find employees earning more than their department average**

```
SELECT e.*
FROM employee e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employee e2
    WHERE e2.department_id =
          e.department_id
);
```

**Follow-up:** Can you solve it using a window function?

```
SELECT *
FROM (
    SELECT e.*,
           AVG(salary) OVER (
               PARTITION BY department_id
           ) AS department_avg
    FROM employee e
) result
WHERE salary > department_avg;
```

## **Q29. Find the highest-paid employee in each department**

```
SELECT *
FROM (
    SELECT e.*,
           DENSE_RANK() OVER (
               PARTITION BY department_id
               ORDER BY salary DESC
           ) AS salary_rank
    FROM employee e
) result
WHERE salary_rank = 1;
```

**Follow-up:**

- ROW_NUMBER versus RANK versus DENSE_RANK?
- What is a composite index?
- How do you analyze an execution plan?
- Why can adding too many indexes reduce performance?

## **Q30. Find employees who joined in the last 30 days**

```
SELECT *
FROM employee
WHERE joining_date >= CURRENT_DATE - INTERVAL '30' DAY;
```

**Note:** Date arithmetic differs between Oracle and MySQL. For Oracle, for example:

```
SELECT *
FROM employee
WHERE joining_date >= SYSDATE - 30;
```

**Follow-up:** How would you make the query efficient for a large employee table?

Expected: Suitable index on joining_date and understanding of sargable predicates.

# **7. Kafka coding questions**

## **Q31. Implement a Kafka producer using Spring Boot**

**Question:** Publish an OrderCreated event to Kafka whenever a new order is created.

**Expected answer:**

```
@Service
public class OrderProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public OrderProducer(
        KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishOrder(String message) {

        kafkaTemplate.send(
            "order-topic",
            message
        );
    }
}
```

**Follow-up:**

- What is KafkaTemplate?
- What is a topic?
- What is a partition?
- How do you handle producer failures?
- How do you configure message keys?

## **Q32. Implement a Kafka consumer**

**Expected answer:**

```
@Component
public class OrderConsumer {

    @KafkaListener(
        topics = "order-topic",
        groupId = "payment-group"
    )
    public void consume(String message) {

        System.out.println(
            "Received order: " + message
        );
    }
}
```

**Follow-up:**

- What happens if a consumer goes down?
- What is consumer group rebalancing?
- How does Kafka maintain message ordering?
- What is offset management?
- What is manual acknowledgment?

## **Q33. Prevent duplicate Kafka message processing**

**Scenario:** A payment event is delivered twice. Ensure that the customer is not charged twice.

**Expected answer:**

Use an idempotency mechanism.

```
@Transactional
public void processPayment(PaymentEvent event) {

    if (processedEventRepository
            .existsByEventId(event.getEventId())) {
        return;
    }

    paymentService.process(event);

    processedEventRepository.save(
        new ProcessedEvent(event.getEventId())
    );
}
```

**Important follow-up:**

What happens if two consumers simultaneously process the same event?

A strong candidate should identify the race condition and propose:

- A unique database constraint on event ID.
- Transactional processing.
- Safe handling of duplicate-key conflicts.
- Appropriate Kafka acknowledgment and retry strategy.

**Lead-level expectation:** Understands idempotency, delivery semantics, database consistency and failure recovery.

## **Q34. Explain and implement retry and dead-letter handling**

**Scenario:** A consumer fails because a downstream service is temporarily unavailable.

Ask the candidate to explain how they would implement:

1. Retry mechanism.
2. Exponential backoff.
3. Maximum retry attempts.
4. Dead-letter topic.
5. Alerting and monitoring.
6. Manual replay after fixing the issue.

**Follow-up:** Should every exception be retried?

Expected: No. Transient failures may be retried; permanent business validation failures generally require different handling.

# **8. Advanced real-world coding questions**

These questions are especially valuable for evaluating Lead-level problem-solving skills.

## **Q35. Implement an LRU Cache**

Medium–Advanced

**Question:** Design a cache with a maximum capacity of three entries. When a fourth entry is added, remove the least recently used entry.

**Expected answer:**

```
public class LRUCache<K, V>
        extends LinkedHashMap<K, V> {

    private final int capacity;

    public LRUCache(int capacity) {

        super(capacity, 0.75f, true);

        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(
            Map.Entry<K, V> eldest) {

        return size() > capacity;
    }
}
```

Usage:

```
LRUCache<Integer, String> cache =
    new LRUCache<>(3);

cache.put(1, "A");
cache.put(2, "B");
cache.put(3, "C");

cache.get(1);

cache.put(4, "D");
```

Entry 2 should be removed because it is now least recently used.

**Follow-up:**

- Difference between insertion order and access order?
- What is the time complexity?
- Is this implementation thread-safe?
- How would you implement a distributed cache?

## **Q36. Implement a rate limiter**

**Scenario:** An API should allow a maximum of five requests per user within 60 seconds.

**Expected approaches:**

- Fixed window.
- Sliding window.
- Token bucket.
- Redis-based distributed rate limiter.

**Follow-up:** If your Spring Boot application has ten Kubernetes pods, how do you enforce the same limit across all pods?

Expected: Shared distributed state, such as Redis, with atomic operations.

## **Q37. Implement retry logic for a failed REST API**

**Scenario:** A downstream service occasionally returns HTTP 503.

**Expected approach:**

```
public String callService() {

    int maxRetries = 3;

    for (int attempt = 1;
         attempt <= maxRetries;
         attempt++) {

        try {
            return invokeRemoteService();

        } catch (TransientServiceException ex) {

            if (attempt == maxRetries) {
                throw ex;
            }

            try {
                Thread.sleep(
                    1000L * attempt
                );
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new RuntimeException(e);
            }
        }
    }

    throw new IllegalStateException();
}
```

This is a simplified demonstration; production implementations should also consider timeouts, exponential backoff with jitter, interruption, retry budgets and circuit breakers.

**Follow-up:**

- What is exponential backoff?
- What is a circuit breaker?
- Should POST requests be retried?
- How do you prevent duplicate operations?

## **Q38. Implement a thread-safe singleton**

**Expected answer – Bill Pugh approach:**

```
public class Singleton {

    private Singleton() {
    }

    private static class Holder {

        private static final Singleton INSTANCE =
            new Singleton();
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

**Follow-up:**

- Why is this thread-safe?
- What is double-checked locking?
- Can enum be used to implement Singleton?

## **Q39. Merge two sorted arrays**

Input:

```
int[] a = {1, 3, 5, 7};
int[] b = {2, 4, 6, 8};
```

Expected output:

```
[1, 2, 3, 4, 5, 6, 7, 8]
```

**Expected answer:**

```
public static int[] merge(
        int[] a, int[] b) {

    int[] result = new int[a.length + b.length];

    int i = 0, j = 0, k = 0;

    while (i < a.length && j < b.length) {

        if (a[i] <= b[j]) {
            result[k++] = a[i++];
        } else {
            result[k++] = b[j++];
        }
    }

    while (i < a.length) {
        result[k++] = a[i++];
    }

    while (j < b.length) {
        result[k++] = b[j++];
    }

    return result;
}
```

**Complexity:** O(n + m) time and O(n + m) additional space.

## **Q40. Find missing numbers in an array**

Input:

```
int[] arr = {1, 2, 3, 5, 7, 8};
```

Expected output:

```
4, 6
```

**Expected answer:**

```
public static List<Integer> findMissing(
        int[] arr, int max) {

    Set<Integer> existing =
        Arrays.stream(arr)
            .boxed()
            .collect(Collectors.toSet());

    List<Integer> missing = new ArrayList<>();

    for (int i = 1; i <= max; i++) {
        if (!existing.contains(i)) {
            missing.add(i);
        }
    }

    return missing;
}
```

**Follow-up:** Can you solve it using a boolean array? What if the array contains duplicates or numbers outside the expected range?

# **9. Recommended question combinations for your four interviews**

To make the evaluation fair, use the same difficulty level across all four candidates, but rotate the actual questions.

**Candidate 1 – Java fundamentals and Streams**

Baseline assessment

| Question | Topic                         |
| -------- | ----------------------------- |
| Q1       | Duplicate elements            |
| Q3       | Second-highest number         |
| Q7       | Group employees by department |
| Q11      | Thread-safe counter           |
| Q20      | Employee CRUD API             |
| Q26      | Second-highest salary SQL     |

**Candidate 2 – Advanced Java and concurrency**

Intermediate–Advanced

| Question | Topic                               |
| -------- | ----------------------------------- |
| Q2       | First non-repeated character        |
| Q8       | Highest-paid employee by department |
| Q14      | CompletableFuture                   |
| Q16      | Virtual threads                     |
| Q23      | Transactional money transfer        |
| Q35      | LRU Cache                           |

**Candidate 3 – Spring Boot and microservices**

Enterprise backend

| Question | Topic                     |
| -------- | ------------------------- |
| Q5       | Anagrams                  |
| Q9       | Character frequency       |
| Q13      | Producer-consumer         |
| Q21      | Global exception handling |
| Q31      | Kafka producer            |
| Q37      | Retry mechanism           |

**Candidate 4 – Lead-level problem solving**

Advanced assessment

| Question | Topic                          |
| -------- | ------------------------------ |
| Q6       | Employee filtering and sorting |
| Q10      | map vs flatMap                 |
| Q15      | Deadlock                       |
| Q17      | Java records                   |
| Q29      | Highest salary by department   |
| Q36      | Distributed rate limiter       |

These are suggested combinations, not candidate-specific rankings. Adjust difficulty based on the actual performance of each candidate.

# **10. Standard 30-minute live coding evaluation**

For your hiring process, I recommend this common format:

| Time      | Assessment                 | Marks   |
| --------- | -------------------------- | ------- |
| 0–5 min   | Core Java coding           | 15      |
| 5–12 min  | Java 8 Streams             | 20      |
| 12–20 min | Multithreading / Java 21   | 20      |
| 20–25 min | SQL / Spring Boot          | 20      |
| 25–30 min | Real-world problem solving | 25      |
| **Total** |                            | **100** |

## **Lead Java Developer evaluation scorecard**

**Reusable interviewer scorecard**

**Core Java coding**

0/15

**Java 8 Streams and Collections**

0/20

**Concurrency and Java 21**

0/20

**Spring Boot, SQL and Kafka**

0/20

**Problem solving and code quality**

0/15

**Communication and technical ownership**

0/10

**Total score**

# **0/100**



Not recommended



Suggested screening thresholds. Consider mandatory role requirements independently of the total.

**Observations**

&#x20;Copy candidate evaluationReset for next candidate

# **11. My top 10 must-know coding questions for Lead Java Developers**

If you want to maintain a smaller question bank for quick interviews, keep these ten as your standard assessment set.

| Priority | Question                           | What it evaluates        |
| -------- | ---------------------------------- | ------------------------ |
| 1        | Find duplicate elements            | Collections              |
| 2        | Second-highest number              | Java fundamentals        |
| 3        | Group employees by department      | Java 8 Streams           |
| 4        | Highest salary per department      | Advanced Streams         |
| 5        | Thread-safe counter                | Concurrency              |
| 6        | Odd/even printing with two threads | Synchronization          |
| 7        | CompletableFuture implementation   | Asynchronous programming |
| 8        | Virtual threads                    | Java 21                  |
| 9        | Transactional money transfer       | Spring Boot / Database   |
| 10       | Kafka duplicate message handling   | Microservices            |

**My recommendation:** For a Lead Java Developer with 7+ years of experience, don't reject someone simply because they cannot remember a particular Java API method. Give more weight to their ability to develop a working solution, explain why it works, identify edge cases, understand complexity and discuss production implications.

Use the same core evaluation criteria for all four candidates. This will make your hiring decision much more objective.
