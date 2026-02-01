# Garage Door Automation Project

## Overview
Home Assistant automation for a garage door controlled via Shelly 1 Gen4 relay on a Raspberry Pi. Features location-based auto-open with walk radius logic.

## Hardware
- Raspberry Pi running Home Assistant
- Shelly 1 Gen4 relay connected to garage door opener
- Smartphone with Home Assistant Companion App (for GPS tracking)

## Key Logic: Walk Radius
The automation distinguishes between walks and actual trips:
- **Dormant** when staying within 1 mile (1609m) of home
- **Arms** only when exceeding 1 mile radius
- **Triggers** garage open when returning within 50 meters (if armed)

This prevents the garage from opening when returning from neighborhood walks.

## File Structure
```
home_assistant_config/
├── configuration.yaml      # Main HA config entry point
├── garage_package.yaml     # Core automation logic (automations, sensors, scripts)
├── lovelace_card.yaml      # Dashboard UI card
└── wifi_presence_nmap.yaml # WiFi presence detection options
```

## Key Entities (in garage_package.yaml)
- `proximity.home_proximity` - Distance from home in meters
- `input_boolean.garage_exceeded_walk_radius` - Armed state (exceeded 1 mile)
- `input_boolean.garage_auto_open_enabled` - Master on/off switch
- `input_number.garage_walk_radius` - Configurable walk radius (default 1609m)
- `input_number.garage_arrival_radius` - Trigger distance (default 50m)
- `cover.garage_door` - The garage door entity (wraps Shelly switch)

## Placeholders to Replace
Before deploying, replace these in garage_package.yaml:
- `switch.shelly_1_gen4_garage` → actual Shelly entity ID
- `person.your_name` → user's person entity
- `device_tracker.your_phone_wifi` → phone's WiFi tracker entity
- `notify.mobile_app_your_phone` → phone's notification service

## Common Tasks
- **Adjust walk radius**: Edit `input_number.garage_walk_radius` initial value or use dashboard
- **Adjust arrival trigger**: Edit `input_number.garage_arrival_radius` initial value
- **Add door sensor**: Update `cover.garage_door` value_template to use sensor state
- **Add time restrictions**: Uncomment time conditions in automations

## GitHub
Repository: https://github.com/erikmbirnel/garage
