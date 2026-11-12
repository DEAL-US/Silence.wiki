Every endpoint has an **access level** that says who can call it. Silence generates all the endpoints public, and you decide, one by one, which ones need a session, which ones are only for some roles, and which ones let each user act only on its own rows.

Access control needs the users table linked (see [[Users and login]]): who is calling is known by the session token that the request sends in the `Token` header.

## The four levels

| Level | Who can call it | In the endpoint |
|---|---|---|
| **Public** | Anyone | nothing (as they are generated) |
| **Logged in** | Any user with a session | `"auth_required": true` |
| **Roles** | Only the users with one of those roles | `"allowed_roles": ["CEO", "Manager"]` |
| **Owner** | Each user, only on its own rows; and, optionally, some roles on any row | `"owner": "bossId"` (and maybe `"allowed_roles": ["CEO"]`) |

The generated endpoints are public: to change the access of one, write a copy of it in `endpoints/<table>.json` with its level (see [[Endpoints]]); deleting the copy makes it public again.

The answers when the access is not enough:

```text
PUT /api/employees/5                     (without a session)
401 {"code": 401, "message": "You must be logged in to access this resource"}

DELETE /api/employees/4                  (as a Programmer, the endpoint is only for the CEO)
403 {"code": 403, "message": "Your role does not allow you to access this resource"}
```

## Roles

The role of a user is a column of the users table (for example, `position` in employees, or `role` in people), set in `auth.role` of `silence.json` (see [[Users and login]]).

```json
"delete": {
    "route": "/employees/$employeeId",
    "method": "DELETE",
    "sql": "DELETE FROM employees WHERE employeeId = $employeeId",
    "allowed_roles": ["CEO"]
}
```

**Roles imply a session**: an endpoint with roles (other than `"*"`) needs a session even if it does not say `"auth_required": true` (and if it says `false`, Silence gives a warning, because it is required anyway).

## Owner

With an **owner**, each user only acts on the rows that belong to it. The owner is a column of the endpoint's table with the id of the user that owns each row, that is, the primary key of the users table (`bossId` in employees, the boss of each employee; `student_id` in grades, the student of each grade). It also implies a session.

```json
"update": {
    "route": "/employees/$employeeId",
    "method": "PUT",
    "sql": "UPDATE employees SET salary = $salary WHERE employeeId = $employeeId",
    "request_body_params": ["salary"],
    "owner": "bossId"
}
```

What it does depends on the method:

- **`GET`**: a collection only returns the rows of the user, and a row of another user, asked for by its id, is a `404` (as if it did not exist). The owner column must be in the result of the `SELECT` (`SELECT *` has it).
- **`POST`**: the owner column of the new row is set to the user of the session, whatever the body says.
- **`PUT` and `DELETE`**: on a row of another user, `403`; on a row that does not exist, `404`.

```text
GET /api/employees/team                  (as jimenez, employeeId 2)
200 [{"employeeId": 3, "bossId": 2, …}, {"employeeId": 4, "bossId": 2, …}]

PUT /api/employees/5   {"salary": 1300}  (as linares, who is not its boss)
403 {"code": 403, "message": "Only the owner can modify or delete this resource"}
```

The owner column must hold the id of a user (the primary key of the users table): a column that references the users table (directly, or through the primary key of a subclass, such as `professor_id`, which references `professors`, whose key references `people`), or the primary key of the users table itself (each user, its own row, for example to read its own profile).

### Owner and roles

An endpoint with an owner and some roles lets the owners act on their rows **or** the users with those roles act on any row:

```json
"update": {
    "route": "/employees/$employeeId",
    "method": "PUT",
    "sql": "UPDATE employees SET salary = $salary WHERE employeeId = $employeeId",
    "request_body_params": ["salary"],
    "owner": "bossId",
    "allowed_roles": ["CEO"]
}
```

Here, each boss changes the salary of its team, and the CEO, the salary of anyone:

```text
PUT /api/employees/5   {"salary": 1300}  (as lacalle, the boss of 5)   → 200
PUT /api/employees/5   {"salary": 1300}  (as jimenez, the CEO)         → 200
PUT /api/employees/5   {"salary": 1300}  (as linares, neither)         → 403
  {"code": 403, "message": "Only the owner or the roles CEO can modify or delete this resource"}
```

In a `POST`, a user with one of the roles may send the owner column itself (for example, a teacher who enters the grade of a student); the others always create their own rows.

## Rules that go through other tables: `$loggedId`

The owner is a column of the endpoint's own table, and it covers the rows that belong directly to
a user. A rule that depends on the logged user and goes through other tables is written in the SQL
of your own endpoint with `$loggedId`.

For example, «a teacher only grades the groups that they teach»: the group of a grade is in
`grades`, but its teacher is in `teaching_loads`. Write it in the SQL of your own endpoint with
`$loggedId`, which Silence replaces with the id of the logged user (the endpoint needs a session):

```json
"update": {
  "route": "/grades/$grade_id",
  "method": "PUT",
  "allowed_roles": ["teacher"],
  "request_body_params": ["grade_value"],
  "sql": "UPDATE grades SET grade_value = $grade_value WHERE grade_id = $grade_id AND group_id IN (SELECT group_id FROM teaching_loads WHERE professor_id = $loggedId)"
}
```

A teacher who tries to grade another group changes no row, and gets a `404`, as for a grade that
does not exist. The same works in a `GET` (`… JOIN teaching_loads t ON t.group_id = g.group_id
WHERE t.professor_id = $loggedId`, «the grades of my groups») and in a `DELETE`. Each endpoint has
its own SQL: write the condition in all the ones that need it. When the user owns the row directly,
you do not need `$loggedId`: use the owner.

## The tests of the access

The generated tests (see [[Tests]]) check the access of each endpoint: without a session, a `401`; with a role that is not allowed, a `403`; and, with an owner, a user who is neither the owner nor has one of the roles gets a `403` on a `PUT` or `DELETE`, and a `404` on a `GET` by id. Run them after changing the access of your endpoints.
