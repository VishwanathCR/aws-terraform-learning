# **Lead Java Developer – SQL Interview Question Bank**

Below is a common SQL question bank you can use across all four candidates. It is designed for developers with **7+ years of experience** and focuses on practical SQL knowledge, database problem-solving, performance tuning, and real-world backend scenarios.

I recommend asking the same core questions to all four candidates, then rotating the scenario-based questions. This makes the evaluation fair while helping you identify who has genuine hands-on experience.

The examples use an `employees` table and are mostly compatible with MySQL and Oracle, with syntax differences highlighted where relevant.

## **1. SQL fundamentals – must-know questions**

### **Q1. What is the difference between DELETE, TRUNCATE, and DROP?**

**Expected answer:**

| Command    | Purpose                                                                          |
| ---------- | -------------------------------------------------------------------------------- |
| `DELETE`   | Deletes selected or all rows; supports `WHERE`.                                  |
| `TRUNCATE` | Removes all rows from a table; generally faster than deleting rows individually. |
| `DROP`     | Removes the table structure and its data.                                        |

**Follow-up:** Can you roll back a TRUNCATE?

- Depends on the database and transaction context.
- Oracle DDL implicitly commits.
- MySQL TRUNCATE is DDL and causes an implicit commit.

**What to evaluate:** Whether the candidate understands practical database differences rather than just definitions.

### **Q2. What is the difference between PRIMARY KEY and UNIQUE KEY?**

**Expected answer:**

- Primary key uniquely identifies each row and cannot contain NULL.
- A table can have only one primary key constraint, which can contain multiple columns.
- A table can have multiple unique constraints.
- NULL handling in unique constraints differs by database.

**Follow-up:** Can a table have a composite primary key?

Yes. For example, `(employee_id, department_id)` can jointly identify a row.

### **Q3. Explain the different types of JOINs.**

**Expected answer:**

| JOIN            | Meaning                                                |
| --------------- | ------------------------------------------------------ |
| INNER JOIN      | Only matching rows from both tables.                   |
| LEFT JOIN       | All rows from left table and matching rows from right. |
| RIGHT JOIN      | All rows from right table and matching rows from left. |
| FULL OUTER JOIN | All rows from both sides, matched where possible.      |
| CROSS JOIN      | Cartesian product of both tables.                      |

**Follow-up:** How do you find employees who do not belong to any department?

```
SELECT e.*
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

### **Q4. What is the difference between WHERE and HAVING?**

**Expected answer:**

- `WHERE` filters individual rows before grouping.
- `HAVING` filters groups after `GROUP BY`.

```
SELECT department_id, COUNT(*) AS employee_count
FROM employees
WHERE salary > 30000
GROUP BY department_id
HAVING COUNT(*) > 5;
```

**Follow-up:** Can you use WHERE and HAVING in the same query?

Yes. This example uses both.

### **Q5. What is the difference between UNION and UNION ALL?**

**Expected answer:**

- `UNION` combines results and removes duplicate rows.
- `UNION ALL` combines results without removing duplicates.
- `UNION ALL` is generally faster because it avoids duplicate elimination.

**Follow-up:** When would you prefer UNION ALL?

When duplicate rows are valid or when the source datasets are already known to be distinct.

## **2. SQL coding questions – important for hands-on evaluation**

Assume the following tables:

```
employees (
    employee_id,
    employee_name,
    salary,
    department_id,
    manager_id,
    email,
    joining_date
);

departments (
    department_id,
    department_name
);
```

### **Q6. Write a query to find the second-highest salary.**

**Expected answer – using DISTINCT and LIMIT (MySQL):**

```
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

**Oracle alternative:**

```
SELECT salary
FROM (
    SELECT DISTINCT salary
    FROM employees
    ORDER BY salary DESC
)
WHERE ROWNUM = 2;
```

**Follow-up:** What happens if there is no second distinct salary?

The query returns no rows.

**Evaluate:** Does the candidate understand duplicate salaries and the meaning of second-highest *distinct* salary?

### **Q7. Find the Nth highest salary.**

**Expected answer – using DENSE_RANK:**

