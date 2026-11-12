Silence notes every request to your app, so that you can see what your web app and your tests ask for, and what your API answers.

## The console

`silence run` writes one line per request in its console, with the time, `[API]` or `[WEB]`, the method, the path, the status (green, yellow or red) and, in the errors, the message:

```text
12/11/2026 14:13:27 | [API] PUT /api/employees/2 - 403 Only the owner can modify or delete this resource
```

Two settings of `silence.json` add more:

- `server.log_bodies` (on by default): the body of each `POST` and `PUT` under its line, without the passwords.
- `debug`: the SQL queries and the full details of the errors. `--debug` turns it on for a single command.

## The request log

Silence also writes each request to `admin/logs/requests.log`, like the access log of any web server:

```text
2026-11-12T14:13:27+01:00 api GET /api/employees/3 200 4ms 312B /employees/$employeeId
2026-11-12T14:13:28+01:00 silence POST /api/login 400 9ms 60B /login The user or the password are not correct
2026-11-12T14:13:29+01:00 web GET /css/main.css 404 1ms 0B - Not found
```

The fields: the local time with its time zone, the group, the method, the path (with its query string), the status, the time taken, the bytes sent, the route of the endpoint that answered (`-` if none) and, in the errors, the message. The groups:

- `api`: your endpoints (the requests that find no endpoint have `-`);
- `silence`: what Silence gives to your app: the login, the logout and the summary of the API (`GET /api`);
- `web`: the files of `web/`.

The requests of the admin panel itself are not logged; the requests of your tests are. Silence keeps the last 10,000 lines, and `silence new` puts `admin/logs/` in the project's `.gitignore`: it is not something to commit. If you delete the file, Silence creates it again with the next request.

## Reading the log

The log is a text file: read it with any editor or tool. The admin API gives it too
(`GET /_silence/v1/files/admin/logs/requests.log`) and deletes it (`DELETE`), so that a client can
show the activity and its statistics; the admin panel of the project does.
