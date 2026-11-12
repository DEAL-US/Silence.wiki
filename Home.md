<p align="center"><img width="50%" src="https://raw.githubusercontent.com/DEAL-US/Silence/master/img/logo.svg" alt="Silence logo"></p>

**Silence** is an educational framework to build a RESTful API and a web application around a
relational database (MariaDB or MySQL), with little code: the API is generated from the database
and changed in JSON files, and an admin panel helps with everything else.

This wiki is about **Silence 3** (see [[Installation]]). Silence 2 has its own pages:
[[Silence 2 (legacy)]].

## Start here

1. [[Installation]]: Python, MariaDB and Silence.
2. [[Getting started]]: a first project, from `silence new` to the first API call.

## How it works

A Silence 3 project is a folder with your database scripts, your endpoints, your tests and your web
app. `silence run` serves:

- **your API** at `/api`: one endpoint per SQL statement, defined in `endpoints/*.json`
  ([[Endpoints]]), public or protected by session, roles or the owner of each row
  ([[Access control]], [[Users and login]]);
- **your web app** at `/`: the files of `web/`, which call the API through the generated JS API
  ([[JS API and molds]]);
- **the admin panel** at `/admin/`: a web app, separate from Silence, that does all the setup with
  forms through the admin API of Silence (`/_silence/v1`), and runs the tests ([[Tests]]).

The pieces of a project come from separate repositories, at fixed versions: the admin panel
([DEAL-US/silence-v3-admin-panel-uikit](https://github.com/DEAL-US/silence-v3-admin-panel-uikit))
and the template of the web app
([DEAL-US/silence-template-v3-ez-ui](https://github.com/DEAL-US/silence-template-v3-ez-ui), with
[ez-ui](https://iissi-us.github.io/ez-ui/en/), or
[DEAL-US/silence-template-v3-blank](https://github.com/DEAL-US/silence-template-v3-blank)).

## Reference

- [[Project structure]]: the folders and `silence.json`.
- [[Database]]: the connection and the scripts that create it.
- [[Command line]]: every `silence` command.
- [[Migrating from Silence 2]] and [[FAQ]].
