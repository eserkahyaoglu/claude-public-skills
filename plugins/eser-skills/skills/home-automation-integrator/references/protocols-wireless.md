# Wireless & local protocols — integrator depth

## Comparison at a glance

| | Zigbee 3.0 / 4.0 | Z-Wave / Z-Wave LR | Thread 1.4 | Matter 1.6 | BLE 5.x | Wi-Fi |
|---|---|---|---|---|---|---|
| Layer | Full stack (PHY 802.15.4 → app ZCL) | Full stack | IPv6 network layer (802.15.4) | Application layer over IP (Thread/Wi-Fi/Ethernet) | PHY+link (+ BLE Mesh) | PHY/link |
| Band | 2.4 GHz (4.0 adds sub-GHz "Suzi") | EU 868.4 MHz, US 908/912 MHz | 2.4 GHz | n/a (rides transport) | 2.4 GHz | 2.4/5/6 GHz |
| Topology | Mesh (router/end device) | Mesh, max 4 hops; LR = star | Mesh, self-healing, multiple border routers | — | Star / Mesh | Star |
| Max nodes | Practical ~100–200 per coordinator | 232 mesh; LR up to 4000 | ~250 per partition (practical 100+) | per fabric | — | AP-limited (~30–50 IoT/AP comfortable) |
| Security | Network key AES-128, install codes | S2 (ECDH, DSK PIN), S0 legacy avoid | Commissioning via Matter/dataset | PASE/CASE, DAC certs, fabrics | LE Secure Conn. | WPA2/3 |
| Interop | Vendor quirks; Z2M converters | Strong certification | Via Matter | Strong-ish, improving | Vendor-specific | Vendor clouds |

## Zigbee

- **Channels**: 11–26. Avoid overlap with Wi-Fi 1/6/11. Safe picks: **15, 20, 25**
  (25 slightly lower TX on some devices). Changing channel later = re-pair many
  devices → choose at install.
- **Coordinators**: Silicon Labs EFR32MG21/MG24 (Sonoff ZBDongle-E, SMLIGHT
  SLZB-06M/-07, HA Connect ZBT-1/ZBT-2), TI CC2652P/CC1352P (Sonoff -P, SLZB-06).
  Prefer **network (PoE/Ethernet) coordinators** (SLZB-06 family) placed centrally
  instead of USB at the rack; if USB, use a **USB 2.0 extension cable** (USB 3
  ports/SSD cause 2.4 GHz noise).
- **ZHA vs Zigbee2MQTT**: ZHA = built-in, simpler, fewer moving parts. Z2M = widest
  device support, OTA, external converters, better diagnostics, needs MQTT broker.
  For integrator projects with mixed brands: Z2M.
- **Routers**: mains-powered devices (plugs, in-wall relays, some bulbs). Bulbs from
  some brands are poor routers — prefer dedicated plugs/routers. Battery = end
  devices, they pick a parent; pair them **in their final location** or near a router.
- **Bindings & groups**: bind remote → light/group directly for HA-independent
  control (great for reliability). Groups use multicast; don't spam unicast to 20 bulbs.
- **Network backup**: Z2M `coordinator_backup.json` / ZHA backup includes network
  key, PAN ID, ext PAN. Migrating coordinators across chip families is possible
  (ZHA migration, Z2M with matching IEEE), keep backups.
- **Zigbee 4.0 / Suzi** (announced Nov 2025): sub-GHz option (needs new hardware),
  Zigbee Direct (BLE onboarding from phone), improved security; backward
  compatible with 3.0 on 2.4 GHz.
- **Green Power**: energy-harvesting switches (Philips Hue Tap, EnOcean-like) —
  need proxy support on routers.
- **Troubleshooting**: LQI is relative; look at network map, "last seen", sporadic
  dropouts → interference (USB3, Wi-Fi channel), weak parent, or end device
  stuck on a bad router (power-cycle router or re-pair). Aqara/Xiaomi devices are
  picky about non-Xiaomi parents.

