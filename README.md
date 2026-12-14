# 🗄️ DBS with MySQL

> Learn database systems from zero to a working project, with notes, runnable SQL, exercises with hidden answers, and a capstone, all in one repo.

I made this while learning databases myself and struggling to find one place that explained the **theory** (keys, normalization, architecture) and the **practice** (real MySQL queries you can run) together, in plain language. If you're starting from scratch, this is the path I wish I'd had.

## 📚 What's inside

The repo has two parts. Do **theory** first for the concepts, then **mysql** for hands-on SQL, or jump between them. Each chapter stands on its own.

### Part 1: Theory

| # | Chapter | You'll learn |
|---|---------|--------------|
| 01 | [DBMS Basics](theory/01-dbms-basics) | History, file system vs DBMS, why databases exist |
| 02 | [Architecture & Data Models](theory/02-architecture-and-models) | Three-schema architecture, data independence, data models |
| 03 | [DB System Architectures](theory/03-db-system-architectures) | Centralized, client-server, parallel, distributed |
| 04 | [Design & Users](theory/04-design-and-users) | Database design process, types of database users |
| 05 | [Relational Model & Keys](theory/05-relational-model-keys) | Tables, tuples, primary/foreign/candidate keys |
| 06 | [ER Modeling](theory/06-er-modeling) | Entities, relationships, ER diagrams |
| 07 | [Functional Dependencies](theory/07-functional-dependencies) | FDs, Armstrong's axioms |
| 08 | [Normalization](theory/08-normalization) | Anomalies, 1NF, 2NF, 3NF, BCNF |

### Part 2: MySQL

| # | Chapter | You'll learn |
|---|---------|--------------|
| 01 | [Setup & SQL Basics](mysql/01-setup-and-sql-basics) | Installing MySQL, connecting, first queries |
| 02 | [DDL](mysql/02-ddl) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| 03 | [Constraints](mysql/03-constraints) | `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `DEFAULT` |
| 04 | [DML](mysql/04-dml) | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| 05 | [Functions](mysql/05-functions) | Single-row and aggregate functions, `GROUP BY`, `HAVING` |
| 06 | [Joins](mysql/06-joins) | `INNER`, `LEFT`, `RIGHT`, `SELF`, `CROSS` |
| 07 | [Subqueries](mysql/07-subqueries) | Single-row, multi-row, correlated |
| 08 | [Views & Indexes](mysql/08-views-and-indexes) | Virtual tables, speeding up queries |
| 09 | [Access Control](mysql/09-access-control) | Users, roles, `GRANT` / `REVOKE` |
| 10 | [Security & Java](mysql/10-security-and-java) | SQL injection, prepared statements, JDBC |
| 11 | [Stored Programs](mysql/11-stored-programs) | Procedures, functions, cursors, error handlers |
| ⭐ | [Capstone](mysql/capstone) | Design and build a complete database end to end |

## 🧱 How each chapter is organized

```
chapter-name/
├── notes.md          # concepts explained simply, with example outputs
├── assignment.md     # practice questions (answers hidden in expandable sections)
├── mini-project.md   # apply the chapter to a growing project
├── leetcode.md       # extra practice problems (where relevant)
└── sql/              # runnable .sql files for every example and solution
```

Answers in `assignment.md` are hidden on purpose. **Try first, then click to check.**

## 🚀 Getting started

**1. Install MySQL** (or use Docker, easier):

```bash
cd setup
docker compose up -d
```

See [setup/install-mysql.md](setup/install-mysql.md) for Windows, macOS, and Linux instructions.

**2. Load the sample database** used in many chapters:

```bash
mysql -u root -p < setup/hr-schema-mysql.sql
```

**3. Open a chapter, read the notes, and run the `.sql` files yourself.** Typing the queries out beats copy-pasting.

## 🎯 The capstone

Throughout Part 2, the mini-projects build toward one final project: **design your own database from scratch**, going from an ER diagram, to normalization, to tables with constraints, to seed data, to queries, to views, to a stored procedure, to a restricted user. By the end you'll have something real to show.

## ✅ Progress

- [ ] Part 1: Theory (8 chapters)
- [ ] Part 2: MySQL (11 chapters)
- [ ] Capstone

## 🤝 Contributing

Found a typo, a wrong answer, or a confusing explanation? Open an issue or send a pull request. This repo exists so learners don't have to struggle, so fixes that make things clearer are always welcome.

## 🙏 Credits

- Sample HR database by [Andrei N. Ciobanu](https://github.com/AndreiCiobanu), shared freely for reuse.
- Built while studying Database Systems at Mehran University of Engineering & Technology, Jamshoro. All notes are written in my own words.

## 📄 License

Released under the [MIT License](LICENSE).

---

⭐ If this helped you, star the repo so others can find it.
