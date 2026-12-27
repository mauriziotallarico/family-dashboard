> 🇬🇧 [English version](README.en.md)

# 🏡 Dashboard Familiare

Una dashboard familiare che si aggiorna automaticamente, pubblicata su GitHub Pages, con un bot Telegram per l'inserimento dei dati.

## Funzionalità

### Persone
- **4 schede membro** (Maurizio, Alessandra, Flavio, Ada) con avatar, bio, programma di oggi/domani, stato, umore e note personali
- **Flavio**: compiti e promemoria dal registro Argo, scheda **🎯 Voti** (riepilogo per materia), link alla playlist e ai **ricevimenti docenti**
- **Maurizio**: link alla propria playlist
- **Orari completi**: orario settimanale di Flavio (Liceo Musicale Passaglia, mattina + pomeriggio) e di Alessandra
- **🚏 Trasporti Flavio**: treni/bus consigliati Lucca → Altopascio, con il giorno corrente evidenziato, più la tabella **Orari Treni Altopascio ↔ Lucca**
- **🎉 Festività e sospensioni**: nei giorni senza scuola (calendario Toscana + ponti) la sezione scolastica resta **congelata** sull'ultimo giorno utile, invece di svuotarsi

### Sezioni condivise
- **🌤️ Meteo Altopascio** (oggi e domani) e **Meteo in giro**: 6 città seguite dalla famiglia, caricate live dal browser
- **🔔 Promemoria**: mostra i 3 più vicini nel tempo, gli altri si aprono con "Mostra altri"
- **📝 Note della famiglia**
- **🖼️ Foto del giorno** (Wikimedia Commons) con **🗓️ Accadde oggi** (Wikipedia in italiano)
- **📅 Google Calendar (Famiglia)**: gli eventi del calendario condiviso finiscono da soli nelle schede dei membri
- **🍽️ Menu del giorno**: c'è ancora ma è disattivato (`FEATURES.menu = false`)

### Casa
- **🌡️ Sensori Casa (Domoticz)**: temperatura, umidità e batteria per stanza, con avviso di batteria scarica e **📈 storico** (3 giorni / 1 mese / 1 anno / tutto, temperatura o 💧 umidità, statistiche)
- **🔥 Caldaia (Viessmann ViCare)**: stato, pressione, gas, bruciatore (accensioni e ore) e grafico temperature / gas al giorno (2 giorni / 7 giorni / 1 mese)
- **❄️ Clima & Frigo (LG ThinQ)**: 2 climatizzatori con modo, temperatura impostata e della stanza, storico temperature e ore di accensione, elenco sessioni; frigorifero (temperature e aperture della porta) in sola lettura
- **🤖 Aspirapolvere (Roborock S7)**: stato, batteria, consumabili con soglie, m² puliti al giorno (31 giorni) e ultime pulizie

### Pagine dedicate
- **🎵 `playlist.html`**: playlist di Flavio (automatica) e di Maurizio (album da time-means-nothing.it), con copertine e raggruppamento per mese
- **🗓️ `ricevimenti.html`**: ricevimenti dei docenti di Flavio
- **💊 `farmacie.html`**: farmacie di turno ad Altopascio e nella Piana di Lucca, adesso e nelle prossime settimane

### Generale
- **4 temi visivi**: Caldo 🌅, Freddo 🌊, Natura 🌿, Scuro 🌙 (la scelta resta salvata nel browser)
- **Layout a tutta larghezza**: card dei membri alla stessa larghezza, card della casa in fondo, link utili in una barra orizzontale
- **🔗 Link Utili**: ClasseViva, Argo, Google Calendar, Gmail, GitHub, Autolinee Toscane, Trenitalia, Farmacie di turno, Libreria NpL
- **⚠️ Banner errori**: avvisa se qualche fonte di dati non è aggiornata
- **Aggiornamento automatico**: 2 volte al giorno (07:30 e 15:00) con PicoClaw 🦞 su Raspberry Pi
- **Bot Telegram** per aggiornare i contenuti dal telefono
- **Zero backend**: sito statico + file JSON + script di aggiornamento locali; Meteo (Open-Meteo) e Foto del giorno non richiedono chiavi API

---

## Struttura delle Directory