## Z-Wave (incl. Long Range)

- **Sub-GHz** → better wall penetration, no Wi-Fi interference. **Region-locked**
  hardware: EU 868.4 MHz for Turkey/Europe. Never mix regions.
- **Z-Wave JS** (HA integration via Z-Wave JS UI or add-on) is the de-facto
  controller software. Controllers: Zooz ZST39 LR, HA Connect ZWA-2, Aeotec Z-Stick 7.
  Use 700/800-series (800 = LR capable).
- **Security**: S2 Authenticated (locks, garage → S2 Access Control); scan DSK QR/
  PIN. Avoid S0 (chatty, 3× traffic). SmartStart = pre-provision via QR, device
  joins when powered.
- **Mesh**: max 4 hops, routes computed by controller; "heal" only when topology
  changes (rebuild routes per node is preferable to network-wide heal).
- **Long Range**: star topology direct to controller, ~1 km+ LOS, up to 4000 nodes,
  ideal for gates, garden, outbuildings. LR devices don't route for others.
- **Associations**: lifeline group 1 → controller; direct associations for
  HA-independent control (e.g., switch → relay).
- **Parameters**: configuration parameters per device (Z-Wave JS UI device DB);
  document them. Shelly Wave / Fibaro / Qubino / Zooz / Aeotec common.

## Thread

- IPv6 802.15.4 mesh, no app layer of its own — used by **Matter** (and legacy
  HomeKit-over-Thread). Roles: Border Router (BR), Router, REED, SED/SSED (sleepy).
- **Border Routers**: HomePod mini/HomePod 2/Apple TV 4K (Ethernet best), Google
  Nest Hub 2nd/Max, Nest Wifi Pro, Amazon Echo 4th, SmartThings Station/hubs, HA
  OTBR (with ZBT-1/ZBT-2 or SLZB-06M/-07 in Thread mode).
- **The #1 problem: fragmented Thread networks.** Each ecosystem creates its own
  network unless credentials are shared. **Thread 1.4** standardises credential
  sharing and BR behaviour; rollout depends on vendor firmware. HA: sync dataset
  ("Use as preferred network", "Send credentials to phone" via HA Companion app) so
  Matter devices join the existing network.
- **IPv6 matters**: Thread devices reach HA via BR-advertised routes (RA/RIO). HA
  host must accept IPv6 RAs; avoid VLAN separation between HA and BRs; multicast/
  mDNS must flow. Routers that block IPv6 RA or ICMPv6 break Thread/Matter.
- **Channel**: avoid same channel as Zigbee network (HA OTBR lets you choose).
- HA 2026.6: OTBR ships Thread 1.4 by default, built-in OpenThread mDNS.

## Matter

- **Application standard** by CSA; transports: Thread, Wi-Fi, Ethernet; BLE only
  for commissioning (1.6 adds **NFC commissioning**).
- **Concepts**: *Fabric* = a controller's administrative domain. **Multi-Admin**:
  a device can join ~5 fabrics (Apple, Google, Alexa, SmartThings, HA) at once.
  Share via "pairing mode" / setup code from the first ecosystem. **Joint Fabric**
  (1.6): multiple controllers co-admin one fabric.
- **Commissioning**: QR (MT:...) or 11-digit manual code; device needs BLE + phone
  near; Thread devices need a BR with credentials on the phone. Keep the QR codes
  (photo/label) in the handover documentation.
- **Bridges**: Hue, Aqara, SwitchBot, IKEA Dirigera, HA (Matter Bridge add-on/
  community) expose non-Matter devices as Matter.
