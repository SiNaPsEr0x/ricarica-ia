<div align="center">

**🇮🇹 Italiano** &nbsp;|&nbsp; [**🇬🇧 English**](README.en.md)

<img src="docs/img/hero.webp" alt="Ricarica IA" width="100%">

# ⚡ Ricarica IA

### La ricarica che **si ferma da sola**.

Colleghi il cavo, lei controlla la batteria e ferma la ricarica al livello che scegli (default 80%).

![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-660066?logo=eclipsemosquitto&logoColor=white)
![Licenza](https://img.shields.io/badge/Licenza-MIT-a78bfa)

<a href="https://paypal.me/sinapse" target="_blank" rel="noopener noreferrer"><img src="docs/img/caffe.svg" alt="Offrimi un caffè con PayPal" width="260"></a>

**[🌐 Presentazione](https://sinapser0x.github.io/ricarica-ia/)**

</div>

> ⚠️ **Al momento il software è solo in italiano** (interfaccia web, screenshot, presentazione). La documentazione è bilingue.

## 🔌 Cosa serve

Provato **solo** con questa combinazione:

- **Wallbox** Silla Prism Solar (con MQTT personalizzato)
- **Auto** MG4 Standard, con app MG iSMART
- **Raspberry Pi** (o mini-server sempre acceso) con Docker/Portainer, sulla stessa rete della Prism
- Un **account MG iSMART secondario**, aggiunto in modo permanente come familiare dell'auto (non usare il principale)

## 🧭 Come funziona

1. Colleghi il cavo → la ricarica va subito in **pausa**.
2. Legge il **livello reale** della batteria dal cloud MG (riprova se l'auto non risponde; se proprio non risponde puoi inserire tu la **% di partenza**).
3. La ricarica parte ed è **sorvegliata** (dato dell'auto + stima di riserva sui kWh erogati).
4. Al target → **pausa automatica**.

Solo la lettura della batteria passa dal cloud, e solo a cavo inserito. I comandi alla wallbox restano in rete locale.

Si ferma al target quando il **dato cloud** lo raggiunge; se il cloud è in ritardo o non risponde decide una **stima** basata sui kWh erogati dalla Prism (sforamento massimo teorico: circa 1 punto %). Dopo un riavvio o un blackout riprende il controllo anche se la Prism sta già caricando, e la sessione viene ripristinata. Lo **Stop** manuale resta valido finché il cavo è collegato.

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

## 🚀 Installazione con Portainer

1. **Stacks → Add stack** e dai un nome (es. `ricarica-ia`).
2. Scegli **Web editor** e incolla il contenuto di [`docker-compose.yml`](docker-compose.yml).
3. Sotto l'editor espandi **Environment variables** e aggiungi due variabili (una per una, oppure con **Load variables from .env file** partendo da [`.env.example`](.env.example)):
   - `SAIC_USER` = email dell'account MG iSMART **secondario**
   - `SAIC_PASSWORD` = la sua password
4. Premi **Deploy the stack**.
5. Apri `http://IP_DEL_RASPBERRY:8088` dal telefono.

Il compose legge le credenziali con `${SAIC_USER}` e `${SAIC_PASSWORD}`: lasciale così nel YAML.

> 🔐 **Non scrivere mai email e password dentro `docker-compose.yml`** e non committare il file `.env`. Se la password contiene `$` nel YAML andrebbe scritto `$$`: con le variabili di Portainer controlla il log (vedi sotto).

**Verifica:** nel log del container `saic-gateway` deve comparire `Logged in as …`.

### ✏️ Modificare o aggiornare lo stack

**Stacks → il tuo stack → Editor**: lì cambi il compose (per esempio `EST_MARGIN`) ed espandi **Environment variables** per le credenziali. Poi **Update the stack**; se hai tolto dei servizi spunta anche **Prune services**. Lo stato del limiter (sessione, target) è nel volume `pydeps`.

> ⚠️ **Watchtower:** `ev-limiter` e `mosquitto` hanno la label `com.centurylinklabs.watchtower.enable: "false"`. Watchtower ricrea i container via API senza i file di `configs: content:` (`app.py`, `mosquitto.conf`): il limiter ripartirebbe in loop con `can't open file '/app/app.py'` e il limite non sarebbe applicato. Non togliere la label; per aggiornare le immagini usa **Update the stack** con **Re-pull image**.

*Alternativa Git:* **Add stack → Git Repository** con Compose path `docker-compose.yml` e le stesse variabili. Gli stack da Git non hanno la scheda Editor: per cambiare le impostazioni serve un tuo fork del repo.

*Senza Portainer* (terminale): `git clone`, `cp .env.example .env` (compila le due variabili), poi `docker compose up -d`.

## 🔧 Impostazioni principali

Nel servizio `ev-limiter` (scheda **Editor** di Portainer, oppure [`docker-compose.yml`](docker-compose.yml)):

| Variabile | Predefinito | Cosa fa |
|---|---|---|
| `PRISM_TOPIC` | `home/prism/` | Topic base MQTT, uguale a quello nell'app Silla |
| `PRISM_PORT` | `1` | Presa della wallbox (1 o 2) |
| `AUTO_ARM` | `true` | Si arma da sola al collegamento del cavo |
| `EST_MARGIN` | `1.0` | Punti % oltre il target dopo cui la stima ferma comunque la carica |
| `TAKEOVER` | `true` | Prende il comando anche se la Prism sta già caricando |

## 📡 Impostare la Prism

Nell'app **Silla**: Impostazioni → Accesso e comunicazione → **MQTT personalizzato**

- **Host:** IP del Raspberry (non `127.0.0.1`)
- **Porta:** `1883`
- **Topic base:** `home/prism/`
- **TLS:** OFF · **Utente/Password:** qualsiasi

Verifica: sulla pagina web, Stato / Modo / Potenza devono mostrare valori.

## 🌍 Da fuori casa con Tailscale

La Prism resta in rete locale e punta all'IP **LAN** del Raspberry. Il telefono, fuori casa, usa solo la pagina web:

1. Installa [Tailscale](https://tailscale.com/) sul Raspberry (sull'host, non in un container) e sul telefono.
2. Apri `http://NOME-RASPBERRY:8088` (nome MagicDNS) oppure `http://100.x.y.z:8088` (IP Tailscale).
3. Con le ACL di Tailscale limita l'accesso alla sola porta `8088` dai tuoi dispositivi: la `1883` serve solo alla Prism, in LAN.

❌ **Non usare `tailscale funnel`** e non aprire le porte sul router: Funnel espone il servizio a tutta Internet, e la pagina non ha password.

## 🕹️ Come si usa

- **Avvia** / **Stop**: avvia la carica verso il target, oppure mette in pausa e disarma.
- **− / +**: cambia il target (20–100%).
- **✎ % di partenza manuale**: se l'auto non risponde, inserisci la % che vedi sul cruscotto; **↺ Reset** torna all'automatico.
- **100% solo questa volta**: carica libera, poi torna al target abituale.
- **Log**: diario in tempo reale.

## ⚠️ Attenzione

- La pagina web (porta 8088) e il broker MQTT (1883) **non hanno password**: tienili **solo in rete locale o in Tailscale**, mai su Internet.
- Il servizio `ev-limiter` monta il socket Docker (`docker.sock`) solo per mostrare i log degli altri container. Anche in sola lettura dà accesso completo a Docker sull'host: se non ti serve, togli la riga `/var/run/docker.sock` (i tab **GW** e **BRK** del log non funzioneranno).
- Se l'auto non risponde, la ricarica resta in pausa: premi **Avvia** per partire dall'ultima lettura SoC nota.
- Provato solo con MG4 Standard + Silla Prism Solar.

## ☕ Sostieni il progetto

Ricarica IA è **gratuito e open source (MIT)** e resterà tale. Se ti è utile e vuoi dire grazie, puoi offrirmi un caffè:

<div align="center">

<a href="https://paypal.me/sinapse" target="_blank" rel="noopener noreferrer"><img src="docs/img/caffe.svg" alt="Offrimi un caffè con PayPal" width="260"></a>

</div>

- Il contributo è **completamente volontario**: non serve per usare il software.
- **Nessuna contropartita**: niente assistenza, priorità, funzioni extra o garanzie in cambio.
- **Non è una donazione a un ente** e non viene rilasciata ricevuta: non è detraibile né deducibile.
- Resta un progetto indipendente, **non affiliato** a MG, SAIC, Silla o Raspberry Pi.
- Il software è offerto **così com'è, a tuo rischio**, come descritto nella licenza.

## 📄 Licenza

MIT, uso a tuo rischio: controlla che la ricarica si fermi come previsto. Progetto indipendente, **non affiliato** a MG, SAIC, Silla o Raspberry Pi. Si appoggia a [SAIC Python MQTT Gateway](https://github.com/SAIC-iSmart-API/saic-python-mqtt-gateway) e [Eclipse Mosquitto](https://mosquitto.org/).
