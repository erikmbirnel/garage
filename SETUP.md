# Garage Door Automation Setup Guide

## Overview

This setup provides automatic garage door opening when you arrive home, using:
- **GPS tracking** via Home Assistant Companion App
- **WiFi presence** as a backup/faster trigger

## Hardware Requirements

- Raspberry Pi with Home Assistant
- Shelly 1 Gen4 (connected to garage opener)
- Smartphone with Home Assistant Companion App
- **Recommended**: Door position sensor (magnetic reed switch or tilt sensor)

## Step 1: Shelly 1 Gen4 Integration

### Option A: Native Shelly Integration (Recommended)
1. In Home Assistant, go to **Settings → Devices & Services**
2. Click **Add Integration** → Search for "Shelly"
3. Enter your Shelly's IP address
4. The device will appear as `switch.shelly_1_gen4_XXXX`

### Option B: MQTT Integration
1. Enable MQTT in Shelly web UI (http://shelly-ip)
2. Configure MQTT broker in Home Assistant
3. Shelly will auto-discover

**MQTT Security (important):**
- Enable TLS on your MQTT broker (e.g., Mosquitto) to encrypt relay commands
- Set a username and password for MQTT authentication
- Do not expose the MQTT port (1883/8883) to the internet
- Configure Shelly to use MQTT with credentials in its web UI

### Wiring the Shelly to Garage Opener
```
Garage Opener Wall Button Terminals:
    [Terminal 1] -------- [Shelly SW/I]
    [Terminal 2] -------- [Shelly O/OUT]

Shelly Power (use 24V AC from opener or separate supply):
    [L/Live] -------- [Shelly L]
    [N/Neutral] ----- [Shelly N]
```

**Important**: Set Shelly to "Momentary" or "Detached" button mode in its settings.

## Step 2: Configure Entity IDs

Edit `garage_package.yaml` and replace these placeholders:

| Placeholder | Replace With |
|-------------|--------------|
| `switch.shelly_1_gen4_garage` | Your Shelly's actual entity ID |
| `person.your_name` | Your person entity (e.g., `person.erik`) |
| `device_tracker.your_phone_wifi` | Your phone's WiFi tracker entity |
| `notify.mobile_app_your_phone` | Your phone's notification service |
| `zone.home` | Your home zone (usually auto-created) |

## Step 3: Set Up Location Tracking

### GPS (Home Assistant Companion App)
1. Install the HA Companion App on your phone
2. Enable location permissions (Always Allow)
3. In app settings, enable:
   - Location tracking
   - High accuracy mode
   - Zone-based tracking

### WiFi Presence Detection
Choose one method in `wifi_presence_nmap.yaml`:

**Method 1: Router Integration** (Best)
- If you have Unifi, TP-Link, or other supported router, use its integration

**Method 2: nmap Tracker**
```bash
# Install nmap on your Pi
sudo apt-get install nmap
```

**Method 3: Ping Tracker**
- Assign static IP to your phone, then use ping tracker

## Step 4: Install the Configuration

```bash
# Copy files to Home Assistant config directory
cp garage_package.yaml /config/packages/
cp configuration.yaml /config/  # Or merge with existing

# Validate configuration
ha core check

# Restart Home Assistant
ha core restart
```

## Step 5: Test the Setup

1. **Enable automation**: Turn on `input_boolean.garage_auto_open_enabled`
2. **Simulate leaving**: Leave your home zone (or manually turn on `input_boolean.garage_away_mode`)
3. **Return home**: The garage should open when you enter the home zone

## Optional: Add Door Sensor

Adding a sensor prevents triggering when already open and confirms actions.

### Sensor Options:
1. **Shelly Door/Window sensor** - Integrates easily
2. **Zigbee contact sensor** - Requires Zigbee coordinator
3. **ESP32 + Reed switch** - DIY option

### Update Configuration:
In `garage_package.yaml`, change the cover template:
```yaml
value_template: "{{ is_state('binary_sensor.garage_door_sensor', 'on') }}"
```

Add condition to automations:
```yaml
condition:
  - condition: state
    entity_id: binary_sensor.garage_door_sensor
    state: "off"  # Only trigger if door is closed
```

## Customization

### Adjust Arrival Radius
- Go to **Settings → Devices → Helpers**
- Find "Garage Arrival Trigger Radius"
- Default: 150m (triggers when within 150m of home)

### Adjust Cooldown Period
- Prevents repeated triggers
- Default: 15 minutes between auto-opens

### Time Restrictions
Uncomment the time condition in automations to limit hours:
```yaml
- condition: time
  after: "06:00:00"
  before: "23:00:00"
```

## Security Recommendations

### Strongly Recommended: Install a Door Sensor
Without a door sensor, the system cannot distinguish between open and closed states. The relay toggle means a "close" command on an already-closed door will **open** it. A magnetic reed switch or tilt sensor resolves this and enables:
- Auto-close after timeout (automation included but commented out)
- Preventing auto-open when door is already open
- Accurate state reporting on the dashboard

### Shelly Device Hardening
- Change the default Shelly web UI password immediately
- Disable Shelly cloud access if not needed (Settings → Cloud → Disable)
- Place IoT devices on a separate VLAN if your router supports it
- Disable UPnP on the Shelly device

### Home Assistant Access
- Enable MFA (multi-factor authentication) on all HA user accounts
- Use HTTPS for remote access (via Nabu Casa or reverse proxy with TLS)
- Do not expose HA directly to the internet without authentication

### Network Security
- If using nmap tracker, scan only the specific phone IP, not the full subnet
- Assign a static IP to your phone via DHCP reservation
- Consider using 802.1X or WPA3 to reduce WiFi spoofing risk

## Troubleshooting

### Garage doesn't open on arrival
1. Check `input_boolean.garage_auto_open_enabled` is ON
2. Check `input_boolean.garage_away_mode` is ON
3. Check cooldown isn't active
4. Verify GPS is updating in HA (check person entity)

### Opens unexpectedly
1. Check zone size (Settings → Areas & Zones → Home)
2. Increase cooldown period
3. Add time restrictions

### WiFi detection unreliable
1. Assign static IP to phone
2. Reduce nmap scan interval
3. Consider using router integration instead
