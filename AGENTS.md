# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This is a Python CLI application (12306 购票小助手) for automating train ticket purchases on China's 12306 railway system. It is a single standalone Python app with no database dependencies.

### Python version compatibility
The codebase was written for Python 2.7.10–2.7.15 and Python 3.6. It runs on Python 3.12 with compatible dependency versions (see below). SyntaxWarnings about `is` with int literals are expected and harmless.

### PyYAML compatibility gotcha
The code calls `yaml.load(f)` without a `Loader` argument. PyYAML 6.0+ raises a `TypeError` for this. A `usercustomize.py` patch is installed at `~/.local/lib/python3.12/site-packages/usercustomize.py` that defaults `yaml.load` to use `yaml.FullLoader`. This is applied automatically on Python startup. If you see `TypeError: load() missing 1 required positional argument: 'Loader'`, the patch is missing—re-run the update script.

### Running the application
- `python3 run.py` — starts the ticket-grabbing loop. Requires valid future dates in `config/ticket_config.yaml`.
- The app validates dates and rejects past dates. Update `station_dates` to a future date before running.
- Between 23:00–07:00 the app auto-sleeps (12306 offline hours).

### Running tests
- `python3 -m unittest UnitTest.TestAll -v` — runs email, proxy, and pushbear tests.
- `testProxy` requires a working proxy IP (configured in `agency/proxy_list`) and will fail in cloud environments.
- `testEmail` and `testPushbear` run but report config errors unless real SMTP/PushBear credentials are configured in `config/ticket_config.yaml`.

### Configuration
All config is in `config/ticket_config.yaml`. See README.md for field descriptions. Key fields: `station_dates`, `from_station`, `to_station`, `station_trains`, `set_type`, `12306account`.

### Dependencies
Installed via `pip3 install beautifulsoup4 bs4 PyYAML six requests Pillow wrapcache ntplib`. The pinned versions in `requirements.txt` are incompatible with Python 3.12; use unpinned latest versions instead.
