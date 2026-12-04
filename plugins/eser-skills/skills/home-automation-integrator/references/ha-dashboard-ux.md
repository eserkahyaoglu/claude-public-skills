# Home Assistant Dashboard UX/UI — expert guide

## 1. Principles (UX before UI)
1. **Dashboards are a fallback, not the primary interface.** Best automation needs no
   tap. A dashboard is for: status at a glance, exceptions, overrides, settings.
2. **Design per persona & device**: homeowner phone, family/guest wall tablet,
   integrator/admin, kids, elderly. Separate dashboards per persona (HA user
   visibility per view/dashboard). Admin stuff never on the family dashboard.
3. **Glanceability (3-second rule)**: the first screen answers "is anything open/
   on/wrong?" — doors, alarm, lights on, climate, weather, energy, alerts.
4. **Show exceptions, hide normality**: conditional cards/visibility — only show
   "Garage open", "Washing done", "Window open while heating", low batteries.
5. **Spatial mental model**: organise by **area/room** (matches how people think),
   with function views (Lights, Climate, Security, Energy, Media) as secondary.
6. **Consistency**: same card type for same function everywhere; same icon for
   same entity type; same tap behaviour (tap = toggle/primary action, hold = more-info).
7. **Feedback & state clarity**: on/off contrast obvious, active state coloured,
   unavailable visibly distinct; avoid relying on colour alone (icon + text).
8. **Touch ergonomics**: targets ≥ 44–48 px, thumb zone for primary controls on
   phones (bottom half), no tiny sliders on wall panels.
9. **Language & names**: household language (Türkçe), short names without room
   prefix inside a room card ("Avize", not "Salon Avize Işık Rölesi").
   2026.11 contextual naming helps: device + entity names composed automatically.
10. **Performance**: fewer custom cards, avoid heavy camera streams on the main view,
    lazy views; old tablets need modern browser (2026.11 requires Chrome 67+/
    Safari 15.4+/Firefox 98+).

## 2. Information architecture (recommended template)
- **Home / Overview** (default): header badges (people, alarm, weather, alerts) →
  alert section (conditional) → favourites/scenes → rooms summary (area cards).
- **Room views** (or sections per area): lights, climate, covers, media, sensors.
- **Function views**: Lights (all), Climate, Security (alarm, locks, cameras,
  doors), Energy (built-in Energy dashboard + key tiles), Media.
- **System/Admin view** (admin-only): updates, batteries, unavailable entities,
  Zigbee/Z-Wave/Thread health, backups, CPU/disk.
- HA's built-in **Areas dashboard / Overview** (2026.2 "Home, sweet overview")
  auto-generates per-area views; good starting point, then curate.

## 3. Native building blocks (prefer these; fewer custom cards = less maintenance)
- **Sections view** (default modern layout): grid, drag & drop, responsive columns;
  section headings; **visibility conditions** (user, screen size, state);
  2026.11 **auto-filling sections** (Common controls, Device, Entities) and
  copy/paste sections across views.
- **Tile card**: primary workhorse; features (brightness slider, color strip/
  saturation — 2026.11, cover position, climate target temp buttons/slider,
  fan speed, alarm modes, lock, vacuum commands). Use `vertical` layout for
  compact grids.
- **Area card**: room image + sensor/alerts + quick toggles.
- **Badges** (entity, new **Alert badge** with pulse, 2026.11) in view header.
- **Heading card** (section titles with badges/actions), **Thermostat**,
  **Humidifier**, **Alarm panel**, **Picture elements** (floor plans),
  **Statistics graph/History graph**, **Energy cards**, **Distribution card**
  (2026.2), **Sensor card** with tint, **Date card**, **Map** (vector map 2026.10),
  **Media control**, **Weather forecast**, **Todo**, **Calendar**, **Webpage**.
- **Conditional / visibility**, **Grid/Vertical/Horizontal stack**.
- Actions: `tap_action`, `hold_action`, `double_tap_action` → `toggle`,
  `more-info`, `perform-action`, `navigate`, `assist`; add `confirmation` for
  destructive actions (unlock door, disarm, open gate).

## 4. Popular custom cards (HACS) — use deliberately
- **Mushroom** cards (clean chips & templated cards), **Bubble Card** (pop-ups,
  mobile-first), **button-card** (fully templated, powerful but YAML-heavy),
  **card-mod** (CSS overrides), **Mini Graph Card**, **ApexCharts card**,
  **layout-card**, **auto-entities** (dynamic lists, e.g., all lights on),
  **Kiosk Mode** (hide header/sidebar), **browser_mod** (pop-ups, per-device
  control), **Streamline card** (templating), **WebRTC/advanced-camera-card**
  (Frigate), **Floorplan (ha-floorplan)**, **Lovelace Horizon / Clock Weather**.
