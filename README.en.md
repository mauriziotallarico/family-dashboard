> 🇮🇹 [Versione italiana](README.md)

# 🏡 Family Dashboard

A self-updating family dashboard published on GitHub Pages, with a Telegram bot for data entry.

## Features

### People
- **4 member cards** (Maurizio, Alessandra, Flavio, Ada) with avatar, bio, today/tomorrow schedule, status, mood and personal notes
- **Flavio**: homework and reminders from the Argo register, a **🎯 Grades** tab (summary per subject), links to his playlist and to the **teachers' office hours**
- **Maurizio**: link to his playlist
- **Full timetables**: Flavio's weekly timetable (Liceo Musicale Passaglia, morning and afternoon) and Alessandra's
- **🚏 Flavio's Transport**: recommended trains/buses Lucca → Altopascio, with the current day highlighted, plus the **Altopascio ↔ Lucca train timetable**
- **🎉 Holidays and closures**: on days without school (Tuscany calendar + bridge days) the school section stays **frozen** on the last school day instead of going empty

### Shared sections
- **🌤️ Altopascio weather** (today and tomorrow) and **Weather around**: 6 cities the family follows, loaded live by the browser
- **🔔 Reminders**: shows the 3 nearest in time, the others open with "Show more"
- **📝 Family notes**
- **🖼️ Photo of the day** (Wikimedia Commons) with **🗓️ On this day** (Italian Wikipedia)
- **📅 Google Calendar (Family)**: events from the shared calendar are distributed to the member cards automatically
- **🍽️ Menu of the day**: still there but turned off (`FEATURES.menu = false`)

### Home
- **🌡️ Home Sensors (Domoticz)**: temperature, humidity and battery per room, with a low-battery alert and **📈 history** (3 days / 1 month / 1 year / all, temperature or 💧 humidity, statistics)
- **🔥 Boiler (Viessmann ViCare)**: status, pressure, gas, burner (starts and hours) and a chart of temperatures / gas per day (2 days / 7 days / 1 month)
- **❄️ Climate & Fridge (LG ThinQ)**: 2 air conditioners with mode, set and room temperature, temperature history and hours on, list of sessions; fridge (temperatures and door openings) read-only
- **🤖 Vacuum (Roborock S7)**: status, battery, consumables with limits, m² cleaned per day (31 days) and latest cleanings

### Dedicated pages
- **🎵 `playlist.html`**: Flavio's playlist (automatic) and Maurizio's (albums from time-means-nothing.it), with covers and grouped by month
- **🗓️ `ricevimenti.html`**: office hours of Flavio's teachers
- **💊 `farmacie.html`**: on-duty pharmacies in Altopascio and the Piana di Lucca, now and in the coming weeks

### General
- **4 visual themes**: Warm 🌅, Cool 🌊, Nature 🌿, Dark 🌙 (saved in the browser)
- **Full-width layout**: member cards at the same width, home cards at the bottom, useful links in a horizontal bar
- **🔗 Useful Links**: ClasseViva, Argo, Google Calendar, Gmail, GitHub, Autolinee Toscane, Trenitalia, On-duty pharmacies, NpL Library
- **⚠️ Error banner**: warns when a data source is not up to date
- **Auto-updates**: 2× per day (07:30 and 15:00) via PicoClaw 🦞 on Raspberry Pi
- **Telegram bot** to update content from the phone
- **Zero backend**: static site + JSON files + local update scripts; Weather (Open-Meteo) and Photo of the day need no API keys

---

## Directory Structure

```
family-dashboard/
├── index.html                    ← The dashboard (GitHub Pages root)
├── playlist.html                 ← Family playlists
├── ricevimenti.html              ← Teachers' office hours (Flavio)
├── farmacie.html                 ← On-duty pharmacies
├── data/
│   ├── dashboard.json            ← Main data (members, weather, reminders, calendar, sensors)
│   ├── sensors_history.json      ← Domoticz sensor history (chart)
│   ├── boiler.json               ← ViCare boiler: latest status + history
│   ├── climate.json              ← LG ThinQ AC and fridge: status + history
│   ├── vacuum.json               ← Roborock vacuum: status, consumables, cleanings
│   ├── playlist.json             ← Playlists
│   ├── ricevimenti.json          ← Teachers and office hours
│   └── farmacie.json             ← Pharmacy shifts (52 weeks)
├── assets/
│   └── images/                   ← Profile pictures (upload here)
├── scripts/
│   ├── update-dashboard.py       ← Main data update script
│   └── github-push.py            ← Auto-push to GitHub
├── bot/
│   ├── bot.py                    ← Telegram bot (run on Raspberry Pi / VPS)
│   ├── fetch_weather.py          ← Weather fetcher
│   └── requirements.txt
└── .github/
    └── workflows/
        └── update-dashboard.yml  ← Auto-update workflow
```

