# MQTT, Zigbee2MQTT, ESPHome, Tasmota, Node-RED

## MQTT essentials
- Pub/sub over TCP 1883 (TLS 8883, WebSocket 9001). Broker: **Mosquitto** (HA
  add-on), EMQX for large/commercial. Clients publish to topics, subscribe with
  wildcards `+` (one level) and `#` (multi-level).
- **QoS**: 0 at-most-once, 1 at-least-once (default for commands), 2 exactly-once
  (rarely needed). **Retain** for state/config topics (so new subscribers get last
  value) — never retain commands (`.../set`) or you'll replay them on reconnect.
- **LWT / availability**: client sets Last Will `.../availability = offline`; HA
  marks entity unavailable.
- **Security**: per-client users, ACLs, no anonymous; TLS if leaving LAN; never
  expose 1883 to the internet.
- Debug: MQTT Explorer, `mosquitto_sub -v -t '#'`, HA MQTT integration "Listen to a topic".

## HA MQTT Discovery
- Topic: `homeassistant/<component>/<node_id>/<object_id>/config` with JSON
  (retained). Supports device grouping (`device` block), `unique_id`, `availability`,
  `state_topic`, `command_topic`, `value_template`. Since 2024.x also **device-based
  discovery** (one config for all components: `homeassistant/device/<id>/config`).
- Example:

```json
{
  "name": "Garaj Kapısı",
  "unique_id": "garage_door_01",
  "device_class": "garage",
  "state_topic": "home/garage/door/state",
  "command_topic": "home/garage/door/set",
  "availability_topic": "home/garage/availability",
  "payload_open": "OPEN", "payload_close": "CLOSE",
  "device": {"identifiers": ["garage01"], "name": "Garaj Kontrol", "manufacturer": "DIY"}
}
```

## Zigbee2MQTT (Z2M)
- Runs as add-on/container; config `configuration.yaml`: `serial.port` (or
  `tcp://IP:6638` for network coordinators), `adapter: ember` (EFR32) / `zstack` (TI),
  `advanced.channel`, `network_key: GENERATE`, `homeassistant.enabled: true`.
- Frontend (Windfront/legacy) for pairing, map, OTA, bindings, groups, reporting.
- Device-specific options (e.g., `debounce`, `occupancy_timeout`, `legacy`).
- External converters for unsupported devices; check the Z2M device database
  before buying ("supported devices" list) — this is part of the integrator's BOM
  check.
- Topics: `zigbee2mqtt/<friendly_name>` state, `/set` commands, `/availability`,
  `zigbee2mqtt/bridge/...` management. Use friendly names = HA naming convention
  (`salon/avize`) — slashes create nested topics, fine.

## ESPHome (integrator favourite for custom hardware)
- YAML → firmware for ESP32/ESP8266/RP2040/nRF52 (partial). Native API to HA
  (encrypted, no broker), OTA, web server, BLE proxy, **Matter/Thread** support
  growing on ESP32-C6/H2.
- Use cases: mmWave presence (LD2410/LD2450, Seeed MR24/60), BLE proxies, IR/RF
  blasters, energy meters (CT clamps, ATM90E32), relay boards (with local fallback
  logic), garage/gate controllers, NFC readers, LED controllers, wall panels
  (ESPHome + LVGL on ESP32-S3 displays), voice satellites (Voice PE).
- Good practices: `api: encryption: key`, `ota: password`, `wifi: ap:` fallback,
  `on_boot` restore modes (`RESTORE_DEFAULT_OFF` for relays), `!secret`,
  `packages:` for reusable config, `substitutions:` for naming; keep local logic
  in the device (e.g., button toggles relay even if HA is offline).

```yaml
substitutions: {name: salon-role, friendly: "Salon Röle"}
esphome: {name: ${name}, friendly_name: ${friendly}}
esp32: {board: esp32dev}
api: {encryption: {key: !secret api_key}}
ota: [{platform: esphome, password: !secret ota_pw}]
wifi: {ssid: !secret wifi_ssid, password: !secret wifi_pw, ap: {}}
switch:
  - {platform: gpio, pin: GPIO26, id: relay, name: "Işık", restore_mode: RESTORE_DEFAULT_OFF}
binary_sensor:
  - platform: gpio
    pin: {number: GPIO27, mode: INPUT_PULLUP, inverted: true}
    name: "Duvar Anahtarı"
    on_press: {then: [switch.toggle: relay]}   # works without HA
```

## Tasmota
- Alternative firmware, MQTT-centric, rules engine, Berry scripting, wide
  template database. Good when MQTT-first architecture or non-HA controller.
  HA via `tasmota` integration (MQTT discovery). ESPHome generally preferred for HA.

## Node-RED
- Flow-based logic (HA add-on with `node-red-contrib-home-assistant-websocket`).
  Good for complex stateful flows, integrators coming from PLC/visual tools.
  Risk: two places for logic — document which automations live where. For most
  projects, HA native automations/scripts/blueprints are enough and more
  maintainable.
