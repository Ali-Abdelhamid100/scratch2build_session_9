# Code Examples – Web Storage, JSON & SQL

The live demo code from Session 9, ready to run and revise after the session.

---

## Table of Contents

- [Files](#files)
- [How to Run](#how-to-run)
- [1. Memory vs. Web Storage](#1-memory-vs-web-storage)
- [2. JSON Serialization and Defensive Guards](#2-json-serialization-and-defensive-guards)
- [3. Relational Tables and CRUD](#3-relational-tables-and-crud)
- [4. From JSON to a SQL Table](#4-from-json-to-a-sql-table)
- [5. Capstone Schema Template](#5-capstone-schema-template)

---

## Files

| # | File | Topic | Runs in |
| --- | --- | --- | --- |
| 1 | `01-web-storage.js` | RAM vs. `sessionStorage` vs. `localStorage` | DevTools Console |
| 2 | `02-json-guards.js` | `[object Object]`, `JSON.stringify()`, `try/catch` | DevTools Console |
| 3 | `03-relational-crud.sql` | Primary keys, foreign keys, CRUD | SQLite |
| 4 | `04-json-to-sql.sql` | Mapping a JSON object to a table | SQLite |
| 5 | `05-schema-template.sql` | Two related tables, seed data, queries | SQLite |

## How to Run

**JavaScript files**

1. Open any page through Live Server (for example `Mini-Task/index.html`).
2. Press `F12` → **Console**.
3. Copy the code **one step at a time** and press `Enter`.

If Chrome blocks pasting, type `allow pasting` in the Console first.

**SQL files**

Open [sqliteonline.com](https://sqliteonline.com), [dbfiddle.uk](https://dbfiddle.uk) (choose SQLite), or a VS Code SQLite extension, then paste and run. Use a blank database for each file.

---

## 1. Memory vs. Web Storage

| Where the data lives | Survives reload? | Survives closing the tab? |
| --- | --- | --- |
| JavaScript variable (RAM) | No | No |
| `sessionStorage` | Yes | No |
| `localStorage` | Yes | Yes |

> `Ctrl + Shift + T` (reopen closed tab) can bring `sessionStorage` back. To see it disappear, open a **new** tab and type the URL.
>
> In an **Incognito** window, `localStorage` is erased once **all** Incognito windows are closed.

## 2. JSON Serialization and Defensive Guards

Web Storage only stores **strings**.

| Direction | Method |
| --- | --- |
| Object or array → string (before saving) | `JSON.stringify()` |
| String → object or array (after reading) | `JSON.parse()` |

Two things can go wrong when reading:

- **Missing key:** `getItem()` returns `null`.
- **Corrupted text:** `JSON.parse()` throws a `SyntaxError`.

A `null` check handles the first, and `try/catch` handles the second.

## 3. Relational Tables and CRUD

```text
activities                 registrations
----------                 -------------
id (PK)        <────────   activity_id (FK)
title                      id (PK)
seats                      student_name
```

| Operation | SQL | What the example does |
| --- | --- | --- |
| Create | `INSERT` | Adds an activity and a registration |
| Read | `SELECT` | Lists activities with free seats |
| Update | `UPDATE` | Changes seats from 25 to 24 |
| Delete | `DELETE` | Removes registration 1 |

> Always add `WHERE` to `UPDATE` and `DELETE`. Without it, **every row** is affected.

## 4. From JSON to a SQL Table

| JSON key | SQL column | Type |
| --- | --- | --- |
| `id` | `id` | `INTEGER PRIMARY KEY` |
| `title` | `title` | `TEXT` |
| `category` | `category` | `TEXT` |
| `maxSeats` | `max_seats` | `INTEGER` |
| `isOpen` | `is_open` | `BOOLEAN` |

| Feature | SQLite | PostgreSQL |
| --- | --- | --- |
| Auto-increment key | `INTEGER PRIMARY KEY AUTOINCREMENT` | `SERIAL PRIMARY KEY` |
| Boolean default | `DEFAULT 1` | `DEFAULT TRUE` |

## 5. Capstone Schema Template

Use `05-schema-template.sql` as a starting point for your squad's `database/schema.sql` (branch `feature/database-schema`). Your file should include:

- [ ] Relational `CREATE TABLE` statements for your project
- [ ] Primary key and foreign key constraints
- [ ] Sample `INSERT` seed data
- [ ] 3 core `SELECT` queries
