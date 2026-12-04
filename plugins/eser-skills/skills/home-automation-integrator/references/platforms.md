# Platforms — strengths, limits, integration patterns

## Home Assistant (the integrator's hub)
- **Install**: HA OS on dedicated hardware — Home Assistant Green/Yellow, an Intel
  N100 mini-PC with SSD, or a VM (Proxmox) with USB/network radios. Avoid SD cards.
  UPS + NUT integration for graceful shutdown.
- **Core concepts**: integrations → devices → entities; **areas & floors**, labels,
  zones; helpers (input_boolean, input_select, timers, schedules, template,
  threshold, group, derivative, utility_meter).
- **Automations**: trigger → condition → action; modes `single/restart/queued/
  parallel`. Purpose-specific triggers/conditions (2026.x) make UI authoring
  easier. Use `id`, descriptions; prefer **blueprints** for repeated patterns
  (motion light per room). Use **scripts** for reusable actions; scenes for states.
- **Templates**: Jinja2; 2026.11 deprecates friendly_name reliance — use
  `entity_name()`, `device_name()`, `area_name()`.
- **Debugging**: automation traces (2026.11: "View trace of" link chaining),
  Activity panel "Triggered by" filter, Action history (Settings › Tools),
  per-integration live logs.
- **Ecosystem**: HACS (now alongside the official Marketplace from 2026.11),
  Music Assistant, Frigate (NVR, Coral/OpenVINO), Assist (local voice, Voice PE,
  Wyoming, LLM agents), Energy dashboard, Companion apps, Nabu Casa Cloud
  (remote access + Alexa/Google without port forwarding).
- **Exposing to other ecosystems**:
  - *HomeKit Bridge* (HAP) → Apple Home: filter entities, one bridge per ~150
    accessories, use accessory mode for cameras/TVs/locks.
  - *Matter Bridge* (community add-on "Matterbridge" / HA Matter hub) → any
    Matter controller (Apple, Google, Alexa, SmartThings).
  - *Google Assistant* / *Alexa* via Nabu Casa or manual setup.
- **Backups**: automatic encrypted backups, off-site (Nabu Casa, network share,
  cloud) + local drives (2026.11). Store the **backup encryption key**.
- **Remote access**: Nabu Casa, or WireGuard/Tailscale. Never raw port-forward 8123.
- **Users**: admin vs non-admin users; per-user dashboards; person entities with
  device trackers (Companion app) for presence.

## Apple Home (HomeKit)
- Requires Home Hub (Apple TV 4K / HomePod) for remote & automations; Thread BR.
- Strengths: polished UX, family sharing, Siri, Secure Video (iCloud), Adaptive
  Lighting, Home Key (NFC locks), CarPlay garage, Activity history. Matter controller
  native.
- Limits: weak automation logic (use Shortcuts for conditions), limited device
  types, no energy depth, Apple-only users.
- Integrator pattern: HA as brain → HomeKit Bridge/Matter to Apple Home for
  iPhone families; native Matter devices can be shared both ways. Use Home
  architecture (the 2022+ "new architecture") everywhere; all users on current iOS.

## Google Home
- Google Home app + Nest hubs (Thread BR, Matter controller), Gemini for Home voice.
  Script editor for automations (YAML-like), Home APIs for third parties.
- Strengths: Android users, voice, Nest thermostats/cams.
- Limits: cloud-dependent for many functions, local Matter execution partial,
  less granular. Integrate HA via Matter (local) or Google Assistant (cloud).

## SmartThings (Samsung)
- Hubs: Station, v3 (Aeotec), built-in to Samsung TVs/fridges; Zigbee, Z-Wave
  (region), Thread, Matter. **Edge drivers** (Lua) run locally on hub; Routines
  (Rules API for advanced). SmartThings Energy, Samsung appliances, Find.
- Strengths: Samsung appliance integration, mass-market app, Galaxy users.
- Limits: driver ecosystem varies; cloud for many features; not a pro platform.
- HA integration: official SmartThings integration (cloud), or move Zigbee/Z-Wave
  devices to HA directly; share Matter devices.

## Control4 (Snap One / Resideo)
- Dealer-only professional platform: controllers (CORE series), Composer Pro (dealer
  programming tool), drivers (.c4z, Lua; DriverWorks), touchscreens, remotes,
  Episode/Triad audio, Pakedge networking, Araknis, OvrC remote management.
- Strengths: AV distribution, polished UI, dealer support model, lighting (C4
  lighting/Zigbee-based Control4 keypads), security panel integration.
- Limits: licence fees (4Sight), closed, dependent on dealer & drivers, Control4
  Zigbee mesh is proprietary (not Zigbee 3.0 HA interoperable).
- Integration: HA ↔ Control4 via community drivers/integration (Control4
  director API, HACS `control4`), or KNX gateway driver, MQTT drivers. Typical
  combo: Control4 for AV + user interface, KNX for field, HA for niche devices.
- Comparable: Crestron Home, Savant, Josh.ai, URC, Loxone (own bus, Tree,
  Miniserver; strong in EU/Turkey mid-premium).

## Amazon Alexa
- Echo devices as Zigbee/Thread/Matter controllers; Routines. Via HA: Nabu Casa
  or Matter bridge. Good for voice-only households; weak as a primary brain.

## Multi-ecosystem strategy (what to tell clients)
1. Pick **one primary controller** that owns devices (usually HA, or Control4/KNX
   for dealer projects).
2. Expose a **curated subset** to voice/phone ecosystems (no diagnostic entities,
   clean names in the household language, rooms mapped identically).
3. Native Matter devices: commission to the primary first, then multi-admin share.
4. Keep **room names identical** across all ecosystems so voice commands work
   ("salon ışıklarını kapat").
5. Turkish voice support: Google Assistant/Gemini and Siri support Turkish;
   Alexa does not (as of 2026, verify). HA Assist supports Turkish with local STT
   (Whisper/Speech-to-Phrase) and LLM agents.