```
family-dashboard/
├── index.html                    ← La dashboard (root di GitHub Pages)
├── playlist.html                 ← Playlist di famiglia
├── ricevimenti.html              ← Ricevimenti docenti (Flavio)
├── farmacie.html                 ← Farmacie di turno
├── data/
│   ├── dashboard.json            ← Dati principali (membri, meteo, promemoria, calendario, sensori)
│   ├── sensors_history.json      ← Storico sensori Domoticz (grafico)
│   ├── boiler.json               ← Caldaia ViCare: ultimo stato + storico
│   ├── climate.json              ← Clima e frigo LG ThinQ: stato + storico
│   ├── vacuum.json               ← Aspirapolvere Roborock: stato, consumabili, pulizie
│   ├── playlist.json             ← Playlist
│   ├── ricevimenti.json          ← Docenti e orari di ricevimento
│   └── farmacie.json             ← Turni delle farmacie (52 settimane)
├── assets/
│   └── images/                   ← Foto profilo (caricare qui)
├── scripts/
│   ├── update-dashboard.py       ← Script principale di aggiornamento dati
│   └── github-push.py            ← Push automatico su GitHub
├── bot/
│   ├── bot.py                    ← Bot Telegram (da eseguire su Raspberry Pi / VPS)
│   ├── fetch_weather.py          ← Raccolta dati meteo
│   └── requirements.txt
└── .github/
    └── workflows/
        └── update-dashboard.yml  ← Workflow di aggiornamento automatico
```

