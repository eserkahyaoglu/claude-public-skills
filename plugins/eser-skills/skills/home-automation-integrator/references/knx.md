# KNX — integrator depth

## Fundamentals
- Open standard (ISO/IEC 14543-3, EN 50090), vendor-neutral (ABB, Schneider,
  Siemens, Gira, Jung, MDT, Theben, Zennio, Hager, Berker, Steinel, Basalte...).
- Decentralised: every device has its own logic; no central controller required.
  System keeps working if the server/visualisation dies.
- Media: **TP** (twisted pair, 9600 bit/s, 30 V DC SELV, the default),
  **IP** (KNXnet/IP routing & tunnelling), **RF** (868 MHz), **PL** (powerline, legacy).
- Tool: **ETS 6** (licensed: Lite/Home/Professional). ETS Inside for simple jobs.
  Certified KNX partner training recommended.

## Topology (TP)
- Line: up to 64 devices per line segment (256 with line repeaters), max 1000 m
  cable per line, max 350 m between PSU and device, 700 m between two devices.
  Use the bus PSU sized for load (640 mA typical; 1280 mA for large lines);
  choke integrated.
- Area/Line/Device: individual address `Area.Line.Device` (e.g., `1.1.12`).
  Line couplers / IP routers (KNX IP Router as line/backbone coupler) filter
  telegrams via filter tables.
- Cable: KNX-certified green `J-Y(St)Y 2x2x0.8` (red/black = bus, yellow/white
  spare or second bus/24 V). Do not run in same conduit as mains without
  proper separation (4 mm insulation rule / KNX cable is 4 kV rated).
- Topology: line, tree or star — **never loops**. No terminating resistors.

## Group addresses (GA) & DPT
- 3-level style `Main/Middle/Sub` (e.g., `1/2/3`). Decide a convention and keep it.
- Recommended function-oriented structure (integrator standard):
  - Main = function: 0 Central, 1 Lighting switch, 2 Lighting dim, 3 Shutters/
    blinds, 4 HVAC, 5 Sensors/Weather, 6 Energy, 7 Scenes, 8 Security, 9 Status/Logic
  - Middle = floor/zone; Sub = room/channel.
  - Alternative: Main = floor, Middle = function. Either is fine; **status
    addresses separate from command addresses** (e.g., command 1/1/1, status 1/1/101
    or a parallel middle group).
- Every actuator must send **status feedback** (read flag on status GA) — visualisations
  and HA need it. Set "L" (read) flag on one object per GA only.
- Key DPTs: 1.001 switch, 1.008 up/down, 1.007 step, 3.007 relative dim,
  5.001 percent (0–100%), 5.010 counter, 9.001 temperature °C, 9.004 lux,
  9.007 humidity %, 13.010 / 14.x energy, 17.001 scene number, 18.001 scene control,
  20.102 HVAC mode, 232.600 RGB, 251.600 RGBW, 242.600 xyY.
- Scenes: scene number DPT 17.001 (value = scene−1) — classic off-by-one bug.

## Typical design
- Lighting: switch actuators (16 A, C-load rated for LED inrush), universal dimmers
  (check LED compatibility, leading/trailing edge), **DALI gateways** for many
  dimmable fixtures / tunable white (DT8).
- Shading: blind/shutter actuators with runtime calibration; weather station
  (wind → safety up, mandatory priority); sun protection with slat tracking.
- HVAC: room controllers / push-button with temperature sensor, valve actuators
  (thermal 24/230 V), fan-coil actuators, KNX gateways for VRF (Intesis/HMS,
  CoolMaster, Zennio), underfloor heating via heating actuators (PWM).
- Presence detectors (Steinel, Theben, B.E.G.) with constant light control.
- Push-buttons: multi-function with LED feedback, room temp; brand chosen for
  design (Gira, Jung, Basalte, Zennio, MDT Glass).
- Logic: logic modules / IP visualisation servers (Gira X1/HomeServer, Jung
  Visu Pro, ABB i-bus, Theben, Zennio Z50 panels) or HA.
- Energy: KNX meters, load control actuators.

## KNX IP & security
- **Tunnelling** (unicast, point-to-point, limited connections per interface —
  typically 4–8 on newer devices) vs **Routing** (multicast 224.0.23.12:3671).
  For HA prefer a KNX IP **Router/Interface with tunnelling via TCP** (more robust
  than UDP) or routing if the network handles multicast (IGMP snooping configured).
- **KNX Secure**: Data Secure (end-to-end telegram encryption) and IP Secure
  (encrypts IP traffic). HA supports both via the **keyring file** (.knxkeys)
  exported from ETS plus password. Store keyring + passwords in handover vault.
- Never expose KNX IP to internet; put on management/automation VLAN.

## Integrating KNX with Home Assistant
- Built-in **KNX integration** (xknx). Configure connection in UI; entities via YAML
  or the **KNX UI entity creator** (lights, switches, covers, binary sensors growing).
- Import ETS project (`.knxproj`) in the KNX panel → group monitor shows names/DPTs,
  great for commissioning and debugging.
- YAML example:

```yaml
knx:
  light:
    - name: "Salon Avize"
      address: "1/1/1"
      state_address: "1/1/101"
      brightness_address: "2/1/1"
      brightness_state_address: "2/1/101"
  cover:
    - name: "Salon Panjur"
      move_long_address: "3/1/1"
      stop_address: "3/1/2"
      position_address: "3/1/3"
      position_state_address: "3/1/103"
      travelling_time_down: 22
      travelling_time_up: 24
  climate:
    - name: "Salon Termostat"
      temperature_address: "4/1/1"
      target_temperature_address: "4/1/2"
      target_temperature_state_address: "4/1/102"
      operation_mode_address: "4/1/3"
      operation_mode_state_address: "4/1/103"
  sensor:
    - name: "Dış Lux"
      state_address: "5/0/1"
      type: illuminance
  expose:
    - type: temperature
      entity_id: sensor.outdoor_temp
      address: "5/0/10"   # send HA values to KNX (e.g., display on push-button)
```

- `expose` sends HA states to the bus; `knx.send` / `knx.event_register` for raw
  telegrams; `knx_event` for triggers on arbitrary GAs (e.g., use a spare
  push-button rocker to run an HA scene).
- Keep **primary logic in KNX** for core functions (switching, shading safety,
  heating basics). HA adds comfort logic, presence, notifications, cross-ecosystem.

## KNX to Apple Home / Google / Alexa
- Via HA (HomeKit Bridge / Matter bridge / Google Assistant / Alexa), or dedicated
  gateways: Gira X1 / KNX IoT, Jung Home, ABB, Zennio, MDT IP Router + third-party
  bridges, KNX IoT (KNX association's IP-based spec, early adoption).

## Commissioning checklist (KNX)
1. Bus voltage at furthest device (≥ 21 V DC); no shorts; insulation test before PSU.
2. Program individual addresses (prog button/LED), then application programs.
3. Group monitor: each push-button → correct actuator; each actuator → status GA.
4. Shutter runtimes measured; wind/rain alarms tested; priority/forced modes.
5. Heating: valve direction (NC/NO), PWM cycle, frost/heat protection.
6. Scenes saved/learnt, central functions (all off, panic) tested.
7. Export ETS project + keyring, label distribution board, print GA list for client.
