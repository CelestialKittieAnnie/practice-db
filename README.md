# Practice DB

A lightweight SQLite practice database (`practice.db`) created during SQLite command-line exercises.

## Contents

- [`practice.db`](./practice.db) — SQLite 3 database containing one practice table (`CREATE TABLE t(x);`, 0 rows).

## Inspect Locally

```bash
sqlite3 practice.db ".schema"
sqlite3 practice.db "SELECT * FROM t;"
```
