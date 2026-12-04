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

It stops at the target when the **cloud reading** reaches it; if the cloud lags or doesn't answer, an **estimate** based on the kWh delivered by the Prism decides (maximum theoretical overshoot: about 1 percentage point). After a restart or blackout it takes control again even if the Prism is already charging, and the session is restored. A manual **Stop** stays valid while the cable is plugged in.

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

In the `ev-limiter` service (Portainer **Editor** tab, or [`docker-compose.yml`](docker-compose.yml)):

| Variable | Default | What it does |
|---|---|---|
| `PRISM_TOPIC` | `home/prism/` | MQTT base topic, same as in the Silla app |
| `PRISM_PORT` | `1` | Wallbox socket (1 or 2) |
| `AUTO_ARM` | `true` | Arms itself when the cable is plugged in |
| `EST_MARGIN` | `1.0` | Percentage points above the target after which the estimate stops charging anyway |
| `TAKEOVER` | `true` | Takes command even if the Prism is already charging |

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

- **Avvia** (Start) / **Stop**: start charging towards the target, or pause and disarm.
- **− / +**: change the target (20–100%).
- **✎ % di partenza manuale** (starting % by hand): if the car doesn't answer, enter the % shown on the dashboard; **↺ Reset** goes back to automatic.
- **100% solo questa volta** (100% just this once): free charge, then back to the usual target.
- **Log**: real-time journal.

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