```
SELECT employee_id, employee_name, salary
FROM (
    SELECT e.*,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS salary_rank
    FROM employees e
) ranked
WHERE salary_rank = 3;
```

This returns employees earning the third-highest distinct salary.

**Follow-up:** Difference between ROW_NUMBER, RANK, and DENSE_RANK?

| Function   | Ranking behavior                                   |
| ---------- | -------------------------------------------------- |
| ROW_NUMBER | Gives every row a unique sequential number.        |
| RANK       | Ties share rank; subsequent ranks are skipped.     |
| DENSE_RANK | Ties share rank; subsequent ranks are not skipped. |

### **Q8. Find the highest-paid employee in each department.**

**Expected answer:**

```
SELECT employee_id, employee_name,
       department_id, salary
FROM (
    SELECT e.*,
           DENSE_RANK() OVER (
               PARTITION BY department_id
               ORDER BY salary DESC
           ) AS salary_rank
    FROM employees e
) ranked
WHERE salary_rank = 1;
```

**Follow-up:** Why use PARTITION BY?

It restarts the ranking separately for every department.

### **Q9. Find employees earning more than their department's average salary.**

**Expected answer – correlated subquery:**

```
SELECT e.*
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

**Alternative – window function:**

```
SELECT *
FROM (
    SELECT e.*,
           AVG(salary) OVER (
               PARTITION BY department_id
           ) AS department_avg
    FROM employees e
) x
WHERE salary > department_avg;
```

**Follow-up:** Which approach would you choose for a large table and why?

A good candidate should discuss execution plans, indexes, data distribution, and actual database behavior rather than claiming one approach is always faster.

### **Q10. Find duplicate email addresses.**

**Expected answer:**

```
SELECT email, COUNT(*) AS duplicate_count
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;
```

**Follow-up:** How would you retrieve the actual duplicate employee records?

```
SELECT *
FROM employees
WHERE email IN (
    SELECT email
    FROM employees
    GROUP BY email
    HAVING COUNT(*) > 1
);
```

### **Q11. Delete duplicate records while retaining one record.**

**Expected answer – using ROW_NUMBER:**

```
WITH duplicates AS (
    SELECT employee_id,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY employee_id
           ) AS rn
    FROM employees
)
DELETE FROM employees
WHERE employee_id IN (
    SELECT employee_id
    FROM duplicates
    WHERE rn > 1
);
```

**Important:** Exact DELETE-with-CTE syntax differs between database versions, particularly MySQL and Oracle. A strong candidate should know how to adapt it.

**Follow-up:** How would you prevent duplicates from occurring again?

- Add a unique constraint on email if the business rule requires uniqueness.
- Validate input in the application.
- Handle concurrent insert attempts safely at the database level.

### **Q12. Find employees who joined in the last 30 days.**

**MySQL:**

```
SELECT *
FROM employees
WHERE joining_date >= CURRENT_DATE - INTERVAL 30 DAY;
```

**Oracle:**

```
SELECT *
FROM employees
WHERE joining_date >= SYSDATE - 30;
```

**Follow-up:** Why should you avoid applying a function to the indexed date column in the WHERE clause?

Because it can prevent efficient index range access, depending on the database and query.

### **Q13. Find employees who do not have a manager.**

```
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

**Follow-up:** How would you retrieve employees and their manager names?

