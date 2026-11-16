An **endpoint** is an operation of your REST API: a method and a route (`GET /api/employees/3`) that runs one SQL statement on your database and returns its result as JSON. Silence generates the usual ones from your tables, and you write your own for anything else.

## Generated and custom endpoints

Silence works with two kinds of files in the `endpoints/` folder of your project:

| File | Who writes it | What it has |
|---|---|---|
| `endpoints/auto_<table>.json` | Silence | The CRUD of each table: `getAll`, `getById`, `create`, `update` and `delete` (only `getAll` for a view or a table without a single primary key) |
| `endpoints/<table>.json` | You | Your own endpoints, and your changes to the generated ones |

The generated endpoints are created from the database schema with `silence createapi` (see [[Command line]]). Generating them again overwrites the `auto_` files, so never edit them: they are only read.

**All the generated endpoints are public**: anyone can call them. Deciding who can call each one is your job (see [[Access control]]).

**A custom endpoint replaces a generated one** with the same method and route. That is how a generated endpoint is customized: copy it to `endpoints/<table>.json` (with the same method and route) and change the copy, which is the one served. Deleting the copy brings back the generated one (run `silence createapi` again if it was generated after the copy existed).

Silence watches the `endpoints/` folder: when a file changes, the endpoints are reloaded at once, without restarting `silence run`. If a file has an error, that endpoint is not loaded, and the error appears in the console (and in the state that the admin API gives).

## The definition of an endpoint

Each file is a JSON object with one entry per endpoint, by name:

```json
{
    "getByCity": {
        "description": "The departments of a city",
        "route": "/departments/byCity",
        "method": "GET",
        "sql": "SELECT * FROM departments WHERE city = $city",
        "query_params": ["city"]
    }
}
```

| Key | Required | Meaning |
|---|---|---|
| `route` | yes | The route, after the API prefix (`/api`), with its params as `$name`: `/employees/$employeeId` |
| `method` | no (`GET`) | `GET`, `POST`, `PUT` or `DELETE` |
| `sql` | yes | The SQL statement, with the params as `$name`, and `$loggedId` for the id of the logged user (see [[Access control]]) |
| `description` | no | What it does (it appears in the summary of the API) |
| `request_body_params` | no | The params of the request body (`POST` and `PUT`) |
| `query_params` | no | The params of the query string that the SQL uses (`?city=Sevilla`) |
| `auth_required` | no (`false`) | It needs a session (see [[Access control]]) |
| `allowed_roles` | no (`["*"]`) | The roles that can call it; `"*"` is any user with a session |
| `owner` | no | The column with the id of the user that owns each row (see [[Access control]]) |
| `disabled` | no | `true`: the endpoint is not published (only in a custom endpoint) |

The SQL params come from three places:

- **The route**: `/employees/$employeeId` gives `$employeeId`.
- **The body** of a `POST` or `PUT`, as JSON or as a form: the names of `request_body_params`.
- **The query string**: the names of `query_params`. If one is missing, the answer is a `400`:

```text
GET /api/departments/byCity
{"code": 400, "message": "Missing parameter 'city' in the query string (?city=...)"}

GET /api/departments/byCity?city=Sevilla
[{"city": "Sevilla", "departmentId": 3, "name": "Informática"}]
```

The values are passed to the database as parameters, never pasted into the SQL: they cannot inject SQL.

## Reading: filtering, sorting and paging

The result of any `GET` can be filtered, sorted and paged with the query string (these params are not used by the SQL, they are applied to its result):

| Param | Example | Effect |
|---|---|---|
| `column=value` | `?position=Manager` | Only the rows with that value (not case sensitive) |
| `_sort` | `?_sort=salary` | Sorted by that column |
| `_order` | `?_order=desc` | Descending order (`asc` by default) |
| `_limit` | `?_limit=10` | At most that many rows |
| `_page` | `?_limit=10&_page=1` | That page of `_limit` rows; the first one is `_page=0` |