> Gli script che raccolgono i dati della casa (Domoticz, ViCare, LG ThinQ, Roborock), le playlist e le farmacie girano
> nel workspace di PicoClaw sul Raspberry Pi e scrivono i JSON qui sopra. Vedi [Come si aggiorna](#come-si-aggiorna).

---

## Guida alla Configurazione

### 1. Creare il Repository GitHub

```bash
cd C:\Projects\Git-Personal\family-dashboard
git init
git add .
git commit -m "🏡 Initial family dashboard"
# Creare il repo su GitHub, poi:
git remote add origin https://github.com/YOURUSERNAME/family-dashboard.git
git push -u origin main
```

### 2. Abilitare GitHub Pages

- Andare nelle **Settings → Pages** del repo
- Source: **Deploy from a branch**
- Branch: `gh-pages` / `root`

> Il workflow usa `peaceiris/actions-gh-pages` che crea automaticamente il branch `gh-pages`.

### 3. Ottenere Chiavi API e Token

#### OpenWeatherMap (gratuito)
1. Registrarsi su https://openweathermap.org/api
2. Copiare la propria chiave API

#### Bot Telegram
1. Scrivere a `@BotFather` su Telegram
2. `/newbot` → scegliere nome e username
3. Copiare il token

#### GitHub Personal Access Token
1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens
2. Assegnare il permesso `Contents: Read and Write` sul repo della dashboard
3. Copiare il token

### 4. Aggiungere i Secrets su GitHub

Nel repo → **Settings → Secrets and variables → Actions**:

| Nome del secret | Valore                          |
|----------------|-------------------------------|
| `OWM_API_KEY`  | La propria chiave API OpenWeatherMap |
| `GITHUB_TOKEN` | (già fornito da Actions)       |

> Il bot necessita anche di `GITHUB_TOKEN` e `TELEGRAM_TOKEN` come variabili d'ambiente sulla macchina dove viene eseguito.

### 5. Aggiungere le Foto Profilo

Caricare le foto come:
- `assets/images/maurizio.jpg`
- `assets/images/alessandra.jpg`
- `assets/images/flavio.jpg`
- `assets/images/ada.jpg`

Consigliato: immagini quadrate, minimo 200×200px. La dashboard usa un'emoji come fallback se l'immagine è mancante.

### 6. Registrare i Membri della Famiglia nel Bot

1. Avviare il bot — ogni membro della famiglia gli scrive su Telegram
2. Ogni membro usa `/whoami` per ottenere il proprio ID Telegram
3. Modificare `bot/bot.py` → dizionario `FAMILY_MEMBERS`:

```python
FAMILY_MEMBERS = {
    123456789: "maurizio",    # ← sostituire con gli ID reali
    234567890: "alessandra",
    345678901: "flavio",
    456789012: "ada",
}
```

### 7. Eseguire il Bot Telegram

**Su Raspberry Pi o qualsiasi server Linux:**

```bash
cd bot/
pip install -r requirements.txt

# Impostare le variabili d'ambiente
export TELEGRAM_TOKEN="your_token"
export GITHUB_TOKEN="your_github_token"
export GITHUB_REPO="yourusername/family-dashboard"
export OWM_API_KEY="your_owm_key"

python bot.py
```

**Eseguire come servizio systemd (consigliato per Raspberry Pi):**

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

## Comandi del Bot Telegram

| Comando | Descrizione |
|---------|-------------|
| `/start` | Aprire il menu interattivo |
| `/whoami` | Mostrare il proprio ID Telegram |
| `/status 🏠 A casa` | Aggiornamento rapido del proprio stato |
| `/reminder <testo> [alta/media/bassa]` | Aggiungere un promemoria condiviso |
| `/menu pranzo: pasta \| cena: pollo` | Aggiornare il menu di oggi |
| `/clearreminders` | Cancellare tutti i promemoria (solo admin) |
| `/help` | Mostrare tutti i comandi |
| `/cancel` | Annullare l'operazione in corso |

**Menu interattivo** (tramite `/start`):
- Aggiornare il programma di oggi / domani
- Cambiare stato e umore
- Modificare note personali e bio
- Aggiungere promemoria
- Aggiornare menu e note familiari
- Aggiornare il meteo

---

## Personalizzare la Dashboard

### Cambiare nome della famiglia / località
Modificare `data/dashboard.json`:
```json
"config": {
  "family_name": "YourName",
  "location": { "city": "YourCity", "lat": 0.0, "lon": 0.0 }
}
```

### Aggiungere/rimuovere un membro
Aggiungere una nuova chiave sotto `members` in `dashboard.json` seguendo la struttura esistente.
Aggiungerlo anche in `MEMBER_ORDER` in `index.html` e in `FAMILY_MEMBERS` in `bot.py`.

### Cambiare la frequenza di aggiornamento
Modificare `.github/workflows/update-dashboard.yml` → le righe `cron`.

### Attivare o disattivare sezioni
In `index.html`, l'oggetto `FEATURES` accende o spegne alcune sezioni senza toccare il codice:
```js
const FEATURES = { menu: false, citiesWeather: true, photoOfDay: true };
```
Le card della casa (Caldaia, Clima & Frigo, Aspirapolvere) e i box degli orari compaiono solo se il loro JSON o i loro dati esistono.

### Città del "Meteo in giro"
Modificare l'elenco `WEATHER_CITIES` in `index.html` (nome, sottotitolo, latitudine, longitudine, fuso orario).

### Temi
Quattro temi integrati (Caldo, Freddo, Natura, Scuro) selezionabili dall'intestazione.
La scelta viene salvata nel `localStorage` per ogni browser.
Per aggiungere temi personalizzati, estendere le variabili CSS in `index.html`.

---

## Layout della Dashboard

La pagina è organizzata in sezioni verticali a tutta larghezza:

1. **Header**: nome della famiglia, data e ora, ultimo aggiornamento, selettore del tema, scorciatoia 💊 Farmacie
2. **Banner errori**: compare solo se qualche fonte non risponde
3. **Sezione condivisa**: Meteo Altopascio, Meteo in giro, Promemoria, Note (più il Menu, se attivato)
4. **Foto del giorno**: immagine, didascalia e "Accadde oggi"
5. **Sensori Casa**: card per stanza + grafico storico
6. **Card membri**: Maurizio, Alessandra, Flavio, Ada, tutte allo stesso livello
7. **Box orari**: Trasporti Flavio, Orari Treni Altopascio ↔ Lucca, Orario completo Flavio, Orario Alessandra (ciascuno compare solo se ci sono dati)
8. **Casa**: Caldaia → Clima & Frigo → Aspirapolvere (ciascuna compare solo se ci sono dati)
9. **Link Utili**: barra orizzontale
10. **Footer**

> Le card dei membri usano tutta la larghezza disponibile (niente sidebar), così hanno tutte lo stesso spazio.

---

## Integrazioni Dati

### Come si aggiorna

| Fonte | Raccolta | File | Frequenza |
|-------|----------|------|-----------|
| Dati principali (Argo, Calendar, meteo, sensori) | `scripts/update-dashboard.py` | `dashboard.json` | 07:30 e 15:00 |
| Storico sensori | archivio Domoticz in CSV (ogni 6 h) → generatore JSON | `sensors_history.json` | 07:30 e 15:00 |
| Caldaia | lettura ViCare (ogni ora) → generatore JSON | `boiler.json` | 07:30 e 15:00 |
| Clima & Frigo | lettura LG ThinQ (ogni 5 min) → generatore JSON | `climate.json` | 07:30 e 15:00 |
| Aspirapolvere | lettura Roborock in locale (ogni 30 min) → generatore JSON | `vacuum.json` | 07:30 e 15:00 |
| Playlist | generatore playlist | `playlist.json` | 07:30 e 15:00 |
| Farmacie | generatore turni | `farmacie.json` | a richiesta (dati validi per settimane) |
| Meteo in giro, Foto del giorno | dal browser (Open-Meteo, Wikimedia) | — | a ogni apertura (meteo ogni 30 min) |

Le letture della casa raccolgono solo dati: le routine della dashboard non mandano **mai** comandi a caldaia, clima o robot.
Dopo l'aggiornamento PicoClaw fa commit e push dei soli file in `data/` su `main`.

### 🌡️ Domoticz (Sensori Casa)

La dashboard legge i sensori di temperatura e umidità da un'istanza [Domoticz](https://www.domoticz.com/) locale.

**Configurazione:**
1. Creare il file `.domoticz-credentials` nella root del workspace PicoClaw:
```
DOMOTICZ_URL=http://localhost:9090
DOMOTICZ_USER=admin
DOMOTICZ_PASS=your_password
```
2. I sensori Temp+Humidity vengono rilevati automaticamente
3. Le card mostrano: temperatura (con barra colorata in base al range), umidità, livello batteria con alert visivo

**Soglie batteria:**
- 🔋 > 30% → normale (grigio)
- 🔋 15–30% → bassa (arancione)
- 🪫 < 15% → critica (rosso lampeggiante)

**Storico:** ogni 6 ore le letture vengono archiviate in CSV e poi riassunte in `sensors_history.json`.
Il grafico permette di scegliere il periodo (3 giorni, 1 mese, 1 anno, tutto), passare da temperatura a umidità, nascondere singole stanze e vedere minimi, massimi e medie.

### 🔥 Caldaia (Viessmann ViCare)

Lettura oraria tramite l'API ViCare (credenziali in `.vicare-credentials`), in sola lettura.
- Stato attuale: modo e programma, temperature (esterna, caldaia, mandata, acqua calda), pressione impianto, bruciatore (modulazione, accensioni, ore), gas di oggi / mese / anno per riscaldamento e acqua calda
- Grafico: temperature oppure gas al giorno, su 2 giorni, 7 giorni o 1 mese

### ❄️ Clima & Frigo (LG ThinQ)

Lettura ogni 5 minuti tramite l'API ufficiale LG ThinQ Connect (token personale in `.lg-thinq-credentials`).
- **Climatizzatori** (Studio, Camera da letto), uno per scheda: acceso/spento, modo, temperatura impostata e della stanza (letta anche da spento), ventola
- Storico: temperature oppure ore di accensione al giorno (2 giorni, 7 giorni, 1 mese) ed elenco delle sessioni
- **Frigorifero**: temperature di frigo e freezer, porta aperta/chiusa, ultime aperture della porta (sola lettura)

### 🤖 Aspirapolvere (Roborock S7)

Lettura ogni 30 minuti **in rete locale** dal robot (libreria `python-roborock`).
- Stato, batteria, modo, mappa attuale
- **Consumabili** (spazzola principale, laterale, filtro, sensori) con le ore usate rispetto al limite consigliato
- Grafico dei m² puliti al giorno (31 giorni) ed elenco delle ultime pulizie

### 📚 Argo Didup (Registro Flavio)

Integrazione con il registro elettronico Argo Didup Famiglia per il Liceo Passaglia.
- **Compiti della settimana** → note personali di Flavio
- **Promemoria** → sezione promemoria condivisa (con filtro date passate)
- **Voti** → riepilogo per materia nella scheda di Flavio

Credenziali salvate in `.argo-credentials`.

**Giorni senza scuola:** festività e sospensioni (calendario della Regione Toscana + ponti) sono gestite dallo script.
In quei giorni la sezione scolastica non viene toccata, quindi resta quella dell'ultimo giorno di lezione, e
`_meta.school_day` / `_meta.no_school_reason` lo segnalano alla pagina.

### 📅 Google Calendar

Eventi dal calendario famiglia Google, distribuiti automaticamente nelle schede dei membri.
- I genitori (Maurizio, Alessandra) vedono **tutti** gli eventi
- I figli vedono solo gli eventi che li riguardano (match per nome)
- Service Account configurato con accesso al calendario condiviso

### 🌤️ Meteo (Open-Meteo)

Previsioni meteo gratuite tramite [Open-Meteo](https://open-meteo.com/), senza API key.
- **Altopascio**, oggi e domani: temperatura min/max, umidità, vento, precipitazioni (dallo script di aggiornamento)
- **Meteo in giro**: le città in `WEATHER_CITIES` (`index.html`), lette direttamente dal browser e aggiornate ogni 30 minuti
- Icone OpenWeatherMap per compatibilità visiva

### 🖼️ Foto del giorno

Dal feed pubblico Wikimedia (`api.wikimedia.org/feed/v1/wikipedia/it/featured/…`), letto dal browser:
immagine del giorno di Wikimedia Commons con autore e licenza, più fino a 5 eventi "Accadde oggi".

### 🚏 Trasporti Flavio

Tabella raccomandazioni treni Lucca → Altopascio per ogni giorno della settimana.
- Evidenziazione automatica del giorno corrente
- Orari uscita, mezzo consigliato, note e alternative
- Tabella a parte con gli orari dei treni Altopascio ↔ Lucca

### 🎵 Playlist

`playlist.html` legge `playlist.json`: la playlist di Flavio viene generata in automatico, quella di Maurizio
viene dalla pagina "Now listening" di [time-means-nothing.it](https://time-means-nothing.it) (album con copertina, raggruppati per mese, più gli artisti).

### 💊 Farmacie di turno

`farmacie.html` legge `farmacie.json` (bacino Piana di Lucca: Altopascio, Capannori, Porcari, Montecarlo):
le farmacie aperte adesso, i turni delle prossime settimane e le regole dei turni. Il file indica fino a quando i dati sono validi (`valido_fino_a`).

### 🗓️ Ricevimenti docenti

`ricevimenti.html` legge `ricevimenti.json`: elenco dei docenti di Flavio con giorno e ora di ricevimento.

---

## Riepilogo del Formato Dati

`data/dashboard.json` è la fonte principale; le card della casa e le pagine dedicate hanno ciascuna il proprio JSON.

```
_meta          → last_updated, versione, fetch_errors[], school_day, no_school_reason, school_data_updated
config         → family_name, location (city, lat, lon)
shared
  ├── weather           → oggi + domani (temp, description, icon, humidity, wind, precipitation)
  ├── sensors[]         → Domoticz: id, name, icon, temp, humidity, battery, last_update, battery_warning
  ├── menu_of_the_day   → date, lunch, dinner, notes  [reset giornaliero automatico]
  ├── reminders[]       → id, text, priority, added_by, added_at
  ├── calendar_events   → today[], tomorrow[] (time, event, all_day, summary)
  ├── train_timetable   → orari treni Altopascio ↔ Lucca
  └── notes             → testo libero
members
  └── <id>
       ├── display_name, emoji, color_theme (blue/rose/green/purple)
       ├── bio, avatar (path)
       ├── today       → date, schedule[], status, mood
       ├── tomorrow    → date, schedule[], status
       ├── transport[] → [solo Flavio] day, exit_time, mode, departure, arrival, notes
       └── personal_notes
```

Altri file:

```
sensors_history.json → generated, sensors[] (id, name, icon, daily = min/max/medie al giorno, recent = letture recenti)
boiler.json          → generated, latest (stato attuale), history (letture), daily (gas e bruciatore al giorno)
climate.json         → generated, updated, ac[] (latest, history, sessions, daily), fridge[] (latest, door_open_events)
vacuum.json          → generated, updated, status, consumables[] (used_h, limit_h, left_pct, level), totals, maps, records (pulizie), daily
playlist.json        → generated, playlists
ricevimenti.json     → generato, docenti
farmacie.json        → updated_at, bacino, regole, fonte, valido_fino_a, sempre_aperta, farmacie, turni
```

---

## Licenza

MIT — libero di usare e adattare per la propria famiglia!