```
SELECT e.employee_name AS employee,
       m.employee_name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

This is a self-join.

### **Q14. Find the department with the maximum number of employees.**

```
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
ORDER BY employee_count DESC
LIMIT 1;
```

**Oracle alternative:**

```
SELECT department_id, employee_count
FROM (
    SELECT department_id,
           COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
    ORDER BY employee_count DESC
)
FETCH FIRST 1 ROW ONLY;
```

**Follow-up:** What if multiple departments have the same maximum count?

Use `DENSE_RANK()` over the employee count and return all rows with rank 1.

## **3. Intermediate and advanced SQL – lead-level questions**

These questions help distinguish someone who can write basic queries from someone who can work with complex enterprise databases.

### **Q15. What is an index? How does it improve query performance?**

**Expected answer:**

An index is a database structure that helps locate rows faster without scanning the entire table.

Example:

```
CREATE INDEX idx_employee_department
ON employees(department_id);
```

A query filtering by `department_id` may benefit:

```
SELECT *
FROM employees
WHERE department_id = 10;
```

**Follow-ups:**

1. What is the disadvantage of having too many indexes?
   - More storage.
   - Slower INSERT, UPDATE and DELETE operations because indexes must be maintained.
2. What is a composite index?
   - An index on multiple columns, for example `(department_id, salary)`.
3. Does column order matter?
   - Yes. The leading column is particularly important for index usage. The best order depends on query patterns and selectivity.

### **Q16. What is the difference between clustered and non-clustered indexes?**

**Expected answer:**

- A clustered index determines how table rows are organized in the database's storage structure. A table generally has one clustered organization.
- A non-clustered index is a separate index structure containing indexed values and row locators.

**Important follow-up:** Is this concept identical in MySQL and Oracle?

No. InnoDB uses a clustered primary-key index. Oracle uses different storage and index organization; it does not have the same general clustered-index model as SQL Server.

A strong candidate should clarify which database they are discussing.

### **Q17. What is an execution plan? How do you troubleshoot a slow SQL query?**

**Expected answer:**

An execution plan shows how the database intends to execute a query or, with an actual plan, how it executed it.

A practical troubleshooting approach:

1. Identify the slow query and reproduce the issue.
2. Check the execution plan.
3. Look for full table scans, expensive joins, sorts and unexpected row estimates.
4. Check whether appropriate indexes exist.
5. Review filtering conditions and joins.
6. Check statistics and data distribution.
7. Test the change using representative data and compare execution time.

**Follow-up:** What is the difference between EXPLAIN and EXPLAIN ANALYZE?

- `EXPLAIN` generally shows the planned execution strategy.
- `EXPLAIN ANALYZE` executes the query and reports actual execution information in databases that support it.

### **Q18. What is normalization? Explain 1NF, 2NF and 3NF.**

**Expected answer:**

Normalization organizes data to reduce unnecessary duplication and update anomalies.

- **1NF:** Each column contains atomic values; no repeating groups.
- **2NF:** In 1NF, and every non-key attribute depends on the entire candidate key, not just part of a composite key.
- **3NF:** In 2NF, and non-key attributes do not depend transitively on a candidate key.

**Follow-up:** Is normalization always the best choice?

No. Some read-heavy systems use controlled denormalization to improve query performance, while managing consistency carefully.

### **Q19. What is a database transaction? Explain ACID properties.**

**Expected answer:**

A transaction is a logical unit of database work.

- **Atomicity:** All operations succeed or the transaction is rolled back.
- **Consistency:** The transaction preserves database constraints and rules.
- **Isolation:** Concurrent transactions are controlled to avoid invalid interference.
- **Durability:** Committed changes survive failures according to the database's durability guarantees.

**Follow-up:** Give a real-time example.

Bank transfer: debit one account and credit another within a single database transaction when both updates belong to the same database transaction boundary.

### **Q20. Explain transaction isolation levels.**

**Expected answer:**

| Isolation level  | Main behavior                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------- |
| Read Uncommitted | May allow dirty reads.                                                                        |
| Read Committed   | Prevents dirty reads.                                                                         |
| Repeatable Read  | Prevents non-repeatable reads; phantom handling depends on the database implementation.       |
| Serializable     | Strongest standard isolation; behaves like serial execution, with possible concurrency costs. |

**Follow-up:** What are dirty reads, non-repeatable reads and phantom reads?

- **Dirty read:** Reading another transaction's uncommitted changes.
- **Non-repeatable read:** Reading the same row twice and seeing a different committed value.
- **Phantom read:** Repeating a range query and seeing additional or missing rows due to another transaction's changes.

A good candidate should know that actual behavior varies by database. For example, MySQL InnoDB's default isolation is commonly Repeatable Read, while Oracle commonly uses Read Committed.

### **Q21. What is the difference between optimistic and pessimistic locking?**

**Expected answer:**

- **Optimistic locking:** Assumes conflicts are uncommon. Uses a version column or equivalent to detect concurrent modifications.
- **Pessimistic locking:** Locks records to prevent conflicting modifications while a transaction is in progress.

Example optimistic locking:

```
@Entity
public class Account {

