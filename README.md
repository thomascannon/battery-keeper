# Pony Battery Keeper

Keeps a LiFePO4 battery (Pony brand, with a Bluetooth-enabled BMS) at a healthy
storage charge (default **40–60%**) while it sits unused for months at a remote site, by
switching its mains charger on and off. 
Home Assistant can be used for remote monitoring, alerts and changing settings. Logic is
handled on the device and it will continue to run without WiFi or internet access.

The battery self-discharges so leaving it unattended may result in an expensive battery
being damaged if the charge level falls too low. The charger is simple and just charges
it to 100% so cannot be used on its own to maintain the charge level. This project makes
the charger smart by adding a Sonoff Basic R4 (ESP32 controlled relay) inline with the mains charger.

![Photo of modified charger](photo.jpg)

---

## Contents

- [How it works](#how-it-works)
- [Hardware](#hardware)
- [Repository layout](#repository-layout)
- [Charging logic](#charging-logic)
- [Networking](#networking)
- [Setup from scratch](#setup-from-scratch)
- [Operating it](#operating-it)
- [Updating the firmware](#updating-the-firmware)
- [Troubleshooting](#troubleshooting)
- [Background and design decisions](#background-and-design-decisions)
- [References](#references)

---

## How it works

```mermaid
flowchart LR
    BMS["Pony LiFePO4 battery<br/>JBD BMS"] -- "Bluetooth LE<br/>SOC, cells, temp, current" --> R4
    R4["Sonoff BASIC R4<br/>ESP32-C3 + ESPHome<br/>(makes all decisions)"] -- "relay" --> CH["Mains LiFePO4 charger"]
    CH -- "DC" --> BMS
    R4 -. "WiFi (Remote LAN)" .-> PI["Raspberry Pi<br/>Tailscale subnet router"]
    PI -. "Tailscale" .-> HA["Home Assistant (Local)<br/>dashboard + alerts"]
```

- The Sonoff reads the BMS over Bluetooth every 10s and decides every 30s
  whether the charger should be on.
- **All decisions are made on the Sonoff.** If WiFi, the Pi, Tailscale or Home
  Assistant go down, the battery is still looked after; you just lose visibility.
- Home Assistant connects to the Sonoff via the ESPHome native API over a
  Tailscale site-to-site route, and can change settings and push OTA updates.

---

## Hardware

| Item | Notes |
|---|---|
| Battery | Pony LiFePO4 with JBD BMS (Bluetooth, JBD/Xiaoxiang protocol) |
| Controller + relay | **Sonoff BASIC R4** (ESP32-C3, 100–240V) |
| Charger | Mains LiFePO4 charger that accepts 220V/60 Hz, **starts charging by itself when mains is applied** |
| Cable | Charger mains cable cut and wired through the R4 |
| Network | WiFi at the battery site + Raspberry Pi running Tailscale |
| Flashing | Flipper Zero used as USB-UART bridge (but any 3.3V USB-serial adapter works) |

### Sonoff BASIC R4 pins

| GPIO | Function |
|---|---|
| GPIO4 | Relay |
| GPIO6 | Blue LED (status LED, inverted) |
| GPIO9 | Button (also the boot/flash strapping pin) |

### Mains wiring

Live and neutral go through the R4's input and output terminals; there was no
earth. Fitted both terminal covers so the cable clamps grip the outer
sheath. **Never connect the serial pins while the R4 is on mains.**

### Placement

- Within a few metres of the battery with line of sight; metal boxes block BLE.
- Keep the battery shaded and ventilated; heat ages LiFePO4.

### Why not other hardware

- **Athom / IoTorero ESP32-C3** (PG03V3-US16A, pre-flashed ESPHome,
  power metering) was the first choice but didn't ship to the remote site.
- **Sonoff S31 / Tuya plugs**: no Bluetooth (ESP8266 or non-ESP chips) and/or 120 V only.
- **Matter-certified Sonoff models** (e.g. MINI R4M): flash is locked, can't run ESPHome.
- **Shelly Plus Plug**: needs disassembly and serial flashing; reports of OTA problems after ESPHome.

---

## Repository layout

```
esphome/
  battery-keeper.yaml        ESPHome firmware config (the controller)
  secrets.yaml.example       Template for the secrets it needs
homeassistant/
  battery_keeper_package.yaml  Phone alerts (HA package)
  dashboard_view.yaml          Dashboard view (Sections layout)
.gitignore                   Keeps real secrets.yaml and build output out of git
```

---

## Charging logic

Runs every 30s on the Sonoff.

| Condition | Charger |
|---|---|
| SOC ≤ **SOC start** (default 40%) | ON |
| Any cell ≤ 3.05 V | ON (emergency, regardless of SOC) |
| SOC ≥ **SOC stop** (default 60%) | OFF |
| Any cell ≥ 3.45 V | OFF |

### Fail-safes (all force the charger OFF)

| Status shown | Cause | Clears |
|---|---|---|
| `disabled from Home Assistant` | "Charging enabled" switched off | When switched back on |
| `no fresh BMS data` | No valid BMS reading for 5 min | Automatically when data returns |
| `BMS protection active` | Any BMS error/protection bit set | Automatically when cleared |
| `too cold to charge` | Any battery temp < 3 °C | Automatically |
| `charger not charging` | Charger on 20 min but BMS current < 0.5 A | **24 h lockout**, or "Clear lockout" |
| `charge took too long` | One session > 8 h | **24 h lockout**, or "Clear lockout" |

### Robustness

- Relay is forced OFF at boot; it waits for fresh BMS data before deciding.
- Reboots if no BMS data for 30 min (or none since boot after 30 min).
- Reboots weekly (also avoids `millis()` wrap-around at ~49 days).
- `wifi.reboot_timeout: 0s` and `api.reboot_timeout: 0s`: it never reboots
  just because WiFi or Home Assistant is unreachable.
- Blank (NaN) BMS readings after a BLE drop don't count as fresh data.
- SOC start/stop always keep a 5% gap: changing one moves the other, and
  the adjusted value is saved and shown in Home Assistant.
- Settings (start, stop, charging enabled) are stored in flash and survive
  reboots and firmware updates.

### Tunables (substitutions at the top of `battery-keeper.yaml`)

`soc_start`, `soc_stop` (initial values only; change live from HA),
`cell_force_charge_v`, `cell_stop_v`, `min_charge_temp_c`,
`max_charge_minutes`, `lockout_minutes`, `stale_seconds`,
`charger_min_current_a` (set well below the charger's rated current),
`charger_check_minutes`.

---

## Networking

ESPHome's native API needs Home Assistant to connect **to** the device, so a
route into the Remote LAN is required. Home Assistant Cloud (Nabu Casa) can't do
this. A webhook-based version was considered and dropped in favour of Tailscale.

1. **Raspberry Pi at the battery site** (subnet router):
   ```bash
   sudo sysctl -w net.ipv4.ip_forward=1   # and persist in /etc/sysctl.conf
   sudo tailscale up --advertise-routes=192.168.X.0/24
   ```
   Approve the route in the Tailscale admin console.
2. **Home Assistant**: enable `accept_routes` in the Tailscale add-on
   (or `tailscale set --accept-routes` on a plain host).
3. The two sites' LAN subnets **must not overlap**.
4. Give the Sonoff a **DHCP reservation** at the battery site.
5. Tailscale ACLs: allow only the HA node to reach the Sonoff on
   **TCP 6053** (API) and **TCP 3232** (OTA).

---

## Setup from scratch

### 1. Secrets

In ESPHome Device Builder → **Secrets**, add the keys from
`esphome/secrets.yaml.example`. Generate the API key with
`openssl rand -base64 32`.

### 2. Create the device

Device Builder → **New device** → skip wizard → **Edit** → paste
`esphome/battery-keeper.yaml` (keep the name `battery-keeper`).

### 3. First flash (serial)

1. **Unplug the R4 from mains.**
2. Flipper Zero: **GPIO → USB-UART Bridge → Config**: **USB channel 0**,
   UART pins **13, 14**, baud **Host**. Start the bridge (keep the app open).
3. Wire it:

   | Flipper | R4 pad |
   |---|---|
   | Pin 9 (3.3 V) | 3V3 |
   | Pin 8 or 11 (GND) | GND |
   | Pin 13 (TX) | RX |
   | Pin 14 (RX) | TX |

4. Hold the R4 button while connecting 3.3 V (enters flash mode).
5. Flash, either:
   - **Browser:** Device Builder → Install → *Plug into this computer* (needs
     HA over HTTPS), or *Manual download → Factory format* then
     [web.esphome.io](https://web.esphome.io) in Chrome/Edge.
   - **CLI:** `esphome run battery-keeper.yaml --device /dev/ttyACM0 --upload_speed 115200`
6. Reconnect 3.3 V **without** holding the button and check the logs.

### 4. Home Assistant

- Add the device: **Settings → Devices & services → ESPHome**, using the
  Sonoff's IP and the API key.
- Alerts: copy `homeassistant/battery_keeper_package.yaml` to
  `config/packages/` (with `homeassistant: packages: !include_dir_named packages`
  in `configuration.yaml`), set your `notify.mobile_app_…` action, restart.
- Dashboard: add a view and paste `homeassistant/dashboard_view.yaml`
  via the view's **Edit in YAML**.

### 5. Commissioning checklist (do this on site before leaving)

- [ ] BMS readings appear from the R4's final position
- [ ] Full 40% → 60% cycle switches the charger on and off
- [ ] Unplugging the charger mid-charge gives `charger not charging`
- [ ] Mains power cut mid-charge: R4 and charger recover, charging resumes
- [ ] HA reaches the device over Tailscale from the remote site
- [ ] A phone alert arrives (e.g. temporarily set an alert threshold)
- [ ] **"Charging enabled" is ON**

---

## Operating it

### Dashboard

Status (SOC gauge, controller status, charger, BMS link), battery readings,
settings (charging enabled, start/stop with +/- buttons, clear lockout,
diagnostics) and a 7-day SOC/charger graph.

Expect a slow sawtooth between start and stop. **Cell spread** (delta cell
voltage) should stay under ~0.03 V at rest; rising spread means the cells are
drifting (partial charging rarely lets the BMS balance).

### Alerts (phone)

| Alert | Trigger |
|---|---|
| Unreachable | SOC sensor unavailable for 1 h (power, WiFi, Pi, Tailscale) |
| Low SOC | Below 30% |
| High SOC | Above 75% (charger stuck on?) |
| Controller status | `BMS protection active`, `charge took too long`, `charger not charging`, `no fresh BMS data` for 30 min |
| BMS link lost | Device up but BLE to BMS down for 1 h |

### Important behaviours

- **"Charging enabled" off persists without WiFi** and overrides everything,
  including the low-cell emergency rule. Don't leave it off while away.
- The BMS accepts **one Bluetooth connection at a time**. While the Sonoff is
  connected, the phone app can't connect (and vice versa). This also stops
  strangers nearby from connecting to the unauthenticated JBD BLE interface.
- The physical button on the R4 does nothing (it can't turn the charger on).

---

## Updating the firmware

- Device Builder → **Install → Wirelessly** (works over Tailscale).
- **Changing a secret (e.g. BMS MAC) requires a rebuild and install.** Secrets
  are compiled in.
- **OTA rollback:** the new firmware must run ~1 min before it's marked good.
  If the device resets before that (crash *or* a manual restart/power blip),
  it rolls back to the previous firmware with
  `OTA rollback detected! ... reset before the boot was marked successful`.
  After any install, **leave it alone for 2+ minutes** with logs open.
- Rollback doesn't protect against firmware that runs but can't reach WiFi
  (e.g. wrong WiFi password). Make WiFi changes on site with a serial adapter
  available.
- Prefer testing risky changes on a spare R4 first.

### Pin the external component

`github://syssi/esphome-jbd-bms@main` is cached after the first build. Before
relying on it long-term, change `@main` to a specific tag/commit so a future
rebuild can't pull in untested changes.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Gauge says *Entity is non-numeric* | SOC is `unknown`: no BMS data. Close the phone app, check MAC, distance, logs. Try `password:` under `jbd_bms_ble` if it connects but gets no data. |
| Still using old MAC after update | Install rolled back (see above), wrong secrets file, literal MAC in YAML, or stale build (**Clean Build Files**). |

---

## Background and design decisions

- **Why not just set a charge limit in the BMS?** JBD BMSes have no SOC target,
  only protection voltages. LiFePO4's flat voltage curve (≈3.25–3.35 V/cell
  from 20–90%) makes a voltage cutoff a poor SOC limit, and protection trips
  are meant for safety, not regulation.
- **Why storage at 40–60%?** LiFePO4 ages slowest stored part-charged and cool.
  Self-discharge is ~2–3%/month plus BMS/BLE draw, which over many months is too
  much to leave to chance, hence active maintenance.
- **SOC drift:** the BMS SOC is coulomb-counted and normally re-syncs at full
  charge. Partial cycling lets it drift; the cell-voltage limits are the
  backstop. A full charge before leaving helps.
- **Why decide locally?** So connectivity failures only cost visibility, never
  battery safety. Relay defaults to OFF on any doubt.
- **Why the charger-current check?** The R4 has no power meter; the BMS current
  reading is a better test anyway (it measures what reaches the battery).

---

## References

- ESPHome JBD BMS component: <https://github.com/syssi/esphome-jbd-bms>
- Sonoff BASIC R4 in the ESPHome devices database: <https://devices.esphome.io/devices/sonoff-basic-r4-v1.0>
- ESPHome OTA configuration: <https://esphome.io/components/ota/esphome/>
- ESPHome Web flasher: <https://web.esphome.io>
- Flipper Zero GPIO docs: <https://docs.flipper.net/gpio-and-modules>
