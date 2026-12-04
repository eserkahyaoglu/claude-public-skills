# Integrator practice — from first meeting to support contract

## 1. Discovery & site survey (keşif)
- **Client interview**: lifestyle, routines, who lives there (kids, elderly, pets,
  staff), phones (iOS/Android), voice assistant, priorities (comfort, security,
  energy, AV), aesthetics (switch design), budget band, timeline, maintenance
  expectations, privacy/cloud stance.
- **Building**: new build / renovation / occupied retrofit; plans (DWG/PDF);
  wall types (betonarme, gazbeton, alçıpan); flush box depth; **neutral at switch
  boxes**; distribution board space (DIN modules); conduit routes; ceiling voids;
  heating type (kombi, yerden ısıtma, VRF, heat pump, fan-coil), shutters (motor
  type, 230 V vs RTS), gate/garage, intercom, alarm panel, solar/EV charger,
  network rack location, ISP & internet backup.
- **RF survey**: Wi-Fi heatmap (NetSpot/Ekahau-lite/phone apps), 2.4 GHz
  congestion, distance & walls between floors, outdoor zones.

## 2. Design deliverables
1. **Functional specification** room-by-room (what each room does, scenes,
   automations, user interfaces).
2. **System architecture diagram** (field buses, radios, controllers, network,
   cloud touchpoints).
3. **BOM** with exact models, protocol, quantity, location, power, mounting —
   checked against HA/Z2M/Z-Wave JS compatibility and local stock in Turkey.
4. **Electrical schedule**: circuits ↔ actuator channels, load type (LED driver,
   motor, resistive), inrush, protection; distribution board layout (KNX PSU,
   actuators, IP router, DIN power supplies, surge protection).
5. **Network design**: rack, PoE switch budget, APs (wired backhaul), VLANs
   (Trusted / IoT / Cameras / Guest / Management), IP plan, mDNS/IGMP settings,
   UPS runtime.
6. **Address plans**: KNX GA plan, Zigbee/Thread channels, naming convention.
7. **Quote** split into hardware, labour (design, programming, installation,
   commissioning, training), optional items, annual support plan.

## 3. Naming convention (apply everywhere)
- Areas: Salon, Mutfak, Yatak Odası, Çocuk Odası 1, Banyo, Hol, Teras, Bahçe.
- Entity IDs: `light.salon_avize`, `cover.salon_panjur`, `binary_sensor.mutfak_hareket`,
  `sensor.yatak_odasi_sicaklik` (ASCII in IDs, Turkish characters in friendly names).
- Devices labelled physically with the same name (label maker on relay/module).

## 4. Network & infrastructure rules
- Wired everything that can be wired (HA server, coordinators, BRs like Apple TV,
  APs, cameras, panels via PoE).
- DHCP reservations for all infra & Wi-Fi IoT; local DNS; NTP.
- IoT VLAN: allow HA → IoT, block IoT → LAN, block IoT → internet where devices
  work locally; mDNS reflector for HomeKit/Matter/Cast; **keep Thread BRs and HA on
  the same L2 segment** or Matter/Thread routes break; IGMP snooping configured
  carefully (KNX routing multicast, Matter).
- UPS on rack (server, switch, router, coordinators, BRs); NUT for HA.
- Remote management: VPN (WireGuard/Tailscale), UniFi/Omada/OvrC style remote
  network management; never port-forward device UIs.

## 5. Installation standards
- Mains work by licensed electricians; KNX & low-voltage separated; label every
  cable both ends; photos of open boxes before closing (for later troubleshooting).
- In-wall modules (Shelly, Fibaro, Zigbee relays): check box depth & heat,
  max load, use bypass for no-neutral dimming of low-wattage LEDs, configure
  switch type (momentary/toggle/detached) and **power-on behaviour** (restore
  previous / off).
- Shutters: calibrate in device; set end limits on motor first.
- Sensors: motion sensor height & orientation (avoid HVAC vents, sunlight),
  mmWave not facing fans/curtains, door sensors aligned on the frame side.

## 6. Commissioning & testing
- Pair radios **room by room from the coordinator outward** (routers first, then
  battery devices in final position).