    @Id
    private Long id;

    private BigDecimal balance;

    @Version
    private Long version;
}
```

**Follow-up:** When would you use `SELECT ... FOR UPDATE`?

When a transaction needs to lock selected rows before updating them, for example, during a balance update. The lock is held until transaction completion.

### **Q22. What is a deadlock in a database? How do you handle it?**

**Expected answer:**

A deadlock occurs when transactions wait on each other's locks, creating a cycle where none can proceed.

Example:

- Transaction A locks account 1 and waits for account 2.
- Transaction B locks account 2 and waits for account 1.

**How to prevent or reduce deadlocks:**

- Access records in a consistent order.
- Keep transactions short.
- Avoid unnecessary locks.
- Use appropriate indexes so queries lock fewer rows.
- Implement safe retry logic for transactions selected as deadlock victims.

**Follow-up:** Should we retry every database exception?

No. Retry only appropriate transient failures, with bounded attempts and backoff. Avoid blindly retrying non-idempotent operations.

### **Q23. What is the difference between EXISTS and IN?**

**Expected answer:**

Both can be used to test whether matching records exist.

```
SELECT *
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

Alternative:

```
SELECT *
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
);
```

**Follow-up:** Which is faster?

There is no universal answer. Modern optimizers may transform both into similar execution plans. Compare the execution plans and consider data distribution.

Also ask about `NOT IN` and NULL: a NULL in the subquery can make `NOT IN` behave unexpectedly. `NOT EXISTS` is often safer for anti-join logic.

### **Q24. What is the difference between a CTE, subquery and temporary table?**

**Expected answer:**

- **Subquery:** A query nested inside another query.
- **CTE:** A named query expression introduced using `WITH`, useful for readability and recursive queries.
- **Temporary table:** A database object used to store intermediate results for a session or transaction, depending on the database.

**Follow-up:** Does a CTE always execute only once or always materialize?

No. Materialization and optimization depend on the database and query. Some CTEs are inlined; others may be materialized.

### **Q25. How do you handle pagination for a table containing millions of records?**

**Expected answer:**

Simple pagination:

```
SELECT *
FROM employees
ORDER BY employee_id
LIMIT 20 OFFSET 100000;
```

For large offsets, the database may need to scan and discard many rows.

A better approach can be keyset pagination:

```
SELECT *
FROM employees
WHERE employee_id > 100000
ORDER BY employee_id
LIMIT 20;
```

**Follow-up:** What are the benefits of keyset pagination?

- Avoids large offset scans.
- Performs well with a suitable index.
- Provides more stable navigation when new rows are inserted before the current position.

It is less suitable when the application needs arbitrary page-number navigation.

## **4. SQL with Java and Spring Boot – practical lead-level questions**

### **Q26. How does Spring Data JPA execute a database query?**

**Expected answer:**

Spring Data JPA creates repository implementations and uses JPA to interact with the database. Hibernate is a common JPA provider.

Example:

```
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    List<Employee> findByDepartmentId(Long departmentId);
}
```

Spring Data derives the query from the method name.

**Follow-ups:**

- What is JPQL versus native SQL?
- When would you use a native query?
- How do you inspect SQL generated by Hibernate?
- How do you prevent N+1 query problems?

### **Q27. What is the N+1 query problem?**

**Expected answer:**

It happens when an application executes one query to fetch parent records and then an additional query for each parent to fetch related data.

For example, fetching 100 employees and then issuing 100 separate department queries.

**Solutions:**

- Fetch joins.
- Entity graphs.
- DTO projections.
- Batch fetching where appropriate.

**Follow-up:** Is changing every relationship to `FetchType.EAGER` a good solution?

No. It can cause excessive data loading, large joins and performance issues. Fetch strategy should match the use case.

### **Q28. What is the difference between JDBC, JPA and Hibernate?**

**Expected answer:**

- **JDBC:** Low-level Java API for database connectivity and SQL execution.
- **JPA:** Java specification for object-relational mapping.
- **Hibernate:** A popular implementation of the JPA specification, with additional capabilities.

