## Requirements

- **Python 3.12 or newer**, with `pip`.
- **MariaDB** (or MySQL), running on your computer or reachable from it, and a user that can
  create databases.
- A browser, for the admin panel.

Silence installs its own Python dependencies (Flask, PyMySQL, argon2…). It does not need Node or
any build tool.

## Installing Silence

Silence 3 is installed from its release in GitHub. (In PyPI, `silence` is still Silence 2 for now:
`pip install silence` would install Silence 2.)

On **Windows** (PowerShell):

```powershell
py -m pip install https://github.com/DEAL-US/Silence/archive/refs/tags/v3.0.0.zip
```

On **Linux** or **macOS**:

```bash
python3 -m pip install https://github.com/DEAL-US/Silence/archive/refs/tags/v3.0.0.zip
```

Check that it works:

```bash
silence --version
```

It prints `Silence v3.0.0` (or the version that you installed).

### "silence" is not recognized

`pip` installs the `silence` command in the `Scripts` folder of Python (on Windows,
`%LOCALAPPDATA%\Programs\Python\Python313\Scripts\`, or similar). If the terminal does not find
it, that folder is not in your `PATH`:

- **Windows**: the Python installer adds it when you tick «Add python.exe to PATH». If you did
  not, install Python again with that option, or add the folder to the `PATH` of your user, and
  open a new terminal.
- **Linux**: `pip` may install it in `~/.local/bin`; add that folder to your `PATH`, or use a
  virtual environment (`python3 -m venv .venv` and `source .venv/bin/activate`).

## Updating

The same command, with the version of the new release in the URL (`--upgrade` replaces the one
that is installed):

```powershell
py -m pip install --upgrade https://github.com/DEAL-US/Silence/archive/refs/tags/v3.0.1.zip
```

(`python3 -m pip …` on Linux.) Once Silence 3 is in PyPI, Silence tells you when it starts if
there is a newer version (`server.check_updates` in `silence.json`). The admin panel and the
template of a project are updated separately (`silence admin update`, see [[Command line]]).

## Silence 2

Silence 3 is not compatible with the projects of Silence 2. If you still need Silence 2, install
it with:

```bash
pip install "silence<3"
```

Its documentation is in [[Silence 2 (legacy)]], and [[Migrating from Silence 2]] explains what
changes.

Next: [[Getting started]].