- Per-device test sheet: physical control, HA control, status feedback, voice,
  automation, failure mode (HA offline → wall switch still works?).
- Stress tests: power cut & restore (what turns on?), internet down (what still
  works?), Wi-Fi AP reboot, HA restart time, coordinator offline.
- Automation acceptance: run scenarios with the client (good morning, leaving,
  arriving, night, holiday, guest, cleaning mode).

## 7. Handover (teslim)
- **User manual** (1–2 pages, pictures, Türkçe): how to use switches, scenes, app,
  voice; what to do when something doesn't respond.
- **Technical dossier**: architecture, BOM with serials/MACs, IP plan, KNX ETS
  project + keyring, Zigbee/Z-Wave/Thread backups & keys, Matter QR codes,
  HA backup + encryption key, admin credentials in a password vault (client-owned,
  integrator access granted), custom cards/add-ons list with versions.
- Training session for household + staff; admin account ownership belongs to client.

## 8. Support & maintenance (bakım sözleşmesi)
- Tiers: remote monitoring, quarterly update windows (never auto-update HA on client
  systems; test on staging/clone, read breaking changes first), annual on-site visit
  (batteries, firmware, cleaning), SLA response times.
- Monitoring: HA "watchman"/unavailable entities report, battery report, backup
  success sensor, uptime ping (Uptime Kuma / Healthchecks) to integrator.
- Change log per site.

## 9. Troubleshooting playbook
1. **Reproduce & scope**: one device, one room, one protocol, or everything?
   Since when? What changed (update, new router, new device, power cut)?
2. **Layer by layer**: power → physical/RF → network (IP, mDNS, IPv6) → controller
   (Z2M/Z-Wave JS/Matter Server/KNX logs) → HA integration → automation logic
   (trace) → UI/voice exposure.
3. Common root causes:
   - Zigbee dropouts: USB3/SSD interference, Wi-Fi overlap, too few routers,
     router-unfriendly bulbs, coordinator firmware.
   - Z-Wave slow: S0 devices, dead nodes, bad routes, unsolicited reports flooding.
   - Matter/Thread: fragmented Thread networks, IPv6 blocked, HA on different VLAN
     than BRs, outdated Matter Server, BR firmware.
   - KNX: no status GA, wrong DPT, filter tables blocking, tunnelling connection
     limit reached, Secure keyring mismatch.
   - Wi-Fi devices: DHCP changes, AP band steering, client limit, cloud outage.
   - Automations: wrong mode (single dropping triggers), race conditions, state
     `unavailable` not handled, restart behaviour (`homeassistant` start trigger).
4. Fix root cause, document, add monitoring so it's caught earlier next time.

## 10. Typical automation catalogue (offer to clients)
- Lighting: presence + lux based, circadian/adaptive lighting, night path lighting
  at 10%, all-off on leaving, holiday simulation.
- Climate: per-room schedules, window-open → heating off, presence-based setback,
  pre-heat before arrival (geofence), heat pump/solar surplus optimisation.
- Shading: sun position + temperature, privacy at dusk, wind/rain protection,
  morning wake-up opening.
- Security: arm on leave, door left open alerts, camera snapshot on doorbell to
  phone/TV, water leak → valve close (motorised valve) + notification, smoke alarm
  → lights on 100%, shutters up, HVAC off.
- Energy: consumption per circuit, tariff-aware appliance scheduling, EV charging
  on solar surplus, standby killers.
- Comfort: scene buttons (Sinema, Yemek, Misafir), media follow-me, voice.
- Care: elderly inactivity alert, medication reminder (NFC tag), bathroom fall/
  long-occupancy detection (mmWave).

## 11. Learning path / credentials to recommend
- KNX Basic & Advanced (KNX Association certified training centres), ETS6.
- CEDIA (residential integrator certifications), Control4 dealer certs,
  Crestron/Loxone partner training.
- Networking: CompTIA Network+ level, UniFi/Omada vendor courses.
- HA: official docs, Home Assistant community/forum, ESPHome docs, Z2M docs,
  Z-Wave JS docs, CSA Matter resources, OpenThread docs.
- Electrical safety qualifications per local regulation (Turkey: yetkili elektrik
  tesisatçısı / EMO for mains work).
