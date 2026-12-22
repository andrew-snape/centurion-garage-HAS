# Centurion Garage Door Integration for Home Assistant

A custom integration for controlling Centurion smart garage doors and accessories via the local API.

**What's new in 0.9.7:**
- Works with current versions of Home Assistant again (setup failed since the old setup call was removed)
- The Stop button now works

**What's new in 0.9.6:**  
- State for lamp, vacation, and door syncs automatically from controller API
- Entity icons and device info
- Door entity maps open/closed/opening/closing/stopped/error correctly for Home Assistant
- Configurable polling interval (default 30s)

## Features
- Open, close, and stop the garage door
- Toggle lamp and vacation mode
- All configuration through Home Assistant UI (no YAML required)
- Reliable local control (no cloud, no camera)

## How to install

### Home Assistant Marketplace / HACS (Custom Repository)
1. Open **Marketplace** (or **HACS**) in Home Assistant and add `https://github.com/andrew-snape/centurion-garage-HAS` as a custom repository (category: **Integration**).
2. Install **Centurion Garage Door**.
3. Restart Home Assistant.
4. Add the Centurion integration via **Settings → Devices & Services → Add Integration**.

### Manual
1. Copy `custom_components/centurion/` to your Home Assistant config folder.
2. Restart Home Assistant.
3. Add the Centurion integration via **Settings → Devices & Services → Add Integration**.

MIT License — Developed by Andrew Snape
