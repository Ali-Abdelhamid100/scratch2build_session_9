# Scratch2Build – Session 9 (Online)

## Web Storage, JSON & SQL Fundamentals

Refreshing a web page wipes every JavaScript variable. This session shows how to **keep data after a reload** with Web Storage and JSON, then how to **model that data in relational tables** with SQL.

> **Week 5 Online "Discover" Session** — Milestone 2 launch.

---

## Table of Contents

- [Skills Practiced](#skills-practiced)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Session Path](#session-path)
- [Assignment #5](#assignment-5)
- [Resources](#resources)

---

## Skills Practiced

- Comparing memory, `sessionStorage` and `localStorage`
- Saving and reading objects with `JSON.stringify()` and `JSON.parse()`
- Handling empty or corrupted storage with `try/catch` and `Array.isArray()`
- Designing tables with primary and foreign keys
- Writing SQL CRUD queries
- Mapping frontend JSON to database tables

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── Mini-Task/
│   ├── README.md
│   ├── index.html
│   ├── storage-bug.js
│   └── query.sql
└── Code Examples/
    ├── README.md
    ├── 01-web-storage.js
    ├── 02-json-guards.js
    ├── 03-relational-crud.sql
    ├── 04-json-to-sql.sql
    └── 05-schema-template.sql
```

| Folder | Purpose |
| --- | --- |
| [`Mini-Task/`](Mini-Task/) | 15-minute live challenge: fix 3 bugs and complete 3 SQL TODOs |
| [`Code Examples/`](Code%20Examples/) | Live demo code for revision |

## Getting Started

**You need:** Git, VS Code with the Live Server extension, Google Chrome, and a SQLite runner ([sqliteonline.com](https://sqliteonline.com) works in the browser).

```bash
git clone https://github.com/FCAI-E-Club-Tech-Committee/scratch2build_session_9.git
cd scratch2build_session_9
code .
```

## Session Path

| Order | Topic | Where |
| --- | --- | --- |
| 1 | Memory vs. Web Storage | [`01-web-storage.js`](Code%20Examples/01-web-storage.js) |
| 2 | JSON and defensive guards | [`02-json-guards.js`](Code%20Examples/02-json-guards.js) |
| 3 | Relational tables and CRUD | [`03-relational-crud.sql`](Code%20Examples/03-relational-crud.sql) |
| 4 | **Live Mini-Task** | [`Mini-Task/`](Mini-Task/) |
| 5 | JSON to SQL mapping | [`04-json-to-sql.sql`](Code%20Examples/04-json-to-sql.sql) |
| 6 | Capstone schema template | [`05-schema-template.sql`](Code%20Examples/05-schema-template.sql) |

## Assignment #5

**Persistent LocalStorage Data Manager** — implement the 7 functions in `js/storageManager.js`.

| Item | Detail |
| --- | --- |
| Deadline | Thursday, 11:59 PM EET |
| Deliverable | Feature-branch pull request + 1 peer code review |
| Squad task | PR on `feature/database-schema` adding `database/schema.sql` |

See the Assignment #5 student guide for the full requirements.

## Resources

- [MDN – `Window.localStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [MDN – `JSON`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
- [JavaScript.info – localStorage & sessionStorage](https://javascript.info/localstorage)
- [JavaScript.info – Error handling with `try...catch`](https://javascript.info/try-catch)
- [Chrome DevTools – View and edit localStorage](https://developer.chrome.com/docs/devtools/storage/localstorage)