**Follow-up:** When would you choose JDBC over JPA?

For performance-sensitive or complex SQL operations, bulk processing, or when precise SQL control is needed. Spring JDBC can reduce boilerplate while retaining SQL control.

### **Q29. How do you manage transactions in Spring Boot?**

**Expected answer:**

Spring provides declarative transaction management using `@Transactional`.

```
@Service
public class TransferService {

    @Transactional
    public void transfer(
            Long fromId,
            Long toId,
            BigDecimal amount) {

        // Debit source account
        // Credit destination account
    }
}
```

**Follow-ups:**

1. What happens if an unchecked exception occurs?
   - By default, Spring rolls back for unchecked exceptions and `Error`, but not all checked exceptions.
2. How do you roll back for a checked exception?
   - Use `rollbackFor`.
3. Does `@Transactional` work when a method calls another transactional method in the same class?
   - In the standard proxy-based configuration, self-invocation bypasses the proxy, so the inner method's transaction settings are not applied independently.
4. Does `@Transactional` solve distributed transactions across microservices?
   - No. It manages a local transaction boundary. Distributed workflows need an appropriate design, such as Saga or another coordination strategy.

### **Q30. How do you identify and fix a slow database operation in a Spring Boot application?**

**Expected answer:**

A strong candidate should explain the complete investigation:

1. Identify the slow API using logs, metrics or tracing.
2. Find the SQL generated by the application.
3. Check query execution plans.
4. Identify missing indexes, inefficient joins or N+1 queries.
5. Check connection-pool usage and database wait times.
6. Optimize SQL and data fetching.
7. Load-test and compare before-and-after results.

**Follow-up:** If the SQL executes quickly in a database client but the API is slow, what else would you investigate?

- Connection pool exhaustion.
- Network latency.
- ORM object mapping.
- Excessive result-set size.
- Application-side processing.
- Locks and transaction duration.
- Serialization and downstream API calls.

## **5. Database scenario-based questions**

These are especially useful for evaluating whether a candidate has handled production databases.

### **Q31. An API is taking 10 seconds because the employee table contains 10 million records. How would you optimize it?**

**Expected answer:**

A good candidate should not immediately say "create an index."

Expected investigation:

1. Identify the exact slow SQL.
2. Check the execution plan.
3. Check indexes on filtering and join columns.
4. Avoid unnecessary `SELECT *`.
5. Use pagination.
6. Review joins and subqueries.
7. Check table statistics and data distribution.
8. Consider partitioning if there is a suitable business and query requirement.
9. Check database load, locking and connection pools.

**Lead-level follow-up:** How would you prove your optimization actually improved performance?

Expected: Compare execution plans, elapsed time, logical reads, rows scanned, and application-level latency under representative load.

### **Q32. Two users update the same bank account balance simultaneously. How do you prevent incorrect balances?**

**Expected answer:**

Possible approaches:

- Optimistic locking with a version column.
- Pessimistic locking using `SELECT ... FOR UPDATE`.
- Atomic conditional updates.
- Appropriate transaction isolation and retry handling.

Example:

```
UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 101
  AND balance >= 1000;
```

Check the affected-row count. If zero rows are updated, the operation should not be treated as a successful debit.

**Follow-up:** Why is reading the balance into Java, subtracting an amount and then updating it potentially dangerous?

Because concurrent requests can read the same original balance and overwrite each other's changes (a lost update).

### **Q33. Your application inserts duplicate customer records when multiple requests arrive simultaneously. How do you prevent this?**

**Expected answer:**

- Enforce uniqueness using a database unique constraint.
- Use an appropriate business key.
- Handle duplicate-key exceptions.
- Use idempotency keys for requests where appropriate.
- Avoid relying only on a Java-side "check then insert".

**Follow-up:** Why is this unsafe?

```
if (!repository.existsByEmail(email)) {
    repository.save(customer);
}
```

Two requests can both pass the check before either inserts. This is a race condition.

### **Q34. A production database migration has to update 20 million records. How would you approach it?**

**Expected answer:**