- Rule: each custom card is a dependency that can break on updates. For client
  projects, keep a **list of custom cards with versions** in the handover and
  prefer native equivalents when they exist (tile features ≈ Mushroom now).

## 5. Wall panel / kiosk design
- Hardware: Android tablets with **Fully Kiosk Browser** (motion wake, screen
  dimming, HA integration), iPads with Guided Access, Lenovo/Amazon tablets,
  dedicated panels (Zennio, Sonoff NSPanel Pro with HA, ESPHome LVGL panels).
  PoE + flush mount or wired USB-C power with battery-health protection
  (smart plug cycling 20–80% or batteryless tablets).
- Landscape grid 3–4 columns, large tiles, dark theme at night, screen off/dim on
  absence (presence sensor), screensaver with clock/weather/photos.
- Content: room-specific controls (panel knows its room), house-wide security,
  scenes ("Sinema", "Misafir", "Uyku"), intercom/doorbell pop-up on ring
  (browser_mod/Bubble pop-up + camera), alarm keypad.
- No scrolling on the main panel screen. Kiosk mode hides HA chrome.

## 6. Visual design system
- **Theme**: define via `themes:` YAML — primary color, card radius, spacing;
  light + dark variants and automatic switching (sun/time). Respect brand of the
  home (interior palette); avoid neon/rainbow.
- **Color semantics**: amber/yellow = light on, red = alarm/open/danger,
  blue = cooling/water, orange = heating, green = OK/secure, grey = off.
  Same semantic across all views.
- **Typography**: system font, 2–3 sizes max; numbers larger than labels for
  sensors. **Icons**: mdi consistently; state-based icons (door-open/door-closed).
- **Density**: phones 2-column tiles; tablets 3–4; desktop sections 3–4 columns.
- **Imagery**: area pictures (subtle, darkened) give orientation; avoid busy images
  behind text (contrast ≥ 4.5:1).
- **Motion**: subtle (pulse on alert badge), never constant animations on panels.

## 7. Accessibility
- Contrast WCAG AA, large text mode for elderly, never colour-only state, labels on
  icons, voice (Assist button) as alternative input, confirmation for risky
  actions, consistent placement. Test in sunlight (wall panel near windows).

## 8. Process for a client dashboard
1. Interview: personas, daily routines, top 10 actions, pain points.
2. Entity hygiene: areas, floors, names, hide diagnostic/unused entities, labels.
3. Wireframe (paper/Figma/Excalidraw) phone + panel; validate with client.
4. Build with native cards first; YAML in version control (dashboard raw config
   saved in repo or `ui-lovelace` YAML mode for strict control).
5. Usability test with a non-technical household member: "turn off all lights",
   "is the garage closed?", "make it warmer in the bedroom" — measure taps.
6. Iterate after 2 weeks of use (check which cards are never used → remove).

## 9. Snippets

```yaml
# Sections view with conditional alert section and tile features
views:
  - title: Ev
    path: ev
    type: sections
    max_columns: 4
    badges:
      - type: entity
        entity: alarm_control_panel.ev
      - type: entity
        entity: sensor.dis_sicaklik
    sections:
      - type: grid
        visibility:
          - condition: or
            conditions:
              - {condition: state, entity: binary_sensor.garaj_kapisi, state: "on"}
              - {condition: numeric_state, entity: sensor.dusuk_pil_sayisi, above: 0}
        cards:
          - type: heading
            heading: Dikkat
            icon: mdi:alert
          - type: tile
            entity: binary_sensor.garaj_kapisi
            name: Garaj açık
            color: red
      - type: grid
        cards:
          - type: heading
            heading: Salon
          - type: tile
            entity: light.salon_avize
            name: Avize
            features:
              - type: light-brightness
          - type: tile
            entity: cover.salon_perde
            name: Perde
            features:
              - type: cover-position
          - type: tile
            entity: climate.salon
            name: Klima
            features:
              - type: target-temperature
```

```yaml
# Confirmation for risky actions
type: tile
entity: lock.giris_kapisi
tap_action:
  action: toggle
  confirmation:
    text: Giriş kapısının kilidi açılsın mı?
```

```yaml
# auto-entities (HACS): list all lights that are on
type: custom:auto-entities
card: {type: entities, title: Açık ışıklar}
filter:
  include: [{domain: light, state: "on"}]
show_empty: false
```
