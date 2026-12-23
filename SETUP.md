# Running AmanahTrack on your own computer

This runs the whole system on one Windows laptop: the server, the app in your
browser, and a pretend donation box. You do not need the Raspberry Pi, a phone,
or any password from the live system. It uses demo data, so you cannot break
the real records.

## 1. Install these first

| Program | Version | Check with |
|---|---|---|
| Git | any | `git --version` |
| Python | 3.12 | `py -3.12 --version` |
| Node.js | 22.13 or newer | `node --version` |

## 2. Download the project

Keep the path short. OneDrive folders and long paths cause errors on Windows.

```powershell
git clone https://github.com/Zulnazmi/amanahtrack.git C:\amanahtrack
```

## 3. Start the server (window 1)

```powershell
cd C:\amanahtrack\backend
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m alembic upgrade head
.venv\Scripts\python seed.py
.venv\Scripts\python -m uvicorn app.main:app --port 8000
```

Leave this window open. http://localhost:8000/health should show
`{"status":"ok"}`.

`seed.py` erases the local database and fills it with demo data again. Next
time, you only need the first and last lines.

## 4. Start the app (window 2)

```powershell
cd C:\amanahtrack\mobile
npm.cmd ci
Set-Content .env "EXPO_PUBLIC_API_URL=http://localhost:8000"
npx.cmd expo start --web
```

Your browser opens the app at http://localhost:8081. The first load is slow.
Next time, you only need the first and last lines.

Sign in with a demo account. The password for all of them is `demo1234`.

| Email | Role |
|---|---|
| `bendahari@al-hidayah.my` | treasurer |
| `admin@al-hidayah.my` | admin |
| `juruaudit@al-hidayah.my` | auditor |
| `ajk@al-hidayah.my` | committee |

These accounts exist only on your own computer.

## 5. Send a pretend box alarm (window 3)

```powershell
cd C:\amanahtrack\device
..\backend\.venv\Scripts\python sensor_client.py --simulate
```

It opens and closes the door, shakes the box, sends photos, then stops. Open
the Box and Alerts pages in the app to see what arrived.

## Running the tests (optional)

```powershell
cd C:\amanahtrack\backend
.venv\Scripts\python -m pip install -r requirements-dev.txt
.venv\Scripts\python -m pytest -q
```

Expect `211 passed, 4 skipped`. It takes about 5 minutes.

## Using a real phone

Use the installed Android app, not Expo Go. The app uses a voice feature that
Expo Go does not include. Phone notifications also need the installed app.
[PUSH_SETUP.md](PUSH_SETUP.md) explains how it is built.

The installed app talks to the live server, so sign in there with your own
account for the real mosque. The demo accounts above do not work on it.

## The real box

The Raspberry Pi runs the files in `device/` and reads its settings from
`box.env`. Copy `box.env.example` to make one. The real box secret is not in
this repository and must never be added to it. Ask the person who set up the
box, and share it privately.

[CLOUD_SETUP.md](CLOUD_SETUP.md) covers the live server and database.

## If something goes wrong

| Problem | Fix |
|---|---|
| `py -3.12` is not found | Install Python 3.12 from python.org, then open a new window |
| Port 8000 is already in use | Close the other server window |
| The app says it cannot connect | Check window 1 is still running, and that `mobile\.env` says `http://localhost:8000`. Then restart window 2 |
| `Filename too long` | Move the project to a short path such as `C:\amanahtrack` |