```text
GET /api/employees?position=Manager&_sort=salary&_order=desc&_limit=2
[{"employeeId": 1, "firstName": "Pedro", "position": "Manager", "salary": 2300.0, …},
 {"employeeId": 3, "firstName": "Lola", "position": "Manager", "salary": 2300.0, …}]
```

A `GET` whose route ends with a param (`/departments/$departmentId`) and finds no row answers `404 Not found`. The others answer a list (maybe empty).

## Writing: POST, PUT and DELETE

- **`POST`** (an `INSERT`) answers `201` with the id of the new row:

  ```text
  POST /api/departments   {"name": "Sales", "city": "Madrid"}
  201 {"affectedRows": 1, "lastId": 4}
  ```

  A param that is not sent is left out of the `INSERT` if its column is optional (it accepts `NULL`, has a `DEFAULT` or is `AUTO_INCREMENT`), so the database uses its default. If it is required, the answer is a `400`: `Missing parameter 'email' in the request body`.

  An empty value (`""`) for a column that accepts `NULL` is stored as `NULL`, in a `POST` and in a `PUT`: an HTML form cannot send `NULL` (an empty field, or the empty option of a `<select>`, sends `""`).

- **`PUT`** (an `UPDATE`) is a partial update: the columns that are not sent keep their value.

  ```text
  PUT /api/departments/2   {"city": "Huelva"}
  200 {"affectedRows": 1, "lastId": 0}
  ```

- **`DELETE`** answers `200` with `affectedRows`.

A `PUT` or `DELETE` whose route ends with a param and finds no row answers `404 Not found`.

## Answers and errors

Every error has the same shape, `{"code": …, "message": "…"}`, and the database errors also say their number (`sqlError`):

| Code | When |
|---|---|
| `200` | It worked (`GET`, `PUT`, `DELETE`) |
| `201` | A row was created (`POST`), with its `lastId` |
| `400` | The request is not valid: a missing param, or the database rejected the data (a `CHECK`, a duplicated `UNIQUE` value, a foreign key, a value too long, or a `SIGNAL` of a trigger) |
| `401` | It needs a session and there is none (or it is not valid, has expired or was closed) |
| `403` | The user's role is not allowed, or the row belongs to another user |
| `404` | The row does not exist, or there is no endpoint with that method and route |
| `405` | The route exists, but not with that method |
| `500` | The SQL of the endpoint has an error (the message says where) |
| `503` | The database cannot be reached |

```text
PUT /api/employees/5   {"salary": -5}
400 {"code": 400, "message": "A CHECK constraint failed: CONSTRAINT `validSalary` failed for …", "sqlError": 4025}
```

The message of a `SIGNAL SQLSTATE '45000'` in a trigger reaches the client as it is, so a business rule can explain itself: `{"code": 400, "message": "RN03: The periods of a task cannot overlap"}`.

## The users table and its passwords

The endpoints of the users table (the one linked in `silence.json`, see [[Users and login]]) are like the others, with one difference: its password column. With encrypted passwords (`argon2`), the reads never send the passwords, and the writes store them encrypted. A public endpoint that changes the users table gets a warning (anybody could change users, their roles and their passwords): give it a session and a role.

## Disabled endpoints

To stop publishing an endpoint (for example, the generated `DELETE` of a table that should never be deleted from the app), write a copy of it in the custom file of its table with `"disabled": true`. A disabled endpoint is not served (`404`, or `405` if the route has other methods), nor listed in the summary of the API, the JS API or the generated tests. Deleting the copy brings back the generated one.

## Decimal numbers

The `DECIMAL` columns are sent as JSON numbers. To send them as strings, exact (`"2300.00"`), set `server.decimals_as_strings` to `true` in `silence.json`.

## The summary of the API

`GET /api` lists the endpoints that are being served, with their method, route and description (and the login and logout, if they are on):

```json
[{"description": "Gets all entries from 'departments'", "method": "GET", "route": "/api/departments"},
 {"description": "Gets an entry from 'departments' by its primary key", "method": "GET", "route": "/api/departments/$departmentId"},
 …]
```

The functions to call the endpoints from your web app are the JS API (see [[JS API and molds]]).
