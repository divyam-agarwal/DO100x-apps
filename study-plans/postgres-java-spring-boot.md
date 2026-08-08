# Study Plan: SQL & PostgreSQL for Java + Spring Boot

A structured, hands-on plan to build strong SQL/PostgreSQL fundamentals and apply
them in idiomatic Java and Spring Boot applications. Designed for roughly **8 weeks**
at ~6–8 hours/week, but each phase is self-contained so you can go faster or slower.

## How to use this plan

- Each week has **concepts**, **hands-on tasks**, and a **deliverable** you can commit.
- Keep one running project (a "Bookstore" or "Task Tracker" API) that grows every week.
  Learning sticks far better when everything lands in the same codebase.
- Prefer running PostgreSQL in Docker so you can reset state freely (see Setup).
- Write down what surprised you each week. Those notes become your reference later.

---

## Prerequisites

- Java 21 (LTS) with a build tool — **Maven** or **Gradle**.
- Basic Java: classes, generics, collections, streams, exceptions.
- An IDE (IntelliJ IDEA recommended) and a SQL client (DBeaver, `psql`, or IntelliJ's DB tools).
- Docker (for a disposable PostgreSQL instance).

### Setup: PostgreSQL in Docker

```bash
docker run --name pg-study \
  -e POSTGRES_USER=app \
  -e POSTGRES_PASSWORD=app \
  -e POSTGRES_DB=bookstore \
  -p 5432:5432 \
  -d postgres:16

# Connect with psql:
docker exec -it pg-study psql -U app -d bookstore
```

### Spring Boot starter dependencies you'll use

```
spring-boot-starter-web
spring-boot-starter-data-jpa
org.postgresql:postgresql          # JDBC driver
spring-boot-starter-jdbc           # for JdbcTemplate / JdbcClient work
org.flywaydb:flyway-core           # schema migrations
spring-boot-starter-validation
org.testcontainers:postgresql      # integration tests (test scope)
spring-boot-testcontainers         # test scope
```

`application.yml` baseline:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/bookstore
    username: app
    password: app
  jpa:
    hibernate:
      ddl-auto: validate        # let Flyway own the schema, not Hibernate
    properties:
      hibernate:
        format_sql: true
    open-in-view: false          # important: avoid lazy-loading in the view layer
  flyway:
    enabled: true
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.orm.jdbc.bind: TRACE   # see bound parameter values
```

---

## Week 1 — SQL Foundations & Relational Modeling

**Concepts**
- Relational model: tables, rows, columns, primary keys, foreign keys.
- `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`/`OFFSET`, `DISTINCT`.
- Data types that matter in Postgres: `text` vs `varchar`, `integer`/`bigint`,
  `numeric` (money!), `boolean`, `timestamptz` (prefer over `timestamp`), `uuid`.
- Normalization to 3NF and when to deliberately denormalize.

**Hands-on**
- Design a schema for the Bookstore: `authors`, `books`, `customers`, `orders`, `order_items`.
- Write DDL by hand. Add PKs, FKs, `NOT NULL`, `CHECK`, and `UNIQUE` constraints.
- Insert ~20 rows across tables and write 10 increasingly specific `SELECT`s.

**Deliverable:** `V1__initial_schema.sql` plus a seed file. Commit both.

---

## Week 2 — Joins, Aggregation & Set Operations

**Concepts**
- `INNER`, `LEFT`/`RIGHT`, `FULL`, `CROSS` joins; self-joins.
- `GROUP BY`, `HAVING`, aggregate functions (`count`, `sum`, `avg`, `min`, `max`).
- `NULL` semantics (three-valued logic) — the #1 source of "wrong result" bugs.
- `UNION`/`UNION ALL`, `INTERSECT`, `EXCEPT`.

**Hands-on**
- "Top 5 best-selling books", "revenue per author", "customers with no orders".
- Deliberately break a query with `NULL` and fix it with `COALESCE`/`IS NULL`.

**Deliverable:** A `queries/analytics.sql` file with 8 annotated reporting queries.

---

## Week 3 — JDBC & Spring's Lightweight Data Access

**Concepts**
- What JDBC actually does: `Connection`, `PreparedStatement`, `ResultSet`.
- **Always** use bind parameters (`?`) — never string-concatenate SQL (SQL injection).
- Spring's `JdbcClient` (Spring 6.1+) and `JdbcTemplate`; `RowMapper`.
- Connection pooling with HikariCP (Spring Boot's default) — pool size basics.

**Hands-on**
- Build a `BookRepository` using `JdbcClient`. Implement CRUD with mapped rows.
- Compare a parameterized query vs a concatenated one — try to inject and confirm the fix.

```java
List<Book> findByAuthor(long authorId) {
    return jdbcClient.sql("SELECT id, title, price FROM books WHERE author_id = :id")
        .param("id", authorId)
        .query(Book.class)
        .list();
}
```

**Deliverable:** A working `/books` REST endpoint backed by `JdbcClient`.

---

## Week 4 — Spring Data JPA & Hibernate Fundamentals

**Concepts**
- ORM mapping: `@Entity`, `@Id`, `@GeneratedValue` (prefer `IDENTITY` or a sequence in Postgres).
- Relationships: `@ManyToOne`, `@OneToMany`, `@ManyToMany`, `@OneToOne`; owning vs inverse side.
- **`FetchType.LAZY` by default** for associations; understand the persistence context.
- Repositories: `JpaRepository`, derived query methods, `@Query` (JPQL and native).
- DTO projections — return DTOs, not entities, from your API.

**Hands-on**
- Map the whole Bookstore schema to entities. Keep Flyway as the schema owner
  (`ddl-auto: validate`), so entities must match migrations exactly.
- Add derived queries and one `@Query` with a JPQL join.

**Deliverable:** JPA-backed repositories replacing (or alongside) the JDBC ones.

---

## Week 5 — The N+1 Problem, Fetching & Performance

**Concepts**
- The **N+1 select problem** — the most common JPA performance trap.
- Fixes: `JOIN FETCH`, `@EntityGraph`, `@BatchSize`, and DTO projections.
- `EXPLAIN` / `EXPLAIN ANALYZE` in Postgres — read a query plan.
- Indexes: B-tree, partial, composite, expression indexes; index-only scans.
- Why `open-in-view: false` matters and how `LazyInitializationException` happens.

**Hands-on**
- Reproduce N+1 (log SQL, count the queries), then fix it three different ways.
- Add indexes to slow queries and confirm the plan changes with `EXPLAIN ANALYZE`.

**Deliverable:** A short `notes/performance.md` with before/after query counts and plans.

---

## Week 6 — Transactions, Concurrency & Isolation

**Concepts**
- ACID; Postgres MVCC (readers don't block writers).
- Isolation levels: `READ COMMITTED` (Postgres default) vs `REPEATABLE READ` vs `SERIALIZABLE`.
- Anomalies: dirty read, non-repeatable read, phantom read, lost update.
- Spring `@Transactional`: propagation, `readOnly`, rollback rules, and the
  **self-invocation pitfall** (calling a `@Transactional` method from the same class).
- Optimistic locking with `@Version`; pessimistic locks (`SELECT ... FOR UPDATE`).

**Hands-on**
- Simulate a lost update (two threads decrement stock) and fix it with `@Version`.
- Write a service where propagation matters (outer + inner transactional methods).

**Deliverable:** An "order placement" flow that safely decrements inventory under contention.

---

## Week 7 — Migrations, Testing & Postgres-Specific Features

**Concepts**
- **Flyway** migrations: versioned vs repeatable, naming, and never editing applied migrations.
- **Testcontainers** for real-Postgres integration tests (no H2 surprises).
- `@DataJpaTest` vs `@SpringBootTest`; slicing tests.
- Postgres power features: `jsonb` (+ GIN indexes), arrays, `generated` columns,
  window functions (`ROW_NUMBER`, `RANK`), CTEs (`WITH`), `RETURNING`, upsert
  (`INSERT ... ON CONFLICT DO UPDATE`), full-text search basics.

**Hands-on**
- Add a `jsonb` column (e.g. book metadata) and query it with `->>` and a GIN index.
- Write a window-function report ("rank books within each genre by sales").
- Convert an insert-or-update flow to `ON CONFLICT`.
- Write one Testcontainers integration test that runs migrations and asserts a query.

**Deliverable:** Green integration test suite running against Postgres in Testcontainers.

---

## Week 8 — Production Concerns & Capstone

**Concepts**
- Connection pool sizing (HikariCP), statement timeouts, and slow-query logging.
- Pagination done right: keyset/seek pagination vs `OFFSET` for large tables.
- Auditing (`@CreatedDate`/`@LastModifiedDate`), soft deletes, and enums in Postgres.
- Schema/versioning discipline in CI; running migrations on deploy.
- Observability: p95 latency, query metrics, `pg_stat_statements`.

**Capstone**
Ship the Bookstore API end to end:
- Flyway-managed schema, JPA + a couple of hand-tuned native/`JdbcClient` queries.
- Transactional order flow with optimistic locking.
- Keyset pagination on the book listing.
- Testcontainers integration tests in CI.
- A README documenting the data model and the three trickiest queries.

**Deliverable:** Tagged `v1.0` of the capstone with tests passing in CI.

---

## Common pitfalls to internalize

| Pitfall | Fix |
| --- | --- |
| String-concatenated SQL | Always bind parameters (`?` / `:name`) |
| N+1 selects | `JOIN FETCH` / `@EntityGraph` / DTO projections |
| Returning entities from controllers | Map to DTOs; keeps API stable and avoids lazy issues |
| `open-in-view: true` (default) hiding N+1 | Set it `false` and fetch explicitly |
| Letting Hibernate own the schema (`ddl-auto: update`) | Use Flyway; `ddl-auto: validate` |
| `float`/`double` for money | Use `numeric`/`BigDecimal` |
| `timestamp` without time zone | Prefer `timestamptz` |
| `@Transactional` self-invocation not applying | Move the method to another bean |
| Testing on H2, deploying on Postgres | Use Testcontainers with real Postgres |
| `OFFSET` pagination on big tables | Use keyset/seek pagination |

---

## Reference resources

- **PostgreSQL docs** — the official manual is excellent; read the "Tutorial" and
  "The SQL Language" chapters. https://www.postgresql.org/docs/current/
- **Spring Data JPA reference** — https://docs.spring.io/spring-data/jpa/reference/
- **Spring Framework Data Access (JDBC, transactions)** —
  https://docs.spring.io/spring-framework/reference/data-access.html
- **Hibernate ORM User Guide** — https://hibernate.org/orm/documentation/
- **Flyway docs** — https://documentation.red-gate.com/flyway
- **Testcontainers for Java** — https://java.testcontainers.org/modules/databases/postgres/
- **Use The Index, Luke!** (indexing & SQL performance) — https://use-the-index-luke.com/
- **Vlad Mihalcea's blog** — deep, practical JPA/Hibernate/Postgres articles.

---

## Quick self-check (you should be able to answer these by the end)

1. When would you use `JdbcClient` instead of Spring Data JPA?
2. What causes the N+1 problem and three distinct ways to fix it?
3. Why is `timestamptz` preferred over `timestamp` in Postgres?
4. What isolation level does Postgres use by default, and what anomaly can still occur?
5. How does optimistic locking (`@Version`) prevent a lost update?
6. Why should Flyway, not Hibernate, own your production schema?
7. When is keyset pagination better than `OFFSET`, and why?
8. How do you read an `EXPLAIN ANALYZE` plan to decide whether an index helped?
