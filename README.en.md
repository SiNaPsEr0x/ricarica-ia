<div align="center">

[**🇮🇹 Italiano**](README.md) &nbsp;|&nbsp; **🇬🇧 English**

<img src="docs/img/hero.webp" alt="Ricarica IA" width="100%">

# ⚡ Ricarica IA

### Charging that **stops by itself**.

Plug in the cable and it checks the battery, then stops charging at the level you choose (default 80%).

![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-660066?logo=eclipsemosquitto&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-a78bfa)

<a href="https://paypal.me/sinapse" target="_blank" rel="noopener noreferrer"><img src="docs/img/coffee.svg" alt="Buy me a coffee with PayPal" width="260"></a>

**[🌐 Presentation](https://sinapser0x.github.io/ricarica-ia/)** *(Italian)*

</div>

> ⚠️ **The software is currently Italian-only** (web interface, screenshots, presentation). The documentation is bilingual. Italian button names are given in parentheses below.

## 🔌 What you need

Tested **only** with this combination:

- **Wallbox:** Silla Prism Solar (with custom MQTT)
- **Car:** MG4 Standard, with the MG iSMART app
- **Raspberry Pi** (or any always-on mini-server) with Docker/Portainer, on the same network as the Prism
- A **secondary MG iSMART account**, added permanently as a family member of the car (don't use your main one)

## 🧭 How it works

1. You plug in the cable → charging is paused immediately.
2. It reads the **real battery level** from the MG cloud (retries if the car doesn't answer; if it really doesn't, you can enter the **starting %** yourself).
3. Charging starts and is **supervised** (car data + backup estimate from the kWh delivered).
4. At the target → **automatic pause**.

Only the battery reading goes through the cloud, and only while the cable is plugged in. Wallbox commands stay on your local network.

### 🛑 How the stop is decided

- **Backup estimate** = starting level + kWh delivered by the Prism × efficiency ÷ capacity. It is recalibrated on every fresh cloud reading. Capacity and efficiency are **not settings**: capacity is read from `drivetrain/totalBatteryCapacity`; efficiency is the car's battery power (`drivetrain/power`) divided by the Prism power, measured on every reading while charging (moving average); both values are saved in `/deps/cap` and `/deps/eff` and reloaded after a restart. Until the car has published both, the backup estimate is disabled and only the cloud SoC is used.
- **Charge limit** = the one you set from the web page (saved in `/deps/target`). If you never set one, it starts from the car's limit (`drivetrain/socTarget`, saved in `/deps/car_target`) and follows it when you change it on the car; if the car has never published anything, no limit (100%). The app always decides when to stop the charge.
- It stops when the **cloud reading** (no older than 10 min) reaches the target. If the cloud doesn't answer or is stale, the **estimate** decides.
- If the cloud lags but the estimate exceeds the target by `EST_MARGIN` (1 point), the estimate wins ("safety estimate").
- **Maximum theoretical overshoot: about `EST_MARGIN` percentage points.** At 2.8 kW the estimate advances about 0.2 points every 2 minutes, which is the refresh interval near the target.
- The pause command is repeated until the Prism confirms "Pause". Safety timeout: 12 hours.
- Cloud refreshes: every 2 min within 3 points of the target, every 10 min when further away; if the cloud doesn't answer the interval doubles (max 10 min).
- The remaining charging time reported by the car (computed for 100%) is **not** used.

### 🔁 Takeover (even after a power outage)

Ricarica IA takes command of the Prism **even when it is already delivering power**:

- If the Prism is charging and the limit is not armed (stack restart, blackout, charge started from the Silla app), it **pauses**, reads the level from the cloud and **re-arms** towards the target. If the level is already at the target, it stays paused.
- The session (armed / at target / stop / free) and "100% just this once" are **saved to a file** (`/deps/state.json`, `pydeps` volume) and survive restarts. While charging it also saves the **level estimate** every 30 seconds: after a stack restart it resumes from there (labelled "Stima salvata") instead of losing the energy already delivered. Only if the session was armed; discarded on Stop, end of charge or cable unplugged.
- Manual **Stop** is respected after a restart too: while the cable stays plugged in it won't take control again. Unplugging the cable starts fresh: the last known level (cloud, estimate or manual %) is also cleared, because the car will be used and its level is unknown.
- If the Prism itself reboots and detects the cable again, the session is treated as new and the limit is applied.
- Anti-loop: at least `TAKEOVER_COOLDOWN_SEC` seconds (120) between two takeovers.
- Mosquitto saves its data every 30 seconds (`autosave_interval`, default is 30 minutes): after a blackout the restored data is recent.
- If the cloud doesn't answer, charging stays paused until the level arrives. Pressing **Start** begins from the last known SoC reading (saved to file, survives restarts) and the % limit control resumes while charging.
- To get the previous behaviour back (arm only when the cable is plugged in): `TAKEOVER=false`.

<table>
  <tr>
    <td align="center"><img src="docs/img/1-attesa.webp" width="120"></td>
    <td align="center"><img src="docs/img/2-carica.webp" width="120"></td>
    <td align="center"><img src="docs/img/3-stop.webp" width="120"></td>
    <td align="center"><img src="docs/img/4-cento.webp" width="120"></td>
    <td align="center"><img src="docs/img/5-log.webp" width="120"></td>
    <td align="center"><img src="docs/img/7-partenza.webp" width="120"></td>
    <td align="center"><img src="docs/img/6-manuale.webp" width="120"></td>
  </tr>
</table>

## 🚀 Installation with Portainer

1. **Stacks → Add stack** and give it a name (e.g. `ricarica-ia`).
2. Choose **Web editor** and paste the contents of [`docker-compose.yml`](docker-compose.yml).
3. Below the editor expand **Environment variables** and add two variables (one by one, or with **Load variables from .env file** starting from [`.env.example`](.env.example)):
   - `SAIC_USER` = email of the **secondary** MG iSMART account
   - `SAIC_PASSWORD` = its password
4. Click **Deploy the stack**.
5. Open `http://RASPBERRY_IP:8088` from your phone.

The compose reads the credentials with `${SAIC_USER}` and `${SAIC_PASSWORD}`: leave them like that in the YAML.

> 🔐 **Never write your email and password inside `docker-compose.yml`** and never commit your `.env` file. If the password contains `$`, it would have to be written `$$` in the YAML: with Portainer variables, check the log (see below).

**Check:** the `saic-gateway` container log must show `Logged in as …`.

### ✏️ Editing or updating the stack

**Stacks → your stack → Editor**: change the compose there (for example `EST_MARGIN`) and expand **Environment variables** for the credentials. Then **Update the stack**; if you removed services, also tick **Prune services**. The limiter's state (session, target) lives in the `pydeps` volume.

> ⚠️ **Watchtower:** `ev-limiter` and `mosquitto` carry the label `com.centurylinklabs.watchtower.enable: "false"`. Watchtower recreates containers through the API without the `configs: content:` files (`app.py`, `mosquitto.conf`): the limiter would restart-loop with `can't open file '/app/app.py'` and no limit would be applied. Keep the label; to update images use **Update the stack** with **Re-pull image**.

*Git alternative:* **Add stack → Git Repository** with Compose path `docker-compose.yml` and the same variables. Git stacks have no Editor tab: to change settings you need your own fork of the repo.

*Without Portainer* (terminal): `git clone`, `cp .env.example .env` (fill in the two variables), then `docker compose up -d`.

## 🔧 Main settings

In the `ev-limiter` service of the stack (Portainer **Editor** tab, or [`docker-compose.yml`](docker-compose.yml)):

| Variable | Default | What it does |
|---|---|---|
| `PRISM_TOPIC` | `home/prism/` | MQTT base topic, same as in the Silla app |
| `PRISM_PORT` | `1` | Wallbox socket (1 or 2) |
| `AUTO_ARM` | `true` | Arms itself when the cable is plugged in |
| `ACQUIRE_SEC` | `300` | How long it waits for the battery level on plug-in; then it stays paused and retries more slowly |
| `REFRESH_SEC` | `120` | Seconds between cloud requests within 3 points of the target |
| `REFRESH_FAR_SEC` | `600` | Same, when the target is further away |
| `REFRESH_EARLY_SEC` | `30,60,120,240` | Extra cloud requests right after start (seconds from start; the first request is already sent on plug-in), while the car just parked still has signal. They stop as soon as the first useful cloud reading arrives. Empty = disabled |
| `EST_MARGIN` | `1.0` | Percentage points above the target after which the estimate stops charging anyway |
| `SOC_STALE_SEC` | `600` | Older than this, the cloud reading is no longer considered fresh |
| `GW_OFF` | `true` | Turns off the gateway's periodic polling: only Ricarica IA makes requests |
| `TAKEOVER` | `true` | Takes command of the Prism even when it is already charging without a limit (needs `AUTO_ARM`) |
| `TAKEOVER_COOLDOWN_SEC` | `120` | Minimum seconds between two takeovers |

In the `saic-gateway` service:

| Variable | Default | What it does |
|---|---|---|
| `MESSAGES_REQUEST_INTERVAL` | `900` | Seconds between message checks on the SAIC API (the gateway's own default is 60) |

## 📡 Setting up the Prism

In the **Silla** app: Settings → Access and communication → **Custom MQTT**

- **Host:** Raspberry IP (not `127.0.0.1`)
- **Port:** `1883`
- **Base topic:** `home/prism/`
- **TLS:** OFF · **User/Password:** anything

Check: on the web page, State / Mode / Power must show values.

## 🌍 Away from home with Tailscale

The Prism stays on the local network and points to the Raspberry's **LAN** IP. Away from home, your phone only needs the web page:

1. Install [Tailscale](https://tailscale.com/) on the Raspberry (on the host, not in a container) and on your phone.
2. Open `http://RASPBERRY-NAME:8088` (MagicDNS name) or `http://100.x.y.z:8088` (Tailscale IP).
3. Use Tailscale ACLs to allow only port `8088` from your own devices: `1883` is only needed by the Prism, on the LAN.

❌ **Don't use `tailscale funnel`** and don't forward ports on your router: Funnel exposes the service to the whole Internet, and the page has no password.

## 🕹️ How to use it

- The **all'80%** box (hours:min) shows the estimated time to the stop, computed from the Prism's power (`--:--` when not charging). The active button is highlighted.
- **Avvia** (Start): reads the level and starts charging towards the target. While charging the button turns into **Avviato** (Started) and fills with an animated green sweep, so you can tell at a glance that it's charging.
- **✎ % di partenza manuale** (starting % by hand, small link under the buttons): type the percentage shown on the dashboard or in the MG app when the car doesn't answer over the Internet, then **✔ Imposta** (Set). Charging starts from that value and stops at the target. A ✋ appears next to the value with a yellow notice; it turns off by itself as soon as the cloud sends a real reading (the estimate re-aligns, charging isn't interrupted). **↺ Reset** cancels the manual % immediately and goes back to fully automatic.
- **100% solo questa volta** (100% just this once): free charge, then back to the usual target
- **− / +**: change the target (20–100%)
- **Log**: real-time journal

## ⚠️ Warning

- The web page (port 8088) and the MQTT broker (1883) **have no password**: keep them **on the local network or Tailscale only**, never on the Internet.
- The `ev-limiter` service mounts the Docker socket (`docker.sock`) only to show the other containers' logs. Even read-only, it gives full Docker access to the host: if you don't need it, remove the `/var/run/docker.sock` line (the **GW** and **BRK** log tabs will stop working).
- If the car doesn't answer, charging stays paused: press **Start** to begin from the last known SoC reading.
- Tested only with MG4 Standard + Silla Prism Solar.

## ☕ Support the project

Ricarica IA is **free and open source (MIT)** and will stay that way. If it is useful to you and you want to say thanks, you can buy me a coffee:

<div align="center">

<a href="https://paypal.me/sinapse" target="_blank" rel="noopener noreferrer"><img src="docs/img/coffee.svg" alt="Buy me a coffee with PayPal" width="260"></a>

</div>

- The contribution is **entirely voluntary**: you do not need it to use the software.
- **Nothing in return**: no support, priority, extra features or warranty.
- **It is not a donation to a charity** and no receipt is issued: it cannot be deducted or claimed as a tax deduction.
- Independent project, **not affiliated** with MG, SAIC, Silla or Raspberry Pi.
- The software is provided **as is, at your own risk**, as stated in the license.

## 📄 License

MIT, use at your own risk: check that charging stops as expected. Independent project, **not affiliated** with MG, SAIC, Silla or Raspberry Pi. Built on [SAIC Python MQTT Gateway](https://github.com/SAIC-iSmart-API/saic-python-mqtt-gateway) and [Eclipse Mosquitto](https://mosquitto.org/).
