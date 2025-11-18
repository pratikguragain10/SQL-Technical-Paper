# SQL Concepts - Technical Paper

## Introduction

- Structured query language (SQL) is a programming language for storing and processing information in a relational database.
- This paper introduces core SQL concepts as a format of technical paper alongside some simple and real-life examples.

---

## 1. ACID Properties

**ACID** stands for **Atomicity, Consistency, Isolation, Durability**. These properties ensure reliable database transactions.

### Definitions

* **Atomicity**: A transaction must complete fully or not at all.
* **Consistency**: A transaction must leave the database in a valid state.
* **Isolation**: Concurrent transactions should not interfere with each other.
* **Durability**: Once a transaction is committed, it remains saved even after failures.

### Simple Example

Transferring money between bank accounts: deduct from Account A and add to Account B. Both actions must succeed or fail together.

### Real-Life Example

At an ATM, if you withdraw money and the machine crashes, it should not deduct the amount without dispensing cash.

---

## 2. CAP Theorem

CAP stands for **Consistency, Availability, Partition Tolerance**. A distributed database can only guarantee **two** of the three.

### Definitions

* **Consistency**: Every node returns the same data.
* **Availability**: Every request gets a response.
* **Partition Tolerance**: The system works even if network communication fails between nodes.

### Simple Example

A distributed key-value store may choose Availability and Partition Tolerance (AP) but sacrifice Consistency.

### Real-Life Example

WhatsApp may show you sent messages even when the internet is unstable. Messages sync later—this prioritizes AP over strict consistency.

---

## 3. Joins

A **JOIN** combines data from two or more tables.

### Types of Joins

* INNER JOIN
* LEFT JOIN
* RIGHT JOIN
* FULL JOIN

### Simple Example

Table **Students** and **Marks** joined on student_id.

### Real-Life Example

E-commerce app joining **Orders** and **Users** to display user information with their orders.

---

## 4. Aggregations & Filters in Queries

Aggregations compute summary values.

* COUNT()
* SUM()
* AVG()
* MIN(), MAX()

Filters use **WHERE**, **HAVING**.

### Simple Example

COUNT all students with marks > 90.

### Real-Life Example

Netflix counts how many users watched a movie.

---

## 5. Normalization

Normalization organizes data to reduce redundancy.

### Common Forms

* 1NF: No repeating groups
* 2NF: No partial dependencies
* 3NF: No transitive dependencies

### Simple Example

Separate student data and address data into two tables.

### Real-Life Example

A hospital storing patient records separately from doctor details avoids duplication.

---

## 6. Indexes

Indexes speed up data retrieval.

### Simple Example

Index on email column to speed up login queries.

### Real-Life Example

Library indexing by book title or author improves search speed.

---

## 7. Transactions

A **transaction** is a group of SQL operations executed as a single unit.

### Simple Example

INSERT into multiple related tables at once.

### Real-Life Example

Booking a movie ticket—seat availability, payment, and confirmation happen in one transaction.

---

## 8. Locking Mechanism

Locks prevent conflicts when multiple transactions access the same data.

### Types of Locks

* Shared Lock
* Exclusive Lock

### Simple Example

Two users editing the same record—one must wait.

### Real-Life Example

Google Docs prevents conflicts by versioning and collaborative locking.

---

## 9. Database Isolation Levels

Isolation levels define how transactions interact.

### Levels

* Read Uncommitted
* Read Committed
* Repeatable Read
* Serializable

### Simple Example

Avoid reading uncommitted data (dirty reads).

### Real-Life Example

E-commerce inventory must not show incorrect stock when multiple users purchase simultaneously.

---

## 10. Triggers

Triggers run automatically in response to events like INSERT, UPDATE, DELETE.

### Simple Example

Log all user updates into an audit table.

### Real-Life Example

Banks use triggers to track all account balance changes.

---

## Conclusion

These foundational concepts form the core of how databases operate. Mastering them enables building reliable, scalable, and efficient systems. As you progress, hands-on practice will strengthen your understanding and intuition.

---

## References

- https://aws.amazon.com/what-is/sql/
- https://www.w3schools.com/sql/sql_intro.asp
- https://www.databricks.com/glossary/acid-transactions