- Take and verify backups.
- Test the migration against representative data.
- Update in controlled batches.
- Commit batches rather than one huge transaction when appropriate.
- Monitor locks, transaction-log/undo growth and database load.
- Make the migration restartable and idempotent.
- Validate row counts and business rules.
- Plan rollback or recovery.

**Follow-up:** Why not update all 20 million rows in a single transaction?

It may create excessive transaction-log or undo usage, hold locks for too long, affect application availability and make recovery difficult.

### **Q35. Your application frequently encounters database connection pool exhaustion. How would you troubleshoot it?**

**Expected answer:**

- Check active, idle and pending connection counts.
- Identify long-running queries.
- Check whether connections are being released.
- Look for long transactions and slow external calls inside transactions.
- Check database capacity.
- Review connection-pool sizing and timeouts.
- Add monitoring and connection leak detection.

**Follow-up:** Should you simply increase the HikariCP maximum pool size?

No. The database may become overloaded. First identify why connections are occupied and size the pool according to database capacity and workload.

## **6. Recommended question allocation for all four candidates**

Use the same foundational questions for everyone, then give each candidate a different combination of coding and production scenarios.

| Candidate   | Core questions | SQL coding questions | Advanced / scenario |
| ----------- | -------------- | -------------------- | ------------------- |
| Candidate 1 | Q1, Q3, Q4     | Q6, Q8, Q10          | Q17, Q21, Q31       |
| Candidate 2 | Q2, Q5, Q3     | Q7, Q9, Q11          | Q19, Q22, Q32       |
| Candidate 3 | Q1, Q4, Q5     | Q8, Q12, Q13         | Q20, Q27, Q34       |
| Candidate 4 | Q2, Q3, Q4     | Q6, Q14, Q25         | Q18, Q23, Q33       |

These are interchangeable rotations. If a candidate has already demonstrated a topic confidently, move to the follow-up rather than spending time on another basic question.

## **7. My recommended 30-minute SQL interview structure**

## **30-minute SQL assessment**

1. **0–5 minutes: SQL fundamentals**

   Ask Q3 (JOINs), Q4 (WHERE vs HAVING), and Q5 (UNION vs UNION ALL).
2. **5–12 minutes: Live SQL coding**

   Ask Q6 (second-highest salary) and Q8 (highest-paid employee per department).
3. **12–19 minutes: Advanced SQL**

   Ask Q15 (indexes), Q17 (execution plans), and Q20 (isolation levels).
4. **19–26 minutes: Real-world scenario**

   Ask Q32 (concurrent bank account updates) or Q31 (slow query with millions of records).
5. **26–30 minutes: Production experience**

   Ask Q30 (slow database operation in Spring Boot) and request one real example from their previous project.

## **8. SQL evaluation scorecard**

Use this scorecard for each candidate.

**Candidate SQL assessment**

0/100

SQL fundamentals and joins

0/10

Query writing and correctness

0/20

Subqueries and window functions

0/15

Indexes and query optimization

0/15

Transactions and concurrency

0/15

Spring Boot / JPA database integration

0/10

Production troubleshooting

0/10

Communication and technical ownership

0/5

**Overall result**

# **0%**

Needs improvement

SQL knowledge may not meet the expected lead-level standard.

Reset scorecard

## **9. Five questions that reveal genuine hands-on experience**

If you have limited time, these are my top five:

1. **Second-highest salary:** Can the candidate handle duplicates and edge cases?
2. **Highest salary per department:** Do they understand window functions and partitioning?
3. **Slow SQL query:** Can they read an execution plan and identify performance bottlenecks?
4. **Concurrent bank balance updates:** Do they understand transactions, locks and race conditions?
5. **Production database issue:** Can they explain a real issue, how they diagnosed it, what they changed and the measurable result?

**My recommendation:** For a Lead Java Developer with 7+ years of experience, don't evaluate SQL only by whether they remember syntax. Evaluate whether they can explain why a query is slow, how concurrent updates affect data correctness, how indexes affect writes, and how their Java/Spring application interacts with the database.

One particularly useful final question for every candidate is:

> "Tell me about the most challenging SQL performance issue you personally resolved in a production application. What was the original problem, how did you identify the root cause, what changes did you make, and what improvement did you observe?"

This is often more revealing than asking ten additional theoretical questions.
