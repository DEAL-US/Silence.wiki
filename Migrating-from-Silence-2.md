Silence 3 keeps the idea of Silence 2 (endpoints are SQL wrapped in a route) but changes how a project is configured and run. This page lists what changes and how to move a project.

**If you want to stay with Silence 2**, pin it: `pip install "silence<3"`. Its documentation is in [[Silence 2 (legacy)]].

## What changes

| | Silence 2 | Silence 3 |
|---|---|---|
| Configuration | `settings.py`, by hand | `silence.json` (by hand, or with the admin panel); Silence checks it and does not start with a wrong value |
| Users of the app | Tables of their own, `/register` and `/login` | The users are rows of **your** users table, linked in `silence.json` (`auth`); `/login` and `/logout`; **no `/register`**: users are created with the endpoints of their table |
| Passwords | Hashed (pbkdf2) | argon2, or plain text for practice databases (`auth.password_mode`); old pbkdf2 hashes are not supported |
| Generated endpoints | `silence createapi` wrote `endpoints/auto/`; `POST`, `PUT` and `DELETE` required a session | `endpoints/auto_<table>.json`, **all public**: you set the access when you customize them |
| Custom endpoints | Any file of `endpoints/` | `endpoints/<table>.json`; one with the method and route of a generated one **replaces it** |
| Access | `auth_required` and `allowed_roles` | Four levels: public, logged in, roles and **owner** (each user only on its rows), see [[Access control]] |
| Responses | 200 for almost everything; database errors as they came | `201` with `lastId` when creating, `404` when a row does not exist, `401`/`403` for the session and the access, a clear `400` when a parameter is missing or a `CHECK`, `FOREIGN KEY`, `UNIQUE` or `SIGNAL` fails |
| Missing parameters | Stored as `NULL` | `POST`: the database uses the column's `DEFAULT`; `PUT`: the columns that are not sent keep their value |
| Database | `silence createdb` with `SQL_SCRIPTS` | The same with `database.scripts` |
| Frontend | Part of Silence | **Templates**: `silence new` copies a frontend template (ez-ui by default) and the admin panel; the JS API is generated from the template's molds, see [[JS API and molds]] |
| Tests | — | Generated from the endpoints, plus your own, run by a client such as the admin panel, see [[Tests]] |
| Admin panel | — | A separate web app in `admin/`, served at `/admin/`, which uses the admin API of Silence |

### From `settings.py` to `silence.json`

| `settings.py` | `silence.json` |
|---|---|
| `DB_CONN` | `database` (`host`, `port`, `user`, `password`, `name`) |
| `SQL_SCRIPTS` | `database.scripts` |
| `LISTEN_ADDRESS`, `HTTP_PORT`, `API_PREFIX` | `server.address`, `server.port`, `server.api_prefix` |
| `DECIMALS_AS_STRINGS`, `CHECK_FOR_UPDATES` | `server.decimals_as_strings`, `server.check_updates` |
| `USER_AUTH_DATA` | `auth.table`, `auth.identifier`, `auth.password`, `auth.role`, `auth.active` |
| `ENABLE_LOGIN`, `MAX_TOKEN_AGE` | `auth.login`, `auth.token_max_age` |
| `ALLOW_CLEAR_PASSWORDS` | `auth.password_mode: "plain"` |
| `DEBUG_ENABLED` | `debug` |
| `SECRET_KEY` | `secret_key` (each project gets its own from `silence new`) |

`RUN_API`, `RUN_WEB`, `ENABLE_REGISTER`, `DEFAULT_ROLE_REGISTER`, `DEFAULT_ACTIVE_STATUS`, `ENABLE_SUMMARY`, `SHOW_ENDPOINT_LIST`, `COLORED_OUTPUT`, `HTTP_CACHE_TIME` and `ENABLE_ENDPOINT_AUTO_GENERATION` no longer exist. A user whose active column is false cannot log in, as before.

## Moving a project

1. Install Silence 3 (see [[Installation]]) and create a **new** project next to the old one: `silence new <name>`. It brings `silence.json`, the admin panel, the frontend template and the molds of the JS API.
2. Copy your SQL scripts to its `sql/`. In `silence.json`, set the connection and the scripts in order (`database`, see [[Database]]), and run `silence createdb`.
3. Link your users table in `auth` (table, identifier, password and, if you have them, role and active columns). Passwords hashed by Silence 2 cannot be checked: store them again with `silence hash`, or use plain text for a practice database. See [[Users and login]].
4. Run `silence createapi`, and copy your own endpoints from Silence 2 (not those of `endpoints/auto/`) to `endpoints/<table>.json`. Their format is the same (`route`, `method`, `sql`, `auth_required`, `allowed_roles`, `description`, `request_body_params`); a `$loggedId` in the SQL still works. Then give each endpoint its access (see [[Access control]]): remember that the generated ones are now public.
5. Copy your web app to `web/`. The generated JS API has a new shape: generate it and adapt your imports (see [[JS API and molds]]). If your app registered users with `/register`, create them with the `POST` of the users table instead.
6. Run the tests, and write your own tests for your business rules (see [[Tests]]).