> The scripts that collect home data (Domoticz, ViCare, LG ThinQ, Roborock), playlists and pharmacies run in the
> PicoClaw workspace on the Raspberry Pi and write the JSON files above. See [How it updates](#how-it-updates).

---

## Setup Guide

### 1. Create GitHub Repository

```bash
cd C:\Projects\Git-Personal\family-dashboard
git init
git add .
git commit -m "🏡 Initial family dashboard"
# Create repo on GitHub, then:
git remote add origin https://github.com/YOURUSERNAME/family-dashboard.git
git push -u origin main
```

### 2. Enable GitHub Pages

- Go to repo **Settings → Pages**
- Source: **Deploy from a branch**
- Branch: `gh-pages` / `root`

> The workflow uses `peaceiris/actions-gh-pages` which auto-creates the `gh-pages` branch.

### 3. Get API Keys & Tokens

#### OpenWeatherMap (free)
1. Sign up at https://openweathermap.org/api
2. Copy your API key

#### Telegram Bot
1. Message `@BotFather` on Telegram
2. `/newbot` → choose name and username
3. Copy the token

#### GitHub Personal Access Token
1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens
2. Give `Contents: Read and Write` permission on your dashboard repo
3. Copy the token

### 4. Add GitHub Secrets

In your repo → **Settings → Secrets and variables → Actions**:

| Secret name    | Value                          |
|---------------|-------------------------------|
| `OWM_API_KEY` | Your OpenWeatherMap API key   |
| `GITHUB_TOKEN` | (already provided by Actions) |

> The bot also needs `GITHUB_TOKEN` and `TELEGRAM_TOKEN` as environment variables where it runs.

### 5. Add Profile Pictures

Upload photos as:
- `assets/images/maurizio.jpg`
- `assets/images/alessandra.jpg`
- `assets/images/flavio.jpg`
- `assets/images/ada.jpg`

Recommended: square images, minimum 200×200px. The dashboard falls back to emoji if the image is missing.

### 6. Register Family Members in the Bot

1. Start the bot — each family member messages it on Telegram
2. Each member uses `/whoami` to get their Telegram user ID
3. Edit `bot/bot.py` → `FAMILY_MEMBERS` dict:

```python
FAMILY_MEMBERS = {
    123456789: "maurizio",    # ← replace with real IDs
    234567890: "alessandra",
    345678901: "flavio",
    456789012: "ada",
}
```

### 7. Run the Telegram Bot

**On Raspberry Pi or any Linux server:**

```bash
cd bot/
pip install -r requirements.txt

# Set environment variables
export TELEGRAM_TOKEN="your_token"
export GITHUB_TOKEN="your_github_token"
export GITHUB_REPO="yourusername/family-dashboard"
export OWM_API_KEY="your_owm_key"

python bot.py
```

**Run as a systemd service (recommended for Raspberry Pi):**

```ini
# /etc/systemd/system/family-dashboard-bot.service
[Unit]
Description=Family Dashboard Telegram Bot
After=network.target

[Service]
User=pi
WorkingDirectory=/home/pi/family-dashboard/bot
Environment=TELEGRAM_TOKEN=xxx
Environment=GITHUB_TOKEN=xxx
Environment=GITHUB_REPO=yourusername/family-dashboard
Environment=OWM_API_KEY=xxx
ExecStart=/usr/bin/python3 /home/pi/family-dashboard/bot/bot.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable family-dashboard-bot
sudo systemctl start family-dashboard-bot
```

---

## Telegram Bot Commands

| Command | Description |
|---------|-------------|
| `/start` | Open the interactive menu |
| `/whoami` | Show your Telegram ID |
| `/status 🏠 A casa` | Quick-update your status |
| `/reminder <text> [alta/media/bassa]` | Add a shared reminder |
| `/menu pranzo: pasta \| cena: pollo` | Update today's menu |
| `/clearreminders` | Clear all reminders (admin only) |
| `/help` | Show all commands |
| `/cancel` | Cancel current operation |

**Interactive menu** (via `/start`):
- Update today's / tomorrow's schedule
- Change status and mood
- Edit personal notes and bio
- Add reminders
- Update family menu and notes
- Refresh weather

---

## Customizing the Dashboard

### Change family name / location
Edit `data/dashboard.json`:
```json
"config": {
  "family_name": "YourName",
  "location": { "city": "YourCity", "lat": 0.0, "lon": 0.0 }
}
```

### Add/remove a member
Add a new key under `members` in `dashboard.json` following the existing structure.
Also add them to `MEMBER_ORDER` in `index.html` and `FAMILY_MEMBERS` in `bot.py`.

### Change update schedule
Edit `.github/workflows/update-dashboard.yml` → the `cron` lines.

### Turn sections on or off
In `index.html`, the `FEATURES` object turns some sections on or off without touching the code:
```js
const FEATURES = { menu: false, citiesWeather: true, photoOfDay: true };
```
The home cards (Boiler, Climate & Fridge, Vacuum) and the timetable boxes appear only when their JSON or data exists.

### "Weather around" cities
Edit the `WEATHER_CITIES` list in `index.html` (name, subtitle, latitude, longitude, time zone).

### Themes
Four built-in themes (Warm, Cool, Nature, Dark) selectable from the header.
The choice is saved in `localStorage` per browser.
To add custom themes, extend the CSS variables in `index.html`.

---

## Dashboard Layout

The page is organized in full-width vertical sections:

1. **Header**: family name, date and time, last update, theme selector, 💊 Pharmacies shortcut
2. **Error banner**: shown only when a source does not respond
3. **Shared section**: Altopascio weather, Weather around, Reminders, Notes (plus Menu, if enabled)
4. **Photo of the day**: image, caption and "On this day"
5. **Home Sensors**: one card per room + history chart
6. **Member cards**: Maurizio, Alessandra, Flavio, Ada, all at the same level
7. **Timetable boxes**: Flavio's Transport, Altopascio ↔ Lucca trains, Flavio's full timetable, Alessandra's timetable (each shown only when data is present)
8. **Home**: Boiler → Climate & Fridge → Vacuum (each shown only when data is present)
9. **Useful Links**: horizontal bar
10. **Footer**

> Member cards use the full available width (no sidebar), so all cards get the same space.

---

## Data Integrations

### How it updates

| Source | Collection | File | Frequency |
|--------|------------|------|-----------|
| Main data (Argo, Calendar, weather, sensors) | `scripts/update-dashboard.py` | `dashboard.json` | 07:30 and 15:00 |
| Sensor history | Domoticz CSV archive (every 6 h) → JSON generator | `sensors_history.json` | 07:30 and 15:00 |
| Boiler | ViCare reading (hourly) → JSON generator | `boiler.json` | 07:30 and 15:00 |
| Climate & Fridge | LG ThinQ reading (every 5 min) → JSON generator | `climate.json` | 07:30 and 15:00 |
| Vacuum | local Roborock reading (every 30 min) → JSON generator | `vacuum.json` | 07:30 and 15:00 |
| Playlists | playlist generator | `playlist.json` | 07:30 and 15:00 |
| Pharmacies | shift generator | `farmacie.json` | on request (data valid for weeks) |
| Weather around, Photo of the day | from the browser (Open-Meteo, Wikimedia) | — | on every page load (weather every 30 min) |

Home readings only collect data: the dashboard routines **never** send commands to the boiler, air conditioners or robot.
After the update PicoClaw commits and pushes only the files in `data/` to `main`.

### 🌡️ Domoticz (Home Sensors)

The dashboard reads temperature and humidity sensors from a local [Domoticz](https://www.domoticz.com/) instance.

**Setup:**
1. Create `.domoticz-credentials` in the PicoClaw workspace root:
```
DOMOTICZ_URL=http://localhost:9090
DOMOTICZ_USER=admin
DOMOTICZ_PASS=your_password
```
2. Temp+Humidity sensors are auto-detected
3. Cards show: temperature (with color-coded top bar by range), humidity, battery level with visual alert

**Battery thresholds:**
- 🔋 > 30% → normal (grey)
- 🔋 15–30% → low (orange)
- 🪫 < 15% → critical (red, pulsing)

**History:** every 6 hours the readings are archived as CSV and then summarized in `sensors_history.json`.
The chart lets you pick the period (3 days, 1 month, 1 year, all), switch between temperature and humidity, hide single rooms and see minimum, maximum and average.

### 🔥 Boiler (Viessmann ViCare)

Hourly reading through the ViCare API (credentials in `.vicare-credentials`), read-only.
- Current status: mode and program, temperatures (outside, boiler, supply, hot water), system pressure, burner (modulation, starts, hours), gas today / month / year for heating and hot water
- Chart: temperatures or gas per day, over 2 days, 7 days or 1 month

### ❄️ Climate & Fridge (LG ThinQ)

Reading every 5 minutes through the official LG ThinQ Connect API (personal token in `.lg-thinq-credentials`).
- **Air conditioners** (Study, Bedroom), one tab each: on/off, mode, set and room temperature (read even when off), fan
- History: temperatures or hours on per day (2 days, 7 days, 1 month) and list of sessions
- **Fridge**: fridge and freezer temperatures, door open/closed, latest door openings (read-only)

### 🤖 Vacuum (Roborock S7)

Reading every 30 minutes **over the local network** from the robot (`python-roborock` library).
- Status, battery, mode, current map
- **Consumables** (main brush, side brush, filter, sensors) with hours used against the recommended limit
- Chart of m² cleaned per day (31 days) and list of the latest cleanings

### 📚 Argo Didup (Flavio's School Register)

Integration with the Argo Didup Famiglia electronic register for Liceo Passaglia.
- **Weekly homework** → Flavio's personal notes
- **Reminders** → shared reminders section (past-due items filtered out)
- **Grades** → summary per subject in Flavio's card

Credentials stored in `.argo-credentials`.

**Days without school:** holidays and closures (Tuscany Region calendar + bridge days) are handled by the script.
On those days the school section is not touched, so it keeps the last school day, and
`_meta.school_day` / `_meta.no_school_reason` tell the page.

### 📅 Google Calendar

Family calendar events automatically distributed to member cards.
- Parents (Maurizio, Alessandra) see **all** events
- Children see only events matching their name
- Service Account configured with shared calendar access

### 🌤️ Weather (Open-Meteo)

Free weather forecasts via [Open-Meteo](https://open-meteo.com/), no API key needed.
- **Altopascio**, today and tomorrow: min/max temperature, humidity, wind, precipitation (from the update script)
- **Weather around**: the cities in `WEATHER_CITIES` (`index.html`), fetched directly by the browser and refreshed every 30 minutes
- OpenWeatherMap icons for visual compatibility

### 🖼️ Photo of the day

From the public Wikimedia feed (`api.wikimedia.org/feed/v1/wikipedia/it/featured/…`), read by the browser:
Wikimedia Commons picture of the day with author and license, plus up to 5 "On this day" events.

### 🚏 Flavio's Transport

Recommended trains Lucca → Altopascio table for each day of the week.
- Auto-highlighting of the current day
- Exit times, recommended transport, notes and alternatives
- Separate table with the Altopascio ↔ Lucca train timetable

### 🎵 Playlists

`playlist.html` reads `playlist.json`: Flavio's playlist is generated automatically, Maurizio's comes from the
"Now listening" page of [time-means-nothing.it](https://time-means-nothing.it) (albums with covers, grouped by month, plus artists).

### 💊 On-duty pharmacies

`farmacie.html` reads `farmacie.json` (Piana di Lucca area: Altopascio, Capannori, Porcari, Montecarlo):
pharmacies open now, shifts for the coming weeks and the shift rules. The file states until when the data is valid (`valido_fino_a`).

### 🗓️ Teachers' office hours

`ricevimenti.html` reads `ricevimenti.json`: list of Flavio's teachers with office-hour day and time.

---

## Data Format Summary

`data/dashboard.json` is the main source; the home cards and the dedicated pages each have their own JSON.

```
_meta          → last_updated, version, fetch_errors[], school_day, no_school_reason, school_data_updated
config         → family_name, location (city, lat, lon)
shared
  ├── weather           → today + tomorrow (temp, description, icon, humidity, wind, precipitation)
  ├── sensors[]         → Domoticz: id, name, icon, temp, humidity, battery, last_update, battery_warning
  ├── menu_of_the_day   → date, lunch, dinner, notes  [auto-reset daily]
  ├── reminders[]       → id, text, priority, added_by, added_at
  ├── calendar_events   → today[], tomorrow[] (time, event, all_day, summary)
  ├── train_timetable   → Altopascio ↔ Lucca train times
  └── notes             → free text
members
  └── <id>
       ├── display_name, emoji, color_theme (blue/rose/green/purple)
       ├── bio, avatar (path)
       ├── today       → date, schedule[], status, mood
       ├── tomorrow    → date, schedule[], status
       ├── transport[] → [Flavio only] day, exit_time, mode, departure, arrival, notes
       └── personal_notes
```

Other files:

```
sensors_history.json → generated, sensors[] (id, name, icon, daily = min/max/avg per day, recent = recent readings)
boiler.json          → generated, latest (current status), history (readings), daily (gas and burner per day)
climate.json         → generated, updated, ac[] (latest, history, sessions, daily), fridge[] (latest, door_open_events)
vacuum.json          → generated, updated, status, consumables[] (used_h, limit_h, left_pct, level), totals, maps, records (cleanings), daily
playlist.json        → generated, playlists
ricevimenti.json     → generato, docenti
farmacie.json        → updated_at, bacino, regole, fonte, valido_fino_a, sempre_aperta, farmacie, turni
```

---

## License

MIT — free to use and adapt for your family!
