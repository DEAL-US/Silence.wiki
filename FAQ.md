Common problems and how to solve them.

## The command `silence` is not found

`pip` installs `silence` in the `Scripts` folder of your Python (on Windows, something like `C:\Users\<you>\AppData\Local\Programs\Python\Python313\Scripts`), which must be in the `PATH`. The Python installer adds it if you tick *Add python.exe to PATH*; otherwise add it by hand, or run Silence through Python: `py -m pip install …` to install, and open a **new** terminal after installing. See [[Installation]].

## «There is no silence.json here»

Every command except `silence new` runs inside the folder of a project. `cd` into the folder that has `silence.json` (the one that `silence new <name>` created).

## «The port 8080 is in use»

Another program (often another `silence run`) is using the port. Stop it, or use another port for this run: `silence run --port 8081`. To change it for good, set `server.port` in `silence.json`, and start Silence again.

## Silence cannot connect to the database

`silence run` starts anyway and says «The database is not configured yet», with the reason. Check, in the `database` section of `silence.json`:

- that MariaDB is running;
- the host, port, user and password (try them with the `mariadb` client);
- that the database exists: Silence uses an existing database (it can be empty), so create it first, for example in HeidiSQL or with `CREATE DATABASE`.

## The database is empty

Silence works with an empty database, but there is nothing to generate yet. Put in `sql/` the scripts that create the tables and load the data, list them in order in `database.scripts`, and run `silence createdb`. See [[Database]].

## My page does not load its JavaScript modules

Modules (`<script type="module">`, `import`) do not work when the HTML file is opened with a double click (`file://`): the page must come from a server. Open your web app from Silence, at the address that `silence run` prints (`http://127.0.0.1:8080/`). The console of the browser's developer tools shows the errors, and its Network tab, the files that are not found (404).

## «The admin API can only be used from this computer»

The admin API (`/_silence/v1`), and with it the admin panel, only answers to the computer where Silence runs (`127.0.0.1` or `localhost`), so that nobody else can change your project. Use it on that computer, for example at `http://127.0.0.1:8080/admin/`.

## I work on a remote machine (VS Code Remote, SSH)

When Silence runs in an SSH session it does not try to open a browser (there is none there): it only prints the addresses. Forward the port to your computer (VS Code does it by itself, usually) and open `http://localhost:8080/admin/` there: through the forwarded port, the admin API still counts as local.

## A user cannot log in: «The stored password of this user is not an argon2 hash»

The password column has a hash that Silence cannot check (for example, from Silence 2 or another framework). Store a hash made with `silence hash <password>` in that column, or, in a practice database, use plain text (`auth.password_mode`: `plain`). See [[Users and login]].

## A generated test fails

Usually because of a rule of yours that Silence does not know about: a trigger or a `CHECK` that rejects the invented data of a `POST`, for example. If the answer of your API is right, write a custom test with that case and the answer it should get. See [[Tests]].

## Silence cannot check for updates

It asks PyPI and GitHub for the latest versions, so it needs the network. Without it, it says why it could not read them. Your project works the same.
