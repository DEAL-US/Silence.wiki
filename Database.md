Silence works on a MariaDB (or MySQL) database that **already exists**: it does not create your
tables. You write them, as usual, in SQL scripts, and Silence runs them.

## Connecting

The connection is the `database` section of `silence.json`:

```json
"database": {
    "host": "127.0.0.1",
    "port": 3306,
    "user": "iissi_user",
    "password": "iissi$user",
    "name": "employees_db",
    "scripts": ["create_tables.sql", "populate.sql"]
}
```

The database may be empty. Silence reloads `silence.json` when it changes; if it cannot connect to
the database, the API answers `503` with the reason.

## Loading it: the scripts of sql/

Put in the `sql/` folder of the project the scripts that create the tables, views, triggers and
procedures, and load the data, and list them in `database.scripts`, in the order to run them.
Then:

```bash
silence createdb
```

It needs `database.name` and `database.scripts`, and the database does not need to exist before.
`silence createdb`:

1. drops the database (`DROP DATABASE`) and creates it again (`CREATE DATABASE`);
2. runs each script, in order, after a `USE` of the database.

So the database is always created again from the scripts: it is the way to start again from the
original data, for example before running the tests. The scripts may change the delimiter
(`DELIMITER //`) for triggers and procedures, as in the `mariadb` client. If a script fails,
Silence says which one, in which line and which statement (the scripts before it have already
been run).

The admin API does the same (`POST /_silence/v1/database/reload`), and also lists the scripts of
`sql/` and the tables and views of the database, with their rows; the admin panel uses it.

## Database errors in the API

When a request breaks a rule of the database, Silence answers with an HTTP error and a message
that says why, the same for generated and custom endpoints:

| What happened | Status | Message |
|---|---|---|
| A `CHECK` fails | 400 | `A CHECK constraint failed: …` |
| A `UNIQUE` or primary key value is repeated | 400 | `Duplicate value: …` |
| A foreign key points to a row that does not exist | 400 | `The referenced row does not exist: …` |
| A row that other rows reference is deleted or changed | 400 | `The row is referenced by other rows: …` |
| A required value is missing, out of range, too long, or a wrong date | 400 | `A required value is missing: …`, `Value out of range: …`… |
| A trigger or procedure runs `SIGNAL SQLSTATE '45000'` | 400 | the message of the `SIGNAL`, as it is |
| The database cannot be reached | 503 | `Cannot connect to the database: …` |
| Any other error (an error in the SQL of the endpoint) | 500 | `SQL error in endpoint 'getAll' (auto_employees.json): …` |

The response is JSON: `{"code": 400, "message": "…", "sqlError": 4025}`, with the error number of
the database in `sqlError`. So the business rules that you write as triggers reach the client with
your own message:

```sql
SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'RN03: The periods of a task cannot overlap';
```

answers `400 {"message": "RN03: The periods of a task cannot overlap", …}`.

See also [[Endpoints]] and [[Access control]].
