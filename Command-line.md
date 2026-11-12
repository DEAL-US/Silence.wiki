Silence is used from a terminal, with these commands (the admin panel of a project does the same with forms, through the admin API). Every command except `new` runs inside the folder of a project (the one with `silence.json`). All of them accept `--debug`, which shows more details (the SQL queries, the full errors) for that run.

```text
silence --version
silence --help              (and silence <command> --help)
```

## silence new

Creates a new project in a new folder: the frontend template, the admin panel and `silence.json` (with its own secret key).

```text
silence new <name> [--template <template> | --url <url> | --blank]
                   [--no-admin | --admin <owner/repo>] [--admin-version <version>]
```

| Option | What it does |
|---|---|
| `--template <template>` | The frontend template, by name (see `silence list-templates`); `ez-ui` by default |
| `--blank` | Same as `--template blank`: only `web/index.html` |
| `--url <url>` | A GitHub repo to use as template |
| `--no-admin` | Without the admin panel |
| `--admin <owner/repo>` | Another admin panel (a GitHub repo) |
| `--admin-version <version>` | A version (git tag) of the admin panel, or `latest` (its latest tag) |

```text
silence new employees
cd employees
silence run
```

It needs the network: it downloads the template and the panel from GitHub. See [[Getting started]].

## silence run

Starts your API, your web app (the files of `web/`) and the admin panel, at the address and port of `silence.json` (`127.0.0.1:8080` by default), and opens the panel in the browser.

```text
silence run [--port <port>] [--no-browser]
```

| Option | What it does |
|---|---|
| `--port <port>` | Another port for this run (e.g., when 8080 is in use) |
| `--no-browser` | Does not open the browser |

It prints the endpoints that it serves and the addresses of the web app, the API and the panel, and then one line per request (see [[Logs]]). It reloads the endpoints, the tests and `silence.json` by itself when they change. Stop it with **Ctrl+C**.

## silence createdb

Creates the database again with the scripts of `sql/` listed in `database.scripts` of `silence.json`, in that order: it drops the database, creates it and runs each script; then it writes the generated tests again, from the original data (see [[Tests]]). See [[Database]].

```text
silence createdb
```

## silence createapi

Generates the endpoints of the tables and views (`endpoints/auto_<table>.json`), their tests (`tests/auto_<table>.json`, see [[Tests]]) and the JS API (see [[JS API and molds]]). Your own endpoints and tests (`endpoints/<table>.json`, `tests/<table>.json`) are never touched.

```text
silence createapi [<table> ...]
```

With table names, only those; without them, all of them. See [[Endpoints]].

## silence hash

Prints the argon2 hash of a password, for example to store it by hand in your data scripts.

```text
silence hash <password>
```

See [[Users and login]].

## silence admin update

Installs or updates the admin panel of the project (the `admin/` folder), and records its version in `silence.json`.

```text
silence admin update [--version <version> | --latest] [--repo <owner/repo>]
```

| Option | What it does |
|---|---|
| (none) | Installs the version recorded in `silence.json` again |
| `--latest` | The latest published version (the latest tag of its repo) |
| `--version <version>` | A specific version (git tag) |
| `--repo <owner/repo>` | Another admin panel (a GitHub repo) |

It replaces the `admin/` folder, but keeps the request log (`admin/logs/`, see [[Logs]]).

## silence list-templates

Lists the frontend templates that `silence new` can use, with their versions, and the default admin panel.

```text
silence list-templates
```