- **Versions**: 1.2 appliances; 1.3 energy, EVSE, water; 1.4 HRAP, solar/battery/
  heat pump, multi-admin improvements; **1.5 (Nov 2025)** cameras & doorbells
  (WebRTC), unified closures (shades, gates, garage), soil sensors, energy tariffs,
  TCP transport; **1.5.1** camera stream improvements, chimes/intercoms;
  **1.6 (Jun 2026)** NFC setup, Joint Fabric, thermostat suggestions, smoke/CO
  unmounted state; **1.6.1** Groupcast final, chime volume.
- **HA**: Matter integration + Matter Server (add-on). HA 2026.11 supports Matter
  cameras (WebRTC; two-way audio in Labs, needs HTTPS).
- **Limitations to communicate**: feature parity lags native integrations (e.g.,
  advanced device settings, firmware via vendor app), each ecosystem exposes
  different subsets; OTA through vendor apps or the controller.

## BLE (Bluetooth Low Energy)

- Used for: sensors (Xiaomi/Govee/Switchbot/Inkbird thermometers via **BTHome**),
  locks (Nuki, Yale), presence/room tracking, Matter commissioning.
- **ESPHome Bluetooth proxies** extend range: ESP32 (Ethernet variants like
  Olimex PoE best) in each zone. HA 2026.6 default "Auto" scanning mode saves
  ~95% battery on BLE sensors.
- Room presence: **Bermuda** (HACS) with proxies + iBeacon/phones, ESPresense.
  Combine with mmWave for "is someone in this room" accuracy.
- BTHome v2 = open format, great for DIY battery sensors (ShellyBLU too).

## Wi-Fi devices

- Fine for mains-powered, bandwidth-hungry or few devices (cameras, Shelly relays,
  ESPHome). Problems: AP client limits, DHCP churn, 2.4-only onboarding,
  cloud-dependence.
- Best practice: separate IoT SSID (2.4 GHz, WPA2-PSK, PMF optional, no band
  steering), DHCP reservations, block WAN for devices that work locally, mDNS
  reflection between VLANs, minimum RSSI tuned not too aggressively.
- Prefer devices with **local API**: Shelly (Gen2+ RPC, also Zigbee/Z-Wave variants),
  ESPHome, Tasmota, WLED, Tuya **only** with local key (LocalTuya / Tuya Local) or
  flashed.

## NFC tags

- HA Companion app writes/reads tags → `tag_scanned` event (`tag_id`, `device_id`).
  Use NTAG213/215/216 stickers; on metal use anti-metal tags.
- Use cases: bedside "good night", door "leaving", guest Wi-Fi card, washing-machine
  "started" timer, dog-walk log, car tag for CarPlay automations (iOS Shortcuts
  Personal Automation → NFC → run HA action).
- iOS: background tag reading for NDEF URL `https://www.home-assistant.io/tag/<id>`
  works without opening the app. Android: app handles intents.
- ESPHome **PN532/RC522** readers for wall-mounted access/arm-disarm (tag + PIN).
  Never sole security factor for doors/alarm; UIDs are clonable.
- Matter 1.6 NFC commissioning ≠ HA tags (different purpose).

## LoRaWAN, 433 MHz, others

- **LoRaWAN**: km-range, very low data, battery years. Farms, villas, water meters,
  gates. HA 2026.11 native integration with ChirpStack / TTN, map of gateways.
- **433/868 MHz RF** (cheap sensors, shutters like Somfy RTS, Nice/Came gates):
  RFXtrx, Sonoff RF Bridge (flashed), rtl_433. One-way, no confirmation — avoid for
  critical functions; Somfy RTS needs TaHoma or RTS-capable transmitter.
- **EnOcean**: batteryless switches, common in EU commercial; USB300 stick.
- **DALI / DALI-2 (DT8)**: professional lighting bus; integrate via KNX-DALI gateway
  (MDT, Lunatone, ABB) or DALI-IP gateways.
- **Modbus RTU/TCP**: heat pumps, inverters, energy meters, VRF gateways — HA
  `modbus` integration; document register maps.
- **IR**: AC units/TVs via Broadlink, ESPHome IR blaster, SmartIR (HACS).
