Silence helps you check that your API does what it should with **tests**. Silence writes many of them for you, you add your own for your business rules, and a client runs them (for example, the admin panel of the project).

## What a test is

A test is always a **single request** and **what you expect** from it: a status code and, optionally, a piece of the error message. For example: «`PUT /employees/4/salary` with a negative salary, as user 2, must answer `400` with a message that contains `validSalary`».

Silence itself never runs tests: a client (for example, the admin panel) sends the requests to your API and compares the answers.

## Generated tests

Silence writes tests for your endpoints, with the data of your database, in `tests/auto_<table>.json`, next to your own. It writes them again **whenever the endpoints change** (when they are generated with `silence createapi`, and when you write, change or delete one of yours) and when the database is created again (`silence createdb`), so they always follow your endpoints and use its original data. Do not edit them: they would be written again. For each endpoint, as far as it makes sense:

| Case | What it checks |
|---|---|
| `ok` | The positive case: a `GET` returns the current rows (200), a `POST` creates a row (201), a `PUT` updates one with its current values (200), a `DELETE` deletes a row that no other row references (200) |
| `not_found` | A row that does not exist is a 404 |
| `missing_param` | A `POST` without a required parameter is a 400 |
| `missing_query` | Without a parameter of the query string, a 400 |
| `no_session` | Without a session, a 401 (if the endpoint needs one) |
| `wrong_role` | With a role that is not allowed, a 403 |
| `not_owner` | A user who is not the owner of the row: 403 in a `PUT` or `DELETE`, 404 in a `GET` by id (see [[Access control]]) |

They are named `<table>_<endpoint>_<case>`, for example `employees_getById_not_found`. Silence uses real values of your data for the positive cases and values that do not exist for the negative ones.

A generated test can fail because of a rule of yours that Silence does not know about, for example a trigger that rejects the invented data of a `POST`. That is expected: write a custom test for that case (see below).

## Custom tests

Your own tests go in `tests/<table>.json`, one object per test. Write them for your **business rules** (a `CHECK`, a trigger, an owner…) or for any case that the generated tests do not cover. Their names cannot be the names of generated tests.

The **short form** puts the request as a key, `"METHOD /path"`, with the body as its value (`null` without a body):

```json
{
    "employees_salary_ok": {
        "description": "The boss of an employee changes their salary",
        "PUT /employees/4/salary": {"salary": 1500},
        "as": 2,
        "expect": 200
    },
    "employees_salary_check": {
        "description": "A negative salary breaks the CHECK validSalary",
        "PUT /employees/4/salary": {"salary": -5},
        "as": 2,
        "expect": {"status": 400, "message": "validSalary"}
    },
    "employees_create_no_session": {
        "description": "Only a logged-in user can create employees",
        "POST /employees": {"email": "new@company.com", "password": "new", "firstName": "Ana",
                            "lastName": "Test", "salary": 1000, "departmentId": 1, "isActive": 1},
        "expect": 401
    }
}
```

- The path goes **after the API prefix**: `/employees/4/salary`, not `/api/employees/4/salary`.
- `as`: the primary key of the user who sends the request. The client that runs the test opens a session for that user without its password (`POST /_silence/v1/users/{id}/session`). Without `as` (or with `null`), the request has no session.
- `expect`: a status (`403`) or `{"status": 400, "message": "validSalary"}`, where `message` is a piece of text that the error message must contain. Without `expect`, any 2xx status is expected.
- `description` (optional) says what the test checks; `endpoint` (optional, e.g. `"PUT /employees/$employeeId/salary"`) says which endpoint it belongs to.

The **long form** is the same with the request as an object:

```json
"employees_salary_not_found": {
    "request": {"method": "PUT", "path": "/employees/999/salary", "body": {"salary": 1500}, "as": 2},
    "expect": 404
}
```

A test has exactly one request: there are no sequences of tests, and `expect` only has `status` and `message`.

You write them by hand in `tests/<table>.json`; Silence checks them when they are saved (a wrong one appears as an error).

## Running the tests

A client runs them against your API. The admin API gives everything it needs:
`GET /_silence/v1/tests/generated` (the generated tests, those of `tests/auto_<table>.json`), the
other files of `tests/` (the custom ones), `POST /_silence/v1/database/reload` (to start from the original data)
and `POST /_silence/v1/users/{id}/session` (the session of each `as`). The admin panel of the project
does it, in this way:

- It creates the database again with the scripts of `sql/` (if `database.scripts` has some), so
  that the tests start from the original data.
- It runs the tests in the order `GET`, `POST`, `PUT`, `DELETE`, so that the reads see the original
  data and a deletion does not break the other tests. Tests change your database: there are no
  transactions.
- A test passes if the status is the expected one (any `2xx` if it does not say) and, if it says a
  message, the error message contains it.
