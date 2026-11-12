This page creates a project, connects it to a database and serves its API, step by step. As an
example, a project of employees and departments.

## 1. Create the project

```bash
silence new employees
```

`silence new` downloads two pieces from GitHub and puts them together in a new folder:

- **A template of the frontend** (`web/`), by default the one with
  [ez-ui](https://iissi-us.github.io/ez-ui/en/), a simple stylesheet with a first page ready to
  grow. It also brings the molds of the JS API (`.silence/js_api/`, see [[JS API and molds]]).
- **The admin panel** (`admin/`), a web app to configure and test the project.

It needs the network the first time. To see the templates:

```bash
silence list-templates
```

```text
Templates of the frontend (silence new --template <name>):
    · ez-ui (default) v1.1.2: Frontend with ez-ui: a first page (index.html) ready to grow
    · blank v1.0.1: Only web/index.html
Admin panel: DEAL-US/silence-v3-admin-panel-uikit v1.3.0
```

Some options of `silence new`:

| Option | What it does |
|---|---|
| `--template blank` (or `--blank`) | The minimal template: only `web/index.html` |
| `--url <repo>` | Any GitHub repo as the template |
| `--no-admin` | Without the admin panel (add it later with `silence admin update`) |

The project is described in [[Project structure]].

## 2. Create the database

Silence works with a database that already exists: create it in MariaDB (it may be empty). For
example, with the `mariadb` client:

```sql
CREATE DATABASE employees_db;
```

Put the scripts that create its tables and load its data in the `sql/` folder of the project (for
example, `create_tables.sql` and `populate.sql`). `silence createdb` runs them (see
[[Database]]).

## 3. Run it

```bash
cd employees
silence run
```

```text
Silence v3.0.0
The database is not configured yet (no database selected): set it up in the admin panel.
Web app:      http://127.0.0.1:8080/
API:          http://127.0.0.1:8080/api
Admin panel:  http://127.0.0.1:8080/admin/
```

Silence serves three things on the same port:

- **The web app**, the files of `web/`, at `http://127.0.0.1:8080/`.
- **The API**, the endpoints of the project, at `http://127.0.0.1:8080/api`.
- **The admin panel**, at `http://127.0.0.1:8080/admin/`. Silence opens it in the browser when
  it starts (not in an SSH session, where it only prints its URL; and not with
  `silence run --no-browser`).

`silence run --port 8081` uses another port. Stop it with `Ctrl+C`. Each request is shown in the
console.

## 4. Set up the project

Everything is in `silence.json` (see [[Project structure]]). Silence watches it and loads every
change while it runs.

1. **Connect to the database**: the `database` section, with the database that you created and
   the scripts of `sql/` that create it, in order:

   ```json
   "database": {"host": "127.0.0.1", "port": 3306, "user": "iissi_user", "password": "iissi$user",
                "name": "employees_db", "scripts": ["create_tables.sql", "populate.sql"]}
   ```

2. **Load the database**: `silence createdb` creates it again with those scripts.
3. **Link the users table** (optional): the `auth` section, with the table of the users of your
   app, for login, roles and owners (see [[Users and login]]).
4. **Generate the endpoints**: `silence createapi`, one file per table with its CRUD (see
   [[Endpoints]]).
5. **Test them**: Silence generates the tests from the endpoints, and a client runs them against
   your API (see [[Tests]]).

The project also brings an admin panel at `http://127.0.0.1:8080/admin/`: a web app, separate
from Silence, that does all of this with forms through the admin API of Silence.

After step 4, the API answers at `http://127.0.0.1:8080/api`; for example,
`http://127.0.0.1:8080/api/employees` returns the employees as JSON, and
`http://127.0.0.1:8080/api` lists all the endpoints.

## What comes next

- Decide who can call each endpoint: [[Access control]].
- Write your own endpoints and tests: [[Endpoints]], [[Tests]].
- Call the API from your web app: [[JS API and molds]].
